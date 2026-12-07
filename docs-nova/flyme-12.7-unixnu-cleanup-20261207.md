# 魅族 20 Pro UniXNU 入口清理与空间验收

## UniXNU 入口清理与存储验收

实机主、备 GPT 的头部和分区表均通过 CRC 校验，两份分区表一致。`unixnu` 条目已移除，`userdata` 保留原起点和 GUID，容量为 241,910,251,520 字节，约 225.3 GiB。与切分时的 173,190,774,784 字节相比，Android 已收回 64 GiB。正常 Android 中挂载的 F2FS 容量约 225.3 GiB。

保留 A 槽写前镜像后，使用与现有 `vbmeta_a` 配套的 Flyme 12.7 官方镜像恢复 `boot_a`、`init_boot_a` 与 `recovery_a`。三项均通过完整双读。`vendor_boot_a`、`dtbo_a`、`vbmeta_a` 和 `vbmeta_system_a` 已与同版配套镜像匹配。A 槽随后独立启动至 Flyme 12.7 锁屏，ADB 确认 `_a`、`sys.boot_completed=1` 和 `init.svc.bootanim=stopped`。返回 fastboot 后，bootloader 报告 `slot-successful:a=yes`。测试结束后切回 B 槽，确认 `_b`、`sys.boot_completed=1` 和 `RUNNING_UNLOCKED`。A 槽验收覆盖启动与锁屏。

恢复后复核了 B 槽七份启动镜像及主、备 GPT。手机从 B 槽重新启动，ADB 报告 `sys.boot_completed=1`、`init.svc.bootanim=stopped`。本次重启后的个人文件验收以机主解锁后能访问原有内容为准。
