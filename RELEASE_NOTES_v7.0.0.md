# sys工具箱 / sysAI 计算器 7.0.0 正式版

这是 7.0 正式发布版本（versionName `7.0.0`，versionCode `107`），基于开发版 `7.0.0-b107` 的完整功能与修复。

## 本次发布包含

- **全新 sys work Agent 模式**：统一本地/远端 agentic loop、27 个工具、三级权限、并行工具、子代理、Todo 计划、结构化历史与排队发送。
- **proot Debian 13 工作环境**：终端与 Agent 命令统一走 proot + bash，常驻 shell，移除 Android 系统 shell 兼容层。
- **推理后端全面优化**：GGUF/MNN 双引擎、前缀缓存修复与预热落盘、混合模型状态快照、q8 KV + Flash Attention、4K–128K 自适应上下文、结构化压缩实现等效长会话。
- **模型与多模态**：ModelScope/HuggingFace 市场、量化选择、视觉权重、视频/图片输入、语音通话。
- **新界面**：FluidMarkdown 渲染、模型管理页重做、真实厂商图标、停止/撤回/重发/回到底部/终端按钮位置等交互细节。

## 安装

下载 `app-release-7.0.0-arm64.apk`，在 Android 8.0+ / arm64 设备安装；首次使用请导入或从模型市场下载 GGUF / MNN 模型。

## 完整更新日志

从 6.0 到 7.0 的全部变化见仓库内 [CHANGELOG.md](CHANGELOG.md)。

---

开发者：宋阳烁 · 许可：MIT
