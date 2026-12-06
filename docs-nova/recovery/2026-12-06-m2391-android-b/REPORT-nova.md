# M2391 Android B 槽保数据恢复报告

> 日期：2026-12-06
>
> 范围：[用户自有设备、B 槽、禁止清数据](SCOPE-nova.md)
>
> 时间线：[从证据采集到桌面验收](TIMELINE-nova.md)
>
> 最终状态：Android B 槽正常启动，`sys.boot_completed=1`，原用户数据与字体内容均保留。

## 概述

Android B 槽反复进入 recovery，BCB 每次都重建出：

```text
command=boot-recovery
recovery=recovery
--prompt_and_wipe_data
--reason=set_policy_failed:/data/fonts
```

解密后的 `/data/fonts` 没有 fscrypt policy，而 `/data/app`、`/data/system` 和 `/data/local` 使用同一有效策略。旧目录中已有字体文件，Android init 无法给它安装 `encryption=Require` 策略，于是请求 recovery。

第一次 rename 在 TWRP 当前会话里成功，但重启后被 F2FS 丢弃。TWRP fstab 以 `checkpoint=disable:0` 挂载 `/data`；该模式下，卸载会丢弃本次挂载后的写入。把同一挂载重新设置为 `checkpoint=enable` 后，普通持久化探针和 `/data/fonts` rename 均通过重启验证。

恢复时先备份并核对字体内容，再将 `/data/fonts` 原子改名为唯一备份路径。随后恢复已核验的原厂 `recovery_b`，让 Android 自行创建带正确 policy 的新 `/data/fonts`。B 槽成功完成开机，Launcher 与设置页面可用。

本流程没有格式化或擦除 `userdata`、`metadata`，没有恢复旧密钥材料，也没有删除字体目录。

## Evidence、Finding 与 Path

### Evidence

以下路径属于本机证据工作区，不随公开仓库发布；哈希用于把仓库结论绑定到当时的原始文件。

| ID | 观察 | 来源类型 | 证据身份 |
| --- | --- | --- | --- |
| E-001 | BCB 再次写出 `set_policy_failed:/data/fonts`；两份 `logfs` 读取一致 | BCB、FAT12 logfs | `logfs` SHA-256 `a2b23e99b0643659cc67644f763bac21e07864d6a7e6aab99867512158c6961b` |
| E-002 | `/data/fonts`、`/data/fonts/files` 返回 `No policy set`；`/data/app`、`/data/system`、`/data/local` 返回 `453889c6402f37b4cd9a7693864efca9` | TWRP `fscryptpolicyget` | 输出 SHA-256 `60f40b7d01b0f0a51cea580daf4ae49ed248be6152f97d3d85e909263ffac451` |
| E-003 | 第一次 rename 在当前会话可见，但 TWRP 重启后恢复原路径 | 前后状态记录 | 重启后记录 SHA-256 `23e9092ceced327731642be311bdc5c873379e53b23bc5eb604e6f767f0dcdd8` |
| E-004 | 普通探针在 `checkpoint=disable:0` 挂载后重启消失 | 持久化负控 | 重启后记录 SHA-256 `c7cb45f1421c51584523eb023b0f673ba47aaf15e7933f248229c26cd8f44478` |
| E-005 | 普通探针在 `checkpoint=enable` 后跨重启保留 | 持久化正控 | 重启后记录 SHA-256 `fcccecad407e98a49a91e7ef621c438071b96d205a7d8d331a3da73e8506bd74` |
| E-006 | rename 跨重启保留，字体内容哈希不变 | 文件与目录状态 | 重启后记录 SHA-256 `4321c1f0e10755390543e7abcc3bc5cb1ba2de0f41aa5821fa570b598cab0bf9`；字体 SHA-256 `f06ab19cd58f6c42ee7e367205e54dd7931c1344b641b977a415a279cf11319f` |
| E-007 | 原厂 `recovery_b` 写回后 B 槽正常完成 Android 启动 | 启动与分区回执 | stock recovery SHA-256 `e6d170e2976bddbbb68a63a97a26504af2e83656e2c2260aa77f1ce948e6e979`；状态记录 SHA-256 `0e082e8f651968f3726a83f9607dad599eaa6a57fa1dc32d86a3874f87af7de0` |
| E-008 | 30 秒内 `boot_id` 和 `system_server` PID 不变，存储设置页可打开 | 运行验收 | 稳定性记录 SHA-256 `ad8ff5dca3dcdb1d821830fe2ba74897846e9fa6be229827dfd1c83c27b07d71` |

