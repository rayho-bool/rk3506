# 第 0 周：准备（11/26 ～ 11/29）

**目标**：板子到货前把软件侧全部就绪，到货当天就能烧写验证。
**验收**：VM 能编译；SDK 源码 `repo` 检出完成；**出厂镜像点亮板子**（串口有 log、屏有画面）。
**投入**：本周只有 4 天且板子 11/29 才到，按 8–10h 算。

## 任务清单

### 环境（板子到货前必须完成）

- [x] 装 VMware + Ubuntu **20.04 desktop**（用 A 盘自带 ISO，不下载）
- [x] VM 规格：系统盘 60G + 数据盘 150G、内存主机一半、vCPU 4–6、**网络桥接**、关 3D 加速、开时间同步
  - 实际：系统盘 40G（够用，SDK 全放数据盘）+ 数据盘 150G（thin，挂 `/data`）+ 8G/4vCPU + 桥接 192.168.31.121
- [x] `apt update` 若报 404 / `Release file expired` → 改旧归档源（记录进 [docs/environment.md](../docs/environment.md)）
- [x] 装依赖（命令见计划第 0 周）+ `repo` 工具
- [x] `sudo systemctl set-default multi-user.target`（默认不进桌面）
- [x] 打快照 `snap0-clean`
- [x] 解压 SDK → **`./repo.sh` 检出源码**（解压 ≠ 检出）
- [x] 打快照 `snap1-src`
- [x] Windows 侧工具（**部分完成**）
  - [x] RKDevTool + DriverAssitant（USB 驱动，烧写用）
  - [x] SDDiskTool v1.78（刷 TF 卡）
  - [x] 串口终端：PuTTY（Xshell 不支持串口，替代 MobaXterm）
  - [x] Xshell + Xftp（SSH / SFTP，替代 MobaXterm 的另两项功能）
  - [x] VS Code 已装（Remote-SSH 扩展待确认能连上 VM）
  - [x] **CH343SER 驱动未装**（在 A 盘 `04、软件\CH343SER.EXE`，装完插板子应出现 COMx）

### TF 卡

- [x] 备份卡里原有的 Pi OS 数据（刷写会**清空整张卡**）
- [ ] 用 SDDiskTool / Rufus / Etcher 刷 `rk3506b_update_sd.img`（A 盘 `09、系统镜像`）
  - 11/28 已刷：64G TF 卡 + `SD_Firmware_Tool.exe` v1.78（勾「SD启动」），成功，约 1 分钟
- [ ] 记下：卡容量、烧写工具、耗时 → 填 [docs/bringup.md](../docs/bringup.md) 烧写记录表
  - 已填：64G / SD_Firmware_Tool v1.78 / ≈1 分钟（含一次 `err=5` 重试）

### 板子到货后（11/29 周日）

- [x] 开箱检查：板子、屏、配件、丝印版本（核心板 `CLRK3506B-S12+512`，底板 `ATK-DLRK3506B`）
- [x] 上电 + 串口连上（**1500000**，不是 115200），看到启动 log → 11/29 抓到完整 679 行 log，见 [docs/bringup.md](../docs/bringup.md)
- [x] 网口、USB、屏逐一确认 → 网口 ✅（eth1，DHCP）、U 盘 ✅（30G）、SSH 免密 ✅、**屏 ✅ 已点亮 720×1280**
- [x] 填 [hardware/board.md](../hardware/board.md) 的清单与接口记录（串口/网口/U盘/SSH/屏/NAND/DDR 全部实测）

## 每日记录

<!-- 每天收工前加一节，三行即可：卡在哪 / 怎么解决 / 明天第一步 -->

### 11/27（周五）· 环境 + 源码就绪（约 6h）

- 卡在：`/data` 开机不自动挂载，`df -h /data` 显示的是根分区 `/dev/sda5`，13G 源码“看不见”。
- 解决：`/etc/fstab` 里 UUID 被写成 `UUID=<23b2...>`（占位符的尖括号没删），systemd 挂载单元解析失败；去掉尖括号、加 `nofail` 后，**还必须** `sudo systemctl daemon-reload` 让 systemd 重新生成单元，再 `sudo mount /data`。详见 [docs/environment.md](../docs/environment.md) 已知问题。
- 明天第一步：装 CH343SER 驱动 + 用 SDDiskTool 刷 `rk3506b_update_sd.img`（板子 11/29 到）。

