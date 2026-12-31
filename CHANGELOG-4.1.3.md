## 4.1.3 修复：远程连接确认后主控端闪退 / 秒断

### 根因
- 不是内核非法调用，也不是系统把应用强杀：是 Android 的 `NetworkOnMainThreadException`。4.1.1 修好配对码后握手可以成功，`RemoteSheet.connect()` 在 `RemoteLink.connect()` 返回后 `ui.post` 执行 `showLive()`，而 `showLive()` 末尾在 **UI 主线程** 直接调用 `link.requestSnap()`；`RemoteLink.sendRaw()` 随即在主线程执行 `SocketOutputStream.write()` / `flush()`，Android 禁止主线程网络 I/O，抛出未捕获的运行时异常，主控端进程当场闪退。被控端随后读到 socket 关闭（EOF），`finally` 里重新生成一次性配对码，所以看起来像“点允许后主控闪退、被控码刷新”。
- 同一个隐患也在点击/拖动画面（`link.sendTouch`）、发送指令（`link.sendSh`）、返回/主页/多任务（`link.sendNav`）、截图按钮（`link.requestSnap`）等所有 UI 线程调用 `sendRaw` 的地方，即使不崩在 `showLive` 也会在第一次操作时崩。
- 同时修复被控端握手竞态：此前先设置 `connected = true` 再写 `OK|1|...`，`frameLoop` 可能在 `OK` 之前抢先把 `A2|0|...` 画面帧写入 socket；主控端把帧当握手回复，报“协议不匹配”并断开，同样导致配对码刷新。

### 修复
- `RemoteLink` 新增单线程发送队列与 `linx-remote-writer` 写线程：`sendRaw()` 只把消息放入队列立即返回，绝不阻塞也不做网络 I/O；写线程按顺序分配 `outSeq`、计算 `C1` HMAC 并写出；连接关闭时中断写线程并清空队列。主线程的截图、触摸、导航、指令、PONG 全部安全。
- 被控端 `RemoteServer`：在 `outLock` 内先写入并刷新 `OK` 握手回复，之后才置 `connected = true` 并启动画面/指令发送，保证所有 `A2` 帧严格排在 `OK` 之后。
- 配套 LX远程 1.2.2 的 `DedicatedServer` 同步修复 OK / 画面帧顺序。
- `RemoteLink` 握手版本号更新为 `4.1.3`；`versionCode 41` / `versionName 4.1.3`；包名与签名不变，可直接覆盖安装 4.1.2 及更早的 3.6.1+ 版本。
- 完整保留 4.1.2 的 AI 后台保活、AI 悬浮窗、滑动/截图优化、`paste_text` 工具，以及 4.1.1 的配对认证、主题弹窗、滑迹手势与 iQOO/vivo 存储写权限修复；无新增第三方依赖；上传源码已剥离全部注释。
