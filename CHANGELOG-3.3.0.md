# LX 终端 3.3.0 更新说明（versionCode 30）

包名 `com.qianshui.linx`，minSdk 21 / targetSdk 28，arm64-v8a + armeabi-v7a，签名证书与 3.0.0 / 3.1.0 / 3.2.0 相同（SHA-256 `a030fb7f3435e663198325a40882916f39dabca74fca366d972f961c9929e77f`，DN `CN=LX Terminal, O=Local, C=CN`），**可以直接覆盖安装 2.9.1 / 3.0.0 / 3.1.0 / 3.2.0，数据不丢**。已装 3.2.0（或 3.1.0）的设备打开 App 就会检查到 3.3.0 并弹更新框。

本次仍是「只在原有基础上加 / 修」：旧 Release、旧文档、旧功能一律保留。

---

## 0. 借鉴与来源声明

- 本版**没有引入任何新的第三方代码**。防火墙垫片与扫描器（`linx-guard-lib` / `linx-guard` / `linx-firewall` / `linx-scan-script` / `rm.guard` / `dd.guard` / `chmod.guard` / `find.guard` / `mkfs.guard` / `shell.guard`、`Firewall.java`）全部为本项目原创的 shell / awk / Java 代码，按 GPL-3.0 发布。
- 简洁模式沿用旧版 `linx-pure`（纯终端）的思路，按 3.3.0 的新布局重写（去掉头部、底栏、☰ 手柄，横屏时精简键位排右侧）。
- Termux 终端内核（`com.termux.*`，GPL-3.0）本版**没有修改**；`ExtraKeysView` / `SpecialButtonState` 只按其公开 API 调用。
- 3.1.0 的 DSH Go 架构思路声明、3.2.0 的风筝（Kite）借鉴声明保持不变，详见 `THIRD_PARTY_NOTICES.md`。

---

## 1. 防火墙：防格机、防「一次性删除所有文件夹」、防恶意指令 / 恶意脚本

**可以在容器里输指令开关：**

| 命令 | 作用 |
| --- | --- |
| `linx-firewall status` | 查看防火墙状态（已启用 / 已解除） |
| `linx-firewall off` | 关闭（解锁）防火墙，高危指令放行 |
| `linx-firewall on` | 重新开启防火墙 |
| `linx-guard status` / `lock` | 同上查看 / 重新上锁 |
| `linx-guard unlock I-KNOW-WHAT-IM-DOING` | 解锁（必须带口令，防止误敲 / AI 自己关掉） |
| `linx-guard help` | 帮助 |

**三层拦截，默认全部开启：**

1. **容器内命令垫片**（`/usr/local/bin` 下的 `rm` / `dd` / `chmod` / `chown` / `find` / `sh` / `bash` / `mkfs*` / `mke2fs` / `mkswap` / `wipefs` / `blkdiscard` / `fdisk` / `sfdisk` / `parted` / `shred` / `tune2fs`）：
   - `rm -r` 作用于危险根（`/`、`/*`、`/data`、`/system`、`/sdcard`（含 `/storage/emulated/0`、`/data/media/0` 本身和下一层）、`/etc`、`/usr`、`/bin` 等系统目录、以及 `cd` 进危险目录后的 `rm -rf *` / `.`）→ 红字拦截，返回 126；
   - `rm --no-preserve-root` 一律拦；
   - `dd of=` 指向 `/dev/block/*`（格机 / 刷分区）、`/dev/disk/*`、`/dev/mapper/*`、`/dev/by-name/*`、`/dev/mem`、`/proc/*`、`/sys/*`、`/system/*`、`/data/*`（`/data/local/tmp`、`/data/media/0` 放行）、`/vendor`、`/boot`、`/cache`、`/mnt/*`（`/mnt/sdcard` 放行）→ 拦截；
   - `mkfs*` / `mke2fs` / `mkswap` / `wipefs` / `blkdiscard` / `fdisk` / `sfdisk` / `parted` / `shred` 格式化 / 抹盘 → 一律拦截；
   - `find ... -delete` 或 `-exec rm/chmod/chown/dd/mkfs/shred/mv/truncate` 作用在危险根上 → 拦截；
   - `sh -c "…"` / `bash -c "…"` 内联脚本、以及直接执行的 shell 脚本（`/usr/local/bin/sh`、`/usr/local/bin/bash` 作为垫片，加上 `/etc/linx-bash-env.sh` 的 `BASH_ENV` 钩子覆盖 `#!/bin/bash` 脚本）先交给 `linx-scan-script` 扫描，命中即拦；
   - 普通操作照常放行：`rm -rf /sdcard/Download/test_dir`、`rm -rf ~/.cache`、`dd of=/dev/null`、`dd of=/sdcard/test.img`、`find /sdcard/Download -name '*.tmp' -delete`、`chmod -R 755 /usr/local/bin`、`echo "hello mkfs"` 等都不受影响。
