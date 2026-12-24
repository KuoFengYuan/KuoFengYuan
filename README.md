# Feng-Yuan Kuo

**3D vision developer in Taiwan** · [繁體中文](README.zh-TW.md)

I build 3D reconstruction tools for ARKit and LiDAR capture, depth fusion, COLMAP pose refinement, on-device Gaussian Splatting, and web visualization.

> **[LichtFeld Studio](https://github.com/MrNeRF/LichtFeld-Studio) contributor** [![4K+ GitHub stars](https://img.shields.io/github/stars/MrNeRF/LichtFeld-Studio?style=social&label=Stars)](https://github.com/MrNeRF/LichtFeld-Studio)\
> Added [Capture Bridge](https://github.com/KuoFengYuan/lichtfeld-capture-bridge) to the [community plugin marketplace](https://lichtfeld.io/plugins/) ([PR #62](https://github.com/MrNeRF/lichtfeld-studio-web/pull/62)).\
> Restored training convergence on PNG datasets ([PR #4346](https://github.com/MrNeRF/LichtFeld-Studio/pull/4346)).

## AnyReplica

AnyReplica scans spaces and trains 3D Gaussian Splatting models directly on iPhone using Swift and Metal. Preview training live, then walk through and edit the reconstruction or export a model or COLMAP dataset.

**[Try on TestFlight](https://testflight.apple.com/join/hKhVdTUR)** · [View source](https://github.com/KuoFengYuan/splatify-anything)

<details>
<summary>Watch the 30-second iPhone demo</summary>

https://github.com/user-attachments/assets/3f8944d1-145c-4fc3-96c1-3cb5fdb734bf

<sub>Sped-up iPhone screen recording. Demo footage is licensed under [PolyForm Noncommercial 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0/).</sub>

</details>

## Projects

### Capture and reconstruction

- **[Capture Bridge](https://github.com/KuoFengYuan/lichtfeld-capture-bridge)** uses LoopMap or VGGT-Omega to turn photos, videos, and 360° footage into COLMAP datasets. You can refine camera poses and train 3D Gaussian splats in LichtFeld Studio.\
  [Reconstruction demos](https://github.com/KuoFengYuan/lichtfeld-capture-bridge#reconstruction-examples) · [881-photo benchmark](https://github.com/KuoFengYuan/lichtfeld-capture-bridge/blob/main/docs/design.md#corridor)
- **[prior-pose-refine](https://github.com/KuoFengYuan/prior-pose-refine)** refines camera poses, focal length, and lens distortion with COLMAP. It works with AnyReplica captures or other compatible prior models and exports an undistorted 3DGS dataset in the original metric coordinate frame.\
  [Method](https://github.com/KuoFengYuan/prior-pose-refine/blob/main/docs/method.md) · [Benchmarks](https://github.com/KuoFengYuan/prior-pose-refine/blob/main/docs/benchmark.md)
- **[align-capture](https://github.com/KuoFengYuan/align-capture)** extracts frames from a drone's RTSP stream and writes matching MAVLink GPS data into the images for COLMAP.
- **[Recon Studio](https://github.com/KuoFengYuan/reconstudio)** processes video frames, runs COLMAP, and trains 3D Gaussian Splatting models from a local web interface.

### Visualization and tooling

- **[3D Tiles Splat Viewer](https://github.com/KuoFengYuan/cesium-gaussian-splat-viewer)** converts Gaussian splat PLY models to 3D Tiles and displays them on a CesiumJS globe.
- **[RAGGlass](https://github.com/KuoFengYuan/RAGGlass)** shows document retrieval results, source passages, and answers side by side.

## Tools

Swift · Metal · ARKit · COLMAP · Python · TypeScript · CesiumJS
