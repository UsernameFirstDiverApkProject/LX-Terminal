# LX 终端 4.1.6 更新日志

- 包名：`com.qianshui.linx`
- 版本：`versionCode 44` / `versionName 4.1.6`
- 签名：沿用 LX 自有证书（SHA-256 `461728a80af58561435fd1e96ce69cf1c318d1245a306f563f85b4410f410474`，可覆盖 3.6.1+）
- 配套：LX远程 1.2.5（协议格式不变，仍兼容 1.2.4/1.2.3，但要得到本版画面与帧率修复需同步升级被控端）

## 一、修复连接后没有画面 / AI 远控截图总是失败

### 根因 1：被控端无障碍截图回调在主线程直接写 socket，帧被静默丢弃
- 非 Root 的 LX远程 1.2.4 通过 `AccessibilityService.takeScreenshot(..., getMainExecutor(), ...)` 截图，`onShot(Bitmap)` 回调运行在主线程；回调里直接调用 `DedicatedServer.sendFrame()` 向 socket 写入 JPEG，在 Android 主线程网络访问策略下抛出 `NetworkOnMainThreadException`，又被 `sendFrame()` 的 `catch (Throwable ignored)` 吞掉。结果被控端一直“连接正常”但从未成功发出一帧，主控端界面空白，AI `remote_control action=screenshot` 一直等不到画面而报“远控截图失败”。
- 修复（LX远程 1.2.5 同步）：无障碍截图改在独立后台线程 `lxr-shot` 回调；`onShot` 只把 Bitmap 交接给后台 `frameLoop`，由 `frameLoop` 统一编码并通过 socket 发送，网络 I/O 不再发生在主线程；错误日志也由后台线程发送。
- Android 11 以下无 Root 原本不支持无障碍截图：现在 LX远程 开启被控时改为请求系统录屏授权（MediaProjection），全版本可用。

### 根因 2：主控端首帧竞态与空白时不重试
- `RemoteSession` 之前用 `ref.get() != null` 挡掉连接建立瞬间到达的首帧，连接成功后又清空缓存；若被控端画面静止只发了一次首帧，主控端就永远空白。`RemoteSheet` 在 `showLive()` 设置好 `ImageView` 之前到达的帧也会被丢弃，且没有任何超时重试；同时旧代码在读取线程直接访问 UI 字段并在读取线程同步解码 JPEG，可能阻塞收包与卡顿。
- 修复：
  - `RemoteSession` 始终接收并缓存最近一帧（含真实屏幕宽高），只在发起新连接或断开时清空；连接回调不再清掉刚到达的首帧。
  - `RemoteSheet.showLive()` 立即显示缓存帧，然后主动 `SNAP`；新增 `liveTick`：2.2 秒没收到新帧就自动重发 `SNAP`，被控端 `SNAP` 会强制重发当前帧（画面静止也能恢复）。
  - 预览 JPEG 改为独立单线程解码（`linx-frame-decode`），只保留最新待解码帧、丢弃过期帧，解码与 `Bitmap` 回收全部脱离网络线程和主线程；`onFrame` 不再直接读写 `ImageView` 字段。
  - 显示后状态栏会实时显示“约 X 帧/秒”，并修复切换首页/控制画面时旧 Bitmap 回收时机，避免复用已回收 Bitmap。
  - AI `remote_control action=screenshot`：`captureFrame()` 若等待新帧超时，会返回刚收到且仍在有效期内的缓存帧；失败提示会说明检查被控端录屏授权/无障碍/被控状态；AI 系统提示与工具说明同步更新。

## 二、提升远程操控帧率与清晰度

