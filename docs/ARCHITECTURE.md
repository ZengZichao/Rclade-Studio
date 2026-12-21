# 架构与平台支持

本文描述 Rclade Studio 的分层架构、外壳与引擎之间的启动协议、用户目录布局、内置 R 运行时的打包方式，以及当前的平台支持现状与依据。读者：贡献者与维护者。

## 1. 总览

Rclade Studio 是一个**薄壳 + R 引擎**的双进程架构，自身不复制任何绘图逻辑：

```
┌────────────────────────────────────────────────────────┐
│ 外壳 RcladeStudio.app（Swift：Cocoa / AppKit + WKWebView） │
│   main.swift · RLocator.swift · EngineProcess.swift     │
│   SingleInstance.swift                                  │
└───────────────────────┬────────────────────────────────┘
                        │ Process: Rscript launch_engine.R
                        │          <port> <handshake> [dropfile] [lang]
┌───────────────────────▼────────────────────────────────┐
│ R 引擎（Resources/launch_engine.R + engine_app.R）        │
│   依赖校验 → Shiny App（UI/server）→ 127.0.0.1:<port>      │
└───────────────────────┬────────────────────────────────┘
                        │ 依赖（内置运行时或本机 R 库）
       Rclade · ggtree · deeptime · ape · shiny
```

| 组件 | 位置 | 职责 |
|---|---|---|
| 外壳入口与界面 | `Sources/RcladeStudio/main.swift` | `NSApplication` 生命周期、窗口、菜单、拖放 `DropWebView`、导航与下载代理、语言切换、R 路径选择 |
| R 定位器 | `Sources/RcladeStudio/RLocator.swift` | 按「缓存 → 内置运行时 → R.framework → Homebrew → conda/mamba」顺序定位 `Rscript` 并探测 `Rclade`；分配本地空闲端口；维护内置运行时的间接路径软链 |
| 引擎进程管理 | `Sources/RcladeStudio/EngineProcess.swift` | 启动 `Rscript launch_engine.R ...`、捕获 stderr 日志（上限 64 KB）、`SIGTERM → SIGKILL` 回收、异常退出回调 |
| 单实例 | `Sources/RcladeStudio/SingleInstance.swift` | `instance.lock`（含 PID）+ PID 存活检测 + 通知已运行实例置前 |
| 引擎启动脚本 | `Resources/launch_engine.R` | 强制 UTF-8 locale → 校验 `shiny` / `Rclade` → 加载 `engine_app.R` → `shiny::runApp(host = "127.0.0.1")` → 通过 `launch.browser` 回调写 handshake 文件 |
| 增强引擎 | `Resources/engine_app.R` | Shiny UI 与 server：三种树源、实时预览、参数联动、可复现代码导出、图像导出 |

## 2. 启动时序

1. `AppController.launchEngine()` 调用 `RLocator.findFreePort()`，向内核申请一个空闲的 `127.0.0.1` 端口后释放；
2. `RLocator.findRscriptAsync()` 在后台队列寻找可用的 `Rscript`：
   - 先读缓存 `~/Library/Application Support/RcladeStudio/rscript.cache`；
   - 再看包内 `Contents/Resources/R/bin/Rscript`（若存在且 `hasRclade` 通过）；
   - 否则扫描 macOS 已知安装位置（R.framework、`/opt/homebrew/bin`、`/usr/local/bin`、conda/mamba 环境等），按 `Rscript --version` 实测版本从新到旧，最多探测 6 个是否装有 `Rclade`，取第一个命中的，全部失败则回退最高版本；
3. `EngineProcess.start()` 启动子进程：

   ```
   Rscript <Resources>/launch_engine.R <port> <handshake> [dropfile] [lang]
   ```

   使用内置运行时注入 `R_LIBS=<R_HOME>/library` 与受限 `PATH`；
4. `launch_engine.R` 依次：
   - 将 `LC_CTYPE` 设为 UTF-8 locale（候选：`LC_CTYPE` → `LANG` → `en_US.UTF-8` → `C.UTF-8`）；
   - 校验 `shiny`（缺失退出码 `3`）与 `Rclade` 及其依赖（加载失败退出码 `4`）；
   - `source` 同目录的 `engine_app.R`，调用 `make_engine_app(dropfile, lang)`；失败则回退 `Rclade::run_rclade_shiny()`；
   - `shiny::runApp(app, port, host = "127.0.0.1", launch.browser = function(url) { writeLines(url, handshake); FALSE })`；
