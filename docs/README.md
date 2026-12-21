# 文档导航与维护约定

本目录存放项目的工程文档。本文件是所有文档的**总入口与维护规范**；面向用户的安装与使用手册在仓库根目录 [使用说明.md](../使用说明.md)，项目总览在 [README.md](../README.md)。

## 文档地图

| 文档 | 读者 | 内容 | 何时更新 |
|---|---|---|---|
| [README.md](../README.md) | 所有人 | 项目门户：定位、平台支持、特性、下载、构建、结构 | 定位 / 特性 / 版本 / 目录结构变化 |
| [使用说明.md](../使用说明.md) | 最终用户 | 安装前提、首次打开、功能一览、FAQ、隐私 | 用户可见行为变化 |
| [docs/ARCHITECTURE.md](ARCHITECTURE.md) | 开发者 | 分层架构、启动协议、文件布局、平台支持分析 | 组件边界 / 协议 / 平台状态变化 |
| [docs/BUILDING.md](BUILDING.md) | 开发者 | 构建、打包运行时、发布、测试、CI、排障 | 脚本 / 依赖 / CI 变化 |
| [CHANGELOG.md](../CHANGELOG.md) | 所有人 | 版本变更记录（Keep a Changelog） | 每次发版 / 重要变更 |
| [CITATION.cff](../CITATION.cff) · [CITATION](../CITATION) | 引用者 | 引用元数据 | 作者 / 版本 / DOI 变化 |
| [.github/CONTRIBUTING.md](../.github/CONTRIBUTING.md) | 贡献者 | 分支、PR、本地开发、提交规范 | 协作流程变化 |
| [.github/SECURITY.md](../.github/SECURITY.md) | 所有人 | 漏洞报告与安全范围 | 安全模型 / 支持版本变化 |
| [.github/ISSUE_TEMPLATE/](../.github/ISSUE_TEMPLATE/) | 报告者 | Issue 表单与联系入口 | 需要新的排查信息时 |
| [.github/PULL_REQUEST_TEMPLATE.md](../.github/PULL_REQUEST_TEMPLATE.md) | 贡献者 | PR 自检清单 | 检查项变化 |

## 单一事实来源（Single Source of Truth）

同一信息只在一处定义，其余文档引用它，不重复维护：

| 信息 | 事实来源 | 需要同步的位置 |
|---|---|---|
| 版本号 | `Info.plist` 的 `CFBundleShortVersionString` | `Resources/engine_app.R` 的 `.RC_VERSION`（引擎界面显示）；README 版本徽章与 Current version；`使用说明.md` 适用版本；`SECURITY.md` 支持版本；`CHANGELOG.md` 最新条目 |
| 平台与系统要求 | `README.md` 的 Platform Support / System Requirements；`Info.plist` 的 `LSMinimumSystemVersion` | `使用说明.md` 安装前提 |
| 用户功能说明 | `使用说明.md` | README 仅做要点概览并链接 |
| 构建命令与脚本行为 | `build_app.sh`、`scripts/*.sh`、`.github/workflows/ci.yml` | `docs/BUILDING.md` 描述它们，不另立第二套命令 |
| 架构与协议 | `Sources/RcladeStudio/*.swift`、`Resources/launch_engine.R`、`Resources/engine_app.R` | `docs/ARCHITECTURE.md` |
| 引用信息 | `CITATION.cff`（纯文本副本：`CITATION`） | README、`使用说明.md` 引用同一文献与 DOI |

## 发版检查清单（Release Checklist）

1. 更新 `Info.plist` 的 `CFBundleShortVersionString`（需要时递增 `CFBundleVersion`）；
2. 同步 `Resources/engine_app.R` 中的 `.RC_VERSION`；
3. 在 `CHANGELOG.md` 将 `[Unreleased]` 内容落到新版本条目并标注日期；
4. 更新 README 版本徽章与「Current version」、`使用说明.md` 适用版本、`SECURITY.md` 支持版本表；
5. 如引用信息变化，同步 `CITATION.cff` 与 `CITATION`；
6. 运行 `cd tests && Rscript test_roundtrip.R`，并确认 CI 两个 job 通过；
7. 打 tag（`vX.Y.Z`），按 [BUILDING.md](BUILDING.md) 执行 `./scripts/release.sh` 并上传附件。

## 写作约定

- **语言**：`README.md` 中英对照（同一小节内英文在前、中文在后）；`使用说明.md` 与 `docs/` 工程文档用中文并保留英文技术术语；Issue / PR 模板中文为主。
- **结构**：文档开头说明读者与适用范围；超过 3 个章节时加目录；标题层级不跳级（`##` → `###`）。
- **标题**：`README.md` 的双语标题统一为 `English / 中文` 形式；中文文档标题保持简洁名词短语。
- **命令**：使用围栏代码块并标注语言（`bash`、`r`）；命令可直接复制运行。
- **链接**：仓库内一律使用相对路径；跨文档引用锚点时核对标题锚点。
- **事实核对**：功能描述以当前源码为准；已失效的历史行为只保留在 `CHANGELOG.md`。
- **禁止**：写入机器相关的绝对路径、个人邮箱、令牌等敏感信息。
- **术语**：版本号遵循 [SemVer](https://semver.org/lang/zh-CN/)；统一称呼「Rclade Studio（外壳）」「引擎（`Resources/engine_app.R`）」「完整版 / 精简版」「内置 R 运行时」。

## 新增文档规则

- 面向最终用户 → 根目录或 `使用说明.md` 的对应章节；
- 面向开发者 / 维护者 → `docs/`，并在本文件的「文档地图」中登记；
- 协作流程类 → `.github/`（GitHub 会自动识别）；
- 任何新增文档都必须能从 `README.md` 或本文件的文档地图到达。