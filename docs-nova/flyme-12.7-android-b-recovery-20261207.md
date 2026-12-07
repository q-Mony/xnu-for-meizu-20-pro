# 魅族 20 Pro Flyme 12.7 B 槽保数据恢复记录

2026 年 12 月 7 日，魅族 20 Pro（M2391）在 B 槽恢复 Flyme 12.7.0.0。ADB 报告 `_b`、`sys.boot_completed=1`、`init.svc.bootanim=stopped`，同一次启动中的 `system_server` 连续稳定 25 秒以上。用户确认进入系统，随后验收得到 `RUNNING_UNLOCKED`，并能列出已有的 `DCIM` 和 `Download` 目录。

## 故障与验证

B 槽的七个逻辑分区与当时安装的 `vbmeta_b` 和 `vbmeta_system_b` 签名摘要均不一致。用官方版本 `20261029043413` 的签名描述符重新计算后，`odm_b`、`product_b`、`system_b`、`system_dlkm_b`、`system_ext_b`、`vendor_b` 和 `vendor_dlkm_b` 的根摘要及盘上哈希树全部通过。系统分区与启动链混用了不同版本。禁用 Flyme Mod 后故障仍然出现，最后一次普通启动的停点未从 ramoops 中恢复。

官方下载包长度为 6,811,558,336 字节。完整 `payload.bin` 的 SHA-256 为 `2f2b3c032e946ffceaacfe1d568be5c39049356cb862d4b0ba184c5cc677fd95`，与包内 `FILE_HASH` 一致。镜像逐项通过 payload 操作摘要与 AVB 签名链核验。[魅族官方下载包](https://download.meizu.com/Firmware/Flyme/meizu20_Pro/12.7.0.0/cn/20261029043413/1def9454/update.zip)

## 实机恢复步骤

1. 在同一台设备确认 B 槽和已解锁的 bootloader，保存启动分区的完整回退镜像，核对当前分区与回退镜像的长度和摘要。确认 `misc` 的前 2,048 字节为空。
2. 根据实机 `super` 的逻辑分区表和 AVB 哈希树确定配套版本。用该版本的官方启动镜像恢复下表七个 B 槽分区。实机的 `dtbo_b`、`vbmeta_b`、`vbmeta_system_b` 比 OTA 镜像大，本次用零补齐分区尾部后写入，并对完整分区做双读校验。
3. 首轮在 `boot_b` 写入后的读回阶段中断。重新连接 TWRP 后，先以摘要确认 `boot_b` 已匹配，其余分区仍处于预期的写前状态，再补齐六项并对七项全部双读。
4. 完整核对 `misc` 前后一致，确认当前槽仍为 B，执行一次正常启动，再检查启动完成、用户解锁及已有数据目录。

| B 槽目标 | OTA 内镜像 SHA-256 |
| --- | --- |
| `boot_b` | `c2f50f4bbfa30b1061d2eb8fe2d9683ca3b183327715b79ac2bdfd5dcb826ab3` |
| `vendor_boot_b` | `0d29cbb450fef4f0ae8f89d0e38453e012899a166c7d97df94734464dbc4461f` |
| `dtbo_b` | `94007435d63f1772e4461148876728a20d9a5026afad92ebdc9be9a97759d127` |
| `init_boot_b` | `feddee6574eafe34265b0fa1a0772e74f8548264f7bbe2ee0d02aea3c570f15a` |
| `vbmeta_system_b` | `36508af061a4e6dcb955fe8fd37b836d5578b16b7e37318ba3658e951410ac36` |
| `vbmeta_b` | `f82467dac570419d66a4425d111e88961131ce02eefb3a524c236ecd9a36e05f` |
| `recovery_b` | `2667b1670b1367e3b37b1b193718cef1dd8539ce77ac0e6e923f6b494db5f493` |

这次恢复保留了 `super`、`userdata`、`metadata` 和 A 槽。B 槽使用官方 `boot` 和 `init_boot`，KernelSU 的恢复及 iOS 分区空间回收是独立操作。

## 复核启动结果

连接当前手机的正常 Android ADB 后，在主机运行以下只读命令。多台设备连接时，用当前设备序列号通过 `adb -s` 选中目标。

```sh
adb shell getprop ro.boot.slot_suffix
adb shell getprop sys.boot_completed
adb shell getprop init.svc.bootanim
adb shell am get-started-user-state 0
adb shell ls -d /sdcard/DCIM /sdcard/Download
```

本次的预期输出依次为 `_b`、`1`、`stopped`、`RUNNING_UNLOCKED` 和两个数据目录。完整镜像、写前备份及原始日志保存在私有工作区。