### Findings

| ID | 结论 | 证据 | 状态 |
| --- | --- | --- | --- |
| F-001 | 阻塞点不是普通文件损坏，而是已有内容的 `/data/fonts` 没有 Android 所需的 fscrypt policy。 | E-001、E-002 | 已验证 |
| F-002 | 只清除 BCB 或反复重刷相同的 B 启动分区不能修复，因为失败会在下一次正常 init 时重建。 | E-001 | 已验证 |
| F-003 | TWRP 的 `checkpoint=disable:0` 会让本次挂载中的目录修改在卸载后消失；在 TWRP 内看到 rename 成功，不能证明它已持久化。 | E-003、E-004 | 已验证 |
| F-004 | `mount -o remount,checkpoint=enable /data` 后执行 rename、`sync` 和 `umount`，可把目录修改提交到 F2FS checkpoint。 | E-004、E-005、E-006 | 已验证 |
| F-005 | 把旧目录改名移出原路径并让 Android 重建后，B 槽可完成开机；新目录由 Android 以正确 policy 创建。 | E-006、E-007、E-008 | 已验证 |

本案例没有捕获 Android init 内部的原始 errno。`F-001` 的已验证部分是策略状态与恢复结果：旧路径没有 policy，移开旧目录并让 Android 从空路径重建后启动成功。具体 ioctl 返回值仍是未知项，因此不能把该流程扩展成“任何 `set_policy_failed` 都只需 rename”。

### Path

以下路径是本案例的恢复路径，不是适用于其它机型的无条件脚本：

```mermaid
flowchart TD
  A[Android B enters recovery] --> B[保存并解码 BCB]
  B --> C[读取 logfs 与启动分区基线]
  C --> D[TWRP 解密并检查 /data/fonts]
  D --> E{policy 缺失且目录有内容}
  E -->|是| F[先备份字体内容]
  F --> G[remount,checkpoint=enable /data]
  G --> H[原子改名 fonts]
  H --> I[sync 并卸载 /data]
  I --> J[重启 TWRP 验证改名持久]
  J --> K[恢复已核验的原厂 recovery_b]
  K --> L[启动 Android B]
  L --> M[sys.boot_completed=1 且桌面可操作]
```

每一步对应的 Evidence：

| Path 步骤 | 证据 |
| --- | --- |
| BCB 与 logfs 确认失败路径 | E-001 |
| TWRP 确认 policy 缺失 | E-002 |
| 负控排除 rename 语义与 I/O 写入故障 | E-003、E-004 |
| 正控确认 checkpoint 持久化方法 | E-005 |
| rename 与字体内容跨重启核验 | E-006 |
| 原厂 recovery 恢复和 Android 开机 | E-007、E-008 |

## 前置条件

仅当以下条件全部满足时采用本流程：

1. 设备是机主授权的研究设备，Bootloader 已解锁。
2. fastboot 报告当前槽为 `b`，且设备身份与基线一致。
3. B 槽 `boot_b`、`init_boot_b`、`vendor_boot_b`、`vbmeta_b` 已按对应运行建立双读基线。
4. `recovery_b` 的当前字节和准备 restore 的原厂镜像均已验证；原厂镜像必须有可复核 SHA-256。
5. 已取得临时 TWRP 的版本与 SHA-256，且只写入 `recovery_b`。
6. 已保存当前 `misc`、`metadata` 和 `logfs` 双读副本。
7. 已把 `/data/fonts` 内容从解密后的 `/data` 复制到独立存储并核对哈希。
8. 有独立的 fastboot 回退路径，且明确禁止 `fastboot -w`、`fastboot erase`、格式化 `userdata` 或恢复旧 `metadata`。

