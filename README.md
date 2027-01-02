# Lx T-Maducers

<p>
  <img alt="version" src="https://img.shields.io/badge/version-4.2.3-blue">
  <img alt="android" src="https://img.shields.io/badge/Android-5.0%2B-3DDC84">
  <img alt="license" src="https://img.shields.io/badge/license-GPL--3.0-orange">
  <img alt="abi" src="https://img.shields.io/badge/ABI-arm64--v8a%20%7C%20armeabi--v7a-lightgrey">
</p>

Lx T-Maducers（`com.qianshui.linx`）是一款面向 Android 的多运行环境终端应用：基于 Termux 终端内核深度定制，集成 **Termux 原生、Alpine、Ubuntu、Linux 原生 chroot** 四种运行环境，内置云端 API 驱动的 AI 助手、手势与自动化工具、LX远程 控制端、后台保活、液态玻璃主题与防格机防火墙。

- 最新正式版：**v4.2.3（versionCode 53）**
- 最低系统：Android 5.0（API 21）；Termux 原生模式需要 Android 7.0（API 24）及以上
- 架构：`arm64-v8a`、`armeabi-v7a`
- 开源许可：GPL-3.0（详见 `LICENSE` 与 `THIRD_PARTY_NOTICES.md`）
- 发布页：https://github.com/UsernameFirstDiverApkProject/LX-Terminal/releases

## v4.2.3 更新内容

### 1. 修复 Termux 原生模式启动无输出（退出码 -3）
- 修复路径映射桥库初始化过早导致的兼容层失效：桥库改为在环境变量就绪后惰性初始化，并在每次启动时通过真实前缀路径加载配置，Termux 原生模式可正常输出提示符。
- 修复 Android FORTIFY 编译优化下 `__open_2` / `__openat_2` 包装函数递归调用自身导致的启动挂起：库内改为直接完成路径映射并调用真实系统函数，解决进程存活但终端始终无输出的问题。
- 修正交互式 bash 的参数顺序（`--rcfile` 先于 `-i`），补齐子进程控制终端设置，启动环境变量、`HOME`、`PREFIX` 与提示符统一使用真实路径和 `lx@linx` 标识。
- 升级后自动刷新 Termux 启动配置（`CONFIG_VERSION` 随版本更新），无需重新解压；此前连续 5 次失败自动降级链路与各模式独立日志保持不变。

### 2. 启动失败弹层不再混入无关日志
- 启动失败弹层只展示真正的启动失败记录，不再把 AI 工具调用等无关历史失败日志滚动进弹层，避免泄露本机命令与凭据信息。
- 新增启动阶段诊断跟踪（子进程、控制终端、切目录、exec 等阶段），启动异常时可据此定位卡点。

### 3. 应用名称与体验
- 应用显示名称更新为 **Lx T-Maducers**（T·M·A·D·U·C·E·R·S：Terminal 终端 · Mobile 移动端 · AI Assistant AI 助手 · Device & Diagnostics 设备与自检 · UI & User Experience 界面与交互 · Client/Console/Command 客户端/控制台/命令 · Engine/Environment 多环境引擎 · Remote & Root 远程与 Root · Security/Scan/System 安全/扫描/系统）。

## v4.2.2 更新内容

### 1. 修复 Termux 原生启动卡在 92%
- Termux 原生模式改为直接进入交互式 bash 并加载 LX 配置，不再等待 Termux 首次登录的 bootstrap 二阶段 postinst 兜底脚本；安装与配置更新时会移除该兜底脚本并写入二阶段锁，已安装旧版本的 Termux 配置会在升级后自动刷新，无需重新解压 100MB。
- 修正启动时重复执行体系探测的问题：Termux 原生模式不再执行 `linx-probe` 自检，避免首个提示符前被阻塞；提示符和 `bash-fast` 正常生效。
- 增加启动看门狗：启动后 18 秒内没有收到可用终端输出时，自动结束卡死的进程并展示完整启动失败日志（日志包含进程状态、终端输出、环境自查与连续失败次数），不再无限停在 92%。