5. 外壳以 0.4 s 间隔轮询 handshake 文件，最多 250 次（约 100 秒）；读到 URL 后 `WKWebView.load()`；
6. 引擎异常退出时弹出「重启引擎 / 退出」对话框；`exit 3 / 4` 视为依赖问题并清空 R 路径缓存。

## 3. 外壳 ↔ 引擎契约

| 通道 | 位置 / 形式 | 说明 |
|---|---|---|
| 命令行参数 | `launch_engine.R <port> <handshake> [dropfile] [lang]` | `port`：本地端口；`handshake`：握手文件路径；`dropfile`：拖入文件路径（空串 = 无）；`lang`：`zh` / `en`（缺省 `zh`） |
| Handshake 文件 | `$TMPDIR/rclade_engine_handshake_<UUID>.txt` | 引擎写入真实访问 URL（防端口自增竞态）；外壳读到后加载页面 |
| 拖放通道 | `~/Library/Application Support/RcladeStudio/drop.txt` | `DropWebView` 将拖入的单个树文件**绝对路径**写入该文件；引擎轮询 mtime 自动载入（保留真实路径，导出代码可复现） |
| 语言偏好 | `~/Library/Application Support/RcladeStudio/language.txt` | 外壳与引擎共用；切换语言走 `WKScriptMessageHandler`（`rcladeLang`）前端就地换文案，不重启引擎 |
| R 路径缓存 | `~/Library/Application Support/RcladeStudio/rscript.cache` | 「设置 → 选择 Rscript…」写入；`invalidateCache()` 清除 |
| 单实例锁 | `~/Library/Application Support/RcladeStudio/instance.lock` | 内容为 PID；通过 `kill(pid, 0)` 判断存活，过期锁自动清理 |

## 4. 内置 R 运行时

由 `scripts/bundle_runtime.sh` 生成到 `Resources/R/`（约 360 MB，已 gitignore）。关键约束与做法：

- macOS 版 R 将 `R_HOME` **编译进可执行文件**且拒绝 `R_HOME` 环境变量，因此脚本将二进制内嵌的原始 `R_HOME` 等长改写为固定的间接路径（默认 `/Users/Shared/rclade/rt/R`），并把「间接路径 + 实际布局（`lib/R` 或 `.`）」写入 `Resources/R/.rclade-link`；
- 每次启动时 `RLocator.ensureBundledRuntimeLink()` 重建该间接路径的符号链接指向当前 `.app` 内的运行时——App 被移动或升级后自愈；
- 支持两种源布局：conda / micromamba 的 `prefix` 布局与 Homebrew 的 `home` 布局；
- R 包库按 `Rclade` + `shiny` 的 `Depends / Imports / LinkingTo` 递归闭包裁剪（保留 base / recommended）；
- 用 `otool -L` 递归收集被引用的动态库闭包，用 `install_name_tool -change` 改写为间接路径下的绝对引用，最后逐文件重签名（ad-hoc）；
- 打包完成后自检：`env -i` 环境下启动包内 `Rscript`，检查 `Rclade / ggtree / shiny` 均可加载。

## 5. 安全边界

- 引擎仅绑定 `127.0.0.1`，不监听局域网 / 公网，不发起网络请求；
- `WKNavigationDelegate` 只允许 `127.0.0.1` / `localhost` 与 `about:` / `data:` / `blob:` 内部 scheme，其余导航一律取消（用户主动点击的外链交给系统默认浏览器）；
- 拖入文件仅接受白名单扩展名：`nwk / newick / tre / tree / treefile / nex / nexus / nhx`；
- 广告/遥测：无。

## 6. 测试策略

- `tests/test_roundtrip.R`：预览参数 → 导出代码 → 干净 R 会话 `eval` → 与直接调用 `Rclade::plot_timetree()` 结果一致；覆盖示例树 / 粘贴 Newick / 文件路径（含多树 `tree_index` / `multi_tree_mode`）、只导出非默认参数、导出代码不含 `output / overwrite` 等契约；
- 该测试不依赖 macOS，CI 的 `test` job 在 `ubuntu-latest` 上运行；`app-build` job 在 `macos-latest` 上做外壳冒烟构建与 bundle 布局检查（详见 [BUILDING.md](BUILDING.md)）。

## Platform Support / 平台支持

### 现状

