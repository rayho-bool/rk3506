# 启动链与烧写

> 这张图和下面的表，是第 1 周的验收标准，也是 JD 原话对照项（「具备底层 Panic/Oops 及现场排查能力」的前置知识）。第 8 周面试前会回来看。

## 启动链路

```mermaid
graph LR
  A["BootROM<br/>(SoC 内固化)"] --> B["MiniLoaderAll.bin<br/>DDR 初始化"]
  B --> C["U-Boot<br/>uboot.img"]
  C --> D["Kernel<br/>boot.img"]
  D --> E["Rootfs<br/>rootfs.img / UBI"]
  E --> F["init<br/>(buildroot init)"]
```

| 级          | 存在哪个介质       | 职责  | 我的理解（自己写，不许抄） |
| ---------- | ------------ | --- | ------------- |
| BootROM    | SoC 内部       |     |               |
| MiniLoader | NAND/SD 特定偏移 |     |               |
| U-Boot     |              |     |               |
| Kernel     | boot 分区      |     |               |
| Rootfs     |              |     |               |
| init       |              |     |               |

**关键问题**（第 1 周要能答）：

- `bootargs` 从哪来？谁传的？改了怎么生效？
- U-Boot 环境变量存在哪？`saveenv` 之后写到了什么位置？
- 怎么进 MaskROM 模式？和 Loader 模式的区别是什么？
- 分区表（parameter.txt）里各分区的偏移和大小怎么读？

## 介质与镜像选择

| 介质 | 镜像 | 读写 | 用在 |
| --- | --- | --- | --- |
| TF 卡 | `rk3506b_update_sd.img` | 可读写 | 第 1–3 周日常开发（写坏了重刷一张卡就行） |
| NAND | `rk3506b_update_ubi_ubifs.img` | 可读写 | 需要持久化数据时 |
| NAND | `rk3506b_update_ubi_squashfs.img` | 只读 | 出厂默认；验证稳定性用 |

> 「push 不进文件」的根因就是 NAND 出厂是 squashfs 只读——不是权限问题，别去 `chmod`。

## 编译记录

| 日期    | 配置                                                                                   | 全程耗时                                      | 产物                                                                                                                    | 备注                                                                                                      |
| ----- | ------------------------------------------------------------------------------------ | ----------------------------------------- | --------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| 11/29 | `08_atk_dlrk3506b_mipi720x1280_sd_defconfig`（DTS `rk3506b-alientek-mipi720x1280-sd`） | **2h23m**（14:14–16:37）                    | `update.img` 453M（SHA256 `de7e5e37…16ca`）、`rootfs.img` 399M、`boot.img` 5.9M、`uboot.img` 4.0M、`MiniLoaderAll.bin` 265K | 首次全量：U-Boot ~5min、Kernel ~20min、buildroot ~2h（其中 `qt5base` 单独约 1h）、打包 ~10min                            |
| 12/01 | `20_atk_dlrk3506b_automipi_sd_defconfig`（automipi：DTS 由 SARADC 自动选 720p/800p）        | 增量：`rootfs` **2min** + `updateimg` **7s** | `update.img` 474,327,626 B（SHA256 `cf86e550…26ff`）                                                                    | 把 `S44fixmac` 加进 `fs-overlay` 后重编；用 `debugfs` 确认镜像内 `/etc/init.d/S44fixmac`（Inode 93 / 0755 / 334B）后再打包 |
| 12/02 | 同上配置，只编 U-Boot（改 `CONFIG_BOOTDELAY` 0→3） | `./build.sh uboot`，**增量约 1–2min** | `uboot.img` 4,194,304 B（SHA256 `d3ea456d…5620`） | 验证：`strings uboot.img \| grep bootdelay=` → `bootdelay=3`；单烧后串口倒计时 3→0；烧写路径见「在 Ubuntu(VM) 里烧」 |

编译前环境依赖（20.04，缺一样就停）：`python2`（U-Boot 打包脚本强制）、`libmpc-dev`、`libmpfr-dev`、`expect`（提供 `unbuffer`）、`texinfo`。

后续增量编译：只改内核/DTS 用 `./build.sh kernel`（约 2–3 分钟），改 buildroot 包才需要重跑 `./build.sh`。

### 屏分辨率由 SARADC 自动识别（automipi，2026-12-01 确认）

U-Boot 启动时会读 **SARADC 通道 2** 的电压，按读数挑设备树：

