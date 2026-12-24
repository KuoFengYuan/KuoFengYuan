# Feng-Yuan Kuo

**台灣的 3D 視覺開發者** · [English](README.md)

我開發 3D 重建工具，涵蓋 ARKit／LiDAR 拍攝、深度融合、COLMAP 相機姿態優化、手機端 Gaussian Splatting 訓練與網頁檢視。

> **[LichtFeld Studio](https://github.com/MrNeRF/LichtFeld-Studio) 貢獻者** [![GitHub 星數 4,000+](https://img.shields.io/github/stars/MrNeRF/LichtFeld-Studio?style=social&label=%E6%98%9F%E6%95%B8)](https://github.com/MrNeRF/LichtFeld-Studio)\
> 我開發的 [Capture Bridge](https://github.com/KuoFengYuan/lichtfeld-capture-bridge) 已在[社群外掛市集](https://lichtfeld.io/plugins/)上架（[PR #62](https://github.com/MrNeRF/lichtfeld-studio-web/pull/62)）。\
> 修正 PNG 資料集訓練不收斂的問題（[PR #4346](https://github.com/MrNeRF/LichtFeld-Studio/pull/4346)）。

## AnyReplica

AnyReplica 可以用 iPhone 掃描空間，並透過 Swift 與 Metal 在手機上直接訓練 3D Gaussian Splatting 模型。訓練時可即時預覽，完成後可走訪、編輯模型，或匯出模型與 COLMAP 資料集。

**[在 TestFlight 試用](https://testflight.apple.com/join/hKhVdTUR)** · [查看原始碼](https://github.com/KuoFengYuan/splatify-anything)

<details>
<summary>觀看 30 秒 iPhone 實錄</summary>

https://github.com/user-attachments/assets/3f8944d1-145c-4fc3-96c1-3cb5fdb734bf

<sub>經加速的 iPhone 螢幕錄影。示範影片採 [PolyForm Noncommercial 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0/)，限非商用。</sub>

</details>

## 專案

### 拍攝與重建

- **[Capture Bridge](https://github.com/KuoFengYuan/lichtfeld-capture-bridge)** 透過 LoopMap 或 VGGT-Omega，將照片、影片與 360° 全景影像轉成 COLMAP 資料集。可直接在 LichtFeld Studio 精修相機姿態並訓練 3DGS 模型。\
  [重建示範](https://github.com/KuoFengYuan/lichtfeld-capture-bridge/blob/main/README.zh-TW.md#重建案例) · [881 張照片實測](https://github.com/KuoFengYuan/lichtfeld-capture-bridge/blob/main/docs/design.zh-TW.md#走廊)
- **[prior-pose-refine](https://github.com/KuoFengYuan/prior-pose-refine)** 用 COLMAP 修正相機姿態、焦距與鏡頭畸變，支援 AnyReplica 拍攝資料與其他相容的先驗模型。輸出去畸變的 3DGS 資料集，並維持與輸入的公尺座標系對齊。\
  [運作方式](https://github.com/KuoFengYuan/prior-pose-refine/blob/main/docs/method.zh-TW.md) · [實驗數據](https://github.com/KuoFengYuan/prior-pose-refine/blob/main/docs/benchmark.zh-TW.md)
- **[align-capture](https://github.com/KuoFengYuan/align-capture)** 從無人機 RTSP 影像擷取照片，寫入對應的 MAVLink GPS 資料，供 COLMAP 使用。
- **[Recon Studio](https://github.com/KuoFengYuan/reconstudio)** 在本機網頁介面處理影片影格、執行 COLMAP 與訓練 3D Gaussian Splatting 模型。

### 檢視與分析工具

- **[3D Tiles Splat Viewer](https://github.com/KuoFengYuan/cesium-gaussian-splat-viewer)** 將 PLY 格式的 Gaussian Splatting 模型轉為 3D Tiles，在 CesiumJS 地球上檢視。
- **[RAGGlass](https://github.com/KuoFengYuan/RAGGlass)** 並排顯示文件檢索結果、來源段落與回答，方便對照。

## 使用工具

Swift · Metal · ARKit · COLMAP · Python · TypeScript · CesiumJS
