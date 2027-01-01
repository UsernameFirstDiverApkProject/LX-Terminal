# LX 终端 4.1.7 更新日志

- 包名：`com.qianshui.linx`
- 版本：`versionCode 45` / `versionName 4.1.7`
- 签名：沿用 LX 自有证书（SHA-256 `461728a80af58561435fd1e96ce69cf1c318d1245a306f563f85b4410f410474`，可覆盖 4.1.6 及更早的 3.6.1+）
- 配套：LX远程 1.2.6（协议格式不变；建议两端一起升级）

## 一、修复远控黑屏 / AI 远程截图截不到（权限之外的像素拷贝根因）
- **根因**：`ScreenCapture`（LX远程）与 `RemoteScreen`（LX终端无 Root 被控）原先用 `rowStride/pixelStride` 计算 `paddedW` 后直接 `Bitmap.createBitmap(paddedW, capH)` + `copyPixelsFromBuffer(buf)`。许多机型 `ImageReader` 的 RGBA_8888 帧带行尾对齐 padding，最后一行没有 padding，`ByteBuffer` 容量小于 `paddedW * capH * 4`，`copyPixelsFromBuffer` 直接抛 `RuntimeException: Buffer not large enough`，导致录屏通道永远产不出 JPEG、主控端一直空白、AI `remote_control screenshot` 超时。
- **修复**：两端改为按行读取，逐行跳过行尾 padding，再用 `setPixels` 生成 `capW x capH` 的 Bitmap 后压缩 JPEG；异常时记录明确原因，不再因缓冲区不足静默黑屏。
- **录屏授权热切换**：LX远程 被控服务被系统重建或先以无录屏方式启动后，再拿到新的系统录屏授权结果仍能把 `MediaProjection` 热接入正在运行的被控会话（`DedicatedServer` 支持运行中切换采集通道）；获取 `MediaProjection` 放到主线程执行，兼容更多 ROM。
- 保留上一版的无障碍截图后台线程发送、默认录屏授权通道与自动回退逻辑。

## 二、手势 / 滑动语义纠正（回到并升级 4.1.4 的 AI 可用逻辑）
- `gesture_home` 明确为**底部上滑回桌面**；`gesture_recents` / `gesture_background` / `切后台` / `切换后台` / `切到手机后台` 统一为**底部上滑后停顿进最近任务**。
- `recents` 档案只表示**最近任务界面里划掉后台卡片**（别名 `kill_app` / `kill_card` / `划掉后台` / `杀后台` 等），不再把“切后台”误映射成划卡片轨迹。
- `byStyle` 补齐方向风格：`short_video_up` / `short_video_down` / `scroll_up` / `scroll_down` / `desktop_left` / `desktop_right` / `向上滑` / `向下滑` / `上滑` / `下滑` 等均可被 `swipe(style=...)` 识别。
- `short_video_down` 保留 4.1.4 镜像轨迹基础，整体左移避免贴右边缘被系统侧边手势抢走；`tuneDuration` 按方向区分顶部下拉（左信息栏 / 右状态栏）、底边上滑（慢速进最近任务 / 快速回桌面）、纵向长滑（上滑取划卡片时长、下滑取慢滑时长）、纵向短滑（短视频上滑时长）与横向桌面翻页时长。

## 三、新增：AI 悬浮窗双击录制 5 秒手指滑动
- 连续双击 AI 悬浮窗 → 悬浮球显示 3 秒倒计时（3/2/1）→ 倒计时结束后开始录制 5 秒手指滑动；录制期间可正常操控手机（悬浮层透明捕获触摸后实时回放给系统）。
- 录制完成自动生成与既有“滑迹”风格一致的报告文本并保存到应用私有目录 `filesDir/gesture_recordings/手势记录_yyyyMMdd_HHmmss.txt`，随后以类似图片附件的 chip 停在对应 AI 对话输入框，等待用户补充文字说明。
- 用户发送时，手势报告文本与说明文字一起作为附件投喂 AI，并写入跨对话手势记忆（`gesture_memory.json`，最多 8 条、单条报告截断 16000 字符）；即使新开对话，系统提示词也会自动注入【跨对话手势记忆】，AI 能继续参考之前的滑迹数据和用户说明。
- 报告包含设备/系统/屏幕、起止时间、每次触摸的按下抬起时间、起止坐标、位移、轨迹长度、平均/峰值速度、方向、起步/末段驻留、压力/面积与约 150 个降采样轨迹点；系统手势区触摸可能被系统直接消费，报告会如实注明采样次数。

## 四、修复剪贴板 / 长按粘贴 / 发送逻辑
- `AiClipboard`：Android 10+ 后台调用 `clearPrimaryClip()` 可能被系统静默拒绝，旧逻辑在无法读回校验时仍返回成功并清空登记，导致 AI 写入的剪贴板内容留在系统剪贴板。现改为必须读回确认剪贴板为空才算清理成功；失败保留登记并延长重试（约 5 分钟，间隔 1.5s/4s/10s/30s），回到 LX 前台时 `flush()` 补清。新增写入前 `prepare()`（有 Root 时先授予剪贴板 appops）与写入失败 `forget()` 撤销登记，`cleanupNow` 清空成功后统一归零登记。
- `paste_text`：先点击输入框获取焦点再长按；粘贴菜单文本匹配放宽（短标签包含“粘贴 / Paste”即可）；点中“粘贴”后以实际粘贴为准，不再在节点无法校验时用 `ACTION_SET_TEXT` 覆盖原有输入；找不到菜单再走 `ACTION_PASTE`；最后兜底改为**追加文本**（保留输入框原有内容），整体流程结束清理 AI 本次写入的剪贴板内容。
- `key` 的 `enter` / `回车` 在无障碍分支优先使用 Android 11+ `ACTION_IME_ENTER` 触发输入框回车/发送，失败或无无障碍时回退 Root `input keyevent`。

## 五、版本与兼容
- `versionCode 45` / `versionName 4.1.7`；`RemoteLink` 握手版本 `4.1.7`；包名与签名不变，可直接覆盖 4.1.6。
- 配套 LX远程 1.2.6（versionCode 9），建议两端一起升级；旧协议不变。
- 完整保留 4.1.6 远程画面/帧率修复、4.1.5 实测滑迹、4.1.4 持久远控 / AI 聊天打断续做 / 悬浮窗、剪贴板自动清理等全部功能；不新增第三方依赖，源码已去注释，未做真机运行验证（本环境仅能编译与静态校验）。