### 11/29（周六）· 板子到货 → 屏点亮 → week1 提前跑通（约 8h，多数操作由 agent 执行）

> 今天信息量很大。下面按「事件」拆开写，每件事都是：**现象 → 原因 → 怎么做 → 怎么验证 → 概念**。
> 想自己复核任何一条，SSH 进板子（`ssh root@192.168.31.198`）直接敲命令即可。

#### ① 串口：波特率不是 115200，是 1500000

- **现象**：PuTTY 连 115200，要么没反应，要么满屏乱码（`Bb2bbrrBm`），一度以为板子没输出。
- **原因**：这套 SDK 的调试口是 `console=ttyFIQ0`，波特率写在设备树里：
  ```c
  // kernel dts: rockchip,baudrate = <1500000>;  /* Only 115200 and 1500000 */
  ```
  手册和网上教程写的 115200 对这版 SDK 是错的。
- **怎么做**：PuTTY 改成 **1500000 8N1 无流控**，立刻出现 `root@ATK-DLRK3506:/#`。
- **怎么验证**：`echo hi` 有回显；上电能看到 `DDR ... → U-Boot → Linux version` 全过程。
- **概念**：Rockchip 的串口调试走 **FIQ debugger**，波特率由设备树决定，**换 SDK 版本就可能变**——永远以源码里的 dts 为准，别信教程。

#### ② 先验证硬件（用出厂 NAND 镜像）

- 出厂镜像跑起来后逐项确认：DDR3 **512MB @750MHz**、内核 **6.1.118**、NAND 分区 uboot/misc/vnvm/recovery/boot/rootfs/userdata、双网口 `eth0/eth1`、USB Host 认 30G U 盘、WiFi RTL8733BU、温度 49°C。
- **概念（重要）**：出厂 rootfs 是 **squashfs 只读** + **overlay**（`/etc` `/opt` `/var/lib` 的写入重定向到 `/userdata`）。所以“往 `/` 里 push 文件失败”不是权限问题，是文件系统本身只读。恢复出厂：`rm -rf /userdata/overlay/upper/*`。

#### ③ SSH 免密：被 sshd 的 StrictModes 挡住

- **现象**：公钥放 `/root/.ssh/authorized_keys`，登录仍 `Permission denied (publickey)`。
- **原因**：两个叠加——rootfs 只读放不进去；`/userdata` 权限是 **775（组可写）**，sshd 的 `StrictModes` 认为“别人能改你的 authorized_keys”，直接拒绝。
- **怎么做**：`AuthorizedKeysFile` 指到 `/userdata/ssh/%u/authorized_keys`，并 `chmod 755 /userdata`。
- **怎么验证**：`sshd -d -p 2222` 起了个调试实例，日志里明写 `Authentication refused: bad ownership or modes for directory /userdata`。
- **概念**：`StrictModes` 会检查公钥文件及其**所有父目录**不能被 group/other 写。排查认证问题，开 `sshd -d` 是最快的手段。

#### ④ 屏黑屏：两个原因同时存在

- **现象**：屏黑，但背光已亮（`/sys/class/backlight/backlight/brightness = 200/255`），DRM 报 `connected`。
- **原因 1（软件）**：出厂 NAND 镜像的 DTS 是 **800×1280**（`hactive = 0x320`），我们这块屏是 **720×1280**，时序对不上 → 屏不 lock。
- **原因 2（硬件）**：**MIPI FPC 排线插反了**。背光仍亮是因为背光由板子侧控制，而 DSI 数据线全部错位。
- **怎么做**：配置切到 `08_..._mipi720x1280_sd`（DTS `...mipi720x1280-sd`）重编；排线按 1↔1 正向重插。
- **怎么验证**：`cat /sys/class/drm/card0-DSI-1/modes` 从 `800x1280` 变成 **`720x1280`**；肉眼看到 UI。
- **教训**：**背光亮 ≠ 排线正确**。我一度根据“背光开”断言排线没问题，判断错了——背光通路和 DSI 通路是两回事。

#### ⑤ 第一次全量编译：2 小时 23 分，踩了两个依赖坑

