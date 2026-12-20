# OrderCreator 專案架構與維護指南

直接在瀏覽器開啟 [index.html](index.html) 即可執行。HTML、CSS 和 JavaScript 都在這個檔案內，沒有建置步驟、後端或資料庫。操作方式見 [README.md](README.md)。

## 要改哪裡

在 [index.html](index.html) 搜尋下列名稱即可定位程式。表中的 `#` 代表元素 ID，例如 `#itemTemplate` 可搜尋 `id="itemTemplate"`。

| 修改目標 | 在 `index.html` 搜尋 | 一起檢查 |
| --- | --- | --- |
| 公司抬頭與聯絡方式 | `companyName`、`companyAddress`、`companyTel`、`companyFax` | `readMeta()` 讀取這四個常數 |
| 預設客戶、專案、日期 | `#customerName`、`#projectName`、`formatDateForInput()` | 前兩欄的初始值在 HTML，日期在載入時設定 |
| 預設品項與新增空白列 | `DEFAULT_ROWS`、`#itemTemplate`、`addRow()` | 初始範例和新增列的預設值分開設定 |
| 桌面與手機版面 | `.items-table`、`@media (max-width: 768px)` | 手機版使用 CSS Grid 和 `data-label` 顯示欄名 |
| 品名排序 | `#sortKeywords`、`#sortForm`、`sortByKeywords()` | 輸入框的 `value` 預設為「直管、法蘭」，送出表單才排序 |
| 拖曳與鍵盤移動 | `.drag-handle`、`startDrag()`、`moveRow()` | 方向鍵事件在 `addRow()`，捲動與取消在 `startDrag()` |
| 圖面讀取與操作 | `setupDrawing()`、`readClipboardImage()`、`readDrawing()`、`#drawingDialog` | `DRAWING_TYPES` 統一設定檔案選擇器與剪貼簿接受的格式 |
| PDF 圖面縮放 | `.pdf-scale`、`setScale()`、`renderSheet()` | 各圖面的 `pdfScale` 只套用於預覽與 PDF |
| 預覽與 PDF 版面 | `buildSheetHtml()`、`.sheet-table`、`downloadPDF()` | 共用訂購單 HTML，PDF 另做分頁 |
| Excel 欄位與格式 | `downloadExcel()`、`setCell()`、`EXCEL_FONT` | ExcelJS 在程式內建立活頁簿，`Example.xlsx` 只供參考 |
| 檔名與日期格式 | `buildFilename()`、`sanitizeFilenamePart()`、`formatRocDate()` | 檔名用西元日期，訂購單內文用民國日期 |
| Email | `EMAIL_TO`、`buildEmailSubject()`、`buildEmailBody()` | `sendEmail()` 用 `mailto:` 開啟郵件程式，附件需手動加入 |

## 資料如何流動

每次預覽或匯出都會重新讀取表單。`readMeta()` 取得公司常數、客戶、專案與日期，`collectRows()` 取得當下的項目、字色與圖面。

```text
readMeta() + collectRows()
├─ 預覽   renderPreview() → renderSheet() → #previewContent
└─ 匯出前檢查 validateBeforeExport()
   ├─ PDF    downloadPDF() → renderSheet() → #printContent → html2canvas → jsPDF
   ├─ Excel  downloadExcel() → ExcelJS → .xlsx
   └─ Email  sendEmail() → 郵件主旨與純文字內文 → mailto
```

文字輸入停止 150 毫秒後，`debounceRenderPreview()` 會更新預覽。新增、刪除和移動列會呼叫 `refreshRows()`，立即重編畫面上的項次並更新預覽。重新整理頁面會清除本次編輯的資料與圖面。

### 項目資料與順序

`#tbody` 中的每個 `<tr>` 代表一筆可編輯的項目。**目前的列順序就是匯出順序。** `collectRows()` 逐列產生下列欄位。

| 欄位 | 來源與規則 |
| --- | --- |
| `no` | 略過空白列後從 1 連續編號。畫面列號可能與匯出項次不同 |
| `name`、`qty`、`unit`、`remark` | 依 `input[name]` 讀取並去除頭尾空白。數量在此仍為字串，寫入 Excel 時才轉換為數值 |
| `highlightRemark` | 來自該列紅字按鈕的 `aria-pressed`，轉成布林值 |
| `drawing` | 從 `drawings.get(tr)` 取出 `src`、`extension`、`width`、`height` 和 `pdfScale`。無圖時為 `undefined` |

只要有圖面，或任一具名輸入欄有非空白且不同於 `defaultValue` 的值，該列就會保留。只含預設數量「1」和單位「只」的列會略過。

