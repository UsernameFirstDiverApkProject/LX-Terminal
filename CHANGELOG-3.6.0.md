# LX 终端 3.6.0 更新说明（versionCode 34）

包名 `com.qianshui.linx`，minSdk 21 / targetSdk 28，arm64-v8a + armeabi-v7a，签名证书与 3.0.0 ~ 3.5.1 相同（SHA-256 `a030fb7f3435e663198325a40882916f39dabca74fca366d972f961c9929e77f`），可直接覆盖安装 2.9.1 / 3.0.0 ~ 3.5.1，数据不丢。

---

## 0. 声明

- 本版未引入新的第三方依赖库；`engine/NativeChroot.java`、`remote/*` 为本项目原创实现。
- 远程功能协议（UDP 8555 发现 / TCP 8554 握手与 CMD 指令格式）沿用本项目作者自有「远控台」的公开协议结构，重新在 LX 包名 `com.qianshui.linx` 下自写实现；**未使用远控台的包名 `com.yj.remote` 与签名证书**。
- 3.1.0 的 DSH Go 架构思路声明、3.2.0 的风筝（Kite）借鉴声明保持不变；LX 终端继续以 **GPL-3.0** 发布。
- 上传源码包已剥离全部代码注释（Java / Kotlin / XML 注释 0 条、中文注释 0 条）。

---

## 1. 三种运行环境定位 + 默认模式 + 提示符

- **模式定位**
  - ① Alpine 3.20「兼容模式 · 免 root」：秒开、极低占用、普通用户身份（提示符 `$`）。
  - ② Ubuntu 22.04「进阶模式 · 免 root」：apt / glibc 完整开发环境、普通用户身份（提示符 `$`）；**未 root 设备的默认环境**。
  - ③ Linux 环境「原生模式 · 需 root」：自研 LXE-3.0 原生 chroot 引擎、真 root 身份（提示符 `#`）；**有 root 设备的默认环境**。
- **默认模式**：首次启动（尚无模式记录）在后台探测 root 后自动选择：有 root → Linux 原生模式；无 root → Ubuntu 进阶模式，并写入偏好；之后仍按用户手动选择生效。
- **提示符 `#` / `$`**：`LINX_ROOT` 只由实际运行模式决定——仅原生 chroot（真 root）为 `1` 显示 `#`；兼容 / 进阶模式（即使手机本身已 root）为 `0`，提示符固定显示普通用户 `$`（不再被 proot 伪 root 误显示成 `#`）。

## 2. 自研 Linux 引擎 LXE-3.0（`engine/NativeChroot.java`）

- 新增完全自写的原生 chroot 启动引擎（`LXE-3.0.0`）：用 root 直接 bind `/dev` `/proc` `/sys` `/sdcard` 共享 tmp / hosthome 与已启用插件目录，再 `chroot` 进 rootfs 启动登录 shell，**不依赖第三方 proot 二进制**。
- 引擎探测对 Linux 模式走原生 chroot 探针（`echo LXOK`），并缓存结果；原生不可用时自动回退经典 chroot / 兼容模式。
- `engine-manifest.json`：`engineVersion 3.0.0`，`runtimeVersion lx-3.6.0-native-chroot`。
- 兼容 / 进阶模式仍保持免 root 定位（使用既有的 LXE 策略表 + 运行时探测），不强行要求 root。

## 3. AI 插件管理升级

- 插件列表（AI 面板 →「插件管理」）每一项新增**启用开关**：可单独启用 / 停用，状态持久化在 `linx_plugin_state`。
- 删除插件保留并同步清理启用状态；停用的插件不进入 `PATH` 也不加载 `profile.sh` / `profile.d` 钩子（`/etc/profile.d/90-lx-plugins.sh` 仅列出已启用插件）。
- 原生 chroot 引擎只挂载已启用插件目录。

## 4. 快捷指令入口 + 远程功能（实验性）

- 快捷指令标题旁：**去掉 AI 旁的红色「（实验性功能）」**；AI 旁新增「远程」按钮并单独带红色「（实验性功能）」标签。
- 「远程」面板：
  - **本机被控（LX 终端）**：开关（需 root），显示本机地址与 4 位配对码；开启后 UDP 8555 应答发现（类型 `LINX`）、TCP 8554 等待控制端；支持远程执行 root 指令并回执、实时屏幕画面（`screencap` 缩放 JPEG 流）、远程点击 / 滑动（`input tap/swipe`）、返回 / 主页 / 多任务（`input keyevent`）、设备信息。状态持久化，重启 App 自动恢复。
  - **连接设备**：局域网自动扫描（广播 + /24 单播探测）与手动输入 IP + 配对码连接；设备卡片按类型标注「LX终端」「专用端」，普通第三方远控端不标注。
  - **连接后**：实时画面（fitCenter，只显示最新帧）、画面点按 = 点击、拖动 = 滑动、快捷导航（返回 / 主页 / 多任务）、截图（请求当前帧）、指令输入 + 执行回执、日志区（最多保留 12000 字）、断开 / 返回设备列表。
- 配套独立 App **LX远程 专用端**（仓库 `LX-Remote`，包名 `com.qianshui.lxremote`，约 0.65MB）：桌面无图标，无障碍服务开启后在局域网等待连接（类型 `LXREMOTE`，默认配对码 2468），提供实时截图、远程手势、导航、普通权限指令回执与设备信息；连接后 LX 终端侧标注「专用端」。详见 `LX-Remote` 仓库 README。

## 5. 卡顿 / 闪烁问题修复与逻辑加固

- `TerminalView`：高频输出时 `onScreenUpdated` 与光标闪烁改用 `postInvalidateOnAnimation()` 合并重绘（每帧最多一次），避免 `top` / 大量输出时整屏反复重绘造成卡顿和闪烁。
- 模式切换文件监视（`linx-mode` 写入 `request`）增加 400ms 去抖，避免 FileObserver 连续回调触发重复重启会话。
- 首次启动默认模式探测从 UI 线程移出（原实现会在 `onCreate` 主线程调用 root 探测），避免冷启动卡顿。
- `Setup` 配置版本升至 3.6.0，老 rootfs 启动时自动刷新新版 `bashrc`（修正提示符）。

---

## 附件

- 安装包：`LX-Terminal-3.6.0.apk`（144,742,378 字节，versionCode 34）
- 源码：`LX-Terminal-3.6.0-source.zip`（顶层 `LX-Terminal-3.6.0/`，含 README、LICENSE、THIRD_PARTY_NOTICES.md、CHANGELOG-3.1.0 ~ 3.6.0.md 与全部源码与 assets，代码注释已清空；依据 GPL-3.0 附源码）

| 文件 | SHA-256 |
| --- | --- |
| `LX-Terminal-3.6.0.apk` | `a2f93594e145c0fe82b5e176e4cdcde519a0d08d83652e4760812d86d532f9ba` |
| 签名证书 | `a030fb7f3435e663198325a40882916f39dabca74fca366d972f961c9929e77f` |
