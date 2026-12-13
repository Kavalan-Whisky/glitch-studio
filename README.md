# 故障藝術工作室 Glitch Studio

像素排序與資料彎折故障藝術工具，單一 `index.html`、無外部相依。

## 功能
- 內建種子生成圖案（風景／色塊／圓環／彩條）；亦可上傳圖片（僅本機處理）
- 像素排序：橫列／直欄、依亮度／色相／飽和度／紅通道、閾值區間、反向
- RGB 頻道錯位、列位移撕裂、資料彎折（區塊重排／通道旋轉／反相）、掃描線＋RGB 分離、種子噪點
- 可重現種子（mulberry32 + FNV-1a 雜湊）、效果疊加、Undo／重設、步驟紀錄、PNG 下載

## 技術
核心函數以純 RGBA 像素陣列運作，透過 `window.__app` 暴露供測試
（`pixelSort`、`sortLine`、`channelShift`、`rowDisplacement`、`databend`、`scanlineEffect`、`rngFromSeed` 等）。
