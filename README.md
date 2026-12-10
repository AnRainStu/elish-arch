# Xiaomi Pad 5 (`elish`) · Arch Linux ARM · CSOT / B 槽

## 下载与校验

从 [GitHub Release v1.0](https://github.com/AnRainStu/elish-arch/releases/tag/v1.0) 下载 `userdata.img.zst`、`boot.img` 和 `SHA256SUMS`。同页还提供该版本的 `README.md` 和 `packages.txt`。GitHub 单个 Release 资产必须小于 2 GiB，因此 `userdata` 只发布压缩包；raw 和 Android sparse 文件均不上传。

| 文件 | 大小（字节） | SHA-256 |
| --- | ---: | --- |
| `userdata.img.zst`（下载） | 1,642,995,871 | `6888395bd4862d00ba1f493ba132f0ec77f633e7b94fdfcc4318d777692b364a` |
| `boot.img`（下载） | 18,186,240 | `2d24bbe9c6ce63848f3eed18751378d39fabadb249561e3d789b52f85edf4206` |
| `userdata.img`（解压所得） | 7,516,192,768（7 GiB） | `f0b91b3258615721b741baf4fdd3c62a0899a6202b8ee5060d197647c72e029b` |

仓库与 Release 提供相同的 `README.md` 和 [`SHA256SUMS`](SHA256SUMS)。先校验要刷的两个下载文件，再解压并校验 raw。`userdata.img.zst` 不能直接刷：

```sh
grep -E '  (userdata\.img\.zst|boot\.img)$' SHA256SUMS | sha256sum -c - &&
  unzstd userdata.img.zst -o userdata.img &&
  grep -E '  userdata\.img$' SHA256SUMS | sha256sum -c -
```

下载全部五个资产并完成解压后，可用 `sha256sum -c SHA256SUMS` 一次校验清单所列文件。

## 面板

该设备有 BOE 和 CSOT 两种面板，本 Release 的 `boot.img` 只适配 CSOT。若当前 Android 或恢复环境能通过 ADB 读取 `/proc/cmdline`，可查看其中的面板参数：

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
- hostname 为 `elish`。systemd 生成新的 machine-id；SSH 启动前生成本机 host keys。USB SSH 不带任何授权公钥，需从本机自行配置，先核对新 host key。Wi-Fi 需自行连接，蓝牙需重新配对。Pacman keyring 首启重建，不携带下载缓存、同步数据库或原密钥；使用阿里云、清华、中科大、南京大学镜像（按此顺序）。键盘 `0.21-7` 已安装，无额外第三方源。
- 保留现有 niri、DMS/NyxDeck 顶栏和电源插件、greetd、Fcitx5/雾凇公开词典、键盘保存的尺寸。`/home/AnRain/NyxDeck` 是公开 main 的浅克隆：`18f3889be53e2140668b63f17b1aede52e55e9fa`，仅配置公开 origin。不含个人档案、浏览器资料、无线凭据、授权 SSH key、日志或个人词库。
