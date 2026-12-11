# sysToolbox · sysAI Calculator 7.0

> On-device LLM × exact arithmetic × a real Agent workspace. Everything runs locally.

[![Version](https://img.shields.io/badge/version-7.0.0%28109%29-blue.svg)](CHANGELOG.md)
[![Platform](https://img.shields.io/badge/platform-Android%208%2B%20arm64-green.svg)](README.md)
[![License](https://img.shields.io/badge/license-MIT-orange.svg)](LICENSE)

**sysToolbox (sysAI Calculator)** keeps fractions and radicals exact, runs GGUF / MNN models on your device, and in 7.0 adds a full **sys work Agent mode** plus a **proot Debian 13 environment** — so the model can call tools, edit files and finish long tasks.

> **This repository is an app release / download page only. No source code is stored here.**
> Development repository: [calculator_android](https://github.com/sys2008/calculator_android).

## Download

- **Latest version**: 7.0.0(109) stable
- **APK**: [app-release-7.0.0-arm64.apk](../../releases/download/v7.0.0%28109%29/app-release-7.0.0-arm64.apk)
- **Requirements**: Android 8+ / arm64-v8a (no x86 builds)
- [All releases](../../releases)

Install the APK, then import a GGUF/MNN model or download one from the built-in market. Open **sys work** to chat; use the bottom-left floating button for the proot terminal.

## Highlights

- **Exact math** — fractions, big integers, radicals, powers, factorials and equation solving without floating-point drift.
- **sys work Agent** — one loop for local and remote models, 27 tools, allow/ask/deny permissions, parallel tools, sub-agents, todos, structured history, undo / edit-and-resend / queued sends.
- **proot Debian 13** — terminal and agent commands run in `proot + /bin/bash`; persistent shell, apt/dpkg, Python and GNU tools.
- **Dual engines** — GGUF via llama.cpp in a foreground service; MNN in the main process. Prefix cache, hybrid snapshots, q8 KV, Flash Attention, 4K–128K adaptive context and structured compaction.
- **Multimodal UI** — image/multi-image/video input, voice calls, FluidMarkdown rendering, LM Studio-style model market, real vendor icons.
- **Privacy first** — no telemetry, no upload; remote APIs only when you explicitly configure one.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for every change from 6.0 to 7.0.

## Credits & license

llama.cpp, MNN, FluidMarkdown, Termux/proot, [OpenCode](https://github.com/sst/opencode), [DeepSeek harness](https://github.com/deepseek-ai/deepseek-harness).

Developer: **Song Yangshuo**. MIT — see [LICENSE](LICENSE).