2. **脚本静态扫描器**（`linx-scan-script`，awk 实现）：全局特征（fork 炸弹 `:(){ :|:& };:`、重定向写 `/dev/block|disk|mapper|by-name|mem|kmem`、写 `/system|vendor|product|odm|boot|cache/`、命令位出现格式化 / 抹盘 / 刷机命令）+ 逐段（按 `;`、`|`、`&`、换行、反引号、`$()` 切分，并且去引号 / 反斜杠后再扫一遍以覆盖 `sh -c "…"`）检查。
3. **Java 侧同规则拦截**（`Firewall.java`）：
   - 你在终端里手敲命令、按回车时检查一遍，命中就改发 Ctrl-C 丢弃该行并打印红字拦截原因（不会执行）；
   - AI 助手走 `AiTools.shell()` 的本机命令同样先过 `Firewall.blockReason()`，恶意命令 AI 也执行不了。
   - 解锁状态存在 `rootfs/etc/linx-guard.state`，容器内垫片与 Java 侧共用同一个状态文件，两边一致。

**老用户升级自动生效**：配置指纹升到 `3.3.0`，第一次打开 App 时 `Setup.refresh` 会自动把 ` /usr/local/bin` 下的垫片、`/etc/linx-bash-env.sh`、`00-linx.sh` 里的 `BASH_ENV` 写好，不需要重装 rootfs。

---

## 2. 简洁模式（纯终端）适配新版本 + 更简洁

- 入口不变：在容器里敲 `linx-pure on`（快捷指令里是「进入简洁模式（纯终端）」），退出敲 `linx-pure off`。
- 更简洁：全屏只剩 **终端 + 一行精简键位**；头部栏、底栏（键盘 / 粘贴 / 复制 / Aa / ⟳）、连右下角 ☰ 手柄也一起去掉（退出就敲 `linx-pure off`，Toast 与返回键提示也这么写）。
- 精简键位：竖屏单行 11 键 `ESC / TAB CTRL ALT ← ↑ ↓ → PGUP PGDN`；**横屏自动改成右侧 2 列 5 行竖排**（`ESC TAB / CTRL ALT / ← ↑ / ↓ → / PGUP PGDN`）。
- 适配新版本：简洁模式走 3.3.0 的新布局重建逻辑（横竖屏切换自动重排），液态玻璃 / 终端配色 / 字号、防火墙、状态栏与导航栏设置都继续生效。

---

## 3. 横屏适配（虚拟快捷键右侧竖排 + 底栏仍在底部 + 修“没按也显蓝”）

- **横屏时**：虚拟快捷键默认排到屏幕**右侧竖排**（2 列 × 7 行）：
  `ESC TAB / - (长按 |) CTRL / ALT HOME / ↑ END / ← PGUP / ↓ PGDN / →`；
  底部栏（键盘 / 粘贴 / 复制 / Aa / ⟳）仍然横着排在底部；终端占左侧剩余空间。
