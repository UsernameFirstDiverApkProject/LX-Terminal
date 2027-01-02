# Lx T-Maducers 4.2.3（versionCode 53）

发布日期：2027-01-02

## 修复
- 修复 Termux 原生模式启动时长期停在 92%「正在启动 Termux 原生 进程…」、18 秒后以退出码 -3 报启动超时且终端无输出的问题：
  - 路径映射桥库改为在环境变量就绪后惰性初始化，不再因为构造函数执行过早而全程失效；
  - 修复 FORTIFY 编译优化下 `__open_2` / `__openat_2` 包装函数调用自身导致的无限递归挂起，改为直接完成路径映射并调用真实系统函数；
  - 修正交互式 bash 参数顺序（`--rcfile` 放在 `-i` 之前），补齐子进程控制终端（`TIOCSCTTY`），`HOME` / `PREFIX` / `PATH` 与 `.bashrc` 统一使用真实前缀路径，提示符用户显示为 `lx`。
- 升级后自动重写 Termux 配置（`CONFIG_VERSION` 更新为 4.2.3），旧版本遗留的失效配置无需重新解压即可修复。
- 启动失败弹层只保留真正的启动失败日志与启动诊断（子进程、控制终端、切目录、exec 等阶段），不再混入 AI 工具等无关失败记录。

## 保留与兼容
- 连续 5 次启动未成功自动降级链路保持不变：**Termux 原生 → 全兼容模式（Alpine 3.20）→ 进阶模式（Ubuntu 22.04）→ Linux 模式**；退出应用重新进入、点击重新启动均计入，成功启动清零，手动切换重置目标环境计数。
- 每种模式的启动失败日志继续独立记录与展示。
- `versionCode 53` / `versionName 4.2.3`；包名 `com.qianshui.linx` 与签名证书保持不变，可直接覆盖安装 4.2.2 及更早正式版，不丢失设置、对话与文件。
- 最低 Android 5.0（API 21）；Termux 原生模式需 Android 7.0（API 24）及以上。

## 名称
- 应用显示名称更新为 **Lx T-Maducers**（T·M·A·D·U·C·E·R·S：Terminal 终端 · Mobile 移动端 · AI Assistant AI 助手 · Device & Diagnostics 设备与自检 · UI & User Experience 界面与交互 · Client/Console/Command 客户端/控制台/命令 · Engine/Environment 多环境引擎 · Remote & Root 远程与 Root · Security/Scan/System 安全/扫描/系统）。
