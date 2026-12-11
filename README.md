# sys工具箱 · sysAI 计算器 7.0

> 端侧大模型 × 精确科学计算 × Agent 工作环境 —— 全部在本地完成，数据不出设备。

[![Version](https://img.shields.io/badge/version-7.0.0%28109%29-blue.svg)](CHANGELOG.md)
[![Platform](https://img.shields.io/badge/platform-Android%208%2B%20arm64-green.svg)](README.md)
[![License](https://img.shields.io/badge/license-MIT-orange.svg)](LICENSE)

**sys工具箱**（sysAI 计算器）是一款完全本地运行的智能计算与 AI 应用：既有保留根号与分数的精确科学计算内核，又能在本机直接运行 GGUF / MNN 大模型。7.0 版本新增完整的 **sys work Agent 模式**与 **proot Debian 13 工作环境**，让模型可以真正调用工具、读写文件、执行长程任务。

> **本仓库仅作为应用发布 / 下载页，不存放源码。**
> 源码与开发测试仓库：[calculator_android](https://github.com/sys2008/calculator_android)。

---

## 📥 下载安装

- **最新版本**：7.0.0(109) 正式版
- **安装包**：[app-release-7.0.0-arm64.apk](../../releases/download/v7.0.0%28109%29/app-release-7.0.0-arm64.apk)
- **适用设备**：Android 8.0+ / arm64-v8a（暂不支持 x86）
- [进入 Releases 查看全部版本](../../releases)

安装步骤：

1. 下载 APK 并在设备上安装（需允许安装未知来源应用）。
2. 首次使用：进入「模型市场」下载模型，或用「导入」选择本地 GGUF / MNN 模型文件。
3. 进入 **sys work** 页开始对话；左下角悬浮按钮可打开 proot 终端。

---

## ✨ 应用亮点

### 🧮 精确科学计算
- 分数 / 大数全流程运算：`1/3 + 1/3 + 1/3 = 1`，告别浮点误差。
- 根式化简、幂运算、万级阶乘、一元一次/二次方程精确求解。

### 🤖 sys work Agent 模式
- 本地与远端模型统一 Agent 循环，支持多轮工具调用、并行工具与子代理。
- 27 个可用工具（文件、Shell、搜索、联网、计划、提问等），按模型能力自动开放。
- 三级权限（允许 / 询问 / 拒绝）、危险命令拦截、审批卡片。
- 结构化会话历史、Todo 计划、思考强度三档、撤回/编辑重发/排队发送。

### 🐧 proot Debian 13 环境
- 终端与 Agent 命令统一运行在 `proot + Debian 13 /bin/bash` 中。
- 常驻 shell 保持 `cd` / `export` 与已安装程序；支持 apt/dpkg、Python、GNU 工具。
- Termux 式直接输入，命令与输出都留在终端里。

### 🦙 双引擎本地大模型
- **GGUF / llama.cpp**：独立进程 + 前台服务，token 级前缀缓存、混合模型状态快照、内存自适应上下文（4K–128K）。
- **MNN**：主进程端侧加速，prompt cache、内存护栏与 mmap。
- 上下文结构化压缩实现等效长会话；生成速度与缓存命中率实时上屏；熄屏/切后台继续生成。

### 🖼️ 多模态与新界面
- 图片、多图、视频输入，语音通话与实时 ASR。
- FluidMarkdown 渲染，表格/代码块/思考折叠块表现稳定。
- LM Studio 风格模型市场、真实厂商图标、单量化删除与缓存清理。
- 回到底部箭头按钮、终端按钮左下角停靠等交互细节。

### 🛡️ 隐私优先
所有计算与推理 100% 在设备本地完成；不收集、不上传。只有当用户主动配置 OpenAI 兼容接口时才会连接远端模型。

---

## 📝 更新日志

从 6.0 到 7.0 的全部变化见 [CHANGELOG.md](CHANGELOG.md)。

---

## 🙏 致谢

llama.cpp、MNN、FluidMarkdown、Termux / proot、[OpenCode](https://github.com/sst/opencode) 与 [DeepSeek harness](https://github.com/deepseek-ai/deepseek-harness)。

---

## 👨‍💻 开发者

**宋阳烁**

许可：MIT，详见 [LICENSE](LICENSE)。