任何一项不满足都应停止恢复并补充证据。

### 验证过的工具身份

仓库不提交镜像，只登记本案例中使用并核验过的对象身份：

| 对象 | 版本或角色 | SHA-256 |
| --- | --- | --- |
| 临时 TWRP | `3.7.1_12-m2391`，只写 `recovery_b` | `b7b13082e494d5371ac8edb558322f1ec696f2bcb77948d5a2b391f8623c6725` |
| 原厂 recovery | 检查完成后恢复 `recovery_b` | `e6d170e2976bddbbb68a63a97a26504af2e83656e2c2260aa77f1ce948e6e979` |

## 可复现步骤

以下命令只展示控制流。所有镜像、分区大小、路径和槽位必须按当前设备重新核验。

### 1. 保存启动基线

在主机关闭无关的 Android 设备，只保留目标设备。验证目标身份、槽位和 fastboot 状态后，保存分区、BCB 与日志。

```bash
SERIAL="${SERIAL:?set the verified target serial}"

fastboot devices -l
fastboot -s "$SERIAL" getvar current-slot
fastboot -s "$SERIAL" getvar unlocked
fastboot -s "$SERIAL" getvar is-userspace

# 以项目现有的只读基线脚本保存 boot、init_boot、vendor_boot、
# recovery、vbmeta、misc、metadata 和 logfs 的双读副本。
```

验收要求：

- `current-slot: b`
- `unlocked: yes`
- `is-userspace: no`
- 两次读回哈希一致
- BCB 的 `recovery` 字段包含 `set_policy_failed:/data/fonts`

### 2. 用已验证 TWRP 检查解密后的 Data

只在临时检查阶段写 `recovery_b`。写入前验证 TWRP 文件长度和 SHA-256；写入后读回；结束检查前必须恢复原厂 `recovery_b`。

```bash
fastboot -s "$SERIAL" flash recovery_b "$VERIFIED_TWRP"
fastboot -s "$SERIAL" set_active b
fastboot -s "$SERIAL" reboot recovery
```

进入 TWRP 后先确认：

```bash
getprop ro.boot.slot_suffix
grep ' /data ' /proc/mounts
command -v fscryptpolicyget

fscryptpolicyget /data/app
fscryptpolicyget /data/system
fscryptpolicyget /data/fonts
fscryptpolicyget /data/fonts/files
```

本案例观察到的结果：

```text
/data/app:    453889c6402f37b4cd9a7693864efca9
/data/system: 453889c6402f37b4cd9a7693864efca9
/data/fonts:  No policy set
/data/fonts/files: No policy set
```

如果 `/data/fonts` 没有 policy 且目录内有文件，不要把字体内容复制进 Android 后续创建的新加密目录，也不要覆盖旧目录。先做独立内容备份。

### 3. 验证 TWRP 的 F2FS checkpoint 行为

本案例中 `/proc/mounts` 显示：

```text
checkpoint=disable:0
```

先用无业务影响的持久化探针做正负控制：

```bash
# 负控：plain TWRP mount
printf 'probe\n' > /data/.fsck-checkpoint-probe
sync
umount /data

# 重启 recovery 后检查：本案例中探针消失

# 正控：同一个已挂载的 /data
mount -o remount,checkpoint=enable /data
printf 'probe\n' > /data/.fsck-checkpoint-probe
sync
umount /data

# 再次重启 recovery：本案例中探针和哈希保留
```

只有正控跨重启保留时，才继续目录 rename。

### 4. 备份并原子改名

选择一个尚不存在的唯一备份名。确认目标名不存在后再 rename。

