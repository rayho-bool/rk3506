# 第 1 周：编译与烧写（11/30 ～ 12/06）

**目标**：自己编出的镜像烧进板子能正常启动。
**验收**：串口能登录；**能画出 BootROM → MiniLoader → U-Boot → kernel → rootfs → init 并说清每级职责**。
**投入**：16h（周末留 5–6h 连续时间给全量编译）

> 顺序很重要：**先验硬件，再验编译**。出厂镜像已经把硬件证明过了，别再同时怀疑两头。

## 任务清单

> 11/29 板子到货当天已提前完成大部分；12/01–12/02 补齐了 **automipi 屏识别**、**fs-overlay 固化 MAC**、**U-Boot 单编单烧**。只剩文末「剩余」里的 2 项——那两项要自己写，别人替不了。

- [x] 读 SDK 目录结构和 `build.sh`（`./build.sh <name>_defconfig` 可非交互切配置；`mk-*.sh` 是各阶段构建脚本）
- [x] 选板级配置：11/29 先用 **08**（`mipi720x1280_sd`，固定 720p，保证点屏）；12/01 起改用 **20**（`automipi_sd`，SARADC 自动识别 5.5"/10.1" 屏）——比计划里的 41（NAND 可读写）更符合“前 3 周用 TF 卡跑”的策略
- [x] `./build.sh` 全量编译 → **2h23m**（U-Boot 5min / Kernel 20min / buildroot 2h 含 qt5base 1h / 打包 10min）
- [x] 认识产物：`MiniLoaderAll.bin`(265K) / `uboot.img`(4.0M) / `boot.img`(5.9M) / `rootfs.img`(399M) / `update.img`(453M)
- [x] 单编验证：`./build.sh kernel` → **40 秒**（改 dts 调屏就靠它）
- [x] 单编验证：`./build.sh uboot`（12/02，增量 1–2min；改 `CONFIG_BOOTDELAY` 0→3 后，用 Ubuntu 侧 `sudo ./rkflash.sh uboot` 单烧到 `0x00002000`，串口倒计时 3→0 验证生效）
- [x] 烧写自编镜像：先用 SDDiskTool 整卡刷，再用 **`upgrade_tool DI -b boot.img`** 单分区烧（10 秒，不动 userdata）
- [x] 串口确认启动 log（**1500000** 不是 115200），SSH 登录（`root@192.168.31.198` 免密）
- [ ] 填 [docs/bringup.md](../docs/bringup.md)：启动链各级职责（表还空着，「我的理解」要自己写）
- [ ] 回答 bringup.md 里那 4 个「关键问题」（bootargs / saveenv / MaskROM / 分区表）

## 每日记录

<!-- 每天收工前加一节，三行即可：卡在哪 / 怎么解决 / 明天第一步 -->

### 11/29（周六）· 提前开工：全量编译 + SD 启动 + 单分区烧写（约 5h）

- 卡在：① 编译缺 `python2`、`libmpc-dev`；② 屏黑屏（DTS 800×1280 + 排线插反）；③ 屏亮几秒就灭（CMA 22MB 不够，weston 拿不到 3.6MB 连续缓冲）。
- 解决：装依赖；切 08 配置重编 + 排线插正；`&cma` 改 64MB 后单编内核、重打包、重刷卡；顺手用 `/etc/init.d/S44fixmac` 固定 MAC 解决 IP 漂移。
- 明天第一步：补「启动链各级职责」表 + `./build.sh uboot` 单编，然后回答那 4 个关键问题（bootargs 谁传的、saveenv 写哪、MaskROM 与 Loader 区别、分区表怎么读）。

### 12/01（周二）· 屏识别 + fs-overlay 固化 MAC（约 3h）

- 卡在：屏一直报 `800x1280`、触摸 `Goodix-TS: I2C communication failure -6`，一度以为设备树用错了、要重编 720p。
- 解决：**根本原因是没插屏**。U-Boot 用 SARADC ch2 自动识别面板：未插屏读到 `482` → 匹配不上 → 回落基础 DTB（800×1280）；插屏后读到 `12` → 选 `...mipi720x1280-sd#_saradc_ch2=12.dtb`，`modes=720x1280`、触摸 `ID 911` 同时恢复。
- 同时把 `S44fixmac` 从“只写卡上 rootfs”升级为 **`fs-overlay` 固化**：`./build.sh rootfs` + `./build.sh updateimg` → `update.img` SHA256 `cf86e550…26ff`；`debugfs` 验证镜像内确有该文件（Inode 93 / 0755）。
- 明天第一步：U-Boot 单编 + 单烧闭环。

### 12/02（周三）· U-Boot 单编单烧，三种烧写路径收官（约 2h）

