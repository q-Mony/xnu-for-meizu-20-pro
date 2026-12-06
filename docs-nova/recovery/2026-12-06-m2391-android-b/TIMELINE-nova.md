# 时间线

| 时间（Asia/Shanghai） | 事件 | 结果 |
| --- | --- | --- |
| 2026-12-06 19:20–19:22 | 从 A 槽维护环境回收 B 槽启动分区、`misc`、`metadata` 与 `logfs` | 得到可重复读取的启动基线；BCB 再次重建出 `/data/fonts` 策略失败 |
| 2026-12-06 19:26 | 临时安装已核验 TWRP 到 `recovery_b` | TWRP 成功识别 B 槽并自动解密 `/data` |
| 2026-12-06 19:28–19:31 | 读取 `/data/fonts` 的 fscrypt policy | `/data/fonts` 为 `No policy set`，同批 `/data/app`、`/data/system` 均有策略 |
| 2026-12-06 19:31–19:33 | 第一次改名并重启 TWRP | 改名消失；F2FS 以 `checkpoint=disable:0` 挂载，写入未被 checkpoint 保存 |
| 2026-12-06 19:33 | 普通持久化探针 | 探针重启后消失，确认问题不是 `/data/fonts` 的 rename 语义 |
| 2026-12-06 19:34 | 重新挂载 `checkpoint=enable` 后重做探针 | 探针跨重启保留，确认写入链可用 |
| 2026-12-06 19:35 | 重新挂载 checkpoint 后原子改名 `/data/fonts` | 字体文件和 inode 身份保留，`/data/fonts` 路径消失 |
| 2026-12-06 19:36 | 重启 TWRP 复核 | 备份目录与字体哈希仍存在 |
| 2026-12-06 19:38 | 清除临时探针并恢复原厂 `recovery_b` | 槽位保持 B，原厂 recovery 哈希与基线一致 |
| 2026-12-06 19:39–19:40 | 启动 B 槽 Android | 重新出现 Android ADB，`sys.boot_completed=1` |
| 2026-12-06 19:40 | 验收桌面与设置 | Launcher 获得焦点；Android 重建 `/data/fonts` |
| 2026-12-06 19:42 | 30 秒稳定性复核 | `boot_id` 与 `system_server` PID 未变化，存储设置页可打开 |

详细证据映射见 [恢复报告](REPORT-nova.md)。