```bash
test ! -e /data/fonts.pre-android-recovery-20261206-v3
find /data/fonts -maxdepth 4 -printf '%m %u %g %s %i %p\n'
sha256sum /data/fonts/files/flyme-mod-webview/*.font

mount -o remount,checkpoint=enable /data
mv /data/fonts /data/fonts.pre-android-recovery-20261206-v3
sync
sha256sum /data/fonts.pre-android-recovery-20261206-v3/files/flyme-mod-webview/*.font
umount /data
```

必须满足：

- rename 前后 inode 和内容哈希一致。
- `/data/fonts` 在卸载前已不存在。
- `umount /data` 返回 0。
- 重启 TWRP 后备份目录仍存在，`/data/fonts` 仍不存在。

本案例字体：

```text
file: f06ab19cd58f6c42ee7e367205e54dd7931c1344b641b977a415a279cf11319f.font
bytes: 35321980
sha256: f06ab19cd58f6c42ee7e367205e54dd7931c1344b641b977a415a279cf11319f
backup path: /data/fonts.pre-android-recovery-20261206-v3
```

### 5. 恢复原厂 recovery 并启动 Android B

在 TWRP 中清除无业务影响的探针，启用 checkpoint、同步并卸载 `/data`。返回 fastboot 后，只写已核验的原厂 `recovery_b`。

```bash
adb -s "$SERIAL" reboot bootloader
fastboot -s "$SERIAL" getvar current-slot
fastboot -s "$SERIAL" flash recovery_b "$VERIFIED_STOCK_RECOVERY_B"
fastboot -s "$SERIAL" set_active b
fastboot -s "$SERIAL" reboot
```

本案例原厂 `recovery_b` SHA-256：

```text
e6d170e2976bddbbb68a63a97a26504af2e83656e2c2260aa77f1ce948e6e979
```

### 6. 运行验收

不能以 fastboot 返回 `OKAY`、出现 ADB recovery 或 boot 镜像构建成功代替 Android 启动验收。至少检查：

```bash
adb -s "$SERIAL" shell getprop ro.boot.slot_suffix
adb -s "$SERIAL" shell getprop sys.boot_completed
adb -s "$SERIAL" shell getprop init.svc.bootanim
adb -s "$SERIAL" shell dumpsys window |
  grep -E 'mCurrentFocus|mFocusedApp'
```

本案例结果：

```text
ro.boot.slot_suffix=_b
sys.boot_completed=1
init.svc.bootanim=stopped
mCurrentFocus=com.meizu.flyme.launcher/.QuickstepLauncher
```

随后：

- Android 重新创建 `/data/fonts`。
- 旧目录仍在 `/data/fonts.pre-android-recovery-20261206-v3`。
- Launcher 可操作。
- 设置中的“存储空间”二级页面可打开。
- 30 秒内 `boot_id` 和 `system_server` PID 不变。

## 失败与回退

| 失败点 | 处理 |
| --- | --- |
| `/data/fonts` 内容备份哈希不符 | 停止，不 rename |
| 普通探针在 `checkpoint=enable` 后仍消失 | 停止，检查 F2FS、mapper 和底层存储；不要继续写 |
| rename 后重启仍出现 `/data/fonts` | 停止，不回写旧 metadata；重新检查 checkpoint 和挂载层 |
| 原厂 recovery 恢复失败或哈希不符 | 保持 fastboot，重新写入并读回；不要启动 Android |
| B 槽仍进入 recovery | 保存新 BCB、logfs、`misc` 和目录状态；按新证据重新判断，不执行清除数据 |

回退边界：本流程只改 `recovery_b` 和 `/data` 中的目录名。旧字体目录仍在原 userdata 内；没有用旧 `metadata` 覆盖当前状态，也没有把整盘快照回写到当前设备。

## 相关文档

- [恢复记录索引](../README.md)
- [docs-nova 文档索引](../../README.md)
- [仅本地保留的证据](../../LOCAL-ONLY-EVIDENCE.md)
- [Nova 变更记录](../../../CHANGELOG-nova.md)

本报告不包含厂商二进制或用户数据。能够提交的是方法、结论、哈希和验收标准；原始镜像与解密后的数据仍由机主保存在私有工作区。