- **坑 1**：U-Boot 打包脚本强制要 **python2**（20.04 默认没有）→ `Your python2 is missing for U-Boot`。
- **坑 2**：内核编译缺 **`libmpc-dev`**（连带补 `libmpfr-dev`、`expect`（提供 `unbuffer`）、`texinfo`）。
- **耗时拆分**（记下来，第 2 周还要重编）：

  | 阶段 | 耗时 |
  | --- | --- |
  | U-Boot | ~5 min |
  | Kernel | ~20 min |
  | Buildroot（200+ 包，其中 `qt5base` 独占 ~1h） | ~2 h |
  | 打包 `update.img` | ~10 min |

- **概念**：buildroot 是“按包顺序逐个编”，Qt5 base 是整棵树最慢的单点；所以**改 dts 只编内核（40 秒）**，不要动不动全量。

#### ⑥ 刷 TF 卡 + 从 SD 启动

- **怎么做**：`SD_Firmware_Tool.exe` 选固件 + 勾 **SD启动** → 开始创建。
- **踩坑**：第一次写 rootfs 报 `err=5`（拒绝访问），因为资源管理器开着卡上分区；关掉窗口后自动重试成功。
- **怎么验证**：上电后 `cat /proc/cmdline` 出现 `root=PARTUUID=614e0000-0000`（SD），而不是 `ubi.mtd=5`（NAND）。
- **概念**：SPL 启动时会先试 `MMC1`（SD 卡），失败才回落到 `MTD1`（NAND）。所以**插卡就优先从卡启动**。SD 镜像本质是 RKFW 包展开成 GPT 多分区，**Windows 资源管理器看不见是正常的**（没有 FAT 分区）。

#### ⑦ 屏亮几秒就灭：CMA 内存不足（今天最难的一个）

- **现象**：屏亮几秒变黑，`reset` 才能再亮；重启 weston、杀掉 Qt UI 都无效。
- **排查路径**（值得记住）：
  1. `cat /sys/kernel/debug/dri/0/summary` → **`VOP [ff600000.vop]: DISABLED`**（显示控制器被关了）
  2. `dmesg` 每 20ms 刷 `vop_plane_atomic_check ... is invisible`——查内核源码发现：**CRTC 关闭后所有 plane 提交都会报这句**，是结果不是原因
  3. `dmesg` 往上找 → `cma: cma_alloc: linux,cma: alloc failed, req-size: 900 pages, ret: -12`
  4. `900 × 4KB = 3.6MB` 正好等于 `720×1280×4` → **一个扫描缓冲**
  5. weston 日志：`Using Pixman renderer` → `Failed to init output pixman state` → `Enabling output "DSI-1" failed.`
- **原因**：这套 buildroot 没带 libmali/GL，weston 用 **Pixman 软件渲染**，每个输出要几块 3.6MB 的**连续**内存；设备树默认 `linux,cma = 22MB` 挤不出来，weston 放弃开屏。
- **怎么做**：`kernel-6.1/arch/arm/boot/dts/rk3506b-alientek.dtsi`
  ```c
  &cma { size = <0x4000000>; };   // 22MB → 64MB
  ```
  然后 `./build.sh kernel`（40 秒）→ `./build.sh updateimg`（20 秒）→ 重刷卡。
- **怎么验证**：`CmaTotal` 55MB→**98MB**、`cma_alloc` 失败 **0 次**、`VOP: ACTIVE`、屏常亮。
- **概念**：**CMA（Contiguous Memory Allocator）** 是给需要物理连续内存的设备（显示、摄像头、编解码）预留的池子。软件渲染的合成器吃这个池子很凶——分辨率越高、缓冲越多，需求越大。

#### ⑧ 板子 IP 每次启动都变：MAC 是随机的

- **现象**：同一块板子，DHCP 地址依次拿到 .123 / .173 / .20 / .198，SSH 每次要重新找 IP。
- **原因**：内核没从 efuse 读到 MAC，gmac 驱动生成**随机本地管理地址**（如 `e2:77:ef:fa:49:00`，首字节第二位是 1），所以 DHCP 每次给新地址。
- **怎么做**：加 `/etc/init.d/S44fixmac`，在 `S45connman` 之前固定 MAC（eth1 = `02:aa:bb:cc:00:02`）。
- **怎么验证**：`cat /sys/class/net/eth1/address` 稳定不变，IP 稳定在 `192.168.31.198`。
- **概念**：本地管理地址（locally administered）的标志就是首字节 bit1=1，`02:` 开头是典型手工指定 MAC。

