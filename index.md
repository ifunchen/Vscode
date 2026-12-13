# SAP ABAP 課程落地頁

這個專案是以單一 HTML 檔案製作的 SAP ABAP 實戰課程介紹頁，採用淺藍色系視覺設計，並支援桌面與手機瀏覽。

## 頁面內容

- **Hero**：從 ABAP 基礎到企業級程式設計，提供前往課程諮詢表單的 CTA。
- **About**：介紹講師的 SAP / ABAP 專案經驗與實作導向的教學理念。
- **Skills**：展示 ABAP 模組化開發、SAP 資料字典與 Open SQL、ALV 報表，以及 RFC 與介面整合等課程能力。
- **Projects**：呈現企業採購報表、庫存異動介面及員工差旅審核流程，提供分類篩選與說明展開功能。
- **Contact**：提供姓名、Email、電話、課程選擇與留言欄位，並包含基本表單驗證提示。

## 互動功能

- CTA 平滑捲動至諮詢表單。
- 手機版導覽選單可開合。
- 作品可依類別篩選並展開更多說明。
- 頁面捲動後顯示「回到頂部」按鈕。
- 表單驗證必填欄位與 Email 格式。

## 技術與檔案

- 網頁入口：[index.html](./index.html)
- 使用原生 HTML、CSS 與 JavaScript，沒有外部 JavaScript 套件或 CDN。
- JavaScript 集中在單一 `<script>` 標籤，互動事件使用 `addEventListener()` 綁定。
- CSS 使用類別選擇器，不使用 ID 選擇器。
- HTML、CSS 與 JavaScript 均保留區塊插槽註解，方便後續維護。

直接以瀏覽器開啟 `index.html` 即可檢視頁面。
