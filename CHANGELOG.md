# Changelog

本文件记录 Fluxio 的版本变更。

## [1.0.0] — 2026-12-09

首个正式版本，Mac App Store 首发。

### 新增

- **全格式音视频转换**：视频支持 MP4、MOV、MKV、WebM、AVI、GIF；音频支持 MP3、
  M4A、ALAC、AAC、WAV、FLAC、AIFF、OGG、Opus、M4R。
- **Apple Silicon 硬件加速**：H.264 / HEVC / ProRes 优先使用 Apple 原生 VideoToolbox
  编码器，AAC 使用 AudioToolbox（`aac_at`）。
- **批量转换队列**：一次拖入多个文件排队处理，逐项显示进度、速度与状态。
- **任务日志**：每个任务保留完整 FFmpeg 输出，可随时查看与复制。
- **无损与专业格式**：ALAC、FLAC、ProRes 422 等专业工作流支持。
- **元数据保留**：标题、作者等元数据默认保留，可选 Fast Start 优化网页播放。
- **Pro 买断**：一次性买断解锁批量队列、全部专业格式、硬件加速与自定义参数。

### 合规

- **纯 LGPL 内核**：内置 FFmpeg 运行时以 `--disable-gpl --disable-nonfree` 构建，
  不含任何 GPL / nonfree 组件，满足 Mac App Store 审核要求。
- **App Sandbox**：运行在 macOS 沙盒中，仅对用户明确选择的文件拥有读写权限。
- **Security-Scoped Bookmark**：输出目录授权在重启后依然有效。
- **StoreKit 2**：一次性买断商品 `site.nicetalking.fluxio.pro`，支持购买与恢复购买。
- 第三方依赖库许可证随应用分发于 `Resources/licenses/`。

### 界面

- 液态玻璃（Liquid Glass）风格 SwiftUI 界面，适配 macOS 13 及更高版本。

---

[1.0.0]: https://github.com/yeyebang/Fluxio-Support/releases