**排序時要移動原本的 `<tr>`。** 圖面以列元素為 `WeakMap` 的鍵，按鈕事件也綁在原列。只交換文字或重建列會失去這些關聯。關鍵字排序會用 NFKC 正規化並轉小寫，依第一個符合的關鍵字分組，維持組內原順序。只有送出排序表單才會重新分組，手動微調後仍可繼續編輯。

### 圖面與匯出

- `setupDrawing()` 將選檔、剪貼簿按鈕和該列的 `paste` 事件交給 `updateDrawing()` 處理。只有點按按鈕才會透過 `readClipboardImage()` 呼叫 `navigator.clipboard.read()`。使用快捷鍵時，直接取用貼上事件中的圖片檔，讓一般文字貼上保留瀏覽器原本的行為。
- `readDrawing()` 解碼 PNG、JPEG 或 WebP，將長邊限制在 2400 像素以內，等比例產生 JPEG 或 PNG 資料網址。讀取成功後才替換原圖。圖面讀取期間，`validateBeforeExport()` 會暫停匯出與 Email 操作。
- `setScale()` 將每張圖的縮放限制在 25% 至 200%。100% 時，圖面等比例放入欄寬一半、長寬比 4:3 的範圍。調整時以百分比設定圖片寬度，高度自動計算，讓分頁程式量到縮放後的高度。換圖會重設為 100%。
- 預覽和 PDF 共用 `renderSheet()`。每個項目和圖面包在同一個 `<tbody>`，`downloadPDF()` 等圖片解碼後量高度，以整組為單位放入 A4 直式頁面。調整表格結構時要保留這個分組。
- Excel 以第 8 列為表頭，第 9 列起寫入明細。B 至 F 欄依序為項次、品名、數量、單位、備註。有圖時多占一列，合併 C 至 F 欄放圖。請用 `rowIndex` 追蹤工作表列號，項次無法直接推算圖片位置。

## 如何新增「規格」欄

1. 在 `.items-table` 的表頭及 `#itemTemplate` 新增對應欄位。輸入框使用 `name="spec"` 和 `aria-label="規格"`，外層儲存格加上 `data-label="規格"`，並調整手機版欄位配置。
2. `addRow()` 和 `collectRows()` 會自動處理具名輸入框。如需範例資料，在 `DEFAULT_ROWS` 加入 `spec`。若欄位必填，在 `validateBeforeExport()` 加入檢查。
3. 在 `buildSheetHtml()` 更新欄寬、表頭與內容，透過 `escapeHtml(row.spec)` 放入文字。同步調整圖面列的 `colspan`。
4. 在 `downloadExcel()` 更新欄寬、表頭、儲存格位置、合併範圍與圖片位置。在 `buildEmailBody()` 加入規格文字。

## 修改後如何驗證

先確認瀏覽器能從 jsDelivr 載入 Pico CSS、html2canvas、jsPDF 與 ExcelJS。版本和網址都在 `<head>`。目前專案採手動驗證，可用下列案例檢查改動。

| 操作 | 預期結果 |
| --- | --- |
| 依序填入「法蘭 B」「直管 A」「其他」「直管 C」，直接按預設排序 | 順序為「直管 A」「直管 C」「法蘭 B」「其他」 |
| 為「直管 C」加圖及紅字備註，拖到第一列，再用 ↓ 移動一列 | 圖面、字色和文字始終跟著「直管 C」，編號即時更新 |
| 同一張圖分別加入兩項，設成 50% 和 150%，排序後匯出 | 預覽與 PDF 的圖面寬度相差三倍，Excel 中兩張圖等大。點百分比可還原 100% |
| 用剪貼簿按鈕加入截圖，再到另一列的品名欄貼圖與貼文字 | 圖片只更新目標列，文字照常填入欄位 |
| 剪貼簿只有文字或瀏覽器拒絕讀取時，按已有圖面的「貼上」 | 顯示操作提示並保留原圖，仍可使用快捷鍵或選檔 |
| 插入空白列，另加一列只附圖面 | 預覽與匯出略過空白列，保留只有圖面的列，編號連續 |
| 加入足以跨頁的圖面，匯出 PDF 與 Excel | PDF 每頁有表頭，圖面與項目同頁。Excel 圖面在正確項目下方，下一筆資料未被遮住 |
| 在手機寬度拖曳，再移除或更換圖面 | 可操作把手與圖面按鈕，預覽同步更新 |
| 在瀏覽器主控台執行 `buildEmailBody(readMeta(), collectRows())` | 可直接檢查內文順序及含圖標示，無須寄信 |
