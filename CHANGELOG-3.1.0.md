# LX 终端 3.1.0 更新说明（versionCode 28）

包名 `com.qianshui.linx`，minSdk 21 / targetSdk 28，arm64-v8a + armeabi-v7a，签名证书与 3.0.0 相同（SHA-256 `a030fb7f3435e663198325a40882916f39dabca74fca366d972f961c9929e77f`，DN `CN=LX Terminal, O=Local, C=CN`），**可以直接覆盖安装 3.0.0 / 2.9.1，数据不丢**。

本次是「往里加新内容」：3.0.0 的 Release 与 main 分支旧内容**一律未动**；3.1.0 以新 Release（tag `v3.1.0`）+ 新源码包形式发布。

---

## 0. 设计借鉴声明（重要）

- LX 3.1.0 新增的自研 Linux 运行引擎 **LXE**，其**架构思路**参考了开源项目 **DSH Go**（<https://github.com/ccch1mneyyy/dsh-Go>，许可证 AGPL-3.0）：
  - 多档启动策略 + 启动自检（探测可用参数组合并缓存结果）；
  - 连续失败自动进入「安全模式」（下次优先保守参数）；
  - 运行资产清单（manifest，含字节数与 SHA-256）校验；
  - 本地插件包导入与挂载（插件清单 + 可执行目录 + 环境钩子）。
- **LXE 的全部代码（`engine/Engine.java`、`engine/EngineManifest.java`、`engine/PluginManager.java` 以及全部 UI 接入）均为本项目独立原创的 Java 代码，没有复制、改写或翻译 DSH Go 的任何源代码 / 脚本 / 资源文件。**
- 按 AGPL-3.0 的传染性规则，只借鉴不受版权保护的思想 / 架构 / 流程不构成衍生作品，因此 LX 终端**继续保持 GPL-3.0 发布，不更换 AGPL**。
- 本说明与 README、THIRD_PARTY_NOTICES.md 均已写明借鉴来源并致谢。

---

## 1. 自研 Linux 引擎 LXE（全新）

### 入口（AI 界面最底部）

- AI 首页最底部新增「**Linux 引擎**」卡片：
  - 「**启用Linux引擎**」开关：**开** → 终端会话用 LXE 引擎启动；**关** → 回到原来的 proot 启动方式（旧引擎保留并已优化）。
  - 开关打开后，下方依次出现：
    - 「**重启引擎**」：清空自检缓存、结束当前会话并按当前引擎配置重新启动；
    - 「**导入插件**」：选择 `.tgz` / `.zip` 插件包 → 预览确认 → 安装到 `/opt/lx-plugins/<id>/`（点「重启引擎」生效）；已安装插件可删除；
    - 一行引擎状态（未自检 / 自检未通过将回退 / 通过 + 策略 + 耗时 / 安全模式）。
- 真 root 的「Linux（chroot）」模式不受影响，照旧走 su + chroot。

### LXE 做了什么

1. **三档启动策略 + 启动自检**
   - `S1 标准`：完整绑定（/dev /proc /sys /system /vendor /apex /product /system_ext /odm /data /sdcard 等）+ `--link2symlink` + `--sysvipc`；
   - `S2 兼容`：去掉 `--link2symlink`，并设置 `PROOT_NO_SECCOMP=1`；
   - `S3 安全`：只保留基础绑定、无 `--sysvipc`、`PROOT_NO_SECCOMP=1` + `PROOT_IGNORE_MISSING_BINDINGS=1`。
   - 首次启用（或设备 / rootfs / 版本变化后）自动逐档探测，选中第一个能跑通 `/bin/sh -c "echo LXOK"` 的策略并缓存；探测失败自动回退旧引擎。
2. **安全模式**：8 秒内异常退出计数，连续 2 次失败 → 置「安全模式」，下次探测优先 S3；正常退出或跑满 15 秒自动解除。
3. **引擎清单校验**：`assets/lx/engine-manifest.json` 记录 proot / rootfs 等资产的字节数与 SHA-256，启动前先校验 proot 包是否完整（`EngineManifest.verifyProot`）。
4. **每次启动同步**：把设备当前 DNS 写入 `/etc/resolv.conf`（原子写）、补 `/etc/hosts`，并给 guest 注入 `TERM / LANG / TZ / PATH / LINX_ENGINE` 等环境变量（`TZ` 取自设备时区）。
5. **root 自动加码**：设备有可用 root 时用 `su -c` 启动；su 探测结果缓存（只缓存成功），不再每次会话都等超时。

### 插件规范 v1（原创）

插件包是 `.tgz` / `.zip`，解压后须包含 `lx-plugin.json`（也可以放在 `package/` 或单层子目录里）：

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
- 运行时挂载：宿主 `files/engine/plugins/` 绑定到 guest 的 `/opt/lx-plugins`，并生成 `/etc/profile.d/90-lx-plugins.sh`（导出 `LX_PLUGINS_DIR`、拼 PATH、source 插件钩子）。
- 安全限制：压缩包 ≤ 16MB、解压 ≤ 64MB、文件数 ≤ 400；拒绝 `..`、绝对路径与符号链接；同名 `id` 不允许覆盖（需先删除）。
- Release 附带可试用的示例插件 **`lx-plugin-demo-1.0.0.tgz`**：导入并「重启引擎」后在终端输入 `lx-hello` 即可验证（源码包根目录也有一份）。

### 旧引擎（原来的 proot 方式）顺手优化