### 2. 连续启动失败自动降级
- 记录每个运行环境的连续启动失败次数（包含退出应用重新进入、点击重新启动等每一次重启，数据持久化保存）；成功进入终端后自动清零。
- 同一环境连续 5 次启动未成功后，下一次启动自动切换到下一档兼容环境：**Termux 原生 → 全兼容模式（Alpine 3.20）→ 进阶模式（Ubuntu 22.04）→ Linux 模式**。
- 每次切换前会给出提示；目标环境未安装时自动弹出安装流程。每种模式启动失败仍然沿用原有启动失败弹层与独立错误日志，日志会显示当前连续失败次数和下一次将切换到的环境；Linux 模式为降级链末端，但同样保留独立日志。
- 手动切换运行环境会重置目标环境的失败计数，不影响用户主动选择。

### 3. 弹层与启动体验
- 启动失败弹层维持动态高度：内容少时贴合内容、内容多时按屏幕可用高度展示，错误日志区域随窗口内容自适应并可在窗口内自由上下滑动查看、长按复制。
- 升级后自动刷新 Termux 启动配置（`CONFIG_VERSION` 随版本更新），修复旧版本安装目录遗留的启动阻塞配置。

## v4.2.1 更新内容

### 1. 第四个运行环境：Termux 原生（默认）
- 「运行环境」弹层中新增 **Termux 原生**，与 Alpine / Ubuntu / Linux 原生同页并排在第一位；Android 7.0+ 首次进入默认选中。
- 直接运行官方 Termux bootstrap 用户态，无 proot，性能接近原生；支持 `apt` / `pkg` 官方预编译包。
- 内置 LX 自研路径映射桥 `liblinx-bridge.so`：把 `/bin`、`/usr`、`/etc`、`/lib`、`/var`、`/tmp`、`/root`、`/usr/local` 等映射到应用私有 Termux 前缀，`/system`、`/proc`、`/sdcard` 保持原样。
- 内置 Termux:API 兼容桥（`termux-api-*.bin`、`linx-tapi`、`am` 垫片）与登录初始化脚本；老版本升级会自动迁移到默认 Termux 模式，Android 7.0 以下保持原模式。

### 2. 启动进度弹层与输入保护
- 每次重新进入应用、切换运行环境或重启引擎时，先显示「正在启动 <运行环境>」底部进度弹层：真实反映启动阶段，进度走完且 shell 就绪后自动进入终端。
- 启动完成前锁定终端输入（触摸、软键盘、硬件键均不接收），避免初始化未完成时直接输入导致报错。
- 弹层外观统一跟随「经典 / 液态玻璃 / 通透液态玻璃」全局 UI 开关，切换主题后同步重建。
- 启动等待超过 15 秒会显示「重新启动」按钮；进程异常退出时自动收起进度并展示启动失败弹层。
- 启动失败弹层改为高度自适应（不写死高度、不残留空白）：上方显示退出码与环境自查，下方利用剩余空间展示完整错误日志（终端输出、环境自查、引擎日志、最近启动失败与启动诊断），可上下自由滑动查看，长按日志可复制；界面同样跟随经典 / 液态玻璃 / 通透液态玻璃开关。
- 首次启动异常会自动重试一次；首次安装 Termux 只解压 Termux bootstrap，不再连带解压 proot 与 Alpine，并对解压链接回退复制、配置写入重试、路径桥多路提取做了加固，提升首次解压启动成功率。

### 3. AI 自动切换运行模式
- AI 新增 `switch_mode` 工具：`termux` / `alpine` / `ubuntu` / `linux` / `auto`，可根据任务需要自动切换运行环境。
- `auto` 规则：检测到 root 且 Linux 环境已安装时优先 Linux；否则选择 Termux 或当前可用的已安装环境。
- 切换前校验目标环境是否已安装、是否具备 root；未安装或缺少 root 时如实返回原因，并提示到主界面「运行环境」安装。
- 【本机环境】摘要同步补充当前运行模式、root 状态与四种模式的安装情况。

