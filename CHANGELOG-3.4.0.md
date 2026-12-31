# LX 终端 3.4.0 更新说明（versionCode 31）

包名 `com.qianshui.linx`，minSdk 21 / targetSdk 28，arm64-v8a + armeabi-v7a，签名证书与 3.0.0 / 3.1.0 / 3.2.0 / 3.3.0 相同（SHA-256 `a030fb7f3435e663198325a40882916f39dabca74fca366d972f961c9929e77f`），可直接覆盖安装 2.9.1 / 3.0.0 / 3.1.0 / 3.2.0 / 3.3.0，数据不丢。3.3.0 设备打开 App 就会检查到 3.4.0 并弹更新框。

---

## 0. 声明

- 本版没有引入新的第三方代码。
- `engine/Proot.java`、`Engine.checkup()` 为本项目原创代码（GPL-3.0），是把 LXE 引擎里原来分散的参数拼装收拢成策略表驱动，属于「引擎自主化」的第一步。
- 3.1.0 的 DSH Go 架构思路声明、3.2.0 的风筝（Kite）借鉴声明保持不变，详见 `THIRD_PARTY_NOTICES.md`。

---

## 1. 界面（UI）过边 / 重叠修复（全局）

针对截图里「标题被按钮压住、输入框 / 发送键被挤出屏幕、按钮跟标题挤在一行」等问题，统一改成「占剩余宽度的控件权重 1 + 单行省略，按钮固定宽度不抢位」，覆盖到所有相关页面：

- **AI 对话页顶栏**：拆成两行——
  - 第一行：`‹` 返回 + 对话标题（自动省略）+（双开时）`⇄` + `＋` 新建；
  - 第二行：副标题（模型 / 搜索 / 图片 / 记忆状态，自动省略）+ 右侧「查看执行的指令」（双开半屏面板里简写为「指令」）。
  这样标题再长、字号再大或半屏 / 双开面板再窄，标题也不会压住按钮或被按钮挡住。
- **AI 对话页输入区**：边距收紧到 10dp / 8dp，`＋` 36dp、发送 38dp、输入框 `minWidth = 0`、控件间距 6dp，窄屏 / 大字号下 `＋`、输入框、发送键不会再被挤出屏幕。
- **气泡 / 工具卡片**：所有气泡内文字、思考块、工具卡片、代码块统一按「气泡内可用宽度 = 气泡最大宽 − 左右 padding（24dp）」限宽（`bubbleContentMaxWidth()`），工具卡片标题单行省略——不会再出现气泡 + 内边距总和超过屏幕的情况。
- **AI 列表页**：「我的对话 N 个」单独一行；「⇄ 双开AI」「＋ 新建对话」放到下一行，两个按钮各占一半宽度（以前四个元素挤一行，窄屏 / 大字号会过边）。
- **所有底部弹层**：`Ui.sheet` 的标题统一单行 + 省略号，长标题不再把 ✕ 或右侧按钮顶出屏幕。
- 列表面板、设置页等原本就是权重布局的部分一并核对过，无固定宽度相加超过屏宽的行。

## 2. AI 工具调用不再中途中断

- 工具调用轮数上限从 **16** 改为 **400**（只是安全阀，实际碰不到）：以前 AI 连续干到第 16 轮就被强行停下并提示「达到上限已停止」；现在只要模型还在调用工具就继续执行，**同一个工具可以反复调用、多轮验证都不拦**，直到模型自己认为任务完成、给出不带工具调用的最终答复为止。
- 系统提示词新增一条行动准则：「只要任务还没完成，就继续调用工具（同一个工具可以多次调用、多轮验证都完全没问题，不会被中断），直到你认为任务确实完成了再给最终答复；不要做到一半就停下来。」

## 3. 识图能力判断修正 + 新增「screen_text」读屏文字工具