```
上电 → U-Boot 读 saradc ch2
     ├─ 读到 12  → rk3506b-alientek-mipi720x1280-sd#_saradc_ch2=12.dtb   （5.5" 720×1280）
     ├─ 读到 691 → rk3506b-alientek-mipi800x1280-sd#_saradc_ch2=691.dtb  （10.1" 800×1280）
     └─ 读到其他（如 482，未插屏）→ 回落基础 dtb（800×1280）
```

**教训**：11/30 我一度判定“镜像设备树用错了、要重编 720p”，实际是**屏没插**导致 adc 读到 482、回落 800p。插上屏后 log 立刻变成：

```
DTB: rk3506b-alientek-mipi720x1280-sd#_saradc_ch2=12.dtb
```

症状也跟着变：`modes` 从 800x1280 → **720x1280**，`Goodix-TS 2-0014: ID 911` 触摸恢复正常。

> **以后遇到“屏不对”，第一步先确认屏插没插、插到位没有**，再怀疑镜像。automipi 配置不要换成固定 08 号——会丢掉自动识别。

### 屏常亮问题：CMA 太小（2026-11-29 修复）

现象：屏亮几秒变黑，`reset` 才能再亮；重启 weston 无效，杀 UI 无效。

定位（三重证据）：

```
dmesg:  cma: cma_alloc: linux,cma: alloc failed, req-size: 900 pages, ret: -12
        [drm:rockchip_gem_create_object] *ERROR* failed to allocate 3686400 byte dma buffer
weston: Failed to init output pixman state → Enabling output "DSI-1" failed.
debugfs: /sys/kernel/debug/dri/0/summary → VOP [ff600000.vop]: DISABLED
```

`900 pages × 4KB = 3.6MB` 正好是 `720×1280×4` 一个扫描缓冲；weston 用 **Pixman 软件渲染器**（该 buildroot 未带 libmali/GL），每个输出要独占若干块连续 CMA，默认 `linux,cma = 22MB` 挤不出来 → 放弃开屏 → VOP 保持关闭。

修复：`kernel-6.1/arch/arm/boot/dts/rk3506b-alientek.dtsi`

```c
&cma {
        size = <0x4000000>;   // 22MB → 64MB
};
```

验证：`CmaTotal 98MB`、`cma_alloc` 失败 0 次、`VOP: ACTIVE`、屏持续常亮。

### 板子 IP 每次都变：MAC 随机（2026-11-29 修复）

现象：同一块板子每次启动 DHCP 拿到不同 IP（.123 / .173 / .20 / .198），SSH 连不上。

根因：内核没从 efuse 读到 MAC，gmac 驱动生成随机本地管理地址（如 `e2:77:ef:fa:49:00`，首字节第二位置位），DHCP 自然每次给新地址。

修复分两步（12/01 完成）：

**第一步（临时，只作用于当前这张卡）**：新增 `/etc/init.d/S44fixmac`，排在 `S45connman` 之前：

```sh
#!/bin/sh
case "$1" in
  start)
    ip link set dev eth0 down 2>/dev/null
    ip link set dev eth0 address 02:aa:bb:cc:00:01 2>/dev/null
    ip link set dev eth0 up 2>/dev/null
    ip link set dev eth1 down 2>/dev/null
    ip link set dev eth1 address 02:aa:bb:cc:00:02 2>/dev/null
    ip link set dev eth1 up 2>/dev/null
    ;;
esac
```

> 必须**先 down 再改再 up**：接口处于 UP 状态时改 MAC，部分驱动会静默失败，表现为“脚本跑了但 MAC 没变”。

**第二步（永久，随镜像走）**：把同一个文件放进 `buildroot/board/alientek/atk-dlrk3506/fs-overlay/etc/init.d/S44fixmac`（`chmod 0755`），然后：

```bash
./build.sh rootfs && ./build.sh updateimg
debugfs -R "stat /etc/init.d/S44fixmac" output/buildroot/images/rootfs.ext4   # 验证真进了镜像
```

验证：重启后 `cat /sys/class/net/eth1/address` → `02:aa:bb:cc:00:02`；DHCP 稳定在 **192.168.31.198**（可在路由器按此 MAC 做静态绑定）。

⚠️ **卡上的 `/etc/init.d/` 会随重刷卡丢失**——11/30 那次 IP 又漂，就是因为重刷卡把 11/29 的脚本冲掉了。所以最终要靠 `fs-overlay` 固化。

## Loader 模式与单分区烧写（2026-11-29 实测通过）

### 进 Loader 模式（2026-11-29 实测记录）