- 卡在：`sudo ./rkflash.sh uboot` 连续失败三次——`No found any rockusb device` → `parameter is invalid` → `Read flash ID Fail`。
- 解决：三个原因依次是 ① 板子在正常系统（`2207:0006`，不是 Loader）；② USB 被 Windows 主机抢走，VM 里 `lsusb` 看不到；③ 用串口 `download` 进的是**“哑” rockusb**，读不到 GPT / flash ID。改用 **RECOVER+RESET**（BootROM 加载 MiniLoader）后 `rkflash.sh uboot` 一次成功：`Download uboot start...(0x00002000) … Download image ok.`
- 现象误判：日志里只有 `Hit key to stop autoboot('CTRL+C'): 0`，以为 `CONFIG_BOOTDELAY` 没生效。抓**原始串口字节**才看清是 `3\b\b\b 2\b\b\b 1\b\b\b 0`——MobaXterm 保存的是渲染后屏幕，退格被吃掉。
- 明天第一步：启动链表 + 4 个关键问题。

## 本周产出

| 类型 | 内容 | 位置 |
| --- | --- | --- |
| 文档 | 启动链 + 烧写记录 + 编译记录 + 本地镜像清单 | [docs/bringup.md](../docs/bringup.md) |
| 文档 | 已知问题（MAC 随机 / heredoc 坑 / reboot loader / 哑 Loader / VMware USB / 退格日志） | [docs/environment.md](../docs/environment.md) |
| 代码 | ① `rk3506b-alientek.dtsi`：`&cma size` 22MB→64MB；② `u-boot/configs/alientek_rk3506_defconfig`：`CONFIG_BOOTDELAY` 0→3；③ `buildroot/.../fs-overlay/etc/init.d/S44fixmac`（新增） | VM `/data/work/atk_.../` |
| 产物 | 11/29：`update.img` 453MB `1abde458…b8f1`、`boot.img` 5.81MB<br>12/01：`update.img` 452.4MB `cf86e550…26ff`（automipi + S44fixmac）<br>12/02：`uboot.img` 4,194,304B `d3ea456d…5620` | `D:\a_rk3506\out\` |

## 剩余 2 项（必须自己写，不能抄）

1. **启动链 6 级职责** → 填 [docs/bringup.md](../docs/bringup.md) 的空表（`我的理解` 一列）
   - 取证命令：`cat /proc/cmdline`、`cat /proc/partitions`、`cat /proc/mtd`
   - 对照材料：`docs/bringup.md` 的「启动链路」图和串口 log 摘录
2. **回答 4 个关键问题**：
   - `bootargs` 从哪来、谁传给内核的、改了怎么生效
   - `saveenv` 之后写到哪个位置
   - MaskROM 与 Loader 的区别（提示：`0x110a` vs `0x350f`，谁在跑）
   - `parameter.txt` 里各分区的偏移怎么读（提示：`0x0000ba00` 是 LBA，×512 = 字节偏移）

> 已完成、可复核的部分：全量编译、SD/Windows/Ubuntu 三种烧写、U-Boot 单编单烧、dts 单编单烧、fs-overlay 加固件。

## 复盘（周日）

| 项      | 计划  | 实际  |
| ------ | --- | --- |
| 投入小时   | 16  | ≈12（11/29 5h + 11/30 2h + 12/01 3h + 12/02 2h，粗估） |
| 全量编译次数 | ≥1  | 2（11/29 因缺依赖失败 1 次，第 2 次 2h23m 成功；12/01 只做 rootfs 增量 2min） |
| 烧写成功   | 是   | 是（SD 整卡 ×3 + 单分区 `DI -b` ×1 + `uboot` ×2：Windows/Ubuntu 各一次） |
| 三种烧写路径 | 3  | 3 ✅（SD 整卡 / Windows upgrade_tool / Ubuntu rkflash.sh） |
| 四项改动闭环 | 4  | 4 ✅（dts / kernel defconfig / u-boot defconfig / rootfs fs-overlay） |
| 启动链与 4 问 | 完成 | ❌ 未完成（唯一欠项） |

- 第一次编译卡在哪：`Your python2 is missing for U-Boot`（U-Boot 打包脚本要 py2）→ 装 python2 后又卡 `libmpc-dev`（内核）→ 一次性补齐 `libmpfr-dev expect texinfo` 后通过。**这一条第 2 周换虚拟机还会再遇到，直接照抄。**
- 掉队原因：无（11/29 提前完成主体）；但计划书里写的「41 号 lunch」与实际不符，实际是 08→20；且「启动链 + 4 问」拖到周末仍未动笔。
- 下周调整：把「启动链 + 4 个关键问题」补完再进第 2 周；改 dts/驱动一律 `./build.sh kernel`（2–3 分钟）+ `upgrade_tool DI -b`（10 秒），不再全量重刷。

## 面试问答（本周能讲清的 3 个问题）

1. 从上电到 login，中间经过了几个软件阶段？每一级如果坏了，串口会停在哪？
2. `bootargs` 是谁传给内核的？改了它怎么生效？
3. NAND 上的 squashfs 和 ubifs 有什么区别？为什么出厂选只读？
