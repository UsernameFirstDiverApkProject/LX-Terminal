# LX 终端 3.6.1 更新说明（versionCode 35）

包名 `com.qianshui.linx`，minSdk 21 / targetSdk 28，arm64-v8a + armeabi-v7a。**自 3.6.1 起改用 LX 自己的新签名证书**（SHA-256 `461728a80af58561435fd1e96ce69cf1c318d1245a306f563f85b4410f410474`，DN `CN=LX Terminal, OU=LX Terminal, O=LX, C=CN`）；3.0.0 ~ 3.6.0 及更早版本保留原签名证书不变。

> 因签名证书不同，3.6.1 **不能直接覆盖安装** 3.0.0 ~ 3.6.0（系统会提示签名不一致，旧版本内置更新校验也会拒绝），请先备份应用内数据并卸载旧版再安装 3.6.1；从 3.6.1 起后续版本沿用新证书，可正常覆盖升级。

---

## 0. 声明

- 本版未引入新的第三方依赖库；无 root 被控的 `RemoteScreen`、`RemoteCaptureService` 与无障碍手势队列均为本项目重新编写。
- 无 root 截屏（`MediaProjection` + `VirtualDisplay` + `ImageReader`）与无障碍手势队列思路参考本项目作者自有「远控台」工程；**未复用其包名 `com.yj.remote`、签名证书与代码文件**。
- 3.1.0 的 DSH Go 架构思路声明、3.6.0 的远程协议与自研引擎声明保持不变；LX 终端继续以 **GPL-3.0** 发布。
- 上传源码包已剥离全部代码注释（Java / Kotlin / XML 注释 0 条、中文注释 0 条）。

---

## 1. 本机被控：无 root / root 双模式

- 点击「开启本机被控」弹出模式选择：**无 root 模式（推荐 · 录屏授权 + 无障碍，免 root）** 或 **Root 模式（su 权限，功能更全）**。
- 本机被控状态显示当前模式、地址、配对码、画面采集方式与无障碍状态。

### 无 root 模式
- **画面**：通过 `MediaProjectionManager.createScreenCaptureIntent()` 请求系统录屏授权；`RemoteCaptureService` 前台服务（`foregroundServiceType="mediaProjection"`，通知栏常驻）内调用 `getMediaProjection()`；`RemoteScreen` 用 `VirtualDisplay` + `ImageReader` 采集，约 450ms 一帧，缩到 480 宽 JPEG 40，经 `FR` 帧实时回传给控制端。Android 10+ 使用 `startForeground(..., FOREGROUND_SERVICE_TYPE_MEDIA_PROJECTION)` 合规保活；`AndroidManifest.xml` 新增 `FOREGROUND_SERVICE_MEDIA_PROJECTION` 权限。
- **触摸 / 导航**：复用「LX 终端 AI 操控」无障碍服务，新增 `LinxAccessibilityService.remoteTouch()` 串行手势队列（最多排队 6 个、失败重试一次、支持多点路径）与 `remoteNav()`（返回 / 主页 / 多任务）。未开启无障碍时仍可看画面、执行普通指令，触摸 / 导航会通过远程日志提示去开启。
- **指令回执**：以普通应用权限 `/system/bin/sh -c` 执行并回传退出码与输出（不能提权、不能替代 root）。
- **设备信息**：显示模式「无 root（录屏授权 + 无障碍）」、无障碍状态、MediaProjection 采集方式与普通权限说明。

### Root 模式
- 保持原有 `su -c` 指令执行、`screencap -p` 截图与 `input tap/swipe/keyevent` 点击、滑动、导航。
- 连接后设备信息显示「root（su 权限）」。

### 状态与恢复
- SharedPreferences 新增 `remote_host_mode`（`root` / `noroot`）。
- 重启 App 后仅 Root 模式自动恢复本机被控；无 root 模式因系统录屏授权不可持久化，需要重新点击开启并在系统弹窗中确认录屏。
- 停止本机被控会释放 `VirtualDisplay` / `ImageReader`、停止 `MediaProjection` 前台服务并关闭 UDP / TCP 监听。

---

## 2. 签名证书切换

- 3.6.1 使用 LX 自有新签名证书（DN `CN=LX Terminal, OU=LX Terminal, O=LX, C=CN`，RSA 2048，SHA-256 `461728a80af58561435fd1e96ce69cf1c318d1245a306f563f85b4410f410474`）。
- 3.0.0 ~ 3.6.0 的旧 Release 与旧安装包保持原签名不动；3.6.1 起（含 LX远程 专用端后续版本）统一使用新证书。
- 因签名不同，3.6.1 不能覆盖安装旧版本，旧版本内置更新会校验签名并拒绝安装，需手动卸载旧版后安装 3.6.1（卸载会清除应用私有数据，请先备份）。

---

## 3. 其他

- 版本号：versionCode 35 / versionName 3.6.1；`RemoteLink` 握手版本号同步 3.6.1。
- 引擎清单 `runtimeVersion` 更新为 `lx-3.6.1-native-chroot`。
- 新增源码文件：`remote/RemoteScreen.java`、`remote/RemoteCaptureService.java`；修改 `remote/RemoteServer.java`、`remote/RemoteSheet.java`、`LinxAccessibilityService.java`、`MainActivity.java`、`AndroidManifest.xml`。

## 附件

- 安装包：`LX-Terminal-3.6.1.apk`（144,750,570 字节，versionCode 35）
- 源码：`LX-Terminal-3.6.1-source.zip`（顶层 `LX-Terminal-3.6.1/`，含 README、LICENSE、THIRD_PARTY_NOTICES.md、CHANGELOG-3.1.0 ~ 3.6.1.md 与全部源码与 assets，代码注释已清空；依据 GPL-3.0 附源码）

| 文件 | SHA-256 |
| --- | --- |
| `LX-Terminal-3.6.1.apk` | `0fd8cfc96826a04ecca024ae69d4d48e54522e4941d28e61498e703d687c34ba` |
| 签名证书 | `461728a80af58561435fd1e96ce69cf1c318d1245a306f563f85b4410f410474` |