- **LX 终端本机被控（无 Root，MediaProjection）**：`RemoteScreen` 采集规格 480 宽 / JPEG 40 / 450ms 一帧 → **600 宽 / JPEG 55 / 95ms 一帧（理论上限约 10 帧/秒）**；`RemoteServer` 轮询从 700ms 一帧改为 20ms 轮询最新帧，连接建立时重置序号并 `SNAP` 立即推首帧，避免等待第一个画面变化；录屏错误会回报到主控端日志。
- **LX 终端本机被控（Root）**：去掉每帧后 700ms 的强制等待，`screencap -p` 完成后立刻继续下一帧；输出规格 480px/40 → 600px/55，失败时限频回报原因。
- **LX远程 1.2.5 被控端**：默认走系统录屏授权 `ScreenCapture`（VirtualDisplay + ImageReader，600 宽 JPEG 55、95ms 间隔约 10 帧/秒），`frameLoop` 25ms 轮询最新帧，`SNAP` 可强制重发静止画面；录屏启动失败自动回退 Root `screencap` 或无障碍截图，并在主控端日志说明；无障碍回退截图按系统限制 ≥340ms 一次（约 2–3 帧/秒）并修复主线程发帧问题。
- **链路**：两端 socket 开启 KeepAlive、256KB 发送/接收缓冲与 TCP_NODELAY 保持不变；保持同一帧格式 `FR|真实宽|真实高|0|len|ts` + JPEG，不改协议，不新增界面按钮。
- **使用提示**：被控端升级 LX远程 1.2.5 后，在 LX远程 主界面点「关闭被控」再点「开启被控」，在系统弹出的录屏授权框点「立即开始 / 允许」，画面才会以高帧率通过录屏回传；拒绝授权时会回退到无障碍截图（较慢）。

## 三、修复“AI 远程控制滑动/点击像报废”与触控回执

- **根因（被控端 LX远程 1.2.4/1.2.5）**：预设手势增加起始按压后，只把 `continueStroke()` 续接笔画加入 `GestureDescription.Builder`，漏加首段 `StrokeDescription`。系统会直接取消没有前序笔画的续接手势；`dispatchTouch` 又忽略 `dispatchGesture` 返回值、异常被吞掉，主控端一律提示“已发送”，因此 AI 用 `remote_control` 的 tap/swipe/gesture 全部像失灵，而 shell 拉起应用仍可用。该问题已在 LX远程 1.2.5 同步修复：补齐首段+续接段+末段停顿，连续手势被拒绝时回退单段手势。
- **LX 终端 4.1.6 本机被控（LX终端 作为被控端）**：`LinxAccessibilityService` 的本地/远端 `buildGesture` 末段停顿改为 0.1px 微位移，避免零长度 Path 被系统拒绝；`dispatchRemote` 在连续手势被系统拒绝时自动回退单段手势，保证点击/滑动仍能执行。
- **执行回执**：主控端 `RemoteLink/RemoteSession` 新增可选序号与 `ACK` 回执（旧版被控端忽略多余字段、不回 ACK 时 AI 会提示“已发送但未收到回执”，不误报成功）。AI `remote_control` 的 tap / swipe / nav / gesture 会等待被控端回执：无障碍服务未开启、预设未知、系统拒绝手势等都会把真实原因返回给 AI，而不再无条件回复“已发送”。
- 不新增界面按钮；旧版 LX终端/LX远程 仍可连接，建议两端一起升级到 4.1.6 / 1.2.5。

## 四、兼容与升级

- `versionCode 44` / `versionName 4.1.6`；`RemoteLink` 握手版本 `4.1.6`；AI 系统提示与工具说明已同步。
- 完整保留 4.1.5 的实测滑迹/系统手势推演、4.1.4 的持久远控与 AI 剪贴板自动清理、4.1.3 的握手与发送线程修复、4.1.2 的 AI 保活/悬浮窗/打断续做、4.1.1 的存储权限与配对认证修复。
- 未做真机运行验证（本环境仅能编译与静态校验）；如某机型录屏授权仍无画面，请把被控端 LX终端/LX远程 的主界面状态“画面：……”与主控端远程日志最后几行发回。
