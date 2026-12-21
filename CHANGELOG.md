# Changelog / 变更记录

本文件记录 Rclade Studio 的所有重要变更。

格式遵循 [Keep a Changelog 1.1.0](https://keepachangelog.com/zh-CN/1.1.0/)，版本号遵循 [Semantic Versioning 2.0.0](https://semver.org/lang/zh-CN/)。

## [Unreleased]

## [0.2.1] - 2026-12-21

### Added
- 文档体系：新增 [docs/README.md](docs/README.md)（文档导航与维护约定）、[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)（架构、协议与平台支持分析）、[docs/BUILDING.md](docs/BUILDING.md)（构建、打包、测试与 CI 指南）。
- 新增 `CHANGELOG.md` 与机器可读引用文件 `CITATION.cff`；新增 `.github/ISSUE_TEMPLATE/config.yml`（Issue 联系入口）。
- README 新增目录、平台支持表、文档导航表、快速上手与完整的项目结构说明。

### Changed
- 重构 [使用说明.md](使用说明.md)：增加适用版本/平台元信息与目录；明确预编译包仅支持 Apple Silicon（arm64）、Intel 需源码构建；补充 Windows/Linux 支持说明。
- 统一 `.github/` 文档：`CONTRIBUTING.md`、`SECURITY.md`、PR 模板与 Issue 模板与文档体系互链，并补充文档自检项。
- 修正 `使用说明.md` 中「切换界面语言会重启引擎」的过时描述——自 v0.2.0 起为前端就地换文案、不重启引擎。

### Fixed
- 同步 `Resources/engine_app.R` 中的 `.RC_VERSION` 为 `0.2.0`，与 `Info.plist` 的 `CFBundleShortVersionString` 一致（引擎界面显示的版本号此前停留在 0.1.0）。
- 修复 CI `test` job 缺少 `libharfbuzz-dev` / `libfribidi-dev` 导致 `textshaping` 编译失败、进而 `marquee → ggforce → deeptime → Rclade` 安装失败的问题。

## [0.2.0] - 2026-11-02

### Added
- **内置 R 运行时**：`scripts/bundle_runtime.sh` 将 R 4.5.3 + `Rclade` + `ggtree` + `deeptime` + `shiny` 打包进 `.app`；完整版无需安装 R，双击即用。
- 发布产物新增精简版 `*-slim.zip`（不含运行时，需自备 R ≥ 4.1 + `Rclade`），与完整版一并由 `scripts/release.sh` 产出。
- `RLocator` 优先使用包内运行时并在启动时自愈间接路径符号链接；`EngineProcess` 注入 `R_LIBS`。
- 新增 GitHub Actions CI（R 往返测试 + macOS 冒烟构建）、`CODEOWNERS`、Dependabot 配置、`CONTRIBUTING.md`、`SECURITY.md`、Issue / PR 模板与 README 徽章。

### Changed
- 界面改为「图版 + 代码抽屉」布局；空态改为虚线拖放区 + 6 张示例卡片；下拉值本地化；配色组实时色卡；对比度与字号层级优化。
- 界面语言切换改为前端就地换文案，不再重启引擎（当前绘图保留）。
- 应用图标改为 SVG 线描黑白风格；示例数据匿名化为 `Taxon_A`。

### Fixed
- 「选择文件」在 WKWebView 中无法打开访达：补齐 `WKUIDelegate.runOpenPanelWith`。
- 类群 / 末端标签被右边界裁切：按实测文本宽度自适应留白。
- 勾选「显示类群标签」后子控件仍锁死：补充原生 `change` / `input` 事件兜底。
- 环形布局末端标签倒字：改用 `geom_text` 接管径向角度。
- 往返测试兼容 CRAN 版 `Rclade` 1.1.5（`groups_label_only` 仅在实际开启时传递）。

## [0.1.0] - 2026-09-15

### Added
- Rclade Studio 首个公开版本：macOS 原生外壳（Swift / Cocoa + `WKWebView`）、`RLocator` 自动定位 Rscript、`EngineProcess` 管理 R 引擎子进程、单实例锁。
- 增强 Shiny 引擎 `Resources/engine_app.R`：三种树源（文件 / 粘贴 Newick / 示例树）、拖入即用、实时预览（450 ms 防抖）、可复现代码导出、PDF/PNG 导出、中英双语界面。
- 往返测试 `tests/test_roundtrip.R`、构建脚本 `build_app.sh`、打包脚本 `scripts/release.sh`、用户手册 `使用说明.md`、`CITATION` 与 MIT `LICENSE`。

[Unreleased]: https://github.com/ZengZichao/Rclade-Studio/compare/v0.2.1...HEAD
[0.2.1]: https://github.com/ZengZichao/Rclade-Studio/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/ZengZichao/Rclade-Studio/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/ZengZichao/Rclade-Studio/releases/tag/v0.1.0