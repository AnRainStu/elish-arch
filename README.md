# Xiaomi Pad 5 (`elish`) · Arch Linux ARM · CSOT / B 槽 · v2.0

## 下载与校验

从 [GitHub Release v2.0](https://github.com/AnRainStu/elish-arch/releases/tag/v2.0) 下载 `userdata.img.zst`、`boot.img` 和 `SHA256SUMS`。同页还提供该版本的 `README.md` 和 `packages.txt`。GitHub 单个 Release 资产必须小于 2 GiB，因此 `userdata` 只发布压缩包；raw 和 Android sparse 文件均不上传。

| 文件 | 大小（字节） | SHA-256 |
| --- | ---: | --- |
| `userdata.img.zst`（下载） | 1,433,777,747 | `46efd58cebda320f4274272fbe20b02c6b1e3d752d92b90fae8f48d925caac24` |
| `boot.img`（下载） | 18,186,240 | `5b6f60d4ca63a7f79e942300535bf613b2a2b6992cc2024a9396aa2f418c30df` |
| `userdata.img`（解压所得） | 7,516,192,768（7 GiB） | `578d12811e261c594dc507de875fb646d7cc64f7bf3643c5cb9e4d239b0e887b` |

仓库与 Release 提供相同的 `README.md` 和 [`SHA256SUMS`](SHA256SUMS)。先校验要刷的两个下载文件，再解压并校验 raw。`userdata.img.zst` 不能直接刷：

```sh
grep -E '  (userdata\.img\.zst|boot\.img)$' SHA256SUMS | sha256sum -c - &&
  unzstd userdata.img.zst -o userdata.img &&
  grep -E '  userdata\.img$' SHA256SUMS | sha256sum -c -
```

下载全部五个资产并完成解压后，可用 `sha256sum -c SHA256SUMS` 一次校验清单所列文件。

## v2.0 相对 v1.0

- **内置麦克风**：`boot.img` 使用 v1.0 的静态 CSOT DTB 加上可追溯的 `0002` 音频补丁（WCD938x capture、MultiMedia2、SoundWire RX/TX 使能），并配套 HiFi UCM 的 Mic 设备与 WirePlumber 的 S16LE 采集规则。该内核+DTB 负载与此前在真机 CSOT/B 上完成录音测试的组合逐字节一致；静态 DTB 与真机 live DTB 的静态部分逐项一致，差异仅为 bootloader 运行时写入的 `/chosen`、`/memory` 数据（不进入发布物）。**v2.0 组装镜像本身未再刷写真机。**
- **悬浮键盘**：升级到公开的 `wvkbd-touch-drag 0.21-8`（AnRainStu/wvkbd-touch-drag `v0.21-touch-drag.8`），桌面、DMS 顶栏和 ReGreet 仍共用同一启动器，二进制只收到 `--no-popup`。
- **内存与实时权限**：加入官方 Arch Linux ARM 的 `zram-generator 1.2.1-1` 与 `rtkit 0.14-2`，`zram0` 为 10 GiB、lz4、swap 优先级 100。zram 配置在启动时生效；不需要时删除 `/etc/systemd/zram-generator.conf` 和对应包即可。
- **升级保护**：`pacman` 增加 `NoExtract` 与 `IgnorePkg = wvkbd-touch-drag`，避免升级覆盖设备 UCM、固件、键盘入口、greeter 和 DMS 插件。
- **保留**：niri 原生触控、DMS/NyxDeck 顶栏与电源插件、Fcitx5/雾凇公开词典、电源键锁屏→熄屏→唤亮仍锁定、永久禁用 suspend、阿里云→清华→中科大→南大镜像顺序、ext4 直写 `userdata` 与成对 `boot/userdata`、`root=PARTUUID=auto` 根定位与恢复流程、`/home/AnRain/NyxDeck` 公开 main 浅克隆、ReGreet 手动键盘。
- **未包含**：相机 `0004`、光感/自动旋转、PPS、显示/HDR/120Hz 等未在真机验收的改动；BOE 面板。

## 面板

该设备有 BOE 和 CSOT 两种面板，本 Release 只适配 CSOT。若当前 Android 或恢复环境能通过 ADB 读取 `/proc/cmdline`，可查看其中的面板参数：

```sh
adb shell cat /proc/cmdline | grep -oE 'msm_drm\.dsi_display0=[^[:space:]]+'
```

`k81_42_02_0a` 对应 CSOT，`k81_35_02_0b` 对应 BOE。未能确认面板时先不要刷写。

## 刷写

刷写会覆盖 `userdata` 文件系统和 `boot_b`；先备份原数据和原 `boot_b`，确认能恢复。目标须为已解锁、已有可用 elish Linux B 槽引导布局的 CSOT 设备。在 bootloader fastboot 确认只连接一台目标：`product=elish`、`current-slot=b`，外层 GPT 有唯一名为 `userdata` 且容量至少 7 GiB 的分区，`boot_b` 足以容纳 `boot.img`。任一条件不符就停下。

```sh
fastboot getvar product
fastboot getvar unlocked
fastboot getvar current-slot
fastboot getvar partition-size:userdata
fastboot getvar partition-size:boot_b
fastboot getvar max-download-size
```

使用解压并校验过的 raw ext4。主机 fastboot 转为 sparse 后分段发送；`-S 768M` 与源设备报告的单次下载上限一致。若目标报告更低的上限，将 `-S` 调低到不超过该值；无法确认上限时先停下。

```sh
fastboot -S 768M flash userdata userdata.img
```

也可以选 Android sparse：先用 `img2simg` 转换已校验的 raw，再分段刷写。两种格式二选一。

```sh
img2simg userdata.img userdata_sparse.img 4096 &&
  fastboot -S 768M flash userdata userdata_sparse.img
```

`userdata` 的所有分段均成功后，再刷配套 boot：

```sh
fastboot flash boot_b boot.img
```

仅在 `boot_b` 也刷写成功后重启：

```sh
fastboot reboot
```

任一步失败就停在 fastboot。回退须成对恢复事前备份的 `userdata` 和 `boot_b`；只恢复 boot 无法找回原数据。

## 首启

`boot.img` 头部 cmdline 原文（不含 bootloader 运行时追加的参数）：

```text
rdinit=/init console=tty0 loglevel=5 systemd.gpt_auto=0 systemd.ssh_auto=0 root=PARTUUID=auto rootfstype=ext4 rootwait rw
```

- `root=PARTUUID=auto` 由配套 initramfs 的 `/init` 解释。内核读取外层 GPT；`/init` 枚举 `/sys/class/block/*/uevent`，要求恰好一个实际分区满足 `PARTNAME=userdata`，并从同一条目的 `PARTUUID=` 取目标机自己的分区标识。分区 PARTUUID 不写死；写死的是配套镜像的 **ext4 UUID** `f1df57d6-9415-47d0-bded-560968aa1c44`，挂载前用 `blkid` 复核。另一台 elish 的 PARTUUID 可以不同；根分区选择仍成立，前提是已满足上面的 CSOT/B 引导、分区名和容量条件，并刷入配套 `userdata`。未在第二台真机刷验。
- UFS、SCSI 磁盘、GPT 和 ext4 均内建于内核。挂载前先检查 ext4；仅在它比目标分区小时运行 `resize2fs`，复查后再挂载。扩展只写这个 ext4，不修改分区表；正常后续启动跳过已完成的扩容。
- ReGreet 里用 `AnRain` 登录；刷写前向发布者确认 `AnRain` 和 `root` 共用的初始本地密码。**首启后立即改密码**：登录后运行 `passwd` 改当前用户的密码，再运行 `sudo passwd root`。`AnRain` 已在 wheel；SSH 禁止密码和 root 登录。若没有实体键盘，点登录页右上角「⌨ 键盘」唤出悬浮键盘，用 `⌄` 收起后可再点；登录页不自动展开。桌面入口、DMS 顶栏入口和 ReGreet 共用启动器，键盘二进制只收到 `--no-popup`。
- hostname 为 `elish`。systemd 生成新的 machine-id；SSH 启动前生成本机 host keys。USB SSH 不带任何授权公钥，需从本机自行配置，先核对新 host key。Wi-Fi 需自行连接，蓝牙需重新配对。Pacman keyring 首启重建，不携带下载缓存、同步数据库或原密钥；使用阿里云、清华、中科大、南京大学镜像（按此顺序）。键盘 `0.21-8` 已安装，无额外第三方源。
- 麦克风在启动后由 UCM/WirePlumber 自动创建 `alsa_input.platform-sound.HiFi__Mic__source`；录音格式按规则使用 S16LE。该链路已在同一 DTB/UCM 组合的真机记录中通过扬声器 997 Hz 测试音验证，v2.0 镜像本身未再刷写。
- 保留现有 niri、DMS/NyxDeck 顶栏和电源插件、greetd、Fcitx5/雾凇公开词典、键盘保存的尺寸。`/home/AnRain/NyxDeck` 是公开 main 的浅克隆：`18f3889be53e2140668b63f17b1aede52e55e9fa`，仅配置公开 origin。不含个人档案、浏览器资料、无线凭据、授权 SSH key、日志或个人词库。

## 校验范围

已离线检查：ext4 `e2fsck -fn`、826 个包版本（v1.0 的 824 个，加上 `rtkit`、`zram-generator`，`wvkbd-touch-drag` 由 `0.21-7` 升为 `0.21-8`）、账户哈希、镜像与主机密钥清理、启动参数、CSOT 内核/DTB 配对、ext4 UUID 与 initramfs `/root-uuid` 一致、`zstd` 完整性与解压哈希。逐字节回读校验了本次新增/替换的每个文件（内容、属主、权限、mtime），并核对 `pacman` 本地数据库可解析。

内核与模块沿用 v1.0 已发布的 7.2.0 配对；本次只替换 CSOT DTB，未换内核、模块或 initramfs。静态 DTB 由 v1.0 DTB 应用 `0002` 补丁后用 `dtc 1.8.1` 重建，重建结果与真机验证过的 DTB 逐字节一致；与真机 live DTB 相比静态部分无差异。

没有在源平板上刷写、重启或扩容；未做 QEMU 登录模拟。此镜像带可验证的默认本地密码，首启即换掉。

## 仍未真机验收

- v2.0 组装镜像未刷写；麦克风结论来自同一内核+DTB+UCM 组合的既有真机记录。
- 触控手感、登录页键盘实际唤出、真实 PAM 登录、Wi-Fi 关联、蓝牙外设配对、第二台 elish、BOE 面板。
- 相机、环境光/自动旋转、PPS、显示/HDR/120Hz 未包含，也未验收。
