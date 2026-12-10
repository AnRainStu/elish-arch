# Xiaomi Pad 5 (`elish`) · Arch Linux ARM · CSOT版

## 下载与校验

从 [GitHub Release v1.0](https://github.com/AnRainStu/elish-arch-images/releases/tag/v1.0) GitHub 单个 Release 资产必须小于 2 GiB，因此只发布压缩包记的校验。

先校验下载的四个文件，再用 `unzstd` 解压。`userdata.img.zst` 不能直接刷：

```sh
grep -E '  (userdata\.img\.zst|boot\.img|README\.md|packages\.txt)$' SHA256SUMS | sha256sum -c - &&
  unzstd userdata.img.zst -o userdata.img &&
  grep -E '  userdata\.img$' SHA256SUMS | sha256sum -c -
```

解压所得的 `userdata.img` 为 7,516,192,768 字节（7 GiB）。`SHA256SUMS` 也列出它的哈希，便于解压后单独校验。

## 面板
该设备使用两个显示面板之一:BOE 或 CSOTCSOT。进入具有 root 访问权限的终端,例如 TWRP 恢复中的 ADB,然后运行: 
```sh
adb  shell  grep  -o  'msm_drm[^ ] *' /proc/cmdline
```

## 刷写

在 bootloader fastboot 确认只连接一台目标设备，已解锁、且切换到B槽。外层 GPT 必须只有一个名为 `userdata` 的分区，容量至少 7 GiB；`boot_b` 必须存在且大于 `boot.img`。
若 A 槽仍是当前槽、目标几何不符或目标面板不明，请停止，不要套用命令。
请确保

```sh
fastboot getvar product
fastboot getvar unlocked
fastboot getvar current-slot
fastboot getvar partition-size:userdata
fastboot getvar partition-size:boot_b
fastboot getvar max-download-size
```

**下列提供一种 `userdata` 刷法

**直接使用解压后的 raw ext4。** 主机 fastboot 转为 sparse 后分段发送：

```sh
fastboot -S 768M flash userdata userdata.img
```

所选 `userdata` 命令的所有分段均成功后，再刷配套 boot：

```sh
fastboot flash boot_b boot.img
```

仅在 `boot_b` 也刷写成功后重启：

```sh
fastboot reboot
```

## 首启

`boot.img` 头部 cmdline 原文（不含 bootloader 运行时追加的参数）：

```text
rdinit=/init console=tty0 loglevel=5 systemd.gpt_auto=0 systemd.ssh_auto=0 root=PARTUUID=auto rootfstype=ext4 rootwait rw
```

- `root=PARTUUID=auto` 由配套 initramfs 的 `/init` 解释。内核读取外层 GPT；`/init` 枚举 `/sys/class/block/*/uevent`，要求恰好一个实际分区满足 `PARTNAME=userdata`，并从同一条目的 `PARTUUID=` 取目标机自己的分区标识。分区 PARTUUID 不写死；写死的是配套镜像的 **ext4 UUID** `f1df57d6-9415-47d0-bded-560968aa1c44`，挂载前用 `blkid` 复核。另一台 elish 的 PARTUUID 可以不同；根分区选择仍成立，前提是已满足上面的 CSOT/B 引导、分区名和容量条件，并刷入配套 `userdata`。未在第二台真机刷验。
- UFS、SCSI 磁盘、GPT 和 ext4 均内建于内核。挂载前先检查 ext4；仅在它比目标分区小时运行 `resize2fs`，复查后再挂载。扩展只写这个 ext4，不修改分区表；正常后续启动跳过已完成的扩容。
- ReGreet 里用 `AnRain` 登录；刷写前向发布者确认 `AnRain` 和 `root` 共用的初始本地密码。**首启后立即改密码**：登录后运行 `passwd` 改当前用户的密码，再运行 `sudo passwd root`。`AnRain` 已在 wheel；SSH 禁止密码和 root 登录。若没有实体键盘，点登录页右上角「⌨ 键盘」唤出悬浮键盘，用 `⌄` 收起后可再点；登录页不自动展开。桌面入口、DMS 顶栏入口和 ReGreet 共用启动器，键盘二进制只收到 `--no-popup`。
- hostname 为 `elish`。systemd 生成新的 machine-id；SSH 启动前生成本机 host keys。USB SSH 不带任何授权公钥，需从本机自行配置，先核对新 host key。Wi-Fi 需自行连接，蓝牙需重新配对。Pacman keyring 首启重建，不携带下载缓存、同步数据库或原密钥；使用阿里云、清华、中科大、南京大学镜像（按此顺序）。键盘 `0.21-7` 已安装，无额外第三方源。
- 保留现有 niri、DMS/NyxDeck 顶栏和电源插件、greetd、Fcitx5/雾凇公开词典、键盘保存的尺寸。`/home/AnRain/NyxDeck` 是公开 main 的浅克隆：`18f3889be53e2140668b63f17b1aede52e55e9fa`、729,006 字节（含 `.git`，仅公开 origin）。不含个人档案、浏览器资料、无线凭据、授权 SSH key、日志或个人词库。


