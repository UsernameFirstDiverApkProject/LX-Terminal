# LX 终端（LX Terminal）

> 一款面向新旧安卓设备、鸿蒙 2.0 与不同机型的「开箱即用」Linux 终端，内置完整 Linux 环境、Termux 生态兼容层、液态玻璃 UI 与可真正在本机干活的 AI 助手。

<p>
  <img alt="version" src="https://img.shields.io/badge/version-4.1.2-blue">
  <img alt="android" src="https://img.shields.io/badge/Android-5.0%2B%20(API%2021%2B)-3DDC84">
  <img alt="abi" src="https://img.shields.io/badge/ABI-arm64--v8a%20%7C%20armeabi--v7a-orange">
  <img alt="license" src="https://img.shields.io/badge/license-GPL--3.0-red">
  <img alt="status" src="https://img.shields.io/badge/AI%20Assistant-Experimental-ff6b7a">
</p>

LX 终端（包名 `com.qianshui.linx`）不是套壳终端，也不是只做一个界面：它把 **proot + Alpine/Ubuntu 根文件系统、Termux 终端内核、Termux:API 全量兼容桥、root/chroot 真 Linux 环境、快捷指令、扩展键、纯终端模式、代码雨、液态玻璃主题、自定义图片/视频背景，以及带本机工具调用能力的 AI 助手** 全部塞进了一个 APK 里。

当前版本：**4.1.2（versionCode 40）**，仅提供 `arm64-v8a` 与 `armeabi-v7a`。

> **签名说明**：自 3.6.1 起改用 LX 自己的新签名证书（SHA-256 `461728a80af58561435fd1e96ce69cf1c318d1245a306f563f85b4410f410474`，DN `CN=LX Terminal, OU=LX Terminal, O=LX, C=CN`）。3.1.0 ~ 3.6.0 使用旧签名证书，更早的 3.0.0 使用另一张早期证书；3.6.1 无法直接覆盖安装 3.0.0 ~ 3.6.0（系统会提示签名不一致，旧版本内置更新校验也会拒绝），请先备份数据并卸载旧版再安装 3.6.2；3.6.1 及之后的版本沿用新证书，可正常覆盖升级。