#### ⑨ Loader 模式 + 单分区烧写（week1 的核心能力）

- **怎么做**：12V 保持供电，**按住 `RECOVER` + 按一下 `RESET`，数 2 秒松开** → Windows 出现 `Rockusb Device`、`VID_2207 & PID_350F`。
- **怎么验证**：`upgrade_tool ld` 显示 `Mode=Loader`；`upgrade_tool PL` 能读出 GPT。
- **烧写**：`upgrade_tool DI -b boot.img` → `Download image ok.`，10 秒完成，不动 `/userdata`。
- **踩坑**：RKDevTool v3.32 选文件后报 `创建IMAGE对象失败`（工具自己的问题），改用 `upgrade_tool` 解决。
- **概念**：`PID_350F` = **Loader 模式**（引导程序在跑，可烧任意分区）；`PID_110A` = **MaskROM 模式**（SoC 内部固化的引导，救砖用）；正常系统下这个 USB 口是 **ADB gadget**（`PID_0006`）。

#### 今天踩的坑一览

| # | 现象 | 根因 | 一句话记住 |
| --- | --- | --- | --- |
| 1 | 串口全乱码 | 波特率不是 115200，是 **1500000** | 以设备树为准，别信教程 |
| 2 | SSH 公钥不生效 | `/userdata` 775 组可写，StrictModes 拒绝 | 用 `sshd -d` 看真实原因 |
| 3 | 屏黑但背光亮 | ① DTS 800×1280 vs 屏 720×1280 ② **FPC 插反** | 背光亮 ≠ 排线对 |
| 4 | 编译报缺 python2 | U-Boot 打包脚本依赖 py2 | 20.04 要手动装 |
| 5 | 编译报缺 mpc.h | 缺 `libmpc-dev` | 内核编译依赖 |
| 6 | 屏亮几秒就灭 | **CMA 22MB 不够**，weston 要 3.6MB 连续缓冲 | `cma_alloc` 失败 → 查 CMA |
| 7 | IP 每次变 | 内核随机 MAC | 固定 MAC 才能稳定调试 |
| 8 | RKDevTool 创建IMAGE对象失败 | 工具 bug | 改用 `upgrade_tool` |

## 本周产出

| 类型 | 内容 | 位置 |
| --- | --- | --- |
| 环境 | VM 规格、数据盘挂载、依赖与工具版本 | [docs/environment.md](../docs/environment.md) |
| 代码 | SDK 源码（repo 检出，13G）+ 版本清单 `manifest-snap1.xml` | VM `/data/work/atk_dlrk3506_linux6.1_release_v1.3.1_20260326` |
| 截图 / log | 首个串口启动 log（板子到货后补） | [docs/bringup.md](../docs/bringup.md) |

## 复盘（周日）

| 项      | 计划   | 实际  |
| ------ | ---- | --- |
| 投入小时   | 8–10 | ≈14（环境 6h + 板子点亮与排障 8h，其中全量编译 2.5h） |
| 快照数    | 2    | 2（`snap0-clean`、`snap1-src`） |
| 板子是否点亮 | 是    | **是**：720×1280 常亮，串口/网口/U 盘/SSH/adb 全通，自编镜像可从 SD 启动 |

- 掉队原因：① 首次全量编译 2h23m（Qt5 独占 1h）+ 缺 `python2`/`libmpc-dev` 等依赖返工；② 屏黑屏是 **DTS 分辨率 + FPC 插反**两个原因叠加；③ 屏常亮又踩了 **CMA 太小**，需要改 dts 重新单编。
- 下周调整：改 dts/驱动一律 `./build.sh kernel`（40 秒）+ `upgrade_tool DI -b`（10 秒），不再全量重刷；每个环境结论先写进文档再动手。
- **额外收获**：week1 的核心项（全量编译、SD 启动、Loader 模式、单分区烧写）今天已提前跑通，详见 [week1.md](week1.md)。

## 面试问答（本周能讲清的 3 个问题）

1. 为什么要用 Ubuntu 20.04 而不是最新的？你的环境里哪些东西和 SDK 版本绑定？
2. `repo` 检出和 `tar` 解压在版本管理上有什么区别？
3. 为什么编译放 VM、烧写放 Windows？（USB 透传 / 救砖可靠性）