- **竖屏**：快捷键仍排在底部，和以前一样。
- **修复“没按却显蓝色”**：3.2.0 的 `styleExtraKeys()` 把 `CTRL / ALT / ESC` 的文字颜色强行设成了强调色（看起来像一直处于按下 / 激活态）；3.3.0 去掉了这段，并且每次重建 / 切换方向重载键位时，把所有特殊按键（CTRL / ALT / ESC 等）的「激活 / 锁定」状态清零，只有真正按下时才高亮。
- **逐键核对过每个键位的作用**（Termux ExtraKeys 键名对照）：

| 键 | 作用 |
| --- | --- |
| `ESC` | 发送 Esc（打断当前命令 / vim 退出插入） |
| `TAB` | 补全 / 切换焦点（发送 Tab） |
| `CTRL` | 组合键修饰（和字母同按 = Ctrl+字母，如 Ctrl+C / Ctrl+D） |
| `ALT` | 组合键修饰（Alt 组合，如 Alt+.） |
| `-`（长按弹出 `|`） | 短按 `-`，长按输入管道符 `|` |
| `/` | 输入 `/` |
| `HOME` / `END` | 行首 / 行尾 |
| `← ↑ ↓ →`（LEFT/UP/DOWN/RIGHT） | 方向键 |
| `PGUP` / `PGDN` | 翻页（less / man / htop 翻页） |

---

## 4. 首次启动解压（rootfs / proot）兼容优化：vivo / iQOO / 一加 / Android 11 类机型

3.3.0 重写了 `TarGz.java` 的解包与 `Setup.java` 的安装流程：

- **TarGz 重写**：
  - 真正解析 PAX 扩展头（`x` 头里的 `path` / `linkpath`，长路径不再丢名），跳过 PAX 全局头（`g`）；
  - 符号链接：先删掉目标再 `Os.symlink`，并用 `Os.lstat` 校验是否真的是链接，失败自动回退 `/system/bin/ln -sf`（部分国产 ROM 上 Java `Os.symlink` 返回 0 但没建成），再失败才报错；
  - 硬链接：`Os.link` 失败自动退化为「复制文件」，复制也失败抛错（不再静默丢文件）；
  - `chmod`：`Os.chmod` 失败回退 `setExecutable / setReadable / setWritable`；
  - `readFully` 读满才算成功，半截数据直接报错（防坏包续解析出错乱）；
  - 目录 / 文件冲突时递归清理后重建；按 `name` 以 `/` 结尾当成目录（兼容部分打包工具）；
  - 防目录穿越改用规范路径前缀判断；
  - 统计解出的文件 / 目录 / 链接数量。
- **Setup 安装流程**：
  - 解压前检查剩余空间（rootfs 约 240MB、ubuntu 约 120MB、proot 约 32MB；不够直接给出中文原因，不让它装到一半才崩）；
  - 解压前可选清理残留（重试 / 清除残留并重装时先删旧目录再解）；
  - 失败自动清残留并**重试最多 3 次**（间隔 400ms，进度文字显示「解压失败，正在重试（第 n / 3 次）…」）；
  - 解压完做**完整性校验**：rootfs 必须有 `bin/sh`、`etc`、`usr`、`bin`；proot 必须有 `usr/bin/proot`；不通过抛中文错误；
  - 最终失败界面：隐藏进度条，红字显示原因 + 提示（vivo / iQOO / 一加 建议关闭应用压缩 / 后台冻结并保证剩余空间 ≥ 1GB），并给两个按钮「↻ 重试」「清除残留并重装」；
  - 安装线程名 `linx-install`，防止重入。

---

## 5. 横屏单 AI 分屏：左半 = AI 正在执行 / 执行过的指令，右半 = 对话框

- 横屏时打开（或旋到横屏）AI 对话页：**右半屏是对话框，左半屏是终端**——AI 正在执行的步骤（状态文字）与执行过的指令都实时显示在左半边终端里（沿用 3.2.0 的「AI 执行的指令同步到终端」），不用再点任何按钮；横屏下「查看执行的指令」按钮自动隐藏（终端就在旁边）。
- 竖屏时保持 3.2.0 原样（整屏对话 + 「查看执行的指令」切到背后终端）。
- **背景不拆**：左半终端 + 右半对话框底下是**同一整张背景**（静态图 / 动态壁纸 / 视频背景都照常按竖屏样式整张铺着），只是右半对话框用半透明遮罩，分屏不会把背景切成两块、也不会单独再生成一份。