> **4.1.2 新增**：**AI 后台保活 + 悬浮窗 + 更快更稳的 swipe / screenshot + `paste_text` 工具**——AI 执行任务期间由前台服务 `AiRuntimeService`（前台通知 + `PARTIAL_WAKE_LOCK`）保活，执行线程脱离对话页面、每步写 `run_*.json` 检查点并在进程被杀重启后恢复；AI 选项新增「开启悬浮窗」开关，退出 LX 后仍可在简洁悬浮窗里和 AI 对话，执行中发消息会取消当前请求、保存“上次执行到哪里/最近命令结果”的 `⏸` 检查点并自动续跑；`screenshot` 优先无障碍直接截屏并自动重试、缩到 960px JPEG；`swipe` 短视频上滑自适应距离与自然抖动、末端驻留防甩、执行后等待大幅缩短；新增 `paste_text`（写剪贴板 → 长按输入框 → 点粘贴 → 校验/兜底 → 清理本次剪贴板）。详见下文「[4.1.2 新增与改进](#412-新增与改进)」。

> **4.1.1 新增**：**实测「滑迹」手势引擎**——把 4 组真实触摸轨迹（短视频上滑 183ms、后台划掉应用卡片 149ms、桌面翻页 149ms、通讯录慢滑 599ms；含 49/49/49/82ms 起步驻留、实测轨迹曲线、速度与压力特征）做成 `GestureEngine` 档案，接入本机 AI 的 `swipe` 工具（`gesture` 预设 / `style` 轨迹与时长校准），并在协议层支持 `CMD|GEST|<预设>`（**不新增任何界面按钮**，远程面板保持原有按钮不变），LX 终端被控端与配套 **LX远程 1.2.1** 均支持预设手势；远程触摸与无障碍手势在 Android 8+ 以「按压驻留 + 连续滑动」两段笔画还原起步驻留，Root 模式按实测时长校准 `input swipe`；同时静默修复远程配对认证、弹窗主题覆盖与 Android 11+ / iQOO 共享存储写入权限。详见下文「[4.1.1 新增与改进](#411-新增与改进)」。

> **4.0.1 新增**：稳定性与体验优化——更新检测修复 Release 说明中文分块解码乱码、API 限流时网页兜底同样遵守「忽略此版本」、两个检测通道都失败时下次启动会重试；轻量协作终端缓存精简内核资产体积（不再每次 `list` 重复读取资源），远程 `exec` 对超长命令提前提示；版本标识同步为 4.0.1 / 握手版本 4.0.1 / `lx-4.0.1-native-chroot`。详见下文「[4.0.1 新增与改进](#401-新增与改进)」。

> **4.0.0 新增**：大版本 **LX 4.0.0**——内置**无界面的轻量协作终端组件**（Alpine minirootfs 3.20.3 精简内核 + proot 运行时），新增精简内核压缩资产约 **7 MB**（两架构合计 6.6 MiB，加 proot 运行时约 0.26 MB），远低于 50 MB 上限；组件不新增任何界面入口，提供默认及可新建的隔离实例（持久 `/workspace`、共享 `/sdcard`），并新增 AI 专用工具 **`collab_terminal`**：`list` 查询实例、`peers` 扫描同局域网 LX 终端 / LX远程、`connect` 连接本地实例或凭一次性配对码连接远程设备、`exec` 执行命令、`create` / `info` / `disconnect` / `delete` 管理实例。普通本机 root 操作仍用 `run_command`。首次 `connect` / `exec` 自动释放精简内核（约 1–3 秒）。完整保留 3.6.2 的全部功能与远程安全机制（一次性配对码、连接确认、黑名单、挑战-应答与会话 HMAC、失败限流、指令通知留痕、被控单次有效）。详见下文「[4.0.0 新增与改进](#400-新增与改进)」。

> **3.6.2 新增**：配套 **LX远程 1.1.0**——远程连接改为**一次性配对码**（只在被控端屏幕显示、不随广播发送，连接成功后立即失效，断开或手动刷新后重新生成）；扫描到设备后点击连接需输入对方屏幕显示的配对码；新连接需被控端弹窗/通知确认（30 秒超时自动拒绝，拒绝的地址记入黑名单，可在远程面板清空）；发现应答、握手与后续消息/画面均带校验封装；同一 IP 认证失败限流；远程指令在通知栏留记录；本机被控改为**单次有效**（关屏或重启 App 后自动关闭，不再自动恢复），支持一键清空远程黑名单。详见下文「[3.6.2 新增与改进](#362-新增与改进)」。

> **3.6.1 新增**：**本机被控支持两种模式选择**——**无 root 模式（推荐）**：系统录屏授权（MediaProjection）实时采集画面回传 + 无障碍服务执行点击 / 滑动 / 返回 / 主页 / 多任务 + 普通应用权限 `sh` 指令回执；**Root 模式**：保持 `su` 权限，可执行 root 指令并用 `screencap` 采集。开启本机被控时弹窗二选一，默认引导无 root；无 root 录屏使用前台服务（`mediaProjection` 类型）保活，重启后 root 模式自动恢复、无 root 模式需重新授权录屏。详见下文「[3.6.1 新增与修复](#361-新增与修复)」。

> **3.6.0 新增**：快捷指令标题旁**去掉 AI 旁红色实验标签**，AI 旁新增「**远程（实验性功能）**」——本机被控（无 root / root 双模式：远程指令 / 实时画面 / 触摸 / 导航）与发现连接设备（标注「LX终端」/「专用端」），配套开源 **LX远程 专用端**（约 0.7MB，桌面显示图标、打开按引导配置）；**自研原生 chroot 引擎 LXE-3.0**（Linux 模式不再依赖第三方 proot 二进制）；**AI 插件管理**支持逐个启用 / 停用与删除；三种模式定位明确（兼容 / 进阶免 root 显示 `$`，原生 Linux 需 root 显示 `#`；未 root 默认进阶模式，有 root 默认 Linux 原生模式）；修复大量输出时终端卡顿闪烁、模式切换重复重启与冷启动默认模式探测阻塞主线程。详见下文「[3.6.0 新增与修复](#360-新增与修复)」。

> **3.4.0 新增**：**全局 UI 过边 / 重叠修复**（AI 对话页顶栏两行化、输入区紧凑、气泡 / 工具卡片 / 代码块统一限宽、AI 列表按钮拆行、弹层标题单行省略）；**工具调用不再中途被硬停**（同一工具可反复调用，轮数安全阀 16 → 400，直到模型自己认为完成）；**识图能力判断修正**（`deepseek-flash` / `deepseek-v4-pro` 等主流模型不再被误判「不支持识图」，点 ＋ 传图可用）；新增 **`screen_text` 只读屏幕文字工具**（不截图、不传图、省 token）；**LXE 引擎自主化第一步 → LXE-2.0.0**（新增原创 `Proot.java` 策略表驱动、`Engine.checkup` 体检、指纹随版本自动重探）。详见下文「[3.4.0 新增与修复](#340-新增与修复)」。

> **3.3.0 新增**：**防火墙**（防格机、防「一次性删除所有文件夹」、防恶意指令 / 脚本；`linx-firewall on|off|status`、`linx-guard unlock I-KNOW-WHAT-IM-DOING` 可开关）；简洁模式（纯终端）更简洁并适配新版本；**横屏适配**（虚拟快捷键右侧竖排、底栏仍在底部、修「没按却显蓝」、逐键核对）；首次启动解压兼容优化（vivo / iQOO / 一加 / Android 11 类机型，失败自动重试 3 次 + 完整性校验 + 重试 / 清除残留并重装）；**横屏单 AI 分屏**（左半 = AI 执行过的指令 / 正在执行的步骤，右半 = 对话框，背景仍是一整张）；模型能力自适应；更新弹窗每次打开都检查（✕ 关闭下次还弹，「忽略此版本」永久不再弹）；**双开 AI**（强制横屏，左右各一个完整对话，各自独立跑 Agent，可同时与 AI 对话并执行指令）。详见下文「[3.3.0 新增与修复](#330-新增与修复)」。

> **3.1.0 新增**：自研 Linux 运行引擎 **LXE**（AI 界面最底部「启用Linux引擎」开关、「重启引擎」、「导入插件」）、旧引擎提速、GitHub 自动更新检测（更新弹窗自动跟随本 App 的液态玻璃开关）、AI 助手修复（API Key 清洗、401 友好提示、「测试连接」、失败消息「重试这条」）。详见下文「[LX 引擎（3.1.0 新增）](#lx-引擎310-新增)」「[自动更新检测（3.1.0 新增）](#自动更新检测310-新增)」与「[AI 助手修复（3.1.0 新增）](#ai-助手修复310-新增api-key-无效http-401等问题)」。
>
> **设计借鉴声明**：LX 引擎的**架构思路**（多层启动策略 + 启动自检 + 失败回退安全模式 + 本地插件包机制）参考了开源项目 **DSH Go**（[ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go)，AGPL-3.0）。LX 引擎的**全部代码均为本项目原创**（保持 GPL-3.0），**未复制 DSH Go 的任何代码**。

---

## 目录

- [为什么做 LX 终端](#为什么做-lx-终端)
- [核心特性](#核心特性)
- [LX 引擎（3.1.0 新增）](#lx-引擎310-新增)
- [自动更新检测（3.1.0 新增）](#自动更新检测310-新增)
- [AI 助手修复（3.1.0 新增）](#ai-助手修复310-新增api-key-无效http-401等问题)
- [4.1.2 新增与改进](#412-新增与改进)
- [4.1.1 新增与改进](#411-新增与改进)
- [4.0.1 新增与改进](#401-新增与改进)
- [4.0.0 新增与改进](#400-新增与改进)
- [3.6.2 新增与改进](#362-新增与改进)
- [3.6.1 新增与修复](#361-新增与修复)
- [3.6.0 新增与修复](#360-新增与修复)
- [3.5.1 新增与修复](#351-新增与修复)
- [3.5.0 新增与修复](#350-新增与修复)
- [3.4.0 新增与修复](#340-新增与修复)
- [3.3.0 新增与修复](#330-新增与修复)
- [3.2.0 新增与修复](#320-新增与修复)
- [AI 助手（实验性功能）](#ai-助手实验性功能)
- [Termux / Termux:API 兼容](#termux--termuxapi-兼容)
- [界面与交互](#界面与交互)
- [截图与权限说明](#截图与权限说明)
- [安装与首次使用](#安装与首次使用)
- [终端命令速查](#终端命令速查)
- [从源码构建](#从源码构建)
- [项目结构](#项目结构)
- [技术架构](#技术架构)
- [隐私与安全](#隐私与安全)
- [已知限制](#已知限制)
- [第三方组件与许可](#第三方组件与许可)
- [贡献与反馈](#贡献与反馈)
- [免责声明](#免责声明)
- [License](#license)

---

## 为什么做 LX 终端

市面上的 Android 终端方案常见这些问题：

- Termux 对新手不够直观，默认界面偏「开发者工具」，缺少中文引导与一键快捷指令；
- 旧机型、鸿蒙 2.0、魔改系统上，proot / root / 存储挂载容易失败，需要手动处理一堆兼容参数；
- 既要「秒开的轻量 Alpine」，又想要「apt / glibc 齐全的 Ubuntu」，还要能切到「真 root chroot 原生 Linux」；
- 想用 Termux:API 的震动、手电筒、相机、通知、短信、传感器、NFC、红外等能力，但插件装不上、广播被拦、脚本找不到；
- 界面要么太「原生 Android」、要么太「纯黑终端」，缺少统一、现代、可自定义的视觉风格；
- 现在的 AI 只会聊天，不能真正读本地文件、执行终端命令、截图看屏、点按手机。

LX 终端就是围绕这些痛点做的一体化方案：**开箱即用的 Linux 环境 + 尽量完整的 Termux 兼容 + 有自己的审美与交互 + 一个能在本机动手的 AI 助手**。

---

## 核心特性

### 1. 三套 Linux 运行环境，一键切换

| 模式 | 底层 | 特点 | 适用场景 |
| --- | --- | --- | --- |
| **Alpine 3.20（兼容模式，默认）** | proot | 体积小、秒开、资源占用极低、容器内默认 root | 日常命令、脚本、轻量开发、旧机型 |
| **Ubuntu 22.04（进阶模式）** | proot | apt / glibc 完整生态、完整开发环境 | Python / Node / C/C++ 开发、安装 deb 软件 |
| **Linux 环境** | `chroot` 真 root | 真 root、原生 `/proc` `/sys`，共用 Ubuntu rootfs | 已 root 设备、需要完整 Linux 能力的场景 |

- 输入 `linx-mode` 或点顶栏模式胶囊即可切换，无需重装。
- 支持 `linx-distro` 创建/切换自定义发行版目录（共用运行时）。
- **设备自适应**：启动时按 Android 版本、系统目录完整度、是否 root、机型特性自动调整 proot 参数、挂载点、link2symlink、seccomp、TMPDIR 等策略，兼容鸿蒙 2.0 与各类魔改系统。
- 首次启动自动解压 rootfs（仅一次），之后每次启动只刷新几 KB 的脚本与配置，不重复解压。

### 2. 完整终端体验

- 基于 Termux 0.119.0-beta.3 终端内核/视图移植：VT100/xterm 序列、256 色 / 真彩色、光标样式、文本选择、粘贴、软键盘扩展键。
- 真 PTY（`forkpty` / JNI），不是命令管道伪终端。
- **像素级平滑滚动**：大字号下也不卡顿，支持惯性、松手吸附、半行偏移渲染。
- **中文界面 + 中文提示**：系统信息、安装进度、错误提示、快捷指令说明均为中文。
- 根提示符语义：root 权限下显示 `#`，普通用户显示 `$`；重启会话、切换模式不失效。
- 特殊指令（无权限、找不到文件、被拒绝等）用醒目红色显示。
- 支持 `linx-guard` 风控开关：默认保护高危误操作（`rm -rf /`、`pm clear`、`fastboot erase` 等），可用 `linx-guard unlock ...` 显式解锁。

### 3. 纯正终端模式

- 进入后只保留终端本体，退出只能通过指令：`linx-pure off`。
- 背景纯黑，无顶栏、无快捷栏干扰。
- 三横线抽屉仍可拉出，提供与整体风格一致的快捷功能。
- 支持圆角悬浮退出句柄，退出后恢复完整 LX 界面。

### 4. 快捷指令中心

- 顶栏左上角一键呼出「快捷指令」，支持搜索与分类筛选：
  - `全部 / 常用 / 文件 / 网络 / 系统 / Root / 开发`
- 常用指令点一下即插入终端，带参数的命令会弹窗提示填写。
- 覆盖文件查找、端口扫描、磁盘分析、进程查看、网络诊断、apt 安装、root 系统操作、开发环境等高频场景。

### 5. 便捷模拟键（Termux 风格扩展键）

- 在「快捷指令 → 设置」里打开 **启动便捷模拟键**。
- 底部出现双行扩展键，采用 LX 自己的圆角玻璃/深色 UI，而不是照搬 Termux：
  - 第一行：`ESC` `/` `—`（上滑 `|`）`HOME` `↑` `END` `PGUP`
  - 第二行：`TAB` `CTRL` `ALT` `←` `↓` `→` `PGDN`
- 支持长按连发、上滑 popup、组合键锁定。

### 6. 视觉与自定义

- **液态玻璃风格（Liquid Glass）**：
  - 全局开关，覆盖顶栏、底栏、快捷指令、设置、字号面板、模式/root/安装页、扩展键、抽屉、AI 面板与对话页；
  - 深色烟熏玻璃质感：半透明深蓝黑底、低亮度顶部高光、镜面渐变描边、冷色色散边缘；
  - 关闭后恢复 LX 经典深色主题。
- **背景板**：
  - 支持静态图片、动态视频（静音循环）、恢复默认；
  - 支持从手机相册/文件选择器上传，也支持手动输入绝对路径 / `file://` / `content://`；
  - 背景固定在终端文字下方，**滚动时只滚文字，壁纸不会跟着上下滑动**；
  - 选择结果持久化，切换主题或重启应用后仍保留。
- **默认壁纸**：低亮度深色极光壁纸，全屏铺满、不刺眼、保证前景文字清晰。
- **字号**：多档字号即时预览，sp 正确换算 px；大字号下依然保持平滑滚动。

### 7. 科技感与趣味功能

- **代码雨**：系统悬浮层多色代码雨，退出 App 后仍持续运行；支持真实终端输出逐行飘落并按红/黄/绿分级（`linx-matrix` / `linx-api rain`）。
- 可关闭的字符雨、可定制的终端提示符、neofetch 等。

### 8. 安卓本机桥 `linx-api`

容器里通过 `am broadcast` / 文件队列调用 Android 能力，无需自己写 Intent：

```sh
linx-api battery              # 电量 / 温度 / 充电状态
linx-api toast "你好"         # 弹 Toast
linx-api vibrate 300          # 震动 300ms
linx-api clipboard get        # 读剪贴板
linx-api clipboard set "abc"  # 写剪贴板
linx-api open https://...     # 打开链接
linx-api prop                 # 读取系统属性
linx-api packages             # 已安装包列表
linx-api settings get system screen_brightness
linx-api host id              # 在安卓宿主机以 root 执行命令
linx-api rain / rain code / rain off
linx-api ai ...               # 查看/修改 AI 配置
```

---

## LX 引擎（3.1.0 新增）

> 3.1.0 起，LX 终端内置一套自研的 Linux 运行引擎 **LXE（LX Engine，版本 `LXE-1.0.0`）**。默认行为不变——仍然是你熟悉的 proot 启动方式；只有你在 AI 界面最底部打开「启用Linux引擎」开关，才会切到 LXE。

### 开关与入口

- 位置：**AI 界面（AI 首页）最底部**的「Linux 引擎」卡片。
- **启用Linux引擎**：打开后，终端会话改由 LXE 引擎启动；关闭后回到原来的 proot 启动方式（旧引擎保留，并已做提速优化）。
- 开关打开后，卡片下方会依次出现：
  - **重启引擎**：清空自检缓存、结束当前会话并按当前引擎配置重新启动（与原来一样会重启当前终端会话）；
  - **导入插件**：选择 `.tgz` / `.zip` 插件包 → 预览确认 → 安装到 `/opt/lx-plugins/<id>/`（点「重启引擎」生效）；已安装插件列表里可以删除；
  - 一行引擎状态（未自检 / 自检未通过将回退 / 通过 + 策略 + 耗时 / 安全模式）。
- 真 root 的「Linux（chroot）」模式与 LXE 互不影响，chroot 照旧走 su + chroot。

### LXE 做了什么

1. **三档启动策略 + 启动自检**
   - `S1 标准`：完整绑定（/dev /proc /sys /system /vendor /apex /product /system_ext /odm /data /sdcard 等）+ `--link2symlink` + `--sysvipc`；
   - `S2 兼容`：去掉 `--link2symlink`，并设置 `PROOT_NO_SECCOMP=1`；
   - `S3 安全`：只保留基础绑定、无 `--sysvipc`、`PROOT_NO_SECCOMP=1` + `PROOT_IGNORE_MISSING_BINDINGS=1`。
   - 首次启用（或设备 / rootfs 变化后）自动逐档探测，选中第一个能跑通 `/bin/sh -c "echo LXOK"` 的策略并缓存；探测失败自动回退旧引擎，不会把终端卡死。
2. **安全模式**：8 秒内异常退出计数，连续 2 次失败 → 置「安全模式」，下次探测优先 S3；成功跑满 15 秒或正常退出后自动解除。
3. **引擎清单校验**：`assets/lx/engine-manifest.json` 记录 proot / rootfs 等资产的字节数与 SHA-256，启动前先校验 proot 包是否完整。
4. **每次启动同步**：把设备当前 DNS 写入 `/etc/resolv.conf`（原子写）、补 `/etc/hosts`，并给 guest 注入 `TERM / LANG / TZ / PATH / LINX_ENGINE` 等环境变量（`TZ` 取自设备时区）。
5. **root 自动加码**：设备有可用 root 时用 `su -c` 启动；并缓存 su 探测结果，不再每次会话都等超时。

### 插件规范 v1（原创）

导入的插件包是 `.tgz` / `.zip`，解压后须包含 `lx-plugin.json`（也可以在 `package/` 或单层子目录里）：

```json
{
  "id": "demo.hello",
  "name": "示例插件：Hello LX",
  "version": "1.0.0",
  "description": "一句话说明",
  "author": "LX 终端",
  "api": 1
}
```

- 可选目录：`bin/`（可执行文件，自动加入 `PATH`）、`profile.d/*.sh`（登录 shell 时自动 `source`）、`profile.sh`。
- 运行时挂载：宿主 `files/engine/plugins/` 绑定到 guest 的 `/opt/lx-plugins`，并生成 `/etc/profile.d/90-lx-plugins.sh`。
- 安全限制：压缩包 ≤ 16MB、解压 ≤ 64MB、文件数 ≤ 400；拒绝 `..`、绝对路径与符号链接；同名 `id` 不允许覆盖（需先删除）。
- Release 附带一个可试用的示例插件 `lx-plugin-demo-1.0.0.tgz`（导入并「重启引擎」后在终端输入 `lx-hello`）。

### 旧引擎（原来的 proot 方式）也顺手优化了

- `Setup.refresh()` 增加配置戳（`etc/linx-cfg.stamp`，含版本 / ABI / 架构）：配置没变就不再每次打开会话都重写全套脚本，只做必要同步；
- `su` 可用性探测结果缓存（只缓存成功），避免每次会话都等最多 2.5 秒；
- 删除了 `writeCommon` 里重复写入的 sudo/su 包装段（原内容不变，只去掉重复）；
- 旧引擎启动前同样会刷新 `/etc/resolv.conf` 与 `/etc/hosts`。

> 说明：本轮没有做「砍掉某些功能或资源」式的体积精简——按「兼容性和功能优先」原则，体积优化只做了上面的重复写入去除，APK 大小与 3.0.0 基本持平（见 Release 页的实际大小）。

---

## 自动更新检测（3.1.0 新增）

- 每次启动后在后台请求仓库最新 Release（`api.github.com/repos/UsernameFirstDiverApkProject/LX-Terminal/releases/latest`），24 小时内不重复请求；tag 只认 `vX.Y.Z` 正式版本，比当前版本新才提示。3.5.1 起 API 被限流 / 不可达时自动回退 `github.com/UsernameFirstDiverApkProject/LX-Terminal/releases/latest`（跟随 302 取 tag，拼接固定安装包地址）；「忽略此版本」仅忽略被点的那个版本，更新的版本仍会提示。
- 更新弹窗**就是 LX 自己的底部弹层样式**（`Ui.sheet` + 本站的按钮样式），所以：
  - 你在设置里**开启了「液态玻璃」风格** → 弹窗自动是液态玻璃样式；
  - **没开启** → 自动是默认深色风格。
  - 两套弹窗共用 LX 同一套 `Ui`（`Ui.isGlass()` / `Ui.glassShape` / `Ui.pill` / 主题色），不是另写一套。
- 弹窗内容：当前版本 → 最新版本、Release 说明里的更新条目（最多 12 条）、安装包大小、**忽略此版本 / 立即更新** 两个按钮。
- 点「立即更新」：HTTPS 从 GitHub 下载 APK 到应用缓存目录 → 校验 **SHA-256**（取自 Release 说明里的 `apk SHA-256：…` 行）→ 校验**签名证书**必须与当前安装包一致 → 拉起系统安装器；Android 8.0+ 未授权「安装未知应用」时先去授权，返回后自动继续安装。
- 下载只允许 `https://` 且域名属于 `github.com` / `*.github.com` / `*.githubusercontent.com`；接口响应 ≤ 1MB；装上新版后自动清理残留更新包。

---

## AI 助手修复（3.1.0 新增）：API Key 无效（HTTP 401）等问题

3.0.0 里如果粘贴的 API Key 带进了空格、换行、零宽字符或中文输入法打出的全角字符，DeepSeek 等接口会直接返回 **HTTP 401 / api key is invalid**，而界面只能看到一长串原始 JSON，也不知道怎么改。3.1.0 做了这些修复：

- **保存 / 读取 / 发送前都清洗 Key**：自动去掉首尾空白、换行、零宽字符、中英文引号、误带的 `Bearer ` 前缀，并把全角 ASCII 转成半角（`AiStore.cleanKey`）；保存后输入框回显清洗后的 Key。
- **防打码 Key 误保存**：如果 Key 里含 `*`、`…`、`•` 之类明显是打码后的字符，直接提示「请粘贴完整 Key」并拒绝保存（`AiStore.looksMasked`）。
- **新增「测试连接」按钮**（在「保存」右边）：不要求先保存，直接用输入框里的服务商 / Base URL / Key 发一次最轻量的 `GET /models` 鉴权请求，状态栏会直接显示「连接成功，API Key 有效（返回 N 个模型）」或「API Key 无效或没有权限（HTTP 401）：…」或「连接失败：…」。
- **401 / 403 / 余额不足的报错变成能照做的中文提示**：原始报错 JSON 保留在前面，后面追加一行提示（例如「API Key 无效或已过期。请回 AI 首页 →「API 设置」重新粘贴完整的 Key……点「保存」后再点这条消息下方的「重试」」）。
- **失败消息下方新增「↻ 重试这条」按钮**：改好 Key 或网络恢复后，点一下就重发上一条用户消息，不用重新打字、不用重新上传附件。

---

## 4.1.2 新增与改进

完整条目见 [CHANGELOG-4.1.2.md](CHANGELOG-4.1.2.md)。摘要：

- **AI 后台任务保活**：前台服务 + 通知 + `PARTIAL_WAKE_LOCK`；执行线程与 `AiChatView` 解耦，退出/重建页面不丢结果；每步写 `run_*.json` 检查点，进程被强杀后下次打开自动恢复成 `⏸` 检查点，回复「继续」接着做；取消请求会断开 HTTP 连接并终止 `run_command` 子进程。
- **AI 悬浮窗**：AI 选项新增「开启悬浮窗」，授权「显示在其他应用上层」后，退出 LX 仍显示可拖动、可收起为气泡的简洁对话窗；AI 执行中从悬浮窗发消息会打断当前任务，先在对话里保存“上次执行到的动作 + 最近命令/代码结果”的 `⏸` 检查点，再自动结合新消息续跑；通知栏有「停止任务」「关闭悬浮窗」。
- **swipe / screenshot 提速稳手**：截图优先无障碍直接拿 Bitmap（失效重试一次）+ 960px JPEG 回传；滑动短视频上滑自适应补足距离、轻微轨迹/时长抖动、末端 24–36ms 驻留防甩、失败重试一次；操作后等待大幅缩短。
- **新增 `paste_text` 工具**：剪贴板写入 → 长按输入框 → 点「粘贴」→ 校验；兜底 `ACTION_PASTE` / `ACTION_SET_TEXT` / root `KEYCODE_PASTE`；完成后只清理本次写入的剪贴板内容。
- **版本**：`versionCode 40` / `versionName 4.1.2`，包名、签名不变，可覆盖升级；完整保留 4.1.1 全部修复。

---

## 4.1.1 新增与改进

### 实测「滑迹」手势档案（GestureEngine）
- 新增 `com.qianshui.linx.gesture.GestureEngine`，数据来自 1080×2340 / Android 11 设备的 4 组真实触摸报告，只保存归一化轨迹、时长、起步驻留与速度特征，不依赖特定机型分辨率与厂商：
  - `short_video_up` / `short_video_down`（短视频上滑/下滑）：183ms，起步驻留约 49ms，轨迹 686px，平均 3749px/s，峰值 7289px/s；
  - `recents` / `kill_app`（划掉后台卡片）：149ms，起步驻留约 49ms，轨迹 1024px，平均 6876px/s，峰值 28611px/s；
  - `desktop_left` / `desktop_right`（桌面左/右翻页）：149ms，起步驻留约 49ms，轨迹 293px，平均 1969px/s，峰值 3815px/s；
  - `scroll_up` / `scroll_down`（列表/通讯录慢滑）：599ms，起步驻留约 82ms，轨迹 629px，平均 1050px/s，峰值 2993px/s，后段减速并短暂停留。
- 每个档案内置 11 个实测采样点，按屏幕分辨率映射；支持反向镜像（下滑/右滑/下翻），也支持 `style=short_video/recents/desktop/scroll` 把实测曲线重映射到任意起终点，未指定时长时按位移比例套用实测时长。
- 远程实时轻扫（时长 ≤ 260ms）会按位移阈值自动套用 149/183ms 实测时长；长距离慢滑保持原有节奏。

### 本机 AI 触摸工具
- `swipe` 工具新增 `gesture` 预设与 `style` 参数：
  - `gesture=short_video_up / short_video_down / recents（或 kill_app，划掉后台卡片）/ desktop_left / desktop_right / scroll_up / scroll_down` 直接执行实测滑迹；
  - 传 `x1/y1/x2/y2` 时可附加 `style` 校准轨迹与时长，不传则保持线性滑动；
  - 有 LX 无障碍服务时走 `swipePlan`：Android 8+ 使用「按压驻留笔画 + 连续滑动笔画」两段 `GestureDescription` 近似真实起步驻留；低版本或构建失败自动回退单段手势；
  - 仅 Root 时回退 `input swipe` 起终点 + 实测时长（线性近似），并在工具回执中标注来源与速度参数。
- 无障碍远程手势新增可选第 4 段 `holdMs`（格式 `时长:点数:点列[:holdMs]`，兼容旧 3 段格式），`LxRemoteService` 同步支持两段驻留笔画。

### 远程控制（LX 终端 ↔ LX 终端 / LX远程 1.2.1）
- `RemoteLink` 新增 `sendGesture(preset)`，经既有会话 HMAC 通道发送 `CMD|GEST|<preset>`；LX 终端被控端与 LX远程 被控端都能按预设执行。
- **不新增界面按钮**：远程面板保持原有「返回 / 主页 / 多任务 / 截图 / 清空日志」按钮不变；实测滑迹档案主要作为 AI 工具（`swipe`）与协议层（`CMD|GEST|<预设>`）能力，供 AI 与自动化按需调用；「划掉后台」对应 `recents` 档案（按住最近任务里的应用卡片向上划掉）。
- 被控端无 Root 模式走无障碍两段笔画；Root 模式用 `input swipe` 起终点 + 实测时长。远程实时触摸 `CMD|TOUCH` 在两个被控端都会自动套用实测轻扫时长。
- 完整保留 3.6.2 以来的远程安全机制（一次性配对码、连接确认与黑名单、挑战-应答 + 会话 HMAC、失败限流、指令留痕、被控单次有效）；`CMD|GEST` 仅接受内置预设名，不接受任意坐标或脚本。
- 配套 **LX远程 1.2.1**（versionCode 4）：内置同一份 `GestureEngine`，支持 `CMD|GEST` 与触摸时长校准；其余安全与保活逻辑保持不变。

### 远程配对、界面主题覆盖与共享存储权限（静默修复）
- **配对码正确仍报认证失败**：远程握手 `HELLO2` 含中文设备名（如「LX终端」），服务端按行读取原先把每个字节直接转成一个字符，UTF-8 中文被拆成乱码，HMAC 输入与客户端不一致；即使配对码正确也会返回 `ERR|AUTH`，被显示为「一次性配对码不正确或已失效」。现两端 `readLine` 改为收集字节后统一按 UTF-8 解码，中文名称握手、HMAC 校验与确认弹窗显示一致。
- **帧序号**：`A1` / `A2` 首帧序号改为 0，与接收起点及 `seq == inSeq + 1` 校验一致。
- **统一主题弹窗**：新增 `Modal`，替换远程模式选择、手动连接、输入配对码、连接确认、Termux API 等处的系统默认 AlertDialog；弹窗卡片、按钮、输入框、单选/复选、列表项和选择器都跟随当前经典 / 液态玻璃 / 通透液态玻璃主题取色，不再出现灰白系统框。
- **主题化 Toast**：应用内 84 处系统 `Toast` 改为 `Ui.toast`，经典主题为圆角描边卡片，液态玻璃与通透液态玻璃沿用玻璃底，并处理后台线程与页面销毁时的安全显示。
- **Android 11+ / vivo / iQOO 等机型共享存储只读、无法写入**：此前清单给 `WRITE_EXTERNAL_STORAGE` / `READ_EXTERNAL_STORAGE` 设了 `maxSdkVersion`，Android 11 以上直接不再声明写权限，系统只给读取权限，导致容器内 `/sdcard` 只能读不能写（实测写 `/sdcard/xxx`、`/sdcard/DCIM` 报 `EPERM`，仅应用专属媒体目录可写）。现移除两权限的 `maxSdkVersion` 限制，补充 `MANAGE_EXTERNAL_STORAGE` 与 `preserveLegacyExternalStorage`；首次启动按真实写入探测结果申请 `READ/WRITE_EXTERNAL_STORAGE`。vivo / iQOO 需同时开启「存储（读写）」与「所有文件访问权限」，且权限变更后可能需重启进程让 sdcardfs 重新计算；设置面板新增「存储权限」卡片，提供「申请 / 检测存储读写权限」「重启 LX 终端（vivo / iQOO 权限生效）」两个入口，仍失败会跳转系统存储 / 所有文件访问权限页；容器 `/sdcard` 挂载恢复可读写。

### 界面导航
- 快捷指令菜单进入「设置」「AI 助手」「远程」等子页后，点右上角 ✕ 或遮罩会**返回快捷指令菜单**，不再直接关闭整个弹层；连续处理多个功能时不用反复重开菜单。快捷指令菜单根页的 ✕ 仍是关闭全部。

### 版本同步
- `versionCode 39` / `versionName 4.1.1`；`RemoteLink` 握手版本 `4.1.1`；`engine-manifest.json` 的 `runtimeVersion` 更新为 `lx-4.1.1-native-chroot`；轻量协作终端内核标识 `lx-mini-4.1.1`。
- 完整保留 4.0.1 及此前全部功能；无新增第三方依赖；上传源码已剥离全部注释。

## 4.0.1 新增与改进

### 更新检测
- 修复读取 GitHub Release 接口响应时逐块转字符串导致的中文乱码问题：改为先收集字节再按 UTF-8 统一解码，更新弹窗里的中文更新条目不再出现乱码。
- 修复 `api.github.com` 被限流或不可达时改用网页跳转兜底却不遵守「忽略此版本」的问题：网页兜底现在同样判断已忽略版本，不再重复弹出用户已忽略的版本。
- 两个检测通道都失败（例如启动瞬间无网络）时重置本次进程的检测标记，下次启动可正常重试，不再整个进程周期静默。
- 补充响应读取上限（1 MB）与输入流关闭保护。

### 轻量协作终端（4.0.0 新增组件的优化）
- 缓存 `minirootfs` 与 `proot` 资产体积，`collab_terminal` 的 `list` / `info` 不再每次重复扫描约 7 MB 资产，响应更快、更省电。
- 远程实例 `exec` 增加命令长度检查：超过约 5 KB 时提前提示改为写脚本执行，避免超出协议单行长度上限导致无回执。
- 精简内核版本标识更新为 `lx-mini-4.0.1`（资产与 4.0.0 相同，不改变 50 MB 以内体积约束）。

### 版本同步
- `versionCode 38` / `versionName 4.0.1`；`RemoteLink` 握手版本 `4.0.1`；`engine-manifest.json` 的 `runtimeVersion` 更新为 `lx-4.0.1-native-chroot`。
- 完整保留 4.0.0 的轻量协作终端与全部既有功能；无新增第三方依赖；上传源码已剥离全部注释。

---

## 4.0.0 新增与改进

### 轻量协作终端组件（无界面）
- **定位**：专供 AI 在远程协作场景下调用的轻量终端，不添加任何图形界面、Activity、快捷方式或设置入口；普通用户界面保持原样。
- **精简内核**：内置 Alpine Linux 3.20.3 官方 minirootfs（`arm64-v8a` / `armeabi-v7a` 双架构），配合 APK 已有的 proot 运行时（复用 `proot-*.pkg`），提供 BusyBox / Alpine `sh` / `apk` 等常用命令与包管理。
- **体积**：`assets/collab/` 下两架构 minirootfs 压缩资产合计 6,962,580 字节（约 6.6 MiB），加 proot 运行时约 0.26 MB，**组件本体约 7 MB**，远低于 50 MB 上限。APK 安装包仍包含原有完整的 LX rootfs / Ubuntu 等资产（约 145 MB），50 MB 约束针对新增的轻量终端组件本体。资产来源与 SHA-256 见 `app/src/main/assets/collab/NOTICE.txt`。
- **按需释放**：首次 `connect` / `exec` 时把 minirootfs 与 proot 解压到应用私有目录 `files/collab/`（约 1–3 秒），之后直接复用；不占用首启解压流程，也不影响原有 LX 引擎。
- **多实例隔离**：默认实例 `mini-default`（默认协作实例），可用 `create` 新建 `mini-xxxx`；每个实例在 `files/collab/instances/<id>/` 拥有独立且持久保留的 `/workspace`，统一共享挂载 `/sdcard`、`/dev`、`/proc`、`/sys`；环境变量带 `LINX_MINI=1`、`LINX_KERNEL=lx-mini-4.0.0`。
- **执行能力**：每条命令经 `/bin/sh -c` 在精简内核内执行，支持工作目录 `cwd`（限定在 `/workspace` 内相对路径）、3–120 秒超时（默认 25 秒）、512 KB 输出截断并返回退出码与耗时。

### AI 专用工具 `collab_terminal`
- 系统提示词、工具 schema 与执行分发均已接入 `collab_terminal`，动作如下：

| 动作 | 作用 |
| --- | --- |
| `list` | 查询本地协作实例、内核释放状态、压缩资产体积、当前已连接远程会话；可带 `scan=true` 同时扫描局域网 |
| `peers` | 通过原有 RemoteDiscovery（UDP 8555，只读发现应答）扫描同局域网开启了远程被控的 LX 终端 / LX远程 |
| `create` | 新建隔离本地实例并设为当前实例（可选 `name`） |
| `connect` | 本地：`instance` 选实例并做环境自检；远程：`host` + `port`（默认 8554）+ `code`（对方屏幕一次性配对码）；连接成功后可对 `remote-<IP>` 执行 `exec` |
| `exec` | 在指定实例（省略时用当前实例）执行 `command`，支持 `cwd`、`timeout`；远程实例经 RemoteLink 安全通道发送 `CMD|SH` 并等待回执 |
| `info` | 查看组件版本、精简内核版本、资产体积、实例/会话数量与能力说明 |
| `disconnect` / `delete` | 断开远程会话或取消当前选择；删除本地实例及其 `/workspace` 数据 |

- **远程协作通道复用既有安全机制**：远程实例连接走 3.6.2 的 RemoteLink 协议（挑战-应答 + HMAC-SHA256 会话封装、一次性配对码、被控端 30 秒确认、失败限流、通知栏留痕），不新增监听端口，也不引入明文口令或新协议入口；远程会话仅保存在内存，断开后需重新凭新一次性配对码连接。
- **与本机 root 工具分工**：`run_command` 仍负责 Android 宿主机 root shell；`collab_terminal` 负责轻量协作实例与远程终端命令，两者互不影响。
- **版本同步**：`versionCode 37` / `versionName 4.0.0`；`RemoteLink` 握手版本 `4.0.0`；`engine-manifest.json` 的 `runtimeVersion` 更新为 `lx-4.0.0-native-chroot`。
- 本版未引入第三方依赖；上传源码已剥离全部注释。

---

## 3.6.2 新增与改进

### 配套 LX远程 1.1.0 的远程连接流程

- **一次性配对码**：本机被控开启后随机生成 6 位一次性配对码并显示在远程面板，只在本机屏幕可见，不随 UDP 发现广播发送；控制端连接时必须手动输入，连接成功后立即失效，断开后自动刷新。
- **连接确认**：控制端输入正确配对码后，被控端弹窗（后台时用高优先级通知）显示「来自 X（IP、型号）的远程连接请求，是否允许」，30 秒未操作自动拒绝；被拒绝的地址加入黑名单（持久化保存，远程面板新增「清空远程黑名单」按钮）。
- **校验封装**：发现 → 挑战-应答握手（HMAC-SHA256）→ 用户确认 → 会话密钥派生；之后的下行消息、上行指令与画面帧统一使用带序号与 HMAC 的封装，校验失败立即断开；同一 IP 每分钟 5 次认证失败后锁定 10 分钟。
- **指令留痕**：每条 `CMD|SH` 在本机通知栏留下「远程指令已执行」记录（包含来源 IP 与指令内容）。
- **单次有效**：移除开机自动恢复逻辑；关闭屏幕时自动停止本机被控；重启 App 后需重新手动开启（无 root 模式仍按原方式重新授权录屏）。
- **LX远程 专用端 1.1.0**：桌面正常显示图标；打开后按引导完成无障碍 / 通知权限 / 电池优化白名单，全部完成显示「状态完整」；主界面「开启被控」开关一键启动前台服务保活，切后台不掉线；检测到 root 时自动使用 Root 模式（su + 前台服务 + WakeLock + 电池白名单 + oom 优先级强化，每 60 秒强化一次）。
- 远程面板扫描列表不再显示广播里的配对码，点击设备会弹出「输入对方屏幕显示的一次性配对码」对话框；手动连接默认不再预填任何配对码。
- `RemoteLink` 握手版本号同步 3.6.2；引擎清单 `runtimeVersion` 更新为 `lx-3.6.2-native-chroot`；versionCode 36 / versionName 3.6.2。
- 修正签名说明：3.1.0 ~ 3.6.0 为旧签名证书，3.0.0 为另一张早期证书；3.6.1 起为 LX 自有新证书。

---

## 3.6.1 新增与修复

### 本机被控：无 root / root 双模式

- 远程面板点击「开启本机被控」会弹出模式选择：**无 root 模式（推荐 · 录屏授权 + 无障碍，免 root）** 与 **Root 模式（su 权限，功能更全）**。
- **无 root 模式**：
  - 画面：`MediaProjection` 系统录屏授权 + `VirtualDisplay` / `ImageReader` 采集（约 450ms 一帧，缩到 480 宽 JPEG），远程面板实时回传；通过前台服务 `RemoteCaptureService`（`foregroundServiceType="mediaProjection"`）保活，Android 10+ 合规。
  - 触摸：新增 `LinxAccessibilityService.remoteTouch()` 手势队列（最多排队 6 个、失败重试），复用已开启的「LX 终端 AI 操控」无障碍服务执行点按 / 滑动；`remoteNav()` 执行返回 / 主页 / 多任务。
  - 指令：以普通应用权限 `/system/bin/sh -c` 执行并回传退出码与输出，不能提权。
  - 未开启无障碍时仍可看画面、执行普通指令，触摸 / 导航时远程日志会提示去开启无障碍。
- **Root 模式**：保持原有 `su -c` 执行、`screencap` 截图与 `input tap/swipe/keyevent` 控制。
- 连接后远程面板的「设备信息」会显示当前模式、无障碍状态、采集方式；本机被控状态区显示当前模式、地址、配对码与画面 / 无障碍状态。
- 自动恢复：开机 / 重启 App 后仅 Root 模式自动恢复本机被控；无 root 模式因录屏授权不能持久化，需要重新点击开启并在系统弹窗中确认录屏。
- 无 root 截屏与手势实现思路参考了作者自有的「远控台」工程，在 LX 包名与自有签名证书下重新编写，未复用其包名、证书与代码文件。

## 3.6.0 新增与修复

### 三种运行环境定位、默认模式与提示符

- **① Alpine「兼容模式 · 免 root」**：秒开、极低占用，普通用户身份（`$`）。
- **② Ubuntu「进阶模式 · 免 root」**：apt / glibc 完整开发环境，普通用户身份（`$`）；**未 root 设备默认环境**。
- **③ Linux「原生模式 · 需 root」**：自研 LXE-3.0 原生 chroot 引擎，真 root 身份（`#`）；**有 root 设备默认环境**。
- 首次启动在后台探测 root 后自动选择默认模式并持久化；提示符只按当前模式实际权限显示：真 root 为 `#`，普通用户固定 `$`（不再被 proot 伪 root 误显示为 `#`）。

### 自研 Linux 引擎 LXE-3.0

- 新增 `engine/NativeChroot.java`：Linux 模式用 root 直接 bind `/dev` `/proc` `/sys` `/sdcard` `/tmp` `/hosthome` 与已启用插件目录后 `chroot` 启动登录 shell，完全自写、不依赖外部 proot 二进制；探测 / 失败时回退经典 chroot；引擎清单升级 `engineVersion 3.0.0`。

### AI 插件管理

- AI 面板「插件管理」：每个插件新增**启用开关**（持久化），可随时停用 / 重新启用，删除插件同时清理状态；停用插件不进 `PATH`、不加载 `profile.sh`、不挂载到 Linux。

### 远程功能（实验性）与 LX远程 专用端

- 快捷指令标题旁：AI 旁红色「（实验性功能）」已移除；AI 旁新增「远程」按钮 + 红色「（实验性功能）」标签。
- 远程面板：**本机被控**开关（需 root）显示地址与 4 位配对码，支持远程 root 指令、实时画面、点击 / 滑动、导航与设备信息；**发现设备**支持局域网扫描与手动连接，设备标注「LX终端」/「专用端」；**连接后**提供实时画面、画面点按 / 拖动、返回 / 主页 / 多任务、截图、指令回执与日志。
- 独立开源 App **LX远程 专用端**（包名 `com.qianshui.lxremote`，约 0.65MB，桌面无图标）：在系统无障碍中开启后自动等待 LX 终端连接（默认配对码 2468），提供截图、手势、导航与普通权限指令回执；仓库见 `LX-Remote`。

### 卡顿 / 闪烁修复

- `TerminalView` 高频更新与光标闪烁改用 `postInvalidateOnAnimation()` 合并重绘，减少 `top` 等大量输出时的整屏重绘卡顿与闪烁；模式切换文件事件 400ms 去抖；首次默认模式探测移出主线程。

## 3.5.1 新增与修复

### 双开 AI 界面更宽松（横屏左右两栏）

- 双开每个面板的顶栏**从两行压成一行**：`‹` 返回 · 对话标题 · `⇄` 切换 · `＋` 新建 · `指令`；副标题（服务商 · 模型 · 搜索 · 识图）在双开面板不再占一行，竖屏单对话页仍保留两行完整信息。
- 输入区收紧：双开时输入区上下内边距 8 → 5dp，深度思考 / 联网搜索开关内边距 10×6 → 8×4dp、最小高度 36 → 30dp，开关行下边距 8 → 4dp，`＋` 附件与发送键 40 → 34dp。
- 消息区更宽：气泡列表内边距 10 → 6dp，助手气泡下边距 8 → 5dp，用户气泡下边距 10 → 6dp，同屏多显示 2–3 条消息。
- 顶部整屏内边距 34 → 28dp、底部 8 → 6dp，居中「✕ 退出双开」字号 11.5 → 10.5、内边距与圆角同步缩小。

### 修复「旧版本点开没检测到新版本」

- 「忽略此版本」改为**只忽略被点的那一个版本**（`upd_ignore_version`），以后发布比它新的版本仍会弹更新框；旧版本留下的 `upd_ignore_forever` 永久标记在首次启动时自动迁移为「忽略当前已装版本」并清除。
- 忽略按钮提示改为「已忽略 X.Y.Z，以后发布更新的版本还会提示」。
- 新增**备用检测通道**：GitHub API 被限流 / 超时 / 无法访问时，回退请求 `https://github.com/UsernameFirstDiverApkProject/LX-Terminal/releases/latest`，跟随 302 从最终地址取 tag，并按固定规则拼接 `releases/download/v{ver}/LX-Terminal-{ver}.apk`。
- 备用通道无 Release 正文时不显示 SHA-256 校验行，但下载后仍强制校验**签名证书**与当前安装包一致，校验通过才拉起安装器；弹窗提示会相应显示「下载后自动校验安装包签名」。

### 源码注释清理

- 从 3.5.1 起上传的源码 zip 在打包前自动剥离所有 `//`、`/* */` 与 XML 注释（跳过字符串 / 字符字面量与原始字符串），76 个代码文件残留注释数为 0，不含任何中文注释；功能与界面文案不受影响。

## 3.5.0 新增与修复

### 后台保活：设置 →「后台保活」两个开关

- **后台保护（前台服务 + 忽略电池优化）**：开启后运行 `KeepAliveService` 前台常驻（常驻通知 + `PARTIAL_WAKE_LOCK`）并申请加入系统「忽略电池优化」白名单；不需要 root。
- **Root 强制锁后台**：需要 root。用 root 执行 `dumpsys deviceidle whitelist +包名`、`cmd appops set 包名 RUN_IN_BACKGROUND / RUN_ANY_IN_BACKGROUND / WAKE_LOCK / START_FOREGROUND allow`、`am set-standby-bucket 包名 active`，并把 `/proc/<pid>/oom_score_adj` 写成 `-1000`（老内核另写 `oom_adj -17`）；常驻服务每 60 秒重施一次。
- 开关状态持久化，App 启动自动恢复；通知栏「停止」同时关闭两个开关。设置行整行可点、开关热区加大。
- 实现见原创 `BgGuard.java`：参考公开资料（Termux 前台服务思路、Android 官方电源管理 / AOSP app_mgmt 命令、内核 oom_score_adj 接口）自写，未复制第三方代码。

### 触摸体验改进

- 气泡文字不再 `setTextIsSelectable(true)`（它会抢触摸事件导致滚动卡顿 / 误选中），改为轻触正常滚动、长按整段复制。
- AI 页返回 / 新建 / 双开切换 / 查看指令按钮至少 34–40dp 热区，`＋` 与发送 40dp，联网 / 深度思考开关至少 36dp 高。
- 新增 `Ui.toast` 应用内自绘轻提示，跟随经典 / 液态玻璃 / 通透液态玻璃，用在切换环境、后台保护、安装完成等提示，替代系统白底 Toast。

### 模式切换修复（不再“卡在兼容模式”）

- 解压成功：刷新卡片 → 关闭「运行环境」弹层 → `restartSession()` 真正重启会话进入新环境 → 轻提示「已切换到 xxx」；直接切换已安装环境同样自动关闭弹层并重启会话。

### 解压 / 准备环境统一弹框

- `showInstall` 从整屏黑底页改成与 `Ui.sheet` 同风格的底部弹框（拖拽条 + 标题 + 圆角面板），自动跟随液态玻璃三档；内含强调色进度条、百分比与步骤、失败后的「↻ 重试」「清除残留并重装」。解压中不能点遮罩关闭。

### 竖屏 AI 对话不再透出终端文字

- 全屏对话页打开时背后终端整列 `INVISIBLE`（只藏文字不删会话，背景壁纸仍是一整张），关闭或横屏分屏时恢复；「查看执行的指令」仍临时显示背后终端。
- 本版未引入新的第三方代码，`BgGuard.java`、`Ui.toast` 等均为本项目原创（GPL-3.0）。

## 3.4.0 新增与修复

### 全局 UI 过边 / 重叠修复

- **AI 对话页顶栏两行化**：第一行 `‹` 返回 + 标题（自动省略）+（双开时）`⇄` + `＋`；第二行 副标题（模型 / 搜索 / 图片 / 记忆状态，自动省略）+ 右侧「查看执行的指令」（双开半屏面板里简写为「指令」）。标题再长、字号再大或半屏面板再窄都不会压住按钮。
- **输入区更紧凑**：边距 10 / 8dp，`＋` 36dp、发送 38dp、输入框 `minWidth = 0`，控件间距 6dp，窄屏 / 大字号下不再把 `＋` 和发送键挤出屏幕。
- **气泡 / 工具卡片统一限宽**：新增 `bubbleContentMaxWidth()`（气泡最大宽 − 24dp 内边距），文字、思考块、工具卡片、代码块全部按内宽限宽，不再总和超过屏宽；工具卡片标题单行省略。
- **AI 列表**：「我的对话 N 个」独占一行，「⇄ 双开AI」「＋ 新建对话」另起一行各占一半宽度。
- **所有底部弹层**：`Ui.sheet` 标题统一单行 + 省略号，长标题不再把 ✕ 顶出屏幕。

### 工具调用不再中途中断

- 轮数上限 16 → **400**（只是安全阀）：只要模型还在调用工具就继续执行，同一个工具可以反复调用、多轮验证，直到模型自己认为完成并给出最终答复为止。
- 系统提示词新增规则：「只要任务还没完成，就继续调用工具……直到你认为任务确实完成了再给最终答复。」

### 识图能力判断修正

- 重写 `AiStore.supportsVision`：`deepseek`（`deepseek-flash` / `deepseek-v4-pro` 等）、`openai`、`gemini`、`claude`、`qwen`、`zhipu`、`kimi` / `moonshot` 当前主线模型一律按支持图片输入处理；只排除 coder / embed / rerank / tts / whisper / moderation 等明确非视觉模型；自定义服务商按模型名视觉线索判断。点 ＋ 传图不会再误报「不支持识图」。

### 新增 `screen_text` 只读屏幕文字工具

- 只读当前屏幕上的文字与控件坐标，**不截图、不传图片、省 token**：优先无障碍节点，否则 root 下 `uiautomator dump`；输出「序号. 文字 @中心x,y [可点]」最多 120 条，可直接拿坐标去 `tap`。
- `screenshot` 标注为「耗 token，只需文字时用 screen_text」，系统提示词同步引导。

### LXE 引擎自主化第一步 → LXE-2.0.0

- 新增原创 `engine/Proot.java`：三档策略表 `SPECS`（S1 标准 / S2 兼容 / S3 安全）+ `args()` / `hostEnv()` / `describe()` 纯函数；`Engine` 删除散落的 if/else 拼参改为委派（行为与 3.1.0 等价）。
- 新增 `Engine.checkup(ctx)`：轻量检查 proot、loader、rootfs、剩余空间，状态行显示「· 体检 …」。
- `VERSION` → `LXE-2.0.0`，指纹变化自动清一次旧探测缓存并重探；`engine-manifest.json` 的 `engineVersion` 改为 `2.0.0`。
- 本版未引入新的第三方代码，`Proot.java` 与 `checkup()` 均为本项目原创（GPL-3.0）。

## 3.3.0 新增与修复

> **3.3.0 新增**：防火墙（防格机 / 防批量删除 / 防恶意脚本，容器内可开关）；简洁模式更简洁 + 适配新版本；横屏适配（虚拟快捷键右侧竖排、底栏在底部、修蓝色假激活、逐键核对）；首次启动解压兼容优化（vivo / iQOO / 一加 / Android 11 类）；横屏单 AI 分屏（左指令右对话、背景整张不拆）；模型能力自适应；更新弹窗「每次打开都查 / ✕ 下次还弹 / 忽略永久生效」；双开 AI（强制横屏，左右各一个完整对话，各自同时跑）。没有引入新第三方代码，详见 `CHANGELOG-3.3.0.md`。

### 防火墙（防格机 / 防一次性删除所有文件夹 / 防恶意指令与恶意脚本）

容器内直接输指令就能开关：

```
linx-firewall status     # 查看状态（已启用 / 已解除）
linx-firewall off        # 关闭（解锁）防火墙，放行高危指令
linx-firewall on         # 重新开启
linx-guard status | lock | help
linx-guard unlock I-KNOW-WHAT-IM-DOING    # 解锁（必须带口令）
```

- **命令垫片**（`/usr/local/bin` 下）：`rm` / `dd` / `chmod` / `chown` / `find` / `sh` / `bash` / `mkfs*` / `mke2fs` / `mkswap` / `wipefs` / `blkdiscard` / `fdisk` / `sfdisk` / `parted` / `shred` / `tune2fs`。拦截：
  - `rm -r` 作用于 `/`、`/*`、`/data`、`/system`、`/sdcard`、`/storage/emulated/0`、`/data/media/0`、`/etc`、`/usr` 等危险根（含 `cd` 进危险目录再 `rm -rf *`）、`rm --no-preserve-root`；
  - `dd of=` 指向 `/dev/block/*`（格机刷分区）、`/dev/disk/*`、`/dev/mapper/*`、`/dev/by-name/*`、`/dev/mem`、`/proc/*`、`/sys/*`、`/system/*`、`/data/*`（`/data/local/tmp`、`/data/media/0` 放行）、`/vendor`、`/boot`、`/cache`、`/mnt/*`（`/mnt/sdcard` 放行）；
  - 一切 `mkfs*` / `mke2fs` / `mkswap` / `wipefs` / `blkdiscard` / `fdisk` / `sfdisk` / `parted` / `shred`；
  - `find ... -delete` 或 `-exec rm/chmod/chown/dd/mkfs/...` 作用于危险根；
  - `sh -c "…"` / `bash -c "…"` 和所有 shell 脚本（`sh`/`bash` 垫片 + `/etc/linx-bash-env.sh` 的 `BASH_ENV` 钩子，覆盖 `#!/bin/bash` 脚本）都会先经 `linx-scan-script` 扫描（fork 炸弹、写 `/dev/block`、写系统目录、格式化命令、`rm -rf /` 等），命中红字拦截返回 126。
  - 普通命令照常：`rm -rf /sdcard/Download/test_dir`、`rm -rf ~/.cache`、`dd of=/dev/null`、`dd of=/sdcard/test.img`、`find /sdcard/Download -name '*.tmp' -delete`、`chmod -R 755 /usr/local/bin`、`echo "hello mkfs"` 全部放行。
- **Java 侧同规则**：终端里手敲命令按回车时检查（命中改发 Ctrl-C 丢弃该行并红字提示），AI 助手通过 `AiTools.shell()` 执行的本机命令同样过 `Firewall.blockReason()`；两侧共用 `rootfs/etc/linx-guard.state` 状态文件。
- 老用户升级：配置指纹升到 `3.3.0`，下次打开 App `Setup.refresh` 自动把垫片与 `BASH_ENV` 钩子写到已有 rootfs，无需重装。

### 简洁模式（纯终端）更简洁 + 适配新版本

- 敲 `linx-pure on` 进入（快捷指令「进入简洁模式（纯终端）」），`linx-pure off` 退出。
- 全屏只剩终端 + 一行精简键位：头部、底栏、右下角 ☰ 手柄全部去掉。
- 精简键位竖屏一行 11 键（`ESC / TAB CTRL ALT ← ↑ ↓ → PGUP PGDN`）；横屏改为右侧 2 列 5 行竖排。
- 走 3.3.0 的新布局重建逻辑，横竖屏切换自动重排；玻璃主题 / 配色 / 字号 / 防火墙照常生效。

### 横屏适配（虚拟快捷键右侧竖排 + 底栏 + 蓝色按键修复）

- 横屏：虚拟快捷键默认排**屏幕右侧竖排**（2 列 × 7 行：`ESC TAB / -(|) CTRL / ALT HOME / ↑ END / ← PGUP / ↓ PGDN / →`），底部栏（键盘 / 粘贴 / 复制 / Aa / ⟳）仍在底部横排，终端占左侧。
- 竖屏：保持原样（快捷键在底部）。
- **修「没按也显蓝」**：去掉 3.2.0 里把 CTRL / ALT / ESC 文字强设成强调色的代码；每次重载键位（切方向 / 重建 UI）把所有特殊键的激活 / 锁定状态清零，只有真按下才高亮。
- 逐键核对：`ESC`（Esc）、`TAB`（Tab 补全）、`CTRL` / `ALT`（组合键修饰）、`-`（长按弹 `|`）、`/`、`HOME` / `END`（行首行尾）、`← ↑ ↓ →`（方向键）、`PGUP` / `PGDN`（翻页）。

### 首次启动解压兼容优化（vivo / iQOO / 一加 / Android 11 类机型）

- `TarGz` 重写：PAX 扩展头真正解析（`path` / `linkpath`，长路径不丢名）；符号链接先删后建并用 `Os.lstat` 校验，失败回退 `/system/bin/ln -sf`；硬链接失败退化为复制（复制失败抛错）；`chmod` 失败回退 `setExecutable` 等；`readFully` 读满才算成功；目录 / 文件冲突递归清理；防目录穿越用规范路径前缀判断；兼容以 `/` 结尾的目录条目。
- `Setup` 安装：解压前检查剩余空间（rootfs 约 240MB / ubuntu 约 120MB / proot 约 32MB），不足给中文原因；解压前清残留；**失败自动重试最多 3 次**（显示「解压失败，正在重试（第 n / 3 次）…」）；解压后完整性校验（rootfs 需 `bin/sh`、`etc`、`usr`、`bin`；proot 需 `usr/bin/proot`）；最终失败红字原因 + 提示（vivo / iQOO / 一加 建议关闭应用压缩 / 后台冻结并保证剩余空间 ≥ 1GB）+「↻ 重试」「清除残留并重装」两个按钮。

### 横屏单 AI 分屏（左指令 / 右对话）

- 横屏打开（或旋到横屏）AI 对话页：**右半屏 = 对话框，左半屏 = 终端**（AI 正在执行的步骤与执行过的指令实时显示在左边）；横屏下「查看执行的指令」按钮隐藏（终端就在旁边）。
- 竖屏保持原样（整屏对话 + 「查看执行的指令」切到背后终端）。
- **背景是一整张**：静态图 / 动态壁纸 / 视频背景都按竖屏样式整张铺在左半终端 + 右半对话框底下，右半只用半透明遮罩，不会拆成两块、也不会生成两份背景。

### 模型能力自适应

- 「🌐 联网搜索」只有在配置了搜索服务商 + Key 时才显示，否则隐藏并强制关闭；
- 「✦ 深度思考」按服务商 + 模型能力（`AiStore.supportsThinking`）判断，不支持就隐藏并强制关闭，不会给不支持的模型硬带思考参数；
- 视觉（图片）：`AiStore.supportsVision` 不支持的模型不启用读图路径。有就沿用，没有就不沿用。

### 更新弹窗逻辑

- **每次打开 App 都检查**最新 Release（去掉 24 小时冷却）；有新版才弹框，没有新版静默、不提示“已是最新版本”。
- 点右上角 **✕**（或点遮罩）关闭：不写忽略记录，划掉 App 下次打开还会弹。
- 点最底部 **「忽略此版本」**：写入永久忽略标记，以后永远不再弹（包括出新版本）。

### 双开 AI（强制横屏，左右各一个完整对话）

- 入口：AI 页「我的对话」右侧 **「⇄ 双开AI」**。
- 强制横屏后左右各一个完整对话页：顶栏 `‹`（换对话）/ `⇄`（换对话）/ `＋` 新建 / 「查看执行的指令」、消息流、`🌐 联网搜索` / `✦ 深度思考`、`＋` 附件、输入框、`↑` 发送。
- 每个面板的「查看执行的指令」在自己的面板里切换：按顺序列出该对话执行过的每条指令（名称 / 参数 / 结果），执行中顶部显示状态并每 1.5 秒刷新追加，点「返回」回到该面板的对话。
- 两个面板必须用不同对话（各自记忆）；`AiAgent` 运行态改为按对话 ID 的集合，**两个对话可同时各自与 AI 对话、同时各自执行指令**。
- 顶部居中「✕ 退出双开」恢复自由旋转并回到终端。整列终端隐藏时背景下仍是同一整张（静态 / 动态 / 视频），面板半透明遮罩。
- 与「横屏单 AI」区分：单 AI = 左半终端 + 右半对话；双开 = 左右都是对话页。

---

## 3.2.0 新增与修复

> **3.2.0 新增**：默认模型改为 `deepseek-flash`（旧默认值自动迁移）；AI 提示词如实说明「推理走云端 API、工具在本机执行」；未开「深度思考」不再展示/保存模型自带推理；对话达 40 条上限后发消息直接提示「当前对话已不可用，请重新开启对话」；每对话独立的 `mem_<id>.json` 长期记忆（结构参考自家风筝 Kite 的 per-chat memory，代码原创）；AI 每一步执行的指令同步显示到背后终端；对话页右上角「查看执行的指令」可隐藏整个对话、直接进入背后终端页上下翻看，只剩一个「返回」按钮；设置里新增第三档「通透液态玻璃」；新增 6 个 AI 工具（`edit_file` / `find_files` / `web_fetch` / `clipboard` / `device_info` / `list_apps`），工具轮数上限 8 → 16。
>
> **借鉴声明**：每对话记忆的存储/淡忘思路与通透玻璃的分层绘制思路，参考了本项目自家的风筝（Kite）；全部为 LX 重新实现的原创代码，详见 `CHANGELOG-3.2.0.md` 与 `THIRD_PARTY_NOTICES.md`。

- **默认模型**：`deepseek-flash`（DeepSeek 官方当前可用 `deepseek-flash` / `deepseek-v4-pro`；旧的 `deepseek-v4.1-flash` 读取时自动迁移）。
- **云端 API 诚实说明**：系统提示词明确写「你不是本地部署的模型，推理由用户配置的云端 API 完成；工具在本机执行」，并要求 AI 被问到时如实回答。
- **深度思考**：只有打开「✦ 深度思考」开关时才保存 / 展示 / 回传推理内容。
- **对话上限**：每个对话最多 40 条消息；达上限后发消息会弹「当前对话已不可用，请重新开启对话」并可一键「重新开启对话」；右上角「＋」可直接新建并切换对话；新对话自动用第一条消息起名。
- **长期记忆（每对话隔离）**：`files/linx_ai/mem_<对话ID>.json`，记录记忆节点（会随整理变淡、变短、淡忘）与「早期对话纪要」；删除对话一并删除；AI 对话页副标题显示记忆状态。
  - `seen`（已整理到第几条）/ `pend`（累计字数）/ `folds`（整理次数）/ `sum`（早期纪要）/ `nodes`（`t` 文本、`s` 清晰度、`i` 重要、`age`、`born`）
  - 累计新增 3600 字整理一次；重要节点衰减慢、普通节点衰减快；最多 40 条，纪要最多 900 字。
- **AI 执行同步到背后终端**：`TerminalSession.appendDisplayText()`（`com.termux.terminal` 新增公开方法）+ `AiTerminalEcho`，每次工具调用后以青色 `[AI] $ 命令` 的形式把指令和输出显示到当前终端页（只显示，不重跑）。
- **背后只留终端**：打开 AI 对话页后，背后的顶栏 / 虚拟快捷键 / 底栏自动隐藏（`MainActivity.setAiBehindMode`）。
- **查看执行的指令**：对话页右上角按钮 → 对话界面整体隐藏，直接看到背后终端里的 AI 指令并可上下滑动，右上角按钮变为「返回」，再点回到对话；系统返回键同样先返回对话。
- **第三档「通透液态玻璃」**：设置 → 外观 → 新增「通透液态玻璃」开关（需先开「液态玻璃风格」）。底色更薄更透、去掉大片白雾高光，改用外圈镜面细边 + 内圈厚度细边 + 顶缘高光短线 + 淡折射带（`Ui.GlassDrawable.drawClear`）。原有标准液态玻璃保持不变。
- **新工具**：`edit_file`、`find_files`、`web_fetch`、`clipboard`、`device_info`、`list_apps`（全部在 `AiTools.java` 原创实现）。
- **其它修复**：同一对话禁止并发 Agent；回到对话页自动刷新后台写入的回复；`HTTP 400` 模型名错误给出中文提示；工具轮数上限 8 → 16。

---

## AI 助手（实验性功能）

> 入口：`快捷指令` 标题栏 → `设置` 右侧的 **AI（实验性功能）**（红色括号标注）。
>
> 3.0.0 的 AI 助手是实验性功能，接口与能力会继续迭代；默认模型 ID 为 `deepseek-v4.1-flash`（界面显示 DeepSeek V4.1 Flash），可按你的 API 账号实际可用模型名修改。

AI 助手不是一个只会聊天的网页壳，它在获得你授权后可以：

- 在终端执行命令、读写本地文件；
- 打开应用/网页、读屏、模拟点击/滑动/按键；
- 自己截图并查看截图，然后继续下一步；
- 打开/关闭手电筒、震动；
- 修改 LX 终端自己的背景板（图片/视频/默认）；
- 每个对话独立保存上下文与记忆，互不串线。

### 1. AI 首页：API 设置永远在最上面

进入 AI 页面后，最顶部固定是 **API 设置卡片**：

| 配置项 | 说明 |
| --- | --- |
| 服务商 | DeepSeek / Kimi / GPT / Qwen / Moonshot / 智谱 / Gemini / Claude / 自定义 |
| API Base URL | 按服务商自动填入，可手动改（支持中转站、自建网关、本地 Ollama 等 OpenAI 兼容接口） |
| 模型（Model ID） | 默认 `deepseek-v4.1-flash`，可改成账号实际可用的模型 |
| API Key | 你的模型服务 API Key；密码框显示 |
| 联网搜索 API（可选） | 关闭 / Tavily / 博查（Bocha）/ Serper，并填写对应 Key |
| 保存 | **只有点击“保存”才生效**；以后每次修改也必须再点保存 |

- 未保存的修改会有橙色提示“有未保存的修改，点「保存」后生效”。
- 保存后立即生效，不需要重启应用。
- 卡片底部显示本机权限状态：`Root 可用/不可用 · 无障碍 已开启/未开启`，点击可跳转系统无障碍设置。
- 打开 AI 页面时会请求相机权限（仅用于手电筒 `CameraManager.setTorchMode`，不拍照）。

#### 支持的服务商与默认值

| 服务商 | 协议 | 默认 Base URL | 默认模型 | 思考开关 | 图片输入 |
| --- | --- | --- | --- | --- | --- |
| DeepSeek（默认） | OpenAI 兼容 | `https://api.deepseek.com/v1` | `deepseek-v4.1-flash` | 支持 | 模型名含 `v4` / `vl` / `vision` / `omni` 时按支持处理 |
| Kimi | OpenAI 兼容 | `https://api.moonshot.cn/v1` | `kimi-k2.5` | 模型名含 `k2` / `thinking` / `kimi-latest` | 含 `k2` / `vl` / `vision` 等 |
| GPT | OpenAI 兼容 | `https://api.openai.com/v1` | `gpt-4o-mini` | `o1` / `o3` / `o4` / `gpt-5` 等 | GPT-4/5、o 系列 |
| Qwen | OpenAI 兼容 | `https://dashscope.aliyuncs.com/compatible-mode/v1` | `qwen-plus` | 含 `qwen3` / `qwq` / `qvq` / `plus` / `max` 等 | 含 `vl` / `omni` / `qvq` |
| Moonshot（月之暗面） | OpenAI 兼容 | `https://api.moonshot.cn/v1` | `moonshot-v1-8k` | 含 `k2` / `thinking` / `kimi-latest` | 含 `k2` / `vl` / `vision` |
| 智谱 GLM | OpenAI 兼容 | `https://open.bigmodel.cn/api/paas/v4` | `glm-4.5-flash` | 含 `glm-4.5` / `glm-z` / `glm-5` 等 | 含 `4v` / `4.5v` / `vision` 等 |
| Gemini | Google Gemini API | `https://generativelanguage.googleapis.com/v1beta` | `gemini-2.5-flash` | 2.5 / 3 等 | 支持 |
| Claude | Anthropic Messages API | `https://api.anthropic.com/v1` | `claude-sonnet-4-5` | Claude 3.7 / 4 系列 | 支持 |
| 自定义 | OpenAI 兼容 | 自行填写 | 自行填写 | 默认不显示 | 按模型名判断 |

> 如果服务商调整了模型名或你使用的是中转/代理服务，直接修改 Model ID 与 Base URL 即可。未填写 Key、Key 错误、余额不足、模型不存在、接口不支持图片等都会在对话气泡里以 `⚠️ 请求失败：...` 明确显示。

### 2. 对话列表：一个对话一份独立记忆

- API 设置下方是「我的对话」列表，点 **＋ 新建对话**，输入对话名字后创建。
- 创建多少个就排列多少个；默认按最近更新时间排序，显示服务商、模型、消息条数、更新时间。
- 每个对话单独存成一个 JSON 文件（应用私有目录 `files/linx_ai/conv_<id>.json`），包含自己的消息、模型、工具执行记录、附件。
- 每次请求只携带当前对话的消息和本对话的工具摘要，**不会读取或拼接其他对话的内容**，实现严格记忆隔离。
- 每个对话可单独删除，删除时连同该对话的附件目录一起清理。
- 点击某个对话进入对话页（参考 DeepSeek 手机端布局）：
  - 顶部：返回、对话名、当前服务商/模型/搜索与图片能力摘要；
  - 中间：消息气泡，用户消息右侧蓝色玻璃气泡，AI 消息左侧深色玻璃气泡；
  - 底部：联网搜索 / 深度思考开关、`＋` 附件按钮、输入框、发送按钮。

### 3. 联网搜索与深度思考

- **联网搜索**：只有配置了搜索服务（Tavily / 博查 / Serper）的 Key 且选择非“关闭”时，对话页才显示「🌐 联网搜索」按钮；否则按钮直接消失。开启后模型可调用 `web_search` 工具获取最新网页结果。
- **深度思考**：只有当前模型被判定为支持思考模式时，才显示「✦ 深度思考」按钮；否则按钮消失。
  - OpenAI 兼容协议按服务商附加 `thinking` / `enable_thinking` / `reasoning_effort` 等参数；如果接口不识别导致 HTTP 400，会自动去掉思考扩展字段重试一次。
  - Gemini 使用 `thinkingConfig.thinkingBudget` + `includeThoughts`；Claude 通过系统提示词强化分步推理。
  - 思考内容会显示在回复气泡的“深度思考”灰色小框里。
- 两者都不满足时，这两个按钮同时消失。

### 4. 附件上传

- 点输入框左侧 `＋` 打开系统文件选择器。
- **图片**（jpg/png/webp/bmp/gif 等）：仅当当前模型被判定支持视觉时允许添加；会压缩为最长边 1280px 的 JPEG 后保存到当前对话专属附件目录；不支持图片的模型直接提示“未上传成功”。
- **文本/代码文件**（txt/md/json/js/ts/java/kt/py/sh/c/cpp/h/xml/yml/yaml/html/css/csv/log/ini/conf/sql/properties/gradle/toml，≤128KB）：读取为文本，以代码块形式内联到消息中。
- **二进制文件、不支持的类型、超过大小限制的文件**：直接提示“不支持当前文件类型/太大，未上传成功”，不会假装上传。
- 添加成功的附件以胶囊显示在输入框上方，点 `✕` 可移除；**必须先手动点发送按钮 `↑` 才会真正发给模型**。

### 5. 本机工具（Agent Tools）

模型可以通过函数调用自动使用以下工具，全部在手机本地执行：

| 工具 | 作用 | 依赖 |
| --- | --- | --- |
| `run_command` | 以 root 在 Android 宿主机执行任意 shell 命令（默认工作目录 `/sdcard`，可执行 `ls/cat/cp/mv/input/am/pm/settings/dumpsys/screencap/uiautomator` 等） | root |
| `collab_terminal` | LX 4.0.0 内置轻量协作终端（无界面、Alpine 精简内核）：`list/peers/create/connect/exec/info/disconnect/delete`，支持本地隔离实例与同局域网 LX 终端 / LX远程 远程实例执行命令 | 无需 root（远程连接需对方一次性配对码并确认） |
| `read_file` | 读取文本文件（≤64KB，优先直读，失败回退 root `cat`） | — / root |
| `write_file` | 写入、覆盖或追加文本文件（系统目录需要 root） | — / root |
| `list_dir` | 列出目录内容（目录/大小/文件名） | — / root |
| `screenshot` | 截取当前屏幕，压缩后发给支持视觉的模型查看，再继续下一步 | root 或 Android 11+ 无障碍 |
| `ui_dump` | 读取当前屏幕可见控件文字、描述、坐标 | 无障碍优先，root `uiautomator` 兜底 |
| `tap` | 模拟点击像素坐标 | 无障碍优先，root `input tap` 兜底 |
| `swipe` | 模拟滑动：支持 `gesture` 实测滑迹预设（短视频上滑 / 划掉后台卡片 / 桌面翻页 / 列表慢滑）与 `style` 轨迹时长校准 | 无障碍优先（两段驻留笔画），root `input swipe` 兜底 |
| `key` | 返回 / 主页 / 多任务 / 电源 / 回车 / `KEYCODE_*` | 无障碍优先，root `input keyevent` 兜底 |
| `open_app` | 按应用名或包名打开本机应用 | — |
| `open_url` | 系统浏览器打开链接 | — |
| `torch` | 开 / 关手电筒 | 相机权限（必要时 root 可另行处理） |
| `vibrate` | 震动指定毫秒 | VIBRATE 权限（普通权限） |
| `set_app_background` | 修改 LX 终端自己的背景板：图片 / 视频 / 恢复默认；复制到私有目录并持久化，立即生效 | — |
| `web_search` | 联网搜索（仅配置搜索 API 且开启开关时可用） | 搜索 API Key |

工作流程：

1. 你的指令 → 2. 模型决定调用工具 → 3. 本地执行并返回结果 → 4. 如果是截图且模型支持视觉，截图作为图片再次发给模型 → 5. 模型继续下一步，最多 8 轮工具调用 → 6. 输出最终答复并保存到当前对话历史。

其他行为约束：

- 修改文件前先列目录/读文件确认真实路径；
- 如果匹配到多个候选文件、目录或同名对象，模型会先向你确认要改哪一个，不会擅自猜测；
- 每次工具执行记录（含参数、结果摘要）会显示在回复气泡下方，点一下可展开。

### 6. 在终端里修改 AI 配置（与面板实时同步）

```sh
linx-ai                                   # 查看当前配置
linx-ai help                              # 帮助
linx-ai set provider deepseek             # deepseek/kimi/openai/qwen/moonshot/zhipu/gemini/claude/custom
linx-ai set model deepseek-chat           # 修改模型；AI 面板会自动刷新显示
linx-ai set base https://api.deepseek.com/v1
linx-ai set key sk-xxxxxxxx
linx-ai set search-provider tavily        # none / tavily / bocha / serper
linx-ai set search-key tvly-xxxxxxxx
linx-ai reset                             # 恢复默认（DeepSeek V4.1 Flash）
```

- `linx-ai` 本质是 `linx-api ai ...`，由 App 进程读写 `files/linx_ai/config.json`，所以与 AI 设置面板共用同一份配置。
- 修改后立即生效；如果 AI 面板正开着，会实时刷新顶部输入框。

---

## Termux / Termux:API 兼容

LX 的目标是：**内置并优先使用 Termux 兼容 API，让常见 `termux-*` 命令和插件式调用在 LX 里也能工作**。

- 内置官方静态 `termux-api` 客户端（`assets/tapi-aarch64.bin` / `tapi-arm.bin`，由官方 termux-api-package 编译）。
- 内置 `linx-tapi` 桥（`assets/linx-tapi-*.bin`）：把 `am` 垫片命中的 Termux:API 请求转发到 App 的本地抽象 socket（`com.qianshui.linx.tapi`），失败时走 TCP/文件通道兜底。
- `assets/lx/` 下内置 **62 个 `termux-*` 脚本**（官方脚本 + LX 适配），部署到每个 rootfs 的 `/usr/local/bin`。
- Android 侧由 `TermuxApi.java`（约 3700 行）实现各 API 能力，`TermuxApiUi.java` 处理需要 Activity/UI 的场景，`TapiPluginServer` / `TapiBridge` 提供桥接。

已覆盖的能力包括但不限于：

`termux-vibrate`、`termux-toast`、`termux-clipboard-get/set`、`termux-battery-status`、`termux-brightness`、`termux-torch`、`termux-camera-info`、`termux-camera-photo`、`termux-dialog`、`termux-fingerprint`、`termux-sensor`、`termux-location`、`termux-notification*`、`termux-notification-list`、`termux-sms-list/send`、`termux-telephony-*`、`termux-contact-list`、`termux-call-log`、`termux-wifi-*`、`termux-audio-info`、`termux-media-player`、`termux-media-scan`、`termux-microphone-record`、`termux-speech-to-text`、`termux-tts-*`、`termux-usb`、`termux-nfc`、`termux-infrared-*`、`termux-saf-*`、`termux-share`、`termux-download`、`termux-open`、`termux-keystore`、`termux-job-scheduler`、`termux-wake-lock/unlock`、`termux-wallpaper`、`termux-setup-storage` 等。

> 提示：部分能力受 Android 版本、厂商限制或系统权限影响（例如 Android 11+ 分区存储、NFC、红外、USB、短信/通话权限）。如果某个命令在你的机型上失败，请带上机型、Android 版本与命令输出反馈。

---

## 界面与交互

- **顶栏**：菜单、应用标题、当前环境与 root 状态胶囊、终端状态点。
- **抽屉**：运行环境切换、字号、环境信息、Root 权限、查看真机指令通道等。
- **快捷指令弹层**：标题行直接放 `设置` 与 `AI（实验性功能）` 入口。
- **设置面板**：
  - 启动便捷模拟键；
  - 液态玻璃风格（全局实时切换，保留当前终端会话）；
  - 背景板：选择图片 / 选择视频 / 恢复默认 / 路径输入 + 应用路径。
- **所有自绘控件**统一走 `Ui.java`，支持普通深色与液态玻璃两套配色；弹出面板统一用自定义底部弹层，不直接使用系统 AlertDialog 样式。
- **代码雨**：`linx-matrix`（悬浮层）或 `linx-api rain code`（终端输出流式代码雨）。

---

## 截图与权限说明

### 权限列表（按用途）

| 权限 | 用途 |
| --- | --- |
| `INTERNET` / `ACCESS_NETWORK_STATE` | AI 模型 API、联网搜索 |
| `CAMERA` / `FLASHLIGHT` | 手电筒、`termux-camera-photo`、`termux-camera-info`（AI 手电筒也会用到 CameraManager） |
| `VIBRATE` | 终端触感、`termux-vibrate`、AI `vibrate` |
| `READ/WRITE_EXTERNAL_STORAGE`（≤Android 12/10） | 背景板、文件选择、共享存储兼容 |
| `READ_MEDIA_IMAGES` / `READ_MEDIA_VIDEO`（Android 13+） | 背景板图片/视频选择 |
| `READ_SMS` / `SEND_SMS` / `RECEIVE_SMS` | `termux-sms-*` |
| `READ_CONTACTS` / `READ_CALL_LOG` / `CALL_PHONE` / `READ_PHONE_STATE` | `termux-contact-list` / `termux-call-log` / `termux-telephony-*` |
| 定位 | `termux-location` |
| 录音 / 通知 / 悬浮窗 / 前台服务 / 唤醒锁等 | `termux-microphone-record`、`termux-notification*`、代码雨悬浮层、后台保活 |
| `WRITE_SETTINGS` | 亮度等系统设置（需用户额外授权） |
| 无障碍服务（用户手动开启） | AI 读屏、点击/滑动、Android 11+ 截图 |
| root（可选，用户自行授权） | 真 root / chroot、Android 宿主机命令、`input`、`screencap`、文件读写等 |

> 权限均按需触发，不会在首次启动时一次性全部索取。你可以拒绝与当前使用场景无关的权限。

### 无障碍服务

- 名称：**LX 终端 AI 操控**
- 开启路径：系统设置 → 无障碍 → 已下载的服务 / 已安装的服务 → LX 终端 AI 操控。
- 开启后 AI 可在你下达指令时：读取当前窗口控件、模拟点击/滑动/全局按键、在 Android 11+ 上免 root 截图。
- 服务只在本机处理界面数据，用于完成你发起的 AI 任务，不会在后台上传屏幕内容。

---

## 安装与首次使用

1. 下载并安装 APK（允许“安装未知来源应用”）。
2. 首次启动会自动解压 proot 运行时与 Alpine 兼容环境（约几十秒，仅首次）；随后进入终端。
3. 顶栏可查看当前模式（Alpine / Ubuntu / Linux）与 root 状态；点击模式胶囊或输入 `linx-mode` 切换/安装其他环境。
4. 想用 Termux 风格按键：快捷指令 → 设置 → 开启「启动便捷模拟键」。
5. 想换风格：快捷指令 → 设置 → 开启「液态玻璃风格」；在「背景板」里选择图片/视频或输入路径。
6. 想用 AI：快捷指令 → `AI（实验性功能）` → 填写并保存 API 设置 → 新建对话 → 发指令。

> 从 3.6.1 起使用新签名证书：3.1.0 ~ 3.6.0 为旧签名证书，3.0.0 为另一张早期证书，均需卸载后重新安装 3.6.2；从 3.6.1 起后续版本可覆盖安装并保留应用私有数据（AI 配置、对话、背景板）。卸载会清除这些本地数据，升级前请先备份。

---

## 终端命令速查

```sh
# 环境与模式
linx-mode                       # 切换/查看运行模式
linx-info                       # 系统与环境信息
linx-disk                       # 磁盘占用
linx-distro                     # 自定义发行版
linx-fix                        # 常见环境修复
linx-pre                        # 预装基础工具
linx-channel auto|direct|bridge # root 执行通道策略
linx-guard status|unlock ...    # 风控保护

# 纯终端 / 代码雨
linx-pure on|off                # 进入/退出纯正终端模式
linx-matrix                     # 全屏代码雨
linx-api rain code              # 终端输出流式代码雨
linx-api rain off               # 关闭代码雨

# 安卓桥
linx-api battery
linx-api toast "hello"
linx-api vibrate 300
linx-api clipboard get|set <text>
linx-api open https://example.com
linx-api host id
linx-api ai show

# AI 配置
linx-ai
linx-ai help
linx-ai set model deepseek-chat
linx-ai set key sk-xxx
linx-ai set provider qwen
linx-ai reset
```

---

## 从源码构建

### 环境要求

- JDK 17
- Android SDK：Platform 34、Build-Tools（建议 34+/37+）、Platform-Tools
- Android NDK：**25.1.8937393**（与 `app/build.gradle.kts` 的 `ndkVersion` 一致）
- CMake 3.22.1
- Gradle 使用仓库自带 wrapper（无需预装 Gradle）
- 仅支持 Linux / macOS / Windows（WSL 亦可）；工程不依赖 AndroidX

### 构建步骤

```bash
# 1. 克隆或解压源码
cd LX-Terminal

# 2. 配置 SDK 路径
cp local.properties.example local.properties
# 编辑 local.properties：sdk.dir=/你的/Android/Sdk

# 3. 构建 Release（未签名）
./gradlew :app:assembleRelease

# 产物：app/build/outputs/apk/release/app-release-unsigned.apk
```

Windows PowerShell：

```powershell
.\gradlew.bat :app:assembleRelease
```

> 仓库不包含 `local.properties` 与签名密钥（均已加入 `.gitignore`），`assembleRelease` 默认产出未签名 APK。发布前请用你自己的 keystore 签名：

```bash
apksigner sign --ks your-release.jks \
  --ks-pass pass:你的密码 --key-pass pass:你的密码 \
  --min-sdk-version 21 \
  --v1-signing-enabled true --v2-signing-enabled true --v3-signing-enabled true \
  --out LX_Terminal_3.0.0.apk \
  app/build/outputs/apk/release/app-release-unsigned.apk
```

> 若 Gradle 报 `targetSdk = 28` 的 `ExpiredTargetSdkVersion` lint 错误，可忽略（`lint { abortOnError = false }` 已配置），`assembleRelease` 仍会成功产出 APK。项目为兼容旧机型/鸿蒙 2.0 有意保持 `targetSdk 28`。

### 源码体积说明

`app/src/main/assets/` 内置了四套压缩 rootfs 包与 proot/termux-api 二进制（约 140MB），因此源码仓库体积较大、APK 约 138MiB。这是「离线开箱即用、不依赖首次联网下载」的直接代价；如果只需要精简版，可自行移除 `ubuntu-*.pkg` 或替换 rootfs。

---

## 项目结构

```text
.
├── app/
│   ├── build.gradle.kts                 # 版本、ABI、CMake/NDK 配置
│   └── src/main/
│       ├── AndroidManifest.xml          # 权限、Activity、无障碍/通知/任务服务等
│       ├── java/
│       │   ├── com/qianshui/linx/       # LX 自有代码
│       │   │   ├── MainActivity.java    # 主界面、会话、主题、背景板、快捷指令/设置/AI 入口
│       │   │   ├── Session.java         # PTY / proot / chroot 启动与会话管理
│       │   │   ├── Setup.java           # rootfs/proot 释放、脚本部署、启动刷新
│       │   │   ├── DeviceProfile.java   # 机型、系统、root、ABI、挂载能力探测
│       │   │   ├── Ui.java              # 统一 UI 组件 + Liquid Glass Drawable
│       │   │   ├── LinxBackdrop.java    # 图片/视频/默认极光背景板（固定不随文字滚动）
│       │   │   ├── SettingsSheet.java   # 设置面板：模拟键/液态玻璃/背景板
│       │   │   ├── QuickCommands.java   # 快捷指令中心（标题含 设置 + AI）
│       │   │   ├── LinxExtraKeys.java   # 扩展键逻辑
│       │   │   ├── MatrixRain / RainService / RainRoot / RainLog  # 代码雨
│       │   │   ├── TermuxApi.java       # Termux:API 全量 Android 实现
│       │   │   ├── TermuxApiUi.java     # 需要 UI 的 Termux:API 场景
│       │   │   ├── TapiBridge / TapiPluginServer / TapiJobService / TapiNfcActivity / TapiNotifyListener / TapiProvider / TapiActionReceiver
│       │   │   ├── ApiReceiver.java     # 文件/广播桥：linx-api 命令分发（含 ai）
│       │   │   ├── Native.java          # JNI 声明
│       │   │   ├── AiStore.java         # AI 配置/对话/附件持久化 + linx-ai CLI
│       │   │   ├── AiClient.java        # OpenAI 兼容 / Anthropic / Gemini + 联网搜索
│       │   │   ├── AiTools.java         # 本地工具执行（shell/文件/截图/点击/手电筒等）
│       │   │   ├── AiAgent.java         # 工具调用循环 + 系统提示词 + 记忆装配
│       │   │   ├── AiSheet.java         # AI 首页：API 设置 + 对话列表 + 新建/删除
│       │   │   ├── AiChatView.java      # 对话页：消息流、联网/深思、附件、发送
│       │   │   ├── LinxAccessibilityService.java # 无障碍：读屏/手势/截图
│       │   │   ├── UpdateChecker / UpdateApkProvider # 3.1.0：GitHub Release 自动更新（弹窗跟随 Ui.isGlass()）
│       │   │   ├── KeepAliveService / DeviceProfile / Mode / TarGz ...
│       │   │   └── engine/              # 3.1.0：LXE 引擎（全原创）
│       │   │       ├── Engine.java      # 三档策略 + 自检探测 + 安全模式 + DNS/时区同步 + 启动计划
│       │   │       ├── EngineManifest.java # 引擎清单（字节数 + SHA-256）校验
│       │   │       └── PluginManager.java  # 插件规范 v1：校验 / 安装 / 删除 / profile.d 激活
│       │   ├── com/termux/terminal/     # Termux 终端内核移植
│       │   ├── com/termux/view/         # TerminalView / TerminalRenderer 移植与改修
│       │   └── com/termux/shared/...   # ExtraKeysView 等移植
│       ├── cpp/
│       │   ├── pty.c                    # 真 PTY
│       │   ├── termux.c                 # 终端 JNI 辅助
│       │   ├── linx-tapi.c              # Termux:API 客户端桥（静态链接）
│       │   └── CMakeLists.txt
│       ├── res/
│       │   ├── xml/linx_accessibility.xml
│       │   └── values/strings.xml ...
│       └── assets/
│           ├── proot-*.pkg              # proot 运行时（按 ABI）
│           ├── rootfs-*.pkg             # Alpine 3.20 rootfs
│           ├── ubuntu-*.pkg             # Ubuntu 22.04 rootfs
│           ├── tapi-*.bin               # 官方 termux-api 静态客户端
│           ├── linx-tapi-*.bin          # LX 桥
│           └── lx/                      # 62 个 termux-* 脚本 + linx-* 工具 + 中文配置
├── README.md
├── LICENSE（GPL-3.0）
├── THIRD_PARTY_NOTICES.md
├── local.properties.example
└── .gitignore
```

---

## 技术架构

```text
┌─────────────────────────────────────────────────────────────┐
│                       MainActivity                          │
│  顶栏/抽屉/快捷指令/设置/AI 面板  主题 Ui.applyTheme(glass)   │
├─────────────────────────────────────────────────────────────┤
│  TerminalView(com.termux.view)  ← 像素级平滑滚动/透明背景      │
│        │ TerminalSession / PTY (JNI pty.c)                   │
│        ▼                                                     │
│  proot (Alpine / Ubuntu) 或 chroot (Linux 模式)              │
│        │                                                     │
│   termux-* 脚本 → termux-api 客户端 → linx-tapi 桥            │
│        │                                       │             │
│        ▼                                       ▼             │
│  ApiReceiver 文件队列 / 广播               TermuxApi.java      │
│        │                                                     │
│        ├── linx-api（battery/toast/vibrate/open/host/ai…）    │
│        └── AiStore.cli（linx-ai）                             │
├─────────────────────────────────────────────────────────────┤
│  AiChatView → AiAgent（工具循环）→ AiClient（三家协议）          │
│                    │                                         │
│                    └→ AiTools（root shell / 文件 / 截图 /       │
│                       无障碍手势 / 手电 / 震动 / 改背景）        │
├─────────────────────────────────────────────────────────────┤
│  LinxBackdrop（固定壁纸层，独立于 TerminalView，不随文字滚动）  │
└─────────────────────────────────────────────────────────────┘
```

**AI 请求协议要点**

- OpenAI 兼容（DeepSeek/Kimi/GPT/Qwen/Moonshot/智谱/自定义）：`POST {base}/chat/completions`，`tools` 使用 `type:function`，解析 `message.tool_calls`；DeepSeek 思考模式会回传 `reasoning_content`。
- Anthropic Claude：`POST {base}/messages`，`x-api-key` + `anthropic-version: 2023-06-01`，`tools` 为 `input_schema`，解析 `tool_use` / `text` / `thinking`，连续 `tool_result` 合并到同一条 user 消息。
- Google Gemini：`POST {base}/models/{model}:generateContent?key=...`，`systemInstruction` + `contents(role=user/model)` + `functionDeclarations`，解析 `functionCall` / `text` / `thought`；思考时附带 `thinkingConfig`。
- 所有网络请求在独立后台线程执行，不阻塞 UI/终端滚动；超时：连接 20s，读取 180s。

**记忆隔离**

- 对话文件：`files/linx_ai/conv_<id>.json`
- 配置：`files/linx_ai/config.json`
- 附件：`files/linx_ai/attachments/<convId>/...`
- 每次 `AiAgent` 只加载当前 `convId` 的消息构建上下文；历史工具调用以摘要形式随该对话保存；最多保留最近 40 条消息，单条工具结果截断到 7KB，避免上下文无限增长。

---

## 隐私与安全

- **无统计、无埋点、无账号系统**，项目不内置任何第三方分析 SDK。
- **AI API Key、Base URL、模型名、搜索 Key** 只保存在应用私有目录 `files/linx_ai/config.json`（`MODE_PRIVATE`，未 root 的其他应用无法读取）；不会上传到项目作者服务器。
- **对话记录与附件** 只保存在应用私有目录；卸载应用即清除。
- **AI 请求** 直接发送到你配置的模型服务商地址（如 `api.deepseek.com`、`api.openai.com` 等），项目不提供任何中转服务器；请自行阅读对应服务商的隐私政策。
- **AI 工具执行**：只有模型在当前对话中发起工具调用时才读取文件、执行命令、截图或点击屏幕；截图仅在模型支持图片输入时作为下一条消息发送给你选择的模型服务商。使用前请自行评估隐私风险，不要在对话中处理你不希望发送给模型服务商的敏感文件/屏幕内容。
- **无障碍与 root** 是高风险高权限能力：只在你明确开启并授权后生效；建议仅在需要 AI 自动操作时开启无障碍，不用时可在系统设置中关闭。
- **风控保护**：`linx-guard` 默认拦截高危系统破坏命令；AI 调用 `run_command` 时同样需要 root；普通应用权限无法越权。
- **API Key 明文存储提示**：为便于终端 `linx-ai` 修改与面板回显，Key 以明文保存在应用私有文件中（未额外加密）；请勿在已 root 且装有不可信软件的环境中存放高价值 Key。

---

## 已知限制

- **AI 助手为实验性功能**：服务商接口、模型名称、计费与能力随时可能变化；默认 `deepseek-v4.1-flash` 只是预设值，若你的账号没有该模型，请改成实际模型 ID。
- **非流式输出**：当前模型回复在完成后一次性出现（工具执行过程中会显示“正在思考/正在执行 xxx”状态）；后续版本会加入流式输出。
- **模型能力判断为启发式**：思考开关/视觉能力根据服务商与模型名中的关键词判断（见上表），可能与你实际开通的模型不一致；可换用包含 `vl` / `vision` 等关键词的模型名，或等待后续版本加入手动覆盖。
- **截图**：Android 11+ 可通过无障碍免 root 截图；Android 10 及以下若无障碍则必须 root（`screencap`）。安全界面（锁屏、部分支付/银行页）可能无法读取或截图。
- **无障碍手势** 需要 Android 7.0+（API 24）；Android 5/6 上点击/滑动自动回退 root `input`。
- **仅支持 ARM**：`arm64-v8a` 与 `armeabi-v7a`，不提供 x86/x86_64。
- **Termux:API 个别能力** 受系统分区存储、厂商后台限制、NFC/红外/USB 硬件与权限影响，可能与原生 Termux 插件存在差异。
- **targetSdk 28**：为兼容旧设备与鸿蒙 2.0 而保留，Android 14+ 上部分新权限模型（如照片选择器）未完全按 targetSdk 35 适配。
- **Ubuntu rootfs 体积较大**：首次切换 Ubuntu 模式需要解压约 27MB 压缩包，耗时取决于存储性能。
- 代码雨悬浮层需要「显示在其他应用上层」权限；不同厂商对后台悬浮窗限制不同。

---

## 第三方组件与许可

本项目移植/集成了以下开源组件，详见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)：

- **Termux**（终端内核、视图、ExtraKeys 扩展键）— GPL-3.0
- **Termux:API**（`termux-api` 客户端、官方 `termux-*` 脚本与协议）— GPL-3.0
- **proot** — GPL-2.0
- **Alpine Linux 3.20** / **Ubuntu 22.04** rootfs（各软件包遵循各自许可证）
- **Android Open Source Project** — Apache-2.0

**架构思路参考（未复制代码）**

- **DSH Go**（[ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go)）— AGPL-3.0
  - LX 引擎 LXE 参考了它的整体架构思路：多层启动策略与启动自检、连续失败自动回退安全模式、资产清单（manifest）校验、本地插件包导入与挂载。
  - LXE 的 `Engine.java`、`EngineManifest.java`、`PluginManager.java` 及全部相关 UI / 接入代码均为 LX 终端项目**独立原创**（Java，保持 GPL-3.0），**没有复制 DSH Go 的任何源代码**；按 AGPL-3.0 的传染性规则，只借鉴思想/架构/流程不需要更换 LX 的许可证。详见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
- **风筝（Kite）** — 本项目自己的另一款应用：3.1.0 的 GitHub 自动更新检测逻辑沿用同一套思路（自校验下载、签名比对、弹层样式按各自 App 的 UI 体系重写适配）。

> LX 终端是个人独立项目，与 Termux 官方、Google、Alpine、Ubuntu、DSH Go 均无隶属或背书关系；文中提及的名称仅用于说明兼容性与技术来源。

---

## 贡献与反馈

欢迎 issue 与 pull request：

- 反馈问题时请尽量附上：机型、系统版本（Android/鸿蒙）、是否 root、是否开启无障碍、复现步骤、相关日志/截图。
- 提交 PR 时请保持纯 Java + Android SDK 依赖（当前工程不使用 AndroidX），并确保 `./gradlew :app:assembleRelease` 可构建。
- AI 相关改动请同时更新本文档的「AI 助手」与工具说明章节。

---

## 免责声明

- 本软件按「现状」提供，不附带任何明示或暗示的担保；使用本软件（尤其是 root、chroot、无障碍、AI 自动执行命令/点击/修改文件等能力）产生的一切风险与后果由使用者自行承担。
- 请仅在你的自有设备或已获授权的设备上使用；不要用于侵犯他人隐私、绕过系统安全限制或任何违法用途。
- 使用第三方 AI 服务时请遵守对应服务商的条款与当地法律法规。

---

## License

本项目以 **GNU General Public License v3.0** 发布，详见 [LICENSE](LICENSE)。第三方组件保留其原始许可，详见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
