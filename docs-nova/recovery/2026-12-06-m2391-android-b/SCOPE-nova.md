# 范围与授权

本案例只记录一次经设备所有者授权、以保留用户数据为目标的 M2391 Android B 槽恢复。

## 范围内

- 读取 B 槽启动状态、recovery BCB 和 `/data/fonts` 的 fscrypt 状态。
- 在临时 TWRP 环境中备份原有字体目录。
- 将缺少 fscrypt policy 的 `/data/fonts` 原子改名，并按 F2FS checkpoint 规则持久化。
- 恢复已核验的原厂 `recovery_b`，启动 B 槽 Android。
- 以 `sys.boot_completed`、焦点窗口和短时稳定性检查验收。

## 范围外

- 格式化或擦除 `userdata`、`metadata`。
- 恢复旧 `metadata`、keymaster 数据或旧 user data 快照。
- 修改 Android 系统镜像、`super`、其它设备的槽位或用户文件。
- 把 M2391 的 LBA、分区大小、镜像哈希或厂商目录名直接复用于其它机型。

案例不记录设备序列号、账号密码、PIN、内部网络地址或包含个人信息的屏幕截图。仓库只保存脱敏后的方法与证据哈希，不提交厂商镜像、字体内容、整盘备份或其它私有输入。
