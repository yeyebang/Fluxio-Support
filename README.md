# Fluxio

**纯本地音视频转换工具 · Mac App Store 上架版**

Fluxio 是一款完全在 Mac 本地运行的音视频转换工具。所有转码工作都由应用内置的
FFmpeg 运行时与 Apple 原生 VideoToolbox 硬件编码引擎完成——**文件不会离开你的电脑，
不会上传到任何服务器，也不收集任何个人数据。**

---

## 核心功能

### 一站式格式转换
支持 MP4、MOV、MKV、WebM、AVI、GIF 等视频容器，以及 MP3、M4A、ALAC、AAC、WAV、
FLAC、AIFF、OGG、Opus、M4R 等音频格式。输出格式与编码策略全部可在侧边栏调整。

### Apple Silicon 硬件加速
H.264、HEVC 与 ProRes 优先使用 **Apple 原生 VideoToolbox 编码器**，音频优先使用
**AudioToolbox（aac_at）**。在 M 系列芯片上，1080p 转码速度可接近实时。

### 批量队列
支持一次拖入多个文件排队处理，实时显示每项任务的进度、速度与状态转换日志。

### 无损与专业格式
支持 ALAC、FLAC、ProRes 等无损与专业中间格式，保留标题、作者等元数据，可选
Fast Start 优化以适配网页播放。

### 沙盒安全
应用运行在 macOS App Sandbox 中，只对用户明确选择的文件拥有读写权限。输出目录
通过 Security-Scoped Bookmark 授权，重启后依然有效。

---

## 下载

- **Mac App Store**：即将上架，搜索「Fluxio」即可。
- **开发者直装版**：可通过本仓库的 Releases 获取。

> 提示：App Store 版本与直装版本是两个独立的分发渠道，功能一致。

---

## 隐私

Fluxio 不收集、不上传、不共享任何个人数据或媒体文件。

- 全部转码在本地完成
- 不含第三方分析 / 广告 / 追踪 SDK
- 不需要账号登录（Pro 买断通过 App Store 完成，购买记录由 Apple 管理）
- 唯一的网络请求是向 App Store 查询与校验内购商品状态

完整的隐私政策见 [隐私政策](docs/privacy.md)。

---

## 反馈与支持

遇到问题或有建议，请：

- 打开应用的「关于 Fluxio」窗口查看版本信息
- 在 [技术支持页](docs/support.md) 查看常见问题解答
- 通过邮箱联系：**wangbang@outlook.com**

报告问题时，请附上：

1. Fluxio 版本号与 macOS 版本
2. 复现步骤
3. 任务日志（应用内右键条目 →「查看任务日志」）

---

## 开源许可

Fluxio 内置的 FFmpeg 运行时为 **LGPL v2.1+** 构建（不含 GPL / nonfree 组件），
第三方依赖库的许可证随应用一并分发于 `Resources/licenses/`。

| 组件 | 许可证 |
|---|---|
| FFmpeg | LGPL v2.1 or later |
| libvpx | BSD |
| SVT-AV1 | BSD-2-Clause |
| libopus | BSD |
| LAME | LGPL |
| Apple VideoToolbox / AudioToolbox | Apple SDK 条款 |

---

© 2026 Aw. All rights reserved.
