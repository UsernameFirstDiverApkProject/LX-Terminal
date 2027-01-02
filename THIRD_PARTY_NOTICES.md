# 第三方组件与许可说明

Lx T-Maducers（`com.qianshui.linx`）在实现过程中移植、集成了以下开源项目/组件，相关权利归各自作者所有。发布或二次分发时请同时遵守下列许可证：

| 组件 | 用途 | 许可证（以原项目为准） | 说明 |
| --- | --- | --- | --- |
| [Termux](https://github.com/termux/termux-app) | 终端内核 `com.termux.terminal`、`com.termux.view`、`com.termux.shared.terminal.io.extrakeys` 的移植与修改；终端视图、扩展键 | GPL-3.0 | 在 Termux 0.119.0-beta.3 的终端内核/视图/扩展键基础上做了中文界面、液态玻璃主题、像素级平滑滚动、透明背景等二次开发 |
| [Termux:API](https://github.com/termux/termux-api) | `termux-api` 客户端可执行文件、官方 `termux-*` 脚本、本地 socket 协议 | GPL-3.0 | 内置静态 `termux-api` 客户端与 `linx-tapi` 桥，Android 侧由 `TermuxApi.java` 实现各 API 能力 |
| [proot](https://github.com/proot-me/proot) | 免 root 运行 Alpine / Ubuntu 根文件系统 | GPL-2.0 | 通过 `app/src/main/assets/proot-*.pkg` 与 JNI 封装集成 |
| Alpine Linux | 兼容模式根文件系统（Alpine 3.20，`rootfs-*.pkg`） | 各软件包各自许可证（以 GPL/MIT/BSD 等为主） | 仅作为运行环境随包分发 |
| Ubuntu 22.04 | 进阶模式根文件系统（`ubuntu-*.pkg`） | 各软件包各自许可证 | 仅作为运行环境随包分发 |
| Android Open Source Project | Android SDK / 系统 API | Apache-2.0 | 平台依赖 |
| [DSH Go](https://github.com/ccch1mneyyy/dsh-Go) | **仅架构思路参考**（LX 引擎 LXE） | AGPL-3.0（原项目） | 见下方「架构思路参考」：未复制任何源代码，LX 引擎全部为原创实现，Lx T-Maducers整体仍按 GPL-3.0 发布 |

## 架构思路参考（未复制代码）

Lx T-Maducers自研 Linux 运行引擎 **LXE**（`com.qianshui.linx.engine` 包）在**架构层面**参考了开源项目 [DSH Go](https://github.com/ccch1mneyyy/dsh-Go)（许可证 AGPL-3.0）公开介绍的设计思路，包括：

- 多档启动策略 + 启动自检（探测可用参数组合并缓存结果）；
- 连续失败自动进入「安全模式」（保守参数优先）；
- 运行资产清单（manifest，含字节数与 SHA-256）校验；
- 本地插件包导入与挂载（插件包声明清单 + 可执行目录 + 环境钩子）。

**LXE 没有复制、改写或翻译 DSH Go 的任何源代码、脚本或资源文件**；上述仅为不受版权保护的思想、架构与流程层面借鉴。依据 AGPL-3.0 的传染性规则，仅借鉴架构思路不构成衍生作品，因此 Lx T-Maducers继续保持 **GPL-3.0** 发布，特此向 DSH Go 作者致谢。

### 记忆与玻璃绘制思路

- **风筝（Kite，`com.kitesol.app`）**：本项目自己开发的另一款应用（非第三方开源组件）。LX 的「每对话独立记忆」存储结构与「记忆会变淡」的整理思路（`AiMemory.java`），以及第三档「通透液态玻璃」的边缘折射分层绘制思路（`Ui.GlassDrawable.drawClear`），参考了风筝的 `Memory.java` 与 `LiquidGlass.java`；LX 中的实现是按 LX 自身场景重新编写的原创代码。
- **Termux 终端内核修改补充**：在 `com.termux.terminal.TerminalSession` 中新增公开方法 `appendDisplayText(String)`，用于把 AI 执行的指令同步显示到终端屏幕（走 `TerminalEmulator.append`，不经过 PTY / shell）。
- **AI 文件工具**：`edit_file`（按原文替换）、`find_files`（递归查找）等参考了开源 coding agent 常见工具的设计思路，全部为 `AiTools.java` 原创实现，未复制任何第三方代码。

GitHub 自动更新检测（`UpdateChecker.java`、`UpdateApkProvider.java`）沿用本项目另一款应用「风筝（Kite）」的同一套自研更新逻辑（下载自校验、签名比对、未知来源授权引导），弹窗 UI 按 LX 自己的 `Ui` 体系（液态玻璃 / 默认风格统一开关）独立重写。

## 说明
- 本仓库内含对 Termux 相关源码的修改版本；依据 GPL-3.0，本项目的整体分发应按 GPL-3.0 兼容方式进行，并保留本说明与 `LICENSE`。
- 如果计划删除或替换 Termux 相关组件后再以其他许可证发布，请自行核对每个组件的许可证文本与原项目声明。
- `app/src/main/assets/lx/` 下的脚本、`linx-api`、`linx-tapi.c`、`TapiBridge.java` 等为 LX 项目自有实现；Termux:API 官方脚本与二进制受其原始许可证约束。

## Alpine Linux minirootfs（轻量协作终端组件）
- 文件：`app/src/main/assets/collab/minirootfs-arm64-v8a.pkg`、`minirootfs-armeabi-v7a.pkg`（均为官方 `alpine-minirootfs-3.20.3-*.tar.gz` 原样改名，gzip 压缩 tar）。
- 来源：https://dl-cdn.alpinelinux.org/alpine/v3.20/releases/
- 许可：Alpine Linux 及其包含的软件包遵循各自开源许可（如 MIT、GPL-2.0、Apache-2.0 等），详见 https://wiki.alpinelinux.org/wiki/Alpine_Linux:Copyright 与各软件包元数据。
- 用途：仅作为内置轻量协作终端组件的精简用户态内核资产，按需释放到应用私有目录运行，不修改原始包内容。

## Termux 原生运行环境
- 文件：`app/src/main/assets/termux-aarch64.pkg`、`termux-armhf.pkg`（官方 Termux bootstrap 压缩包原样打包，仅作运行环境释放到应用私有目录）。
- 来源：Termux 官方 bootstrap 构建（`https://github.com/termux/termux-packages` / `https://archive.termux.dev` 对应的 aarch64 与 arm 架构 bootstrap）。
- 许可：Termux 及其 bootstrap 内各软件包遵循各自开源许可（主要为 GPL-3.0、Apache-2.0、MIT、BSD 等），相关权利归 Termux 项目及各软件包作者所有；本项目未修改 bootstrap 内文件内容。
- 说明：「Termux 原生」运行模式由 LX 自行实现的路径映射桥 `liblinx-bridge.so`（`app/src/main/cpp/linx_bridge.c`）、启动脚本与安装/刷新逻辑组成，**未复制 Termux 应用或 Termux:API 应用的源代码**；`termux-api-*.bin` 为 LX 自研的动态转发壳（`app/src/main/cpp/termux_api_lx.c`），`linx-tapi` 为 LX 自研桥接程序，仅协议兼容 Termux:API 的本地接口与官方 `termux-*` 客户端脚本。