### 4. 终端与脚本体验优化
- `bash-fast` 登录环境与快速路径（`sleep` / `clear` 快速实现）、DNS 快速解析，减少启动与常用命令等待。
- 大输出保留头尾并给出省略统计，不再直接硬截断丢失上下文。
- 启动失败自查弹层、安装/解压进度弹层与启动进度弹层统一使用同一套底部弹层样式。

### 5. 防火墙与稳定性
- 保留 LX 防格机防火墙，仅拦截 `rm -rf /`、格式化、写块设备、fork 炸弹、一次性删除所有目录等灾难性指令；支持 `linx-firewall on|off|status` 开关。
- 修复模式切换卡顿、旧会话/旧界面残留、启动过程中过早输入导致异常等问题。

## 功能特性

### 四种运行环境

| 模式 | 定位 | root | 说明 |
| --- | --- | --- | --- |
| **Termux 原生** | 原生 · 免 root | 否 | Android 7.0+ 默认；无 proot，接近原生性能；`apt` / `pkg` 预编译包 |
| **Alpine 3.20** | 兼容 · 免 root | 否 | 轻量快速，`apk` 包管理，适合脚本与轻量任务 |
| **Ubuntu 22.04** | 进阶 · 免 root | 否 | `apt` 仓库、glibc，适合开发与常驻服务 |
| **Linux 环境** | 原生 · 需 root | 是 | 自研 LXE chroot 引擎，完整 root 权限与 `/proc`、`/sys`、`/dev` 挂载 |

### 终端与界面
- 移植 Termux 终端内核与视图：多会话（最多 4 个）、双指切换会话、像素级平滑滚动、透明背景。
- 纯终端（Termux 风）模式、横屏适配、简洁模式。
- 液态玻璃 / 通透液态玻璃 / 经典三档主题，所有弹层、键盘、按键同步跟随。
- 自定义背景板：图片 / 视频 / 默认背景。
- 虚拟扩展键、音量键 Ctrl/Fn、手势与快捷指令面板。

### 内置 AI 助手
- 云端 API 推理（OpenAI 兼容 / Anthropic / Gemini），工具在本机真实执行；未开启深度思考时不展示或保存模型推理。
- 每对话独立上下文与长期记忆，运行日志 `runtime_log`。
- 工具能力：`run_command`、`switch_mode`、`root_firewall`、`collab_terminal`、`remote_control`、文件读写/编辑/查找、`screen_text`、`ui_dump`、`screenshot`、`tap` / `swipe` / `key`、`paste_text`、`device_doctor`、`open_app` / `open_url` / `list_apps`、`torch` / `vibrate` / `device_info`、`clipboard`、`set_app_background`。
- 横屏双开 AI：左半终端实时显示 AI 执行步骤，右半对话；支持「查看执行的指令」、附件、深度思考开关。
- AI 调用 `paste_text` / `clipboard` 写入的剪贴板内容会在任务结束后自动清理，不影响用户自己的剪贴板内容。

### 远程控制（配合 LX远程）
- 快捷指令面板进入「远程」：本机被控（root 录屏 / 无 root 无障碍双通道）与发现连接设备。
- 连接持久化：关闭面板、切后台、回 AI 对话不断开，只有手动「断开」或对端断开才结束。
- 支持实时画面、触摸、导航、手势预设与远程 shell。
- 专用端仓库：https://github.com/UsernameFirstDiverApkProject/LX-Remote

### 后台保活与设备能力
- 前台服务 + WakeLock + 忽略电池优化；Root 模式可锁定后台。
- Termux:API 兼容：电量、通知、剪贴板、短信、通话记录、定位、相机、NFC、红外、传感器、音量、震动、手电筒等。
- 无障碍服务：屏幕文字读取、截图、点击/滑动/返回等自动化操作。

### 防火墙
- 防格机 / 防一次性清空所有目录的静态防火墙，默认开启。
- 命令：`linx-firewall status` 查看、`linx-firewall off` 临时关闭、`linx-firewall on` 恢复。
- 同时提供容器内命令垫片、脚本扫描与 root shell 检查，拦截明确的灾难性指令。

