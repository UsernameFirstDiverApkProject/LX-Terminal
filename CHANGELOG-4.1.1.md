## 4.1.1 新增与改进

### 实测「滑迹」手势档案引擎
- 新增 `GestureEngine`：4 组真实触摸报告（短视频上滑 183ms / 驻留 49ms、后台划掉应用卡片 149ms / 驻留 49ms、桌面翻页 149ms / 驻留 49ms、通讯录慢滑 599ms / 驻留 82ms）归一化为 11 点轨迹与速度特征，支持按分辨率映射、反向镜像、任意起终点曲线重映射与按位移缩放时长；「划掉后台」档案兼容 `recents`、`kill_app`、`划掉后台` 等别名。
- 新增内部元数据：轨迹长度、平均/峰值速度与压力特征随结果回传，供 AI 与远程日志说明来源。

### 本机 AI 触摸
- `swipe` 工具支持 `gesture` 预设（`short_video_up/down`、`recents`/`kill_app`、`desktop_left/right`、`scroll_up/down`）与 `style` 校准（`short_video`/`recents`/`desktop`/`scroll`）。
- 无障碍执行新增 `swipePlan(points, durationMs, holdMs)`：Android 8+ 用「按压驻留 + 连续滑动」两段连续笔画近似起步驻留，失败回退单段；Root 回退按实测时长执行 `input swipe`。
- 无障碍远程触摸 `remoteTouch` 支持可选第 4 段 `holdMs`，兼容旧 3 段格式。
- AI 系统提示与 `swipe` 工具说明同步更新。

### 远程控制
- `RemoteLink` 新增 `sendGesture(preset)` → `CMD|GEST|<preset>`，经既有 HMAC 会话发送。
- 不新增任何界面按钮：远程面板保持原有「返回 / 主页 / 多任务 / 截图 / 清空日志」按钮不变；实测滑迹档案仅作为 AI 工具与协议层能力（`CMD|GEST|<预设>`）供按需调用。
- 被控端（LX 终端 4.1.1、LX远程 1.2.1）支持 `CMD|GEST`：无 Root 走无障碍两段笔画，Root 走 `input swipe` 实测时长。
- `CMD|TOUCH` 轻扫按位移阈值自动套用实测 149/183ms；仅接受内置预设名，不开放任意命令。
- 完整保留一次性配对码、连接确认、黑名单、挑战-应答/会话 HMAC、失败限流与指令留痕。

### 界面导航
- 快捷指令菜单 → 设置 / AI 助手 / 远程 子页的右上角 ✕ 与遮罩改为返回快捷指令菜单（保留当前菜单上下文，不再直接关掉全部）；根菜单的 ✕ 才关闭全部。
- 弹层关闭增加幂等保护，连续点击 ✕ 不会重复触发返回或叠加弹层。

### 版本同步与配套 LX远程 1.2.1
- `versionCode 39` / `versionName 4.1.1`；`RemoteLink` 握手版本 `4.1.1`；`engine-manifest.json` 的 `runtimeVersion` 更新为 `lx-4.1.1-native-chroot`；协作终端内核标识 `lx-mini-4.1.1`。
- 配套 LX远程 1.2.1（versionCode 4）：内置同源 `GestureEngine`、`CMD|GEST`、触摸时长校准与两段驻留笔画；其余功能与安全机制保持不变。
- 无新增第三方依赖；上传源码已剥离全部注释。
