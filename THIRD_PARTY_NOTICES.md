# 第三方组件与许可说明

LX 终端（`com.qianshui.linx`）在实现过程中移植、集成了以下开源项目/组件，相关权利归各自作者所有。发布或二次分发时请同时遵守下列许可证：

| 组件 | 用途 | 许可证（以原项目为准） | 说明 |
| --- | --- | --- | --- |
| [Termux](https://github.com/termux/termux-app) | 终端内核 `com.termux.terminal`、`com.termux.view`、`com.termux.shared.terminal.io.extrakeys` 的移植与修改；终端视图、扩展键 | GPL-3.0 | LX 终端在 Termux 0.119.0-beta.3 的终端内核/视图/扩展键基础上做了中文界面、液态玻璃主题、像素级平滑滚动、透明背景等二次开发 |
| [Termux:API](https://github.com/termux/termux-api) | `termux-api` 客户端可执行文件、官方 `termux-*` 脚本、本地 socket 协议 | GPL-3.0 | LX 内置静态 `termux-api` 客户端与 `linx-tapi` 桥，Android 侧由 `TermuxApi.java` 实现各 API 能力 |
| [proot](https://github.com/proot-me/proot) | 免 root 运行 Alpine / Ubuntu 根文件系统 | GPL-2.0 | 通过 `app/src/main/assets/proot-*.pkg` 与 JNI 封装集成 |
| Alpine Linux | 兼容模式根文件系统（Alpine 3.20，`rootfs-*.pkg`） | 各软件包各自许可证（以 GPL/MIT/BSD 等为主） | 仅作为运行环境随包分发 |
| Ubuntu 22.04 | 进阶模式根文件系统（`ubuntu-*.pkg`） | 各软件包各自许可证 | 仅作为运行环境随包分发 |
| Android Open Source Project | Android SDK / 系统 API | Apache-2.0 | 平台依赖 |

## 说明
- 本仓库内含对 Termux 相关源码的修改版本；依据 GPL-3.0，本项目的整体分发应按 GPL-3.0 兼容方式进行，并保留本说明与 `LICENSE`。
- 如果计划删除或替换 Termux 相关组件后再以其他许可证发布，请自行核对每个组件的许可证文本与原项目声明。
- `app/src/main/assets/lx/` 下的脚本、`linx-api`、`linx-tapi.c`、`TapiBridge.java` 等为 LX 项目自有实现；Termux:API 官方脚本与二进制受其原始许可证约束。