- `Setup.refresh()` 增加配置戳（`etc/linx-cfg.stamp`，含版本 / ABI / 架构）：配置没变就不再每次打开会话都重写全套脚本；
- `su` 可用性探测结果缓存（只缓存成功），避免每次会话都等最多 2.5 秒；
- 删除 `writeCommon` 里重复写入的 sudo/su 包装段（内容不变，只去掉重复）；
- 旧引擎启动前同样刷新 `/etc/resolv.conf` 与 `/etc/hosts`。

### 体积说明

按「兼容性和功能优先」原则，本轮**没有砍任何功能或资源**做体积精简；只去掉了重复写入。APK 与 3.0.0 基本持平（3.0.0：144,647,683 字节 → 3.1.0：144,676,431 字节，+28,748 字节）。

---

## 2. GitHub 自动更新检测（全新）

- 每次启动后在后台请求 `https://api.github.com/repos/UsernameFirstDiverApkProject/LX-Terminal/releases/latest`，24 小时内不重复请求；tag 只认 `vX.Y.Z` 正式版，比当前版本新才提示；用户点「忽略此版本」后该版本不再提醒。
- 更新弹窗就是 **LX 自己的底部弹层**（`Ui.sheet` + LX 的按钮样式），**跟随 App 里的液态玻璃开关**：
  - 开启了「液态玻璃」风格 → 弹窗自动是液态玻璃样式；
  - 没开启 → 自动是默认深色风格。
  - 与 Kite（风筝）的 `GlassDialog` 是两套 UI 体系，因此这边按 LX 的 `Ui.isGlass() / Ui.glassShape() / Ui.pill()` 统一管理，不混用。
- 弹窗内容：当前版本 → 最新版本、Release 说明里的更新条目（最多 12 条）、安装包大小、「忽略此版本 / 立即更新」。
- 点「立即更新」：HTTPS 从 GitHub 下载 APK 到缓存 → 校验 **SHA-256**（本 Release 说明里的 `LX-Terminal-3.1.0.apk SHA-256：…` 行）→ 校验**签名证书**必须与当前安装包一致 → 拉起系统安装器；Android 8.0+ 未授权「安装未知应用」时先去授权，返回后自动继续。
- 只允许 `https://` 且域名属于 `github.com` / `*.github.com` / `*.githubusercontent.com`；接口响应 ≤ 1MB；装上新版后自动清理残留更新包。
- 相关类：`UpdateChecker.java`、`UpdateApkProvider.java`（`content://com.qianshui.linx.updates/update.apk`，不导出、只读、仅 URI 临时授权）。

---

## 3. AI 助手修复（针对旧版 401「api key is invalid」）

3.0.0 中如果 API Key 粘贴时带进了空格、换行、零宽字符或中文输入法打出的全角字符，接口会返回 `HTTP 401 / Authentication Fails, Your api key: ****xxxx is invalid`，界面只显示一大串原始 JSON。3.1.0 修复：

- **Key 清洗**（`AiStore.cleanKey`）：保存 / 读取 / 发送前统一去掉首尾空白、换行、零宽字符、中英文引号、误带的 `Bearer ` 前缀，并把全角 ASCII 转半角；保存后输入框回显清洗后的 Key。
- **防打码 Key 误保存**（`AiStore.looksMasked`）：Key 里含 `*`、`…`、`•` 等明显打码字符时，提示「请粘贴完整 Key」并拒绝保存。
- **「测试连接」按钮**（在「保存」右侧）：不用先保存，直接用输入框里的服务商 / Base URL / Key 发一次最轻量的 `GET /models` 鉴权请求，状态栏直接显示「连接成功，API Key 有效（返回 N 个模型）」/「API Key 无效或没有权限（HTTP 401）：…」/「连接失败：…」。
- **401 / 403 / 余额不足的可读中文提示**（`AiAgent.authHint`）：原始报错保留，后面追加一行「API Key 无效或已过期。请回 AI 首页 →「API 设置」重新粘贴完整的 Key……点「保存」后再点这条消息下方的「重试」」等。
- **失败消息下方「↻ 重试这条」按钮**：改好 Key 或网络恢复后一键重发上一条用户消息，不用重新打字或重传附件。

---

## 4. 文件与校验值

- 安装包：`LX-Terminal-3.1.0.apk`（144,676,431 字节）
  - `LX-Terminal-3.1.0.apk SHA-256：59b3c00165995b582e3d6f9128181c9713ee46c9be14d8ef618d4826fc0f8803`
  - 签名证书 SHA-256：`a030fb7f3435e663198325a40882916f39dabca74fca366d972f961c9929e77f`
- 源码：`LX-Terminal-3.1.0-source.zip`（顶层目录 `LX-Terminal-3.1.0/`，含 README、LICENSE、THIRD_PARTY_NOTICES.md、本说明、示例插件）
- 示例插件：`lx-plugin-demo-1.0.0.tgz`（646 字节，id `demo.hello`）

---

## 5. 升级提示

- 3.0.0 / 2.9.1 用户：**同包名同签名，直接覆盖安装即可**，数据（AI 配置、对话、rootfs、引擎设置）全部保留。
- 装好后打开 AI 首页最底部即可看到「启用Linux引擎」开关；首次打开会自动做一次启动参数自检（几秒钟）。
- 旧版 AI 的 401 问题：进 AI 首页 → API 设置 → 粘贴完整 Key → 点「测试连接」确认 →「保存」→ 回对话点「↻ 重试这条」。