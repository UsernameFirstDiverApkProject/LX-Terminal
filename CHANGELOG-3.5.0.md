# LX 终端 3.5.0 更新说明（versionCode 32）

包名 `com.qianshui.linx`，minSdk 21 / targetSdk 28，arm64-v8a + armeabi-v7a，签名证书与 3.0.0 / 3.1.0 / 3.2.0 / 3.3.0 / 3.4.0 相同（SHA-256 `a030fb7f3435e663198325a40882916f39dabca74fca366d972f961c9929e77f`），可直接覆盖安装 2.9.1 / 3.0.0 ~ 3.4.0，数据不丢。3.3.0 / 3.4.0 设备打开 App 会检查到 3.5.0 并弹更新框。

---

## 0. 声明

- 本版没有引入新的第三方代码。
- `BgGuard.java`（后台保活）为本项目原创实现：设计上参考了公开资料里的通用做法（Termux 一类终端 App 的「前台服务 + 唤醒锁」保活思路；Android 官方电源管理 / AOSP app_mgmt 文档公开的 `dumpsys deviceidle whitelist`、`cmd appops set ... RUN_ANY_IN_BACKGROUND allow`、`am set-standby-bucket ... active` 命令；Linux 内核公开接口 `/proc/<pid>/oom_score_adj`），代码全部自写，未复制任何第三方源码。
- 3.1.0 的 DSH Go 架构思路声明、3.2.0 的风筝（Kite）借鉴声明保持不变；LX 终端继续以 **GPL-3.0** 发布。详见 `THIRD_PARTY_NOTICES.md`。

---

## 1. 设置 →「后台保活」新增两个开关

- **后台保护（前台服务 + 忽略电池优化）**：开启后启动 `KeepAliveService` 前台常驻服务（常驻通知 + `PARTIAL_WAKE_LOCK`），同时申请把 LX 加入系统「忽略电池优化」白名单；切后台 / 锁屏后 AI 对话和终端任务不容易被系统回收。不需要 root。关闭时同时停止常驻服务。
- **Root 强制锁后台**：需要 root（未 root 时会提示并自动把开关弹回去）。在上面的基础上，用 root 执行：
  - `dumpsys deviceidle whitelist +com.qianshui.linx`（Doze 白名单）
  - `cmd appops set com.qianshui.linx RUN_IN_BACKGROUND / RUN_ANY_IN_BACKGROUND / WAKE_LOCK / START_FOREGROUND allow`
  - `am set-standby-bucket com.qianshui.linx active`（待机分桶设为活跃）
  - `echo -1000 > /proc/<本进程 pid>/oom_score_adj`（LMK 最低杀优先级；老内核同时写 `oom_adj -17`）
  - 常驻服务每 60 秒重施一次（系统有时会把 oom_score_adj / 分桶改回去）；成功后会提示 `oom_score_adj` 回读值。
- 两个开关状态持久化：App 每次启动自动恢复上次开启的保护；通知栏点「停止」会同时关掉两个开关，下次打开不会自己再起。
- 设置行整行可点（以前只能点右边小开关本体），开关热区加大。

## 2. 触摸体验改进

- **去掉气泡文字的 `setTextIsSelectable(true)`**：可选文本会抢走触摸事件，在 ScrollView 里经常「滑不动 / 误选中」。改成轻触正常滚动、**长按整段复制**（并弹出应用内提示「已复制这段文字」）；用户气泡、AI 回复、代码块都适用。
- 小按钮补足触控热区：AI 页返回 `‹`、`＋` 新建、双开 `⇄`、`查看执行的指令` 至少 34–40dp，`＋` 附件与发送键 40dp，联网搜索 / 深度思考开关至少 36dp 高；设置页开关整行可点。
- 设置 / 模式切换 / 安装完成等提示改成**应用内自绘轻提示**（`Ui.toast`），跟随经典 / 液态玻璃 / 通透液态玻璃主题，不再弹出系统白底 Toast。

## 3. 修复切换环境后「还显示兼容模式 / 像是卡住」

- 原因：解压完成后代码只调了 `startSession()`（旧会话还在，直接显示旧终端），既没有重启会话，也没有刷新「运行环境」卡片，旧弹层还留在屏幕上——所以界面看着还停在旧的兼容模式 / 蓝框上，要关掉重开才正常。
- 修复：解压成功 → `refreshModeCards(true)` 刷新卡片高亮 → 自动关闭「运行环境」弹层 → `restartSession()` 真正重启会话进入新环境 → 应用内轻提示「已切换到 xxx」。直接切换已安装环境（Alpine ↔ Ubuntu ↔ Linux）也同样自动关掉弹层并重启会话。
- 「运行环境」弹层最大高度从 70% 调到 74%，内容可滚动。

## 4. 解压 / 准备环境改成统一弹框（跟随液态玻璃）

- 不再用整屏黑底页：改为和 `Ui.sheet` 同一套外观的底部弹框（顶部拖拽条 + 标题 + 圆角面板），**经典 / 液态玻璃 / 通透液态玻璃三档自动跟随**，半透明外加淡黑遮罩。
- 弹框内容：环境说明 + 进度条（强调色）+ 百分比与当前步骤文字；失败时红字原因 +「↻ 重试」「清除残留并重装」按钮。首次安装与切换环境解压统一使用同一个弹框。
- 解压进行中不能点遮罩关闭。

## 5. 竖屏 AI 对话页不再透出背后终端文字（修复“气泡重叠”）

- 以前竖屏全屏 AI 对话页在液态玻璃 / 通透液态玻璃下背景是半透明的，背后的终端文字会透出来，看起来像跟聊天气泡、错误提示叠在一起。
- 修复：全屏对话页打开时把背后的终端整列设为 `INVISIBLE`（只隐藏文字，不删会话，背景壁纸 / 动态壁纸仍是一整张），关闭对话页或横屏分屏（左终端 + 右对话）时恢复；「查看执行的指令」页仍临时显示背后终端。

---

## 附件

- 安装包：`LX-Terminal-3.5.0.apk`（144,721,898 字节，versionCode 32）
- 源码：`LX-Terminal-3.5.0-source.zip`（顶层 `LX-Terminal-3.5.0/`，含 README、LICENSE、THIRD_PARTY_NOTICES.md、CHANGELOG-3.1.0 ~ 3.5.0.md 与全部源码与 assets；依据 GPL-3.0 附源码）

| 文件 | SHA-256 |
| --- | --- |
| `LX-Terminal-3.5.0.apk` | `56a84fe4fba49339a0cd97e024ceb7e2a37b7eb29e075310f47a5b5213f3ac8b` |
| 签名证书 | `a030fb7f3435e663198325a40882916f39dabca74fca366d972f961c9929e77f` |