## 安装

1. 在 [Releases](https://github.com/UsernameFirstDiverApkProject/LX-Terminal/releases) 下载最新 `LX-Terminal-4.2.3.apk` 与 `LX-Terminal-4.2.3-source.zip`。
2. 核对 Release 页给出的 SHA-256。
3. 允许「安装未知来源应用」后安装；首次启动按引导授予存储等必要权限。
4. 首次进入 Termux 原生模式会自动解压运行环境（约 100MB，仅一次）；Alpine / Ubuntu 在首次切换时解压。
5. root 相关功能需要设备已 root 并在弹窗中授权。

> 升级：保持与旧正式版相同包名与签名（`com.qianshui.linx`），可直接覆盖安装，不丢失已有对话、设置与文件。

## 使用说明

### 切换运行环境
- 顶栏点击当前模式胶囊或「快捷指令 → 运行环境」，在四张模式卡片中选择；未安装时会自动弹出解压进度。
- 也可以让 AI 直接调用 `switch_mode`（例如「切换到 Termux 模式」「切到 Linux 原生环境」），或执行终端命令 `linx-mode` 查看/切换。
- 切换或重启时终端会先显示启动进度弹层，进度完成前不要输入。

### AI 助手配置
1. 快捷指令面板点击「AI」→ 设置，填写服务商、模型、接口地址与 API Key。
2. 新建对话后直接发指令；AI 每一步工具调用会同步显示在背后终端（可在对话页右上角「查看执行的指令」查看）。
3. 深度思考按服务商与模型能力决定是否显示；不支持的模型不会附带思考参数。

### 防火墙
```sh
linx-firewall status   # 查看状态
linx-firewall off      # 临时关闭（灾难性指令将直接执行）
linx-firewall on       # 重新开启
```

## 权限说明

| 权限组 | 用途 |
| --- | --- |
| 存储读写 / 所有文件访问 | 终端工作目录 `/sdcard`、背景板、文件读写工具 |
| 悬浮窗 / 无障碍 | 悬浮球、屏幕文字读取、截图、点击/滑动自动化 |
| 录音 / 相机 / 定位 / 通讯录 / 短信 / 通话记录 / 电话 / 传感器 / NFC / 红外 / 蓝牙 / 壁纸 / 设置 | Termux:API 兼容能力（按需申请，可拒绝单项） |
| 网络 | AI 云端 API、远程控制、GitHub 更新检测 |
| 后台保活 / 电池优化 / 通知 | 前台服务、常驻终端、远程被控 |
| 安装未知应用 | GitHub 自动更新下载 APK 后拉起系统安装器 |
| root（可选） | Linux 原生 chroot 模式、root 命令与提权能力 |

## 构建

环境要求：JDK 17、Android SDK Platform 34、Build-Tools 34.0.0、NDK 25.1.8937393、CMake 3.22.1。

```sh
# release 构建（需自行配置签名）
./gradlew assembleRelease
```

- 项目：`app/src/main/java/com/qianshui/linx/`（Kotlin/Java 源码）、`app/src/main/cpp/`（路径映射桥与 API 转发壳）、`app/src/main/assets/`（运行环境包与启动脚本）。
- 终端内核相关源码位于 `app/src/main/java/com/termux/`，遵循上游许可证。

## 第三方组件与致谢

见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。主要包含：

- Termux（终端内核/视图/扩展键，GPL-3.0）与 Termux:API 兼容客户端；
- proot（GPL-2.0）、Alpine Linux、Ubuntu 22.04 根文件系统与 Termux bootstrap；
- 架构思路参考 [DSH Go](https://github.com/ccch1mneyyy/dsh-Go)（未复制代码，LXE 引擎为原创实现）。

## 许可证

本项目以 **GPL-3.0** 发布，详见 [LICENSE](LICENSE)。

## 免责声明

本软件按「现状」提供，不附带任何明示或暗示的担保。使用终端、root 权限与自动化功能产生的风险由使用者自行承担；请勿执行破坏性命令，并遵守所在地法律法规。
