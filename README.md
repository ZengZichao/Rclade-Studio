# Rclade Studio

[![CI](https://github.com/ZengZichao/Rclade-Studio/actions/workflows/ci.yml/badge.svg)](https://github.com/ZengZichao/Rclade-Studio/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-v0.2.0-blue.svg)](https://github.com/ZengZichao/Rclade-Studio/releases)
[![Platform](https://img.shields.io/badge/platform-macOS%2011%2B%20arm64-lightgrey.svg)](#platform-support--平台支持)
[![ORCID](https://img.shields.io/badge/ORCID-0000--0001--6553--970X-a6ce39?logo=orcid&logoColor=white)](https://orcid.org/0000-0001-6553-970X)

A native macOS desktop client for the [`Rclade`](https://github.com/ZengZichao/Rclade) R package. Rclade Studio does not duplicate any plotting logic: it locates R, verifies dependencies, launches the bundled enhanced Shiny engine on `127.0.0.1`, and presents it as a real app window via `WKWebView`.

[`Rclade`](https://github.com/ZengZichao/Rclade) R 包的 macOS 原生桌面客户端。Rclade Studio 自身不复制任何绘图逻辑：它自动定位 R、校验依赖、在本地回环地址启动内置的增强 Shiny 引擎，并通过 `WKWebView` 将其呈现为一个真正的 App 窗口。

## Table of Contents / 目录

- [Platform Support / 平台支持](#platform-support--平台支持)
- [Highlights / 主要特性](#highlights--主要特性)
- [Documentation / 文档导航](#documentation--文档导航)
- [System Requirements / 系统要求](#system-requirements--系统要求)
- [Download & First Launch / 下载与首次启动](#download--first-launch--下载与首次启动)
- [Quick Start / 快速上手](#quick-start--快速上手)
- [Build from Source / 从源码构建](#build-from-source--从源码构建)
- [Project Structure / 项目结构](#project-structure--项目结构)
- [Contributing & Security / 贡献与安全](#contributing--security--贡献与安全)
- [Citation / 引用](#citation--引用)
- [License / 许可](#license--许可)
- [Acknowledgements / 致谢](#acknowledgements--致谢)

## Platform Support / 平台支持

| Platform / 平台 | Status / 状态 | Notes / 说明 |
|---|---|---|
| macOS ≥ 11 · Apple Silicon (arm64) | ✅ Supported / 支持 | Official prebuilt release, double-click to run. 官方预编译包，开箱即用。 |
| macOS ≥ 11 · Intel (x86_64) | 🛠 Source build / 需源码构建 | Build locally with `./build_app.sh` (follows host arch); no prebuilt zip yet. 本机源码构建即可，暂无预编译包。 |
| Windows | ❌ Not supported / 不支持 | Shell is macOS-only (Cocoa/AppKit + WKWebView). The R engine itself is portable — see [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md#platform-support--平台支持). |
| Linux | ❌ Not supported / 不支持 | Same as above; CI only runs the R engine round-trip test on Ubuntu. 同上；CI 只在 Ubuntu 上验证 R 引擎测试。 |

PDF/PNG export requires macOS ≥ 11.3. Full platform analysis: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md#platform-support--平台支持).

## Highlights / 主要特性

- **Bundled R runtime / 内置 R 运行时**: Release builds ship R 4.5.3 + `Rclade` + `ggtree` + `deeptime` + `shiny` inside the app bundle — no R installation required. The slim build falls back to any local R with `Rclade`.
  发布版内置 R 4.5.3 + `Rclade` + `ggtree` + `deeptime` + `shiny`，无需另装 R；精简版回落使用本机任意装有 `Rclade` 的 R。
- **Drag-and-drop trees / 拖入即用**: Drop a single `.nwk`, `.tre`, `.nex`, or `.nexus` file onto the window; the app records the real path so the exported code is reproducible.
  将单个 `.nwk`、`.tre`、`.nex` 或 `.nexus` 树文件拖入窗口即可自动载入，并保留真实路径以便导出代码可复现。
- **Live preview / 实时预览**: Parameters and tree object are merged reactively with a 450 ms debounce; errors are shown inline.
  参数与树对象响应式合并，450 ms 防抖自动重绘；错误以内联方式展示。
- **Reproducible code export / 可复现代码导出**: Only non-default parameters are exported; running the script in a clean R session reproduces the same figure.
  仅导出非默认参数，在干净 R 会话中运行即可得到同一张图。
- **Bilingual UI / 中英双语界面**: Follows macOS system language by default; switch between Chinese and English at any time from the header or Settings menu.
  默认跟随 macOS 系统语言；可随时通过标题栏或"设置"菜单在中英文之间切换。
- **Local-only / 完全本地**: The engine binds to `127.0.0.1` only; no network access, no external CDN or font requests.
  引擎仅监听 `127.0.0.1`，不联网、无外部 CDN 或字体请求。

## Documentation / 文档导航

| Document / 文档 | Audience / 读者 | Content / 内容 |
|---|---|---|
| [使用说明.md](使用说明.md) | Users / 用户 | 安装前提、首次打开、功能一览、常见问题 |
| [docs/BUILDING.md](docs/BUILDING.md) | Contributors / 开发者 | 构建、打包内置运行时、发布、测试与 CI |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Contributors / 开发者 | 外壳–引擎架构、启动协议、平台支持分析 |
| [docs/README.md](docs/README.md) | Maintainers / 维护者 | 文档地图与维护约定（单一事实来源） |
| [CHANGELOG.md](CHANGELOG.md) | Everyone / 所有人 | 版本变更记录 |
| [CONTRIBUTING.md](.github/CONTRIBUTING.md) · [SECURITY.md](.github/SECURITY.md) | Contributors / 所有人 | 贡献流程 · 漏洞报告 |

## System Requirements / 系统要求

- **macOS ≥ 11 (Big Sur)**; PDF/PNG export requires macOS ≥ 11.3.
  macOS ≥ 11；导出 PDF/PNG 需要 macOS ≥ 11.3。
- **Full release: no R installation required** — a bundled R runtime (R 4.5.3 + `Rclade` + `ggtree` + `deeptime` + `shiny`) ships inside the app bundle.
  完整版无需安装 R —— 发布包内置 R 运行时（R 4.5.3 + `Rclade` + `ggtree` + `deeptime` + `shiny`）。
- **Slim build / source build**: falls back to any local **R ≥ 4.1** with `Rclade` installed.
  精简版或源码构建：回落使用本机任意已安装 `Rclade` 的 **R ≥ 4.1**。
- Prebuilt binaries are Apple Silicon (arm64) only; Intel Macs build from source (see [docs/BUILDING.md](docs/BUILDING.md)).
  预编译包仅支持 Apple Silicon（arm64）；Intel 机型请从源码构建。

## Download & First Launch / 下载与首次启动

Grab the latest release from the [Releases](https://github.com/ZengZichao/Rclade-Studio/releases) page.
从 [Releases](https://github.com/ZengZichao/Rclade-Studio/releases) 页面下载最新版本。

Current version / 当前版本: **v0.2.0** · [CHANGELOG](CHANGELOG.md)

| Edition / 版本 | Contents / 内容 | Local R required / 需自备 R |
|---|---|---|
| `RcladeStudio-<ver>-arm64.zip` (~200 MB) | App + bundled R runtime | No / 否 |
| `RcladeStudio-<ver>-arm64-slim.zip` | App shell only | Yes / 是（R ≥ 4.1 + `Rclade`） |

### First launch / 首次打开

Because the app is signed with an ad-hoc signature and is not notarized, macOS Gatekeeper may show "RcladeStudio is damaged" or "cannot be opened". To allow it:
由于应用使用 ad-hoc 签名且未公证，macOS Gatekeeper 可能提示"已损坏，无法打开"或"无法验证开发者"。解决方法：

1. Right-click `RcladeStudio.app` → **Open** → confirm.
   右键点击 `RcladeStudio.app` → **打开** → 确认。
2. Or run in Terminal:
   或在终端执行：

```bash
xattr -dr com.apple.quarantine /path/to/RcladeStudio.app
```

## Quick Start / 快速上手

1. Drag a single tree file (`.nwk` / `.tre` / `.nex` / `.nexus`) onto the window, or click an example card in the sidebar.
   把单个树文件拖入窗口，或点击侧栏示例卡。
2. Adjust parameters — the plot redraws automatically after ~0.5 s.
   调整参数，约 0.5 秒后自动重绘。
3. Export the figure (PDF/PNG) or copy the reproducible code from the code drawer.
   导出图像，或在代码抽屉复制可复现代码。

Complete feature list and FAQ: [使用说明.md](使用说明.md).

## Build from Source / 从源码构建

Prerequisites: macOS ≥ 11, Xcode Command Line Tools, and R ≥ 4.1 with `Rclade` (for tests and bundling the runtime).
前置条件：macOS ≥ 11、Xcode 命令行工具，以及装有 `Rclade` 的 R ≥ 4.1（用于测试与打包运行时）。

```bash
./scripts/bundle_runtime.sh   # optional: bundle R + Rclade into Resources/R
./build_app.sh                # build dist/RcladeStudio.app
open dist/RcladeStudio.app
./scripts/release.sh          # package dist/RcladeStudio-0.2.0-arm64.zip (+ -slim)
```

Run the round-trip test in an environment with R + Rclade:
在装有 R + Rclade 的环境中运行往返测试：

```bash
cd tests && Rscript test_roundtrip.R
```

Step-by-step instructions, script internals and CI details: [docs/BUILDING.md](docs/BUILDING.md).

## Project Structure / 项目结构

```
Rclade-Studio/
├── Sources/RcladeStudio/
│   ├── main.swift            # NSApp, window, menus, DropWebView, navigation/download delegates
│   ├── RLocator.swift        # Locate Rscript: bundled runtime / R.framework / Homebrew / conda
│   ├── EngineProcess.swift   # Start/stop the R subprocess, log capture, crash callback
│   └── SingleInstance.swift  # Single-instance lock + activate existing instance
├── Resources/
│   ├── launch_engine.R       # Dependency check -> load engine_app.R -> runApp + handshake
│   ├── engine_app.R          # Enhanced Shiny engine (UI/server)
│   ├── AppIcon.{icns,png,svg}
│   └── R/                    # Bundled R runtime (generated by bundle_runtime.sh; gitignored)
├── scripts/
│   ├── bundle_runtime.sh     # Copy + relink R runtime into Resources/R
│   └── release.sh            # Build .app and package full / slim zips
├── tests/test_roundtrip.R    # Reproducible code-export round-trip test
├── docs/
│   ├── README.md             # Documentation map & maintenance conventions
│   ├── ARCHITECTURE.md       # Shell-engine architecture, protocol, platform support
│   └── BUILDING.md           # Build, bundle, release, test & CI guide
├── .github/                  # CI workflow, issue/PR templates, contributing & security policies
├── Info.plist                # Bundle metadata (version 0.2.0)
├── build_app.sh              # swiftc -> assemble .app -> ad-hoc codesign
├── CHANGELOG.md              # Version history
├── CITATION / CITATION.cff   # Citation metadata
├── 使用说明.md               # User guide (Chinese)
├── README.md                 # This file
└── LICENSE                   # MIT
```

## Contributing & Security / 贡献与安全

Contributions are welcome — start with [CONTRIBUTING.md](.github/CONTRIBUTING.md) and the document conventions in [docs/README.md](docs/README.md).
欢迎贡献——请先阅读 [CONTRIBUTING.md](.github/CONTRIBUTING.md) 与文档约定 [docs/README.md](docs/README.md)。

Please report vulnerabilities privately per [SECURITY.md](.github/SECURITY.md).
安全问题请按 [SECURITY.md](.github/SECURITY.md) 私下报告，勿公开提交 Issue。

## Citation / 引用

Rclade Studio is a companion client for the **Rclade** R package. If you use this software in your research, please cite:
Rclade Studio 是 **Rclade** R 包的配套客户端。如在研究中使用本软件，请引用：

> **Rclade**: automated taxonomic collapsing and geological-timescale annotation of time-calibrated phylogenetic trees in R.
> https://github.com/ZengZichao/Rclade
> DOI: https://doi.org/10.64898/2026.08.27.747462

Machine-readable citation metadata: [CITATION.cff](CITATION.cff) (legacy plain text: [CITATION](CITATION)).
机器可读引用信息见 [CITATION.cff](CITATION.cff)（纯文本版：[CITATION](CITATION)）。

## License / 许可

MIT License — see [LICENSE](LICENSE).
MIT 许可证 — 详见 [LICENSE](LICENSE)。

## Acknowledgements / 致谢

Rclade Studio bundles [Shiny](https://shiny.posit.co/) for the UI layer and relies on [Rclade](https://github.com/ZengZichao/Rclade), [ape](https://cran.r-project.org/package=ape), [ggtree](https://bioconductor.org/packages/ggtree), and [deeptime](https://github.com/willgearty/deeptime) for tree parsing, plotting, and geological timescale annotation. Each component retains its own license.
Rclade Studio 内置 [Shiny](https://shiny.posit.co/) 作为 UI 层，并依赖 [Rclade](https://github.com/ZengZichao/Rclade)、[ape](https://cran.r-project.org/package=ape)、[ggtree](https://bioconductor.org/packages/ggtree) 和 [deeptime](https://github.com/willgearty/deeptime) 完成树解析、绘图及地质时间轴标注。各组件保留其原有许可。