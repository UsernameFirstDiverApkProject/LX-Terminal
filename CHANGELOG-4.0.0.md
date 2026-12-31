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

