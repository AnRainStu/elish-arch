# Xiaomi Pad 5 (`elish`) · Arch Linux ARM · CSOT / B 槽

这是从运行中的 elish 文件级采集、清理后重建的安装镜像。`userdata.img` 是写入外层 `userdata` 的 ext4，没有内层分区表；`boot.img` 是 Android boot v0（4096 字节页），内含 Nura 7.2.0、CSOT DTB 和配套 initramfs。

## 下载与校验

从 [GitHub Release v1.0](https://github.com/AnRainStu/elish-arch-images/releases/tag/v1.0) 下载 `userdata.img.zst`、`boot.img`、`README.md`、`packages.txt` 和 `SHA256SUMS` 到同一个目录。GitHub 单个 Release 资产必须小于 2 GiB，因此 `userdata` 只发布压缩包。7 GiB 的 raw 和 Android sparse 版均不直接上传。

先校验下载的四个文件，再用 `unzstd` 解压。`userdata.img.zst` 不能直接刷：

```sh
grep -E '  (userdata\.img\.zst|boot\.img|README\.md|packages\.txt)$' SHA256SUMS | sha256sum -c - &&
  unzstd userdata.img.zst -o userdata.img &&
  grep -E '  userdata\.img$' SHA256SUMS | sha256sum -c -
```

解压所得 `userdata.img` 为 7,516,192,768 字节（7 GiB）。`SHA256SUMS` 也列出它的哈希，便于解压后单独校验。

## 刷写

此操作覆盖目标机的 `userdata` 文件系统与 `boot_b`，原系统数据将无法正常访问。sparse 传输允许跳过空块，不能用于安全擦除。先备份原系统数据及原 `boot_b`，确认有独立可用的恢复路径。只适用于已解锁、已有可用 elish Linux B 槽引导布局的设备；未知的 Android、DTBO 或 AVB 状态不在验证范围。CSOT 是本镜像的面板配置；BOE 需要用同版 BOE DTB 重新打包 `boot.img`，不是替换根目录下的 DTB 就能生效。BOE 未验证。

在 bootloader fastboot 确认只连接一台目标设备，`product=elish`、已解锁、`current-slot=b`。外层 GPT 必须只有一个名为 `userdata` 的分区，容量至少 7 GiB；`boot_b` 必须存在且大于 `boot.img`。若 A 槽仍是当前槽、目标几何不符或目标面板不明，请停止，不要套用命令。已验证的历史直挂安装布局是 CSOT、B 槽，配套引导链保持不变。

```sh
fastboot getvar product
fastboot getvar unlocked
fastboot getvar current-slot
fastboot getvar partition-size:userdata
fastboot getvar partition-size:boot_b
fastboot getvar max-download-size
```

**下列两种 `userdata` 刷法二选一。** 原机报告单次下载上限为 805,306,368 字节（768 MiB）。两种格式都显式使用 `-S 768M`，由主机 fastboot 分段；预制 sparse 也不能当作单包发。如果目标报告更低的上限，把所选命令的 `-S` 调低到不超过该上限；无法确认上限时先停下。

**直接使用解压后的 raw ext4。** 主机 fastboot 转为 sparse 后分段发送：

```sh
fastboot -S 768M flash userdata userdata.img
```

**可选：先生成 Android sparse。** 使用 Android `libsparse` 的 `img2simg`（例如 Arch 的 `android-tools`）。`simg2img` 做的是反向转换，可用于校验。先将已校验的 raw 转换出来：

```sh
img2simg userdata.img userdata_sparse.img 4096
# 可选：展开到临时文件，再与原 raw 对比；需要额外磁盘空间。
simg2img userdata_sparse.img userdata.verify.img && cmp userdata.img userdata.verify.img
```

转换成功后，若选择 sparse，仅运行：

```sh
fastboot -S 768M flash userdata userdata_sparse.img
```

所选 `userdata` 命令的所有分段均成功后，再刷配套 boot：

```sh
fastboot flash boot_b boot.img
```

仅在 `boot_b` 也刷写成功后重启：

```sh
fastboot reboot
```

任一步失败就停在 fastboot。不要格式化 `userdata`，不要改 GPT、`dtbo`、`vbmeta`、`vendor_boot`、ABL 或 A 槽。回退时使用事前验过的原 `userdata` 与原 `boot_b` 备份成对恢复；只有原 boot 不能找回已覆盖的数据。如没有完整备份，只能走该设备原系统的已知恢复流程。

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

## 如需分卷分发

本版无需分卷。以后若要分发 raw 或 sparse 本体，可用下面的命令（示例为 sparse；raw 可同样处理）：

```sh
split -b 1900M -d -a 3 userdata_sparse.img userdata_sparse.img.part-
sha256sum userdata_sparse.img userdata_sparse.img.part-* > SHA256SUMS.parts
```

接收端在空目录内收齐所有分卷，按数字后缀顺序用 `cat userdata_sparse.img.part-* > userdata_sparse.img` 合并，再用 `sha256sum -c SHA256SUMS.parts` 核对整件和各卷。分卷是下载用的，不能逐卷刷；合并后仍按 `-S` 参数刷写。

## 校验范围

已离线检查 ext4、文件清单、824 个包版本、账户哈希、启动参数和 CSOT 内核/DTB。ARM64 QEMU 使用 4 KiB 扇区的 GPT 虚拟盘验证根识别、首次扩容、二次启动跳过扩容，以及生成 machine-id、SSH host keys 和 pacman keyring。没有在源平板上刷写、重启或扩容；QEMU 不验证 elish ABL 和实际面板。此镜像带可验证的默认本地密码，首启即换掉。

主机 fastboot 37.0.3 对本机回环模拟端点验证分段传输及重组，未在真机验证本版刷入。公开版移除了旧版 Fcitx 运行态、Fcitx5 布局缓存及 NyxDeck 克隆的本地 reflog，保留输入法配置和原有公开 Git 提交。

真机待持有人验收：v7 登录页点按钮唤出键盘、确认密码框不被遮挡、收起后再次唤出；v7 重装后的电源键复测（桌面亮屏和锁屏亮屏各一轮，确认熄屏、唤亮后仍锁定、无 suspend）。