> 通用步骤（含 MaskROM、软件进 Loader）见文末 [进 Loader / MaskROM 的步骤](#进-loader--maskrom-的步骤)。

**12V 供电保持不动**（USB 只作数据），用 `RECOVER` + `RESET` 组合：

1. 按住 `RECOVER` 不放
2. 按一下 `RESET`
3. 保持按住 `RECOVER` 约 2 秒后松开
4. Windows 枚举出 `Rockusb Device`，`VID_2207 & PID_350F`

验证：

```powershell
upgrade_tool ld
# DevNo=1  Vid=0x2207,Pid=0x350f  Mode=Loader  SerialNo=...
```

> MaskROM 模式是 `PID_110A`，Loader 是 `PID_350F`，两者不同。正常系统里这个 USB 口是 **ADB gadget**（`PID_0006`），插上电脑 `adb devices` 能直接看到板子。

### 单分区烧写（改内核后 10 秒完成）

```powershell
# 1. 看设备分区表（会打印 GPT，确认 boot 的 LBA）
upgrade_tool PL
# 05  0x0000ba00 0x00005000 boot

# 2. 只写 boot 分区
upgrade_tool DI -b D:\a_rk3506\out\boot-720p-cma64.img
# Download boot start...(0x0000ba00) ... Download image ok.

# 3. 按 RESET 退出 Loader 正常启动
```

对比整卡重刷：单分区 ~10 秒且不动 `/userdata`；整卡要 5 分钟且清空数据。

### 在 Ubuntu(VM) 里烧：`rkflash.sh`（2026-12-02 实测通过）

前提**两条缺一不可**：

1. 板子用 **RECOVER+RESET** 进 Loader（BootROM 加载 MiniLoader）
2. USB 设备挂在虚拟机里：VM → Removable Devices → Rockusb → **Connect**

```bash
cd /data/work/atk_dlrk3506_linux6.1_release_v1.3.1_20260326
sudo ./rkflash.sh uboot     # 0x00002000
sudo ./rkflash.sh boot      # kernel
sudo ./rkflash.sh rootfs
sudo ./rkflash.sh all       # 各分区全烧
sudo ./rkflash.sh update    # 整包 update.img
```

实测输出：

```text
flash uboot: .../rockdev/uboot.img
directlba=1,first4access=1,gpt=1,env=0
Download uboot start...(0x00002000)
Write file...(100%)
Download image ok.
```

三个失败模式（连续踩了三次）：

| 报错 | 真实原因 |
| --- | --- |
| `No found any rockusb device` | 板子在正常系统（`2207:0006`），或 USB 被主机抢走、VM 里没有 |
| `Reading partition info from device failed!` | 进的是串口 `download` 造的“哑” rockusb，读不到 GPT |
| `parameter is invalid, please check!` / `Read flash ID Fail!` | 同上——`DI`/`WL` 依赖 flash ID，哑模式给不了 |

> 判断工具到底能不能干活：先 `sudo ./upgrade_tool pl`。**能打印 GPT 才是真 Loader**；报 `Reading partition info failed` 就回去按 RECOVER+RESET。

### 两种 `PID_350F` 不一样（2026-12-02 确认）

| 进入方式 | `lsusb` | `pl` 打印 GPT | `rid` 读 flash | `DI`/`WL` | `UF` 整包 |
| --- | --- | --- | --- | --- | --- |
| **RECOVER+RESET**（BootROM→MiniLoader） | `2207:350f` | ✅ | ✅ `45 4D 4D 43 20`（"EMMC"） | ✅ | ✅ |
| 串口 `CTRL+C` → `download`（U-Boot 发起） | `2207:350f` | ❌ | ❌ | ❌ | ✅ |

**结论**：日常单分区烧写用 RECOVER+RESET；串口 `download` 只适合整包 `UF` 或救急。

### RKDevTool 的坑

GUI 里选文件后点执行报 **`创建IMAGE对象失败，停止执行！`**（v3.32），确认与板子无关，是工具打不开该路径的文件。绕过方式：

1. 把镜像复制到 `RKDevTool.exe` 同目录再选（`D:\tools\RKDevTool\RKDevTool_Release\boot.img`）；
2. 或者直接用 `upgrade_tool.exe`（`D:\tools\upgrade_tool\upgrade_tool_v2.36\`），实测稳定。

注意：`下载镜像` 页默认只有一行 `Loader @ 0x00000000`，**必须先手动把地址改成目标分区（如 `0x0000ba00`）再执行**，否则会把引导区写坏。

## 本地镜像清单（`D:\a_rk3506\out\`）

| 文件 | 大小 | 配置 / 介质 | SHA256 | 状态 |
| --- | --- | --- | --- | --- |
| `rk3506b_update_sd.img` | 452.4 MB | 出厂 SD 镜像（800×1280） | `190A5986…9E15` | 归档，已被自编镜像取代 |
| `rk3506b_update_sd_720p_cma64.img` | 452.4 MB | 11/29 自编：08 号 + CMA 64MB | `de7e5e37…16ca` | 可用，但无 `S44fixmac` |
| `update-nand.img` | 138.2 MB | 11/30 自编：NAND + squashfs（automipi） | `7A7D2EC7…A6409` | 已烧进 NAND，可回退 |
| **`update-sd-automipi-fixmac-20261201.img`** | **452.4 MB** | **12/01 自编：20 号 automipi_sd + `S44fixmac` 固化** | **`cf86e550…26ff`** | **当前推荐，下次刷 SD 卡用这个** |
| `boot-720p-cma64.img` | 5.8 MB | 单独的内核分区镜像 | — | 只烧 boot 时用 |

> 判介质不用拆包：`RKFW` 头 + 全文件扫 `storagemedia=`。`mtd` = NAND，`root=PARTUUID=` = SD。烧错介质会起不来。

## 烧写记录

| 日期 | 镜像 | 介质 / 入口 | 工具 | 结果 | 问题与解决 |
| --- | --- | --- | --- | --- | --- |
| 11/28 | `rk3506b_update_sd.img`（452.4MB，SHA256 `190A5986…9E15`） | TF 卡 64G（WMI 显示 59.5GB，`Mass Storage Device`） | `SD_Firmware_Tool.exe` v1.78（勾「SD启动」） | ✅ 成功（约 1 分钟） | 第一次写 rootfs 报 `err=5`（拒绝访问），因为资源管理器还开着卡上的 `F:`；关掉窗口后重试成功 |
| 11/29 | **自己编译的** `update.img`（453MB，SHA256 `de7e5e37…16ca`，配置 `08_..._mipi720x1280_sd`） | 同一张 TF 卡 | `SD_Firmware_Tool.exe` v1.78（勾「SD启动」） | ✅ 成功（16:47，约 1 分钟） | 同样第一次 `err=5`、自动重试后成功；`boot.img` 从 6 178 304 → 6 089 216 字节，可确认写进去的是 720p 的新 DTB |
| 12/01 | **自己编译的** `update.img`（452.4MB，SHA256 `cf86e550…26ff`，配置 `20_..._automipi_sd`，含 `S44fixmac`） | 同一张 TF 卡 | `SD_Firmware_Tool.exe`（勾「SD启动」） | ✅ 成功，从卡启动正常 | 首次启动较慢（重定义分区）；刷完 `modes=720x1280`、`Goodix ID 911`、`/userdata` 54.2G 已清空 |
| 12/02 | `rockdev/uboot.img`（4,194,304 B，SHA256 `d3ea456d…5620`，`CONFIG_BOOTDELAY=3`） | 卡上 uboot 分区（LBA `0x2000`） | **Ubuntu 侧 `sudo ./rkflash.sh uboot`** | ✅ `Download image ok.` | 必须 RECOVER+RESET 进真 Loader；串口 `download` 模式会报 `parameter is invalid`。复位后串口实测 `3\b\b\b 2\b\b\b 1\b\b\b 0`，倒计时生效 |

> 刷完**资源管理器里看不到这张卡是正常的**：该镜像是 `RKFW` 更新包，SDDiskTool 会展开成 GPT 的 8 个分区（loader / uboot / misc / recovery / boot / rootfs / oem / userdata），全部是 Linux 类型，没有 FAT32，Windows 无法识别。不要去格式化，也不要在 Windows 里往里写文件。
>
> 卡上最终布局（实测）：4MB / 1MB / 0MB / 14MB / 10MB / **rootfs 5120MB** / 16MB / **userdata 55737MB**（剩余空间全部给 userdata）。

## 怎么判断“是不是从 SD 卡启动”（2026-12-01 实测判据）

| 判据 | SD 卡启动 | NAND 启动 |
| --- | --- | --- |
| SPL log | `Trying to boot from MMC1` | `Trying to boot from MTB1` |
| 内核 cmdline | `root=PARTUUID=614e0000-0000`、`storagemedia=emmc` | `root=/dev/ubiblock0_0`、`ubi.mtd=5` |
| 设备 | `mmcblk0: mmc0:... SD64G`，`p1…p8` | `mtdblock*`、`ubi0` |
| 根文件系统 | `/dev/root` **4.7G ext4，可读写**（6% 已用） | `/dev/root` **98.1M squashfs，100%** |
| 附加分区 | `/dev/mmcblk0p7 → /oem`、`p8 → /userdata` | `/dev/ubi6_0 → /userdata` 255.7M |

> `storagemedia=emmc` 不代表 eMMC——RK 把 SD 和 eMMC 都归到 MMC 通道，只看这个字段会误判。

## 进 Loader / MaskROM 的步骤

**Loader（PID_350F，开发首选）**——12V 保持供电，USB 接板子 `USB`(OTG) 口，不是 `USART`：

1. 按住 `RECOVER` **不松**
2. 点一下 `RESET`
3. 继续按住约 2 秒后松开
4. `upgrade_tool ld` → `Mode=Loader`

**MaskROM（PID_110A，救砖用）**：按住 `UPDATE`/`MASKROM`（无此键按 `V-`）再上电；或 U-Boot 命令行敲 `rbrom`；或 Flash 全空时上电自动进入。

**软件进入（不用按键，2026-12-01 实测）**：

```text
系统里 adb shell reboot loader  → 无效（busybox reboot 只认 -d/-n/-f）
替代方案：串口 1500000 上，复位瞬间以 6ms 间隔连发 CTRL+C 打断 autoboot
         → 出现 => 后敲 download → 板子切到 Loader，PC 侧 ld 立刻能看到 PID_350F
```

模式与 PID 对照：

| 状态 | PID | `upgrade_tool ld` | 能否烧写 |
| --- | --- | --- | --- |
| 正常系统（ADB gadget） | `0x0006` | connected(0) | ❌ |
| Loader | `0x350f` | connected(1) Mode=Loader | ✅ |
| MaskROM | `0x110a` | connected(1) Mode=MaskRom | ✅ |

## 串口 log 摘录

只保留关键几行（完整 log 不入库）。实测记录：2026-11-29，出厂 NAND 镜像，**1500000 8N1**。

```text
DDR d27ac532c4 typ 25/03/11-14:46:28,fwver: v1.06
DDR3, 750MHz
BW=16 Col=10 Bk=8 CS0 Row=15 CS=1 Size=512MB
U-Boot SPL 2017.09-g26c8833 #alientek (Mar 26 2026 - 10:45:57)
SPI Nand ID ef aa 23
Trying to boot from MMC1
Card did not respond to voltage select!          ← 没插 SD 卡时的正常现象
spl: mmc init failed with error: -95
Trying to boot from MTD1                        ← 回落到 NAND 启动
## Checking optee ... + OK
I/TC: OP-TEE version: 3.13.0-958-g46dcf51e88a   fwver: v2.10
U-Boot 2017.09-g26c8833 #alientek
Net:   eth0: ethernet@ff4c8000, eth1: ethernet@ff4d0000
Starting kernel ...
[    2.023200] Linux version 6.1.118 (alientek@alientek) ... #1 SMP PREEMPT Wed Mar 25 17:43:11 CST 2026
[    2.023544] OF: fdt: Machine model: ATK-DLRK3506B Board
[    2.079984] Memory: 455012K/524288K available
[    2.181528] printk: console [ttyFIQ0] enabled
[    2.297856] mipi-dsi ff640000.dsi.0: Fixed dependency cycle(s)
[    2.300997] dw-mipi-dsi-rockchip ff640000.dsi: failed to find panel or bridge: -517   ← 未插屏
[    2.303690] panel-simple-dsi ff640000.dsi.0: Expected bpc in {6,8} but got: 0
[    2.761638] dwmmc_rockchip ff480000.mmc: ...
root@ATK-DLRK3506:/#                             ← 约 12 秒到 shell，root 自动登录
```

### 串口日志的退格陷阱（2026-12-02，踩了一晚上）

U-Boot 的 autoboot 倒计时是**原地刷新**的：

```c
printf("Hit key to stop autoboot('CTRL+C'): %2d ", bootdelay);   // 先打 3
printf("\b\b\b%2d ", bootdelay);                                  // 每秒：退格×3 再打 2/1/0
```

原始字节长这样（实测抓取）：

```text
Hit key to stop autoboot('CTRL+C'):  3 \b\b\b 2 \b\b\b 1 \b\b\b 0
```

但 **MobaXterm / PuTTY 的“日志”保存的是渲染后的屏幕**，退格被吃掉，文件里只剩：

```text
Hit key to stop autoboot('CTRL+C'):  0
```

看起来像“`CONFIG_BOOTDELAY` 没生效”，其实倒计时正常跑完了。同一份 log 里 `BACKSPACE_COUNT = 0` 就是证据。

**两个快速判别法**：

1. 上电后 3 秒内按任意键 / `CTRL+C` → 能停在 `=>` 就是生效了
2. 用脚本抓**原始字节**（Linux 侧）：

```python
fd = os.open("/dev/ttyACM0", os.O_RDWR | os.O_NOCTTY)   # termios 设 1500000 raw
# 读到的原始数据里数 0x08：9 个 = 3 帧 × 3 个退格
```

**顺带理清 `bootdelay` 的优先级**（`common/autoboot.c:309`）：

```c
s = env_get("bootdelay");                                  // ① 环境变量
bootdelay = s ? simple_strtol(s) : CONFIG_BOOTDELAY;       // ② 编译配置
bootdelay = fdtdec_get_config_int(gd->fdt_blob, "bootdelay", bootdelay);  // ③ DT /config
```

这块板 `CONFIG_ENV_IS_NOWHERE=y`（没有持久化环境），所以实际取的是**默认环境里的 `bootdelay=3`**（`include/env_default.h` 用 `CONFIG_BOOTDELAY` 生成），DT 里没有 `/config` 节点。

### 出厂镜像实测（NAND squashfs）

| 项 | 值 |
| --- | --- |
| 启动介质 | NAND（`storagemedia=mtd`，`root=/dev/ubiblock0_0`） |
| 根文件系统 | `squashfs` **只读**，`/dev/root` 98.1M **100% 已用** |
| 可写 | `/userdata` 255.7M；`/etc` `/opt` `/var/lib` 通过 **overlay** 落到 `/userdata/overlay/` |
| 恢复出厂 | `rm -rf /userdata/overlay/upper/*` |
| DDR | DDR3 512MB @ 750MHz，fwver `v1.06` |
| 内核 | 6.1.118，`#1 SMP PREEMPT` |
| 屏幕配置 | VOP 输出 `800x1280p61`（出厂按 800×1280 配的，插 5.5" 720×1280 时注意花屏文档） |
| CPU / 内存 | 3 核 A7；`Mem: 445MB` 可用 |
| 网络 | `eth0` / `eth1` 都在（`rk_gmac-dwmac`，RMII），但默认无 IPv4 |

> **要抓完整冷启动 log，串口必须独立供电**：`USB` 口接 5V 电源、`USART` 口接电脑。直接拔 `USART` 断电会让 `COMx` 消失，抓不到开头。

### SD 卡启动实测（2026-11-29，自己编译的 720p 镜像）

| 项 | 实测 |
| --- | --- |
| kernel cmdline | `root=PARTUUID=614e0000-0000 rw rootwait ... storagemedia=emmc`（**不是** `ubi.mtd=5`） |
| 设备 | `/dev/mmcblk0`，8 个分区；`p6` = 5G rootfs，`p8` = 54.2G userdata |
| 根文件系统 | `/dev/root` 4.7G，已用 290M（ext4 可读写，编译产物/脚本都能直接放进去） |
| 屏幕 | `cat /sys/class/drm/card0-DSI-1/modes` → **`720x1280`**（出厂 NAND 镜像是 `800x1280`） |
| `/oem` | 单独挂 `mmcblk0p7`（11.6M） |
| 网络 | `eth1` DHCP 拿到 **192.168.31.173**（地址会漂，见 environment.md） |
| SSH | 新镜像根文件系统可写，直接 `mkdir /root/.ssh` + 写公钥即可免密，**不用**再改 sshd 配置 |

## 救砖流程

| 场景 | 现象 | 处理 |
| --- | --- | --- |
| 烧写中断电 | 只能进 MaskROM | 重新进 MaskROM，用 RKDevTool「低级格式化」后重烧 |
| U-Boot 改坏 | 串口无输出 | 短路 CLK/DATA 或按 MaskROM 键强制进入 |
| 根文件系统只读 | 无法写文件 | 换 `ubi_ubifs` 镜像，或改从 TF 卡启动 |

救砖成功后，**必须**在这里补一行记录：怎么进的 MaskROM、哪一步卡住、最后怎么恢复的。
