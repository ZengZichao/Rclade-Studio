# 构建、打包与测试

本文说明如何从源码构建 Rclade Studio、打包内置 R 运行时、产出 Release、运行测试以及 CI 的构成。读者：贡献者与维护者。

## 1. 前置条件

| 依赖 | 用途 | 说明 |
|---|---|---|
| macOS ≥ 11 | 构建 / 运行 | 外壳使用 Cocoa / WKWebView，无法在 Windows / Linux 构建 |
| Xcode Command Line Tools | 提供 `swiftc`、`xcrun`、`codesign`、`otool`、`install_name_tool`、`ditto` | `xcode-select --install` |
| R ≥ 4.1（已装 `Rclade` 与 `shiny`） | 运行往返测试；执行 `bundle_runtime.sh` 时需要 | 安装：`install.packages("Rclade")`；Bioconductor 依赖（ggtree / deeptime / treeio）随安装自动补齐，缺包时用 `BiocManager::install()` |
| `Info.plist` 中的 `PlistBuddy` | `release.sh` 读取版本号 | macOS 自带 `/usr/libexec/PlistBuddy` |

> 预编译发布包仅面向 Apple Silicon（arm64）。Intel 机型可执行同样的构建命令：`build_app.sh` 按 `uname -m` 自动选择目标架构。

## 2. 快速开始

```bash
./scripts/bundle_runtime.sh   # 可选：把 R + Rclade 打进 Resources/R（完整版必需）
./build_app.sh                # 编译并组装 dist/RcladeStudio.app
open dist/RcladeStudio.app
./scripts/release.sh          # 构建并打包 dist/RcladeStudio-<版本>-<架构>.zip 与 -slim.zip
```

运行往返测试（需要本机 R 已装 `Rclade`）：

```bash
cd tests && Rscript test_roundtrip.R   # 失败时退出码非 0
```

## 3. 脚本说明

### 3.1 `build_app.sh`

1. 以 `uname -m` 确定 `ARCH`（arm64 / x86_64），固定 `MACOS_MIN=11.0`，通过 `xcrun --sdk macosx --show-sdk-path` 取 SDK；
2. 若 `dist/RcladeStudio.app` 已存在，将其移到 `dist/.RcladeStudio.app.old-<时间戳>`（非破坏式，不删除旧构建）；
3. 编译：`swiftc -O -sdk "$SDK" -target "${ARCH}-apple-macosx${MACOS_MIN}" Sources/RcladeStudio/*.swift -o dist/RcladeStudio.app/Contents/MacOS/RcladeStudio`；
4. 组装 bundle：拷贝 `Info.plist`、`Resources/launch_engine.R`、`Resources/engine_app.R`、`Resources/AppIcon.icns`；若存在 `Resources/R/` 则用 `rsync -a --delete` 一并拷入；
5. 写入 `Contents/PkgInfo`，执行 ad-hoc 签名 `codesign --force --deep --sign - dist/RcladeStudio.app`（失败不致命，但 Gatekeeper 会拦截，见 README「首次打开」）。

### 3.2 `scripts/bundle_runtime.sh`

把一套可独立运行的 R 运行时复制进 `Resources/R/`，使完整版 App 不依赖用户机器上的 R。

**关键约束**：macOS 版 R 将 `R_HOME` 编译进可执行文件并忽略 `R_HOME` 环境变量，所以要把内嵌路径**等长**改写为固定间接路径（默认 `/Users/Shared/rclade/rt/R`，可用 `RCLADE_BUNDLE_HOME` 指定更短路径），再由外壳在每次启动时把该路径软链到当前 `.app` 内的 `Resources/R`（`Resources/R/.rclade-link` 记录间接路径与布局）。

| 环境变量 | 作用 |
|---|---|
| `RCLADE_R_HOME` | 指定源 R 的 `R.home()`（其下含 `bin/Rscript`）；不指定时自动在 mamba / micromamba / Homebrew 环境中搜索装有 `Rclade` 的 R |
| `RCLADE_BUNDLE_HOME` | 间接路径（必须不短于源 `R_HOME` 与默认值 `/Users/Shared/rclade/rt/R` 的长度约束），默认 `/Users/Shared/rclade/rt/R` |

处理流程：