- **重写 `AiStore.supportsVision`**（以前 deepseek 只认模型名里带 vl / vision / v4 / omni 的，结果 `deepseek-flash` 被误判成「不支持识图」，点 ＋ 传图片直接提示不支持）：
  - `deepseek`（`deepseek-flash` / `deepseek-v4-pro` 等）、`openai`、`gemini`、`claude`、`qwen`、`zhipu`、`kimi` / `moonshot` 当前主线模型一律按支持图片输入处理；
  - 只排除名字里明确是代码 / 向量 / 重排 / 语音 / 审核类模型（coder / embed / rerank / tts / whisper / moderation）；
  - 自定义服务商按模型名里的常见视觉线索（vl / vision / omni / gpt-4 / gpt-5 / gemini / claude / glm-4v / qwen / deepseek / kimi / k2…）判断。
  - 因此现在给 `deepseek-flash` 传图片不会再被拒绝，截图也能真正作为图片发回给模型。
- **新增 AI 工具 `screen_text`**：只读当前屏幕上的文字和控件坐标，**不截图、不把图片传给模型**，省流量省 token：
  - 优先用无障碍节点（`text` / `desc` + bounds 中心点），没有无障碍时用 root 的 `uiautomator dump` 解析 XML；
  - 输出紧凑格式：每行「序号. 文字 @中心x,y [可点]」，最多 120 条，直接拿坐标去 `tap`；
  - 和 `ui_dump`（更详细的控件信息）互补；`screenshot` 现在明确标注「耗 token，只需要屏幕文字时请用 screen_text」。
- 系统提示词同步更新：需要看屏幕时先 `screen_text` / `ui_dump` 读文字与坐标，只有确实需要看画面 / 图标 / 颜色时才截图；模型不支持图片时不要用 screenshot。

## 4. LXE 引擎自主化（第一步：简单项）→ LXE-2.0.0

- **新增 `engine/Proot.java`（原创）**：把原来散在 `Engine` 里的三档启动参数拼装，收拢成「策略表 + 纯函数」：
  - `Proot.Spec[] SPECS`：S1 标准 / S2 兼容 / S3 安全 每档开哪些开关（link2symlink / sysvipc / 宿主目录挂载 / 忽略缺失绑定 / 关 seccomp / kill-on-exit）一眼可见；
  - `Proot.args(strategy, setup, dev, rootfs, pluginDir)` 生成 proot 参数（含 `/system /vendor /apex …` 挂载、`/sdcard`、插件目录 `/opt/lx-plugins`）；
  - `Proot.hostEnv(strategy, setup, dev)` 生成宿主环境变量（`LD_LIBRARY_PATH` / `PROOT_LOADER` / `PROOT_TMP_DIR` / `PROOT_NO_SECCOMP` 等）；
  - `Proot.describe(strategy, dev)` 输出该设备上这一档的实际形态，写入引擎日志。
- `Engine` 删除原来的 if/else 拼参代码，改为委派 `Proot`；行为与 3.1.0 保持等价（S1：--link2symlink(设备支持时) --sysvipc + 宿主挂载；S2：--sysvipc + 宿主挂载 + NO_SECCOMP；S3：IGNORE_MISSING_BINDINGS + NO_SECCOMP + 不挂宿主目录）。
- **新增 `Engine.checkup(ctx)`**：毫秒级轻量体检（不启动任何进程）——检查 proot 可执行、proot loader、rootfs 是否就位、剩余存储空间，状态行直接显示「· 体检 proot✓ loader✓ rootfs✓ 剩余NGB」。
- **版本号 `LXE-1.0.0` → `LXE-2.0.0`**：引擎指纹随之变化，旧版本探测缓存自动失效并重新探测一次（不用手动清缓存）；`assets/lx/engine-manifest.json` 的 `engineVersion` 同步改为 `2.0.0`。

---

## 附件

- 安装包：`LX-Terminal-3.4.0.apk`（144,717,802 字节，versionCode 31）
- 源码：`LX-Terminal-3.4.0-source.zip`（顶层 `LX-Terminal-3.4.0/`，含 README、LICENSE、THIRD_PARTY_NOTICES.md、CHANGELOG-3.1.0 / 3.2.0 / 3.3.0 / 3.4.0.md 与全部源码与 assets；依据 GPL-3.0 附源码）

| 文件 | SHA-256 |
| --- | --- |
| `LX-Terminal-3.4.0.apk` | `e75e54bd3a2b2c7464490fc2025882c71ee313028ae62dd7f0bbb5abfb5c3283` |
| 签名证书 | `a030fb7f3435e663198325a40882916f39dabca74fca366d972f961c9929e77f` |