| 平台 | 状态 | 依据 |
|---|---|---|
| macOS ≥ 11 · Apple Silicon (arm64) | ✅ 官方预编译 | `RcladeStudio-<ver>-arm64.zip`（含内置运行时）与 `-slim.zip` |
| macOS ≥ 11 · Intel (x86_64) | 🛠 需源码构建 | `build_app.sh` 以 `uname -m` 为目标架构；未提供 x86_64 预编译包 |
| Windows | ❌ 不支持 | 外壳为 macOS 专有实现（见下） |
| Linux | ❌ 不支持 | 同上；仅 `tests/test_roundtrip.R` 在 Ubuntu CI 上验证 |

### 为什么不是跨平台

**外壳层（`Sources/RcladeStudio/*.swift`）全部依赖 Apple 平台 API，无法在 Windows / Linux 编译运行：**

- `main.swift`：`import Cocoa / WebKit / UniformTypeIdentifiers`；使用 `NSApplication`、`NSWindow`、`NSAlert`、`NSOpenPanel`、`NSSavePanel`、`NSWorkspace`、`WKWebView`、`WKDownloadDelegate`；数据目录写死 `~/Library/Application Support/RcladeStudio/`；
- `RLocator.swift`：`import Darwin`；`realpath`、BSD socket；候选 R 路径只有 macOS 布局（R.framework、Homebrew、`/usr/local/bin`、conda/mamba），没有 Windows 的 `Rscript.exe` 或 Linux 的 `/usr/bin/Rscript`；
- `EngineProcess.swift`：`import Darwin`；用 `kill(pid, SIGTERM / SIGKILL)` 停进程；写死 `.app` 的 `Contents/Resources/R/` 结构与 `PATH=...:/usr/bin:/bin:/usr/sbin:/sbin`；
- `SingleInstance.swift`：`NSRunningApplication` + `DistributedNotificationCenter`。

**构建与打包链同样是 macOS 专有工具：** `build_app.sh`（`xcrun --sdk macosx`、`swiftc -target ${ARCH}-apple-macosx11.0`、`codesign`）、`scripts/bundle_runtime.sh`（`otool`、`install_name_tool`、Mach-O 检测、`codesign`、BSD `sed -i ''`）、`scripts/release.sh`（`PlistBuddy`、`ditto`）。内置运行时 `Resources/R/` 为 Mach-O arm64 可执行文件与 `.dylib` 动态库。`Info.plist` 的 `LSMinimumSystemVersion` 为 `11.0`。

**CI 没有 Windows / Linux 的构建任务：** `.github/workflows/ci.yml` 仅有 `test`（`ubuntu-latest`，只跑 R 引擎测试）与 `app-build`（`macos-latest`）。

### 具备跨平台基础的部分

- `Resources/engine_app.R` 与 `Resources/launch_engine.R` 是纯 R / Shiny 实现，文件操作使用 `tempfile` / `writeLines` / `file.copy` 等平台无关 API，没有 `quartz` / `X11` / `windowsFonts` 等平台专有图形设备调用；
- `launch_engine.R` 已包含 Linux 可用的 `C.UTF-8` locale 回退；
- 依赖包 `Rclade`、`shiny`、`ggtree`、`deeptime`、`ape` 均为跨平台 R 包；
- 外壳与引擎之间的协议（命令行参数 + handshake 文件 + dropfile + language.txt）本身与操作系统无关。

因此，在装有 R + `Rclade` + `shiny` 的 Windows / Linux 上，可以手动执行：

```bash
Rscript Resources/launch_engine.R <port> <handshake_file>
```

然后从 handshake 文件读取 URL 并在浏览器中打开——引擎本身可运行，但这不等同于「软件支持该平台」。

### 若要做跨平台

1. **重写外壳**（工作量主体）：保留引擎与上述协议，用跨平台方案替换 Swift 外壳（Tauri / Electron / pywebview，或「Rscript + 系统默认浏览器」的最简启动器）；按系统实现 R 定位（Windows：`Program Files\R\R-*\bin\Rscript.exe`、`%LOCALAPPDATA%`、conda；Linux：`/usr/bin/Rscript`、`/usr/local/bin`、conda）、子进程终止、应用数据目录、文件对话框与拖放；
2. **运行时与打包**：Windows 内置 `Rscript.exe` 运行时或探测系统 R + 安装包；Linux 提供 AppImage / deb 或依赖系统 R；macOS 补 x86_64 / universal 包；
3. **CI**：增加 `windows-latest`、`ubuntu-latest` 的引擎测试与三平台外壳构建矩阵；
4. **R 侧小修**：`engine_app.R` 中 `.RC_ARCH` 目前把所有 `arm64/aarch64` 标为 "Apple Silicon"（仅显示用）；Windows 下 UTF-8 locale 与带空格路径的引号处理需验证。