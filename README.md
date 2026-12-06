# AI 助教批閱工作站（Gemini 獨立版）

> 原作：Ray's Classroom Lab・Design by Ray Chen／陳耿睿  
> 本版本已改造為可獨立執行的單檔網頁應用程式，改接 Google Gemini API，並支援一般瀏覽器直接匯出 PDF 與全班成績表 CSV。

## 功能特色

- **台灣直書作文簿擬真批改**：上傳學生手寫作文照片（含 JPG／PNG／HEIC）或 PDF 掃描檔，由 Gemini 逐格轉錄並以紅筆標示錯別字、標點、語病、補字、佳句波浪線與段落眉批。
- **會考寫作四向度評分與評語助手**：依立意取材、結構組織、遣詞造句、錯別字格式標點評定 1～6 級分與百分制，支援勾選罐頭評語、AI 自動撰寫與一鍵整合。
- **自動生成「錯字訂正頁」**：自動彙整已採用的錯別字，產生可供列印練寫的稿紙頁。
- **全班批次批閱與匯出**：支援單篇與全班批次上傳、省額度模式、503 尖峰自動重試與備援切換，並可直接由瀏覽器下載 A4 橫式批改 PDF 及 Excel 相容的 UTF-8 BOM 成績總表 CSV。

## 使用方式

1. 直接開啟 GitHub Pages 線上網址，或下載 `index.html` 於瀏覽器雙擊開啟。
2. 點擊右上角 **「設定 API Key」**，填入您從 [Google AI Studio](https://aistudio.google.com/apikey) 取得的 Gemini API Key。
3. 點擊 **「測試連線並載入可用模型」** 確認後儲存（預設使用 `gemini-4-hydrogen` 與省額度模型 `gemini-3.5-flash-lite`）。
4. 即可開始單篇或全班批次批閱；未填 API Key 亦可瀏覽內建範例作文並體驗 PDF 下載。

## 隱私說明

本工具為純前端網頁，您的 Gemini API Key、批閱紀錄與老師修改皆僅儲存於您自己裝置的瀏覽器（`localStorage`），不會上傳至任何第三方伺服器。