1. 识别源布局：`prefix`（conda / micromamba：`<prefix>/lib/R` + `<prefix>/lib/*.dylib` + `<prefix>/bin/Rscript`）或 `home`（Homebrew：`<R_HOME>/bin/Rscript` + `<R_HOME>/lib/*.dylib`）；
2. 复制到临时目录 `Resources/.R-build`（成功后再整体换位，避免中途失败破坏旧运行时）；
3. 等长改写所有二进制 / 脚本中的源 `R_HOME`；
4. 用**源** R 计算 `Rclade` + `shiny` 的依赖闭包，裁剪 `library/`（保留 base / recommended）；
5. 用 `otool -L` 递归收集被引用动态库闭包，拷入对应位置并用 `install_name_tool -change` 改写引用；
6. 对改动过的二进制重新 ad-hoc 签名；
7. 换位到 `Resources/R/`，写入 `.rclade-link`；
8. 自检：在 `env -i` 洁净环境下启动包内 `Rscript`，验证 `Rclade`、`ggtree`、`shiny` 可加载。

产物约 360 MB，`Resources/R/` 已加入 `.gitignore`，不入库。

### 3.3 `scripts/release.sh`

1. 从 `Info.plist` 读取 `CFBundleShortVersionString`，以 `uname -m` 为架构；
2. 调用 `./build_app.sh`；
3. 用 `ditto` 打包完整版 `dist/RcladeStudio-<版本>-<架构>.zip`（含内置运行时，约 200 MB），并附 `使用说明.md`；
4. 若 `Resources/R/` 存在，再用 `rsync --exclude 'Contents/Resources/R'` 产出精简版 `dist/RcladeStudio-<版本>-<架构>-slim.zip`，附 `使用说明.md` 与「此版本需要自备 R.txt」。

## 4. 测试

### 4.1 往返测试 `tests/test_roundtrip.R`

用途：验证「预览参数 → 导出代码 → 干净 R 会话 `eval` → 与直接调用 `Rclade::plot_timetree()` 结果一致」。覆盖的契约：

- 导出代码的 diff 基准动态取 `formals(plot_timetree)`，只导出非默认参数；
- tree 落地规则：示例树 `data(example_tree)` / 粘贴 `ape::read.tree(text=)` / 文件 `read_tree_auto("<真实路径>")`（含多树 `tree_index` / `multi_tree_mode`）；
- 导出代码非交互化：不含 `output` / `overwrite`；
- 干净会话 `eval` 与直接调用结果语义一致。

该测试不依赖 macOS，可在任意装有 R + `Rclade` 的环境运行。

### 4.2 CI（`.github/workflows/ci.yml`）

| Job | Runner | 超时 | 内容 |
|---|---|---|---|
| `test`（R round-trip test） | `ubuntu-latest` | 45 min | 安装 R 4.5（rspm）、系统库（X11 / 字体 / 图像 / curl / ssl / icu）、`BiocManager`、`ggtree`、`Rclade`；验证 `library(Rclade)` 可导入；运行 `Rscript tests/test_roundtrip.R` |
| `app-build`（macOS app smoke build） | `macos-latest` | 20 min | 运行 `./build_app.sh`；检查 `dist/RcladeStudio.app` 内可执行文件、`Info.plist`、`launch_engine.R`、`engine_app.R`；`codesign --verify --deep` |

## 5. 故障排查

| 现象 | 处理 |
|---|---|
| 首次打开提示「已损坏 / 无法打开」 | ad-hoc 签名未公证，右键打开或 `xattr -dr com.apple.quarantine /path/to/RcladeStudio.app`（见 [使用说明.md](../使用说明.md)） |
| `bundle_runtime.sh` 报间接路径过长 | 换更短的 `RCLADE_BUNDLE_HOME`（如 `/Users/Shared/rc/R`），长度不得短于源 `R_HOME` 的字符数 |
| `bundle_runtime.sh` 找不到源 R | 用 `RCLADE_R_HOME=/path/to/lib/R`（prefix 布局）或 `RCLADE_R_HOME=/path/to/R_HOME`（home 布局）显式指定 |
| 往返测试失败 | 确认测试环境 R 中 `Rclade` 可加载、Bioconductor 依赖齐全；测试输出 `PASS / FAIL` 行定位失败契约 |
| 构建后应用仍显示旧版本 | 清理 `dist/` 旧目录后重跑 `./build_app.sh`；确认 `Info.plist` 与 `Resources/engine_app.R` 的 `.RC_VERSION` 一致 |

## 6. 清理与忽略规则

以下路径由构建 / 打包生成，已列入 `.gitignore`，可安全删除后重建：

- `dist/`（含 `.old-*` 旧构建与 zip）
- `Resources/R/`、`Resources/.R-build/`、`.bundle-*`
- `*.iconset/`、`.release-stage/`
- `.DS_Store`、`._*` 等 macOS 元数据；`.Rhistory`、`.RData`、`.Rproj.user/` 等 R 本地文件