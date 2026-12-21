# 贡献指南 / Contributing

感谢关注 Rclade Studio！项目目前由个人维护，欢迎 Issue 与 PR。

## 开始之前

- 使用问题、功能建议：使用 [Issue 模板](ISSUE_TEMPLATE/) 提交（bug / feature）；
- 安全问题：**请勿公开提交 Issue**，按 [SECURITY.md](SECURITY.md) 私下报告；
- 文档改哪里、怎么写：见 [docs/README.md](../docs/README.md) 的「文档地图」与「单一事实来源」。

## 提交变更

1. 从 `main` 切出分支，命名如 `feat/xxx`、`fix/xxx`、`docs/xxx`、`ci/xxx`；
2. `main` 受分支保护：**所有变更需通过 Pull Request**，并按 [PR 模板](PULL_REQUEST_TEMPLATE.md) 填写；
3. PR 保持小而聚焦，合并统一采用 squash；
4. 提交信息遵循仓库现有风格：`type: 摘要`（`feat` / `fix` / `docs` / `ci` / `chore`）。

## 本地开发

前置：macOS ≥ 11、Xcode 命令行工具、R ≥ 4.1 且已 `install.packages("Rclade")`。

| 任务 | 命令 | 详见 |
|---|---|---|
| 构建 App | `./build_app.sh`（产物 `dist/RcladeStudio.app`，非破坏式） | [docs/BUILDING.md](../docs/BUILDING.md) |
| 打包内置运行时 | `./scripts/bundle_runtime.sh` | [docs/BUILDING.md](../docs/BUILDING.md) |
| 打包 Release zip | `./scripts/release.sh` | [docs/BUILDING.md](../docs/BUILDING.md) |
| R 端往返测试 | `cd tests && Rscript test_roundtrip.R` | [docs/BUILDING.md](../docs/BUILDING.md) |
| 单独运行引擎 | `Rscript Resources/launch_engine.R <port> <handshake>` | [docs/ARCHITECTURE.md](../docs/ARCHITECTURE.md) |

CI（GitHub Actions）包含两个必需 job：`test`（Ubuntu 上的 R round-trip test）与 `app-build`（macOS 上的 app smoke build）。

## 文档同步

行为、构建流程、架构或引用信息变化时，按 [docs/README.md](../docs/README.md) 的「单一事实来源」更新对应文档：

- 用户可见行为 → [使用说明.md](../使用说明.md)
- 构建 / 脚本 / CI → [docs/BUILDING.md](../docs/BUILDING.md)
- 架构 / 协议 / 平台支持 → [docs/ARCHITECTURE.md](../docs/ARCHITECTURE.md)
- 重要变更 → [CHANGELOG.md](../CHANGELOG.md) 的 `[Unreleased]`
- 发版 → 按 [docs/README.md](../docs/README.md) 的「发版检查清单」执行

## 报告问题

优先使用 Issue 模板（[bug](ISSUE_TEMPLATE/bug_report.yml) / [feature](ISSUE_TEMPLATE/feature_request.yml)）。
**安全问题请勿公开提交**，见 [SECURITY.md](SECURITY.md)。