---

## 6. 模型能力自适应（没有的 API 能力不强用）

- 「🌐 联网搜索」：只有配置了搜索服务商 + Key 才显示，否则隐藏并强制关闭；
- 「✦ 深度思考」：按当前服务商 + 模型判断（`AiStore.supportsThinking`），不支持就隐藏并强制关闭，不会给不支持的模型硬带思考参数；
- 图片（视觉）：`AiStore.supportsVision` 不支持的模型不启用读图路径，副标题里也会标注「支持图片 / 不支持图片」。
- 结论：模型支持的能力就沿用，没有的能力就不沿用、也不在界面上给开关。

---

## 7. 更新弹窗逻辑（每次打开都检查）

- **每次点开 App 都检查 GitHub 最新 Release**（去掉了 3.1.0 的 24 小时冷却）；有新版才弹更新框，没有新版**静默**，不弹“已是最新版本”。
- **点右上角 ✕（或点遮罩）关闭**：不写任何忽略记录，把 App 划掉下次再打开还会弹。
- **点最底部「忽略此版本」**：写入永久忽略标记，**以后打开永远不再弹更新框，哪怕出了新版本**（想恢复：系统设置 → 应用 → LX 终端 → 清除数据，或等作者后续提供入口）。

---

## 8. 双开 AI（强制横屏，左右各一个完整对话）

- 入口：AI 页「我的对话」右侧的「⇄ 双开AI」按钮。
- 点后**强制横屏**（`SCREEN_ORIENTATION_SENSOR_LANDSCAPE`），屏幕左右两半各一个**完整对话页**：
  - 每一半都有：顶栏（`‹` 换对话 / 标题 / `⇄` 换对话 / `＋` 新建 / 「查看执行的指令」）、消息流、`🌐 联网搜索` / `✦ 深度思考` 开关、`＋` 附件、输入框、`↑` 发送；
  - 每一半的「查看执行的指令」在**自己的面板里**切换显示：按顺序列出该对话执行过的每条指令（名称 / 参数 / 结果），AI 正在执行时顶部显示状态、每 1.5 秒刷新并持续追加，点「返回」回到该面板的对话；
  - 两个面板用**不同的对话**（选到同一个会被拒绝并提示），各自独立记忆；
  - `AiAgent` 的运行态从「全局单个对话」改成「按对话 ID 的集合」，**两个对话可以同时各自与 AI 对话、同时各自执行指令**，互不阻塞；
  - 顶部居中「✕ 退出双开」：恢复自由旋转 / 竖屏，回到终端。
- **和横屏单 AI 区分**：单 AI = 左半终端（指令直接在那里）+ 右半对话；双开 = 左右都是对话框，背后整列终端隐藏。
- 背景：双开时整列内容隐藏但背景（静态图 / 动态壁纸 / 视频）仍是同一整张，双开面板用半透明遮罩，不会变成两个背景。

---

## 9. 附件与校验值

- 安装包：`LX-Terminal-3.3.0.apk`（144,713,706 字节，versionCode 30）
- 源码：`LX-Terminal-3.3.0-source.zip`（254 个文件，顶层 `LX-Terminal-3.3.0/`，含 README、LICENSE、THIRD_PARTY_NOTICES.md、CHANGELOG-3.1.0 / 3.2.0 / 3.3.0.md 与全部源码与 assets；依据 GPL-3.0 附源码）

| 文件 | SHA-256 |
| --- | --- |
| `LX-Terminal-3.3.0.apk` | `39b1dcb5a4bbd745550d6616adf92d33881ffd5bf9c5fb5850f44862c2c1b5fa` |
| 签名证书 | `a030fb7f3435e663198325a40882916f39dabca74fca366d972f961c9929e77f` |
