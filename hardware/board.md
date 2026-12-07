# 硬件记录

## 清单

| 项 | 型号 | 数量 | 到货 | 价格 | 备注 |
| --- | --- | --- | --- | --- | --- |
| 开发板 | 正点原子 ATK-DLRK3506B | 1 | 11/29 到货 | | 板载 CH343（USB 转串口），无需另买 USB-TTL；核心板丝印 `CLRK3506B-S12+512`（512 = 存储容量，待按手册确认） |
| 屏幕 | **ATK-MD0550M V1.4**，5.5" MIPI 720×1280 | 1 | 已购 | | 默认竖屏；横屏见手册 27。对应 SDK dtsi：`rk3506-alientek-mipi720x1280.dtsi`（720×1280 @65MHz，2 lanes），配 08 号 `..._mipi720x1280_sd` / 05 号 NAND 配置 |
| TF 卡 | 待填容量/品牌 | 1 | 已有 | | **原刷 Pi OS，重刷前先备份数据**；建议再买一张 32G 备用 |
| 电源 | 待填 | 1 | | | 电压/电流以规格书为准 |
| 逻辑分析仪 | 正点原子 DL16 或 DSLogic | 0 | | | 第 4 周前买 |
| USB 线 | Type-C / Micro | | | | 一根连串口，一根供电 |

## 接口使用记录

| 接口 | 板载资源 | 我用到 | 备注 |
| --- | --- | --- | --- |
| 调试串口 | `USART` Type-C → CH343 → 主机侧 `COM3`，**1500000 8N1** | ✅ 已通 | **不是 115200**（SDK dts：`rockchip,baudrate = <1500000>`）；CH343 由板子供电，断电=口消失 |
| USB 烧写口 | `USB` Type-C → RK3506 USB OTG（device） | 未测 | **RKDevTool 走这个口**：按住 `RECOVER` 上电 → 出现 `Rockchip USB Device`；救砖按 `MASKROM` |
| CAN | can0 / can1，隔离收发器 CA-IS372x | | 可板内对打，不用买 USB-CAN |
| I2C | | | |
| SPI | | | |
| RS485 | | | 需方向控制引脚 |
| GPIO | | | 点灯 / 按键 |
| 以太网 | YT8512C ×2 → `eth0`(ff4c8000) / `eth1`(ff4d0000)，RMII | ✅ eth1 | 网线插 **NET1 = eth1**，DHCP 拿到 `192.168.31.123/24`，100Mbps 全双工；`eth0`(NET0) 无载波 |
| USB Host | USB-A 口 | ✅ | 插 30G U 盘识别为 `/dev/sda`（sda1 29G），自动挂到 `/media/udisk1`，能读 ISO 文件 |
| WiFi | RTL8733BU（USB 总线） | 未用 | 枚举出 `wlan0`/`wlan1`，未连 |
| SSH | `sshd` OpenSSH 9.6p1 | ✅ 免密 | 见下方“SSH 配置” |
| 屏接口 | MIPI DSI（另有 RGB 转接板方案） | ✅ **已点亮** | 自编 720p 镜像：`connected`、`modes = 720x1280`、`weston` 在跑、`/dev/fb0` 存在 |
| 音频 | ES8388 | | 可选 |

## 引脚分配表

> 每用一个引脚就加一行。做个项目最怕的就是「这个脚被谁占了」。

| 信号 | 板子引脚 | 复用功能 | 设备树节点 | 备注 |
| --- | --- | --- | --- | --- |
| | | | | |

## 电源与上电

- 供电方式：`USART` 那根 USB-C 目前同时供电 + 串口；**要抓冷启动 log 或带屏跑，需要 `USB` 口另接 5V 电源**（否则断电即掉串口/可能掉压重启）
- 上电顺序：接串口 → 开终端（1500000）→ 上电，否则会漏掉 DDR/U-Boot 前几行
- 指示灯含义：待填
- 板子温度 / 发热点：待填

### 板载存储与内存（实测，出厂镜像）
| 项 | 值 |
| --- | --- |
| DDR | DDR3 512MB @ 750MHz，ddr fwver `v1.06` |
| 存储 | SPI NAND（ID `ef aa 23`），分区：uboot 4M / misc 1M / vnvm 256K / recovery 14M / boot 10M / rootfs 180M / userdata 305M |
| 系统 | 出厂 squashfs 只读 + overlay（`/etc` `/opt` `/var/lib` 写进 userdata） |

### 板子 SSH（免密，11/29 配好）

出厂镜像 `/` 是 squashfs 只读，`/root/.ssh` 写不进去，所以把授权文件挪到可写的 `/userdata`：

```bash
# 板子上执行（已做，改动落在 overlay 里，重启保留；重烧镜像会丢）
mkdir -p /userdata/ssh/root && chmod 700 /userdata/ssh/root
printf '%s\n' '<Windows 的 id_ed25519.pub>' > /userdata/ssh/root/authorized_keys
chmod 600 /userdata/ssh/root/authorized_keys
sed -i 's|^AuthorizedKeysFile.*|AuthorizedKeysFile /userdata/ssh/%u/authorized_keys|' /etc/ssh/sshd_config
chmod 755 /userdata          # ← 关键：原来 775 组可写，StrictModes 会拒绝认证
/etc/init.d/S50sshd restart
```

Windows 侧直接 `ssh root@192.168.31.123`（已在 `known_hosts` 里）。

### 板载按键（丝印，照片确认）

| 按键 | 作用 | 什么时候用 |
| --- | --- | --- |
| `RESET` | 复位 | 重启；**实测可用于退出 Loader 模式** |
| `MASKROM` | 按住上电进 MaskROM（`PID_110A`） | 救砖、整片擦除后重烧 |
| `RECOVER` | 按住 + 按 `RESET` → 进 Loader（`PID_350F`） | RKDevTool / upgrade_tool 烧写（已实测通过） |

## 已知问题

| 日期 | 现象 | 定位 | 处理 |
| --- | --- | --- | --- |
| 11/29 | 5.5" 屏**黑屏**，但背光已亮（`brightness=200/255`）、DRM 报 `connected` | ① 出厂 NAND 镜像 DTS 是 800×1280（`hactive=0x320`），屏是 720×1280；② **MIPI FPC 排线插反** | 烧自编 720p 镜像（`modes` 变 `720x1280`）；排线按 1↔1 正向重插后点亮。**教训：背光亮 ≠ 排线正确**，CH343 与背光都在板上，FPC 反插时背光照样亮、DSI 全错位 |
| 11/29 | 屏**亮几秒就灭**，reset 才能再亮；重启 weston / 杀 UI 均无效 | weston 用 Pixman 软件渲染，申请 3.6MB 连续 CMA 失败：`cma_alloc ... req-size: 900 pages, ret:-12` → `Failed to init output pixman state` → VOP 停在 DISABLED。默认 `linux,cma` 只有 22MB | 把 `rk3506b-alientek.dtsi` 的 `&cma size` 改成 `0x4000000`（64MB），单编内核 + 重打包 `update.img` + 刷卡。修后 `CmaTotal 98MB`、`VOP: ACTIVE`、常亮 |
| 11/29 | 同一板子每次启动 IP 都不同（.123/.173/.20/.198），SSH 连不上 | 内核无 efuse MAC，gmac 生成随机本地管理 MAC | 加 `/etc/init.d/S44fixmac` 固定 MAC（eth1=`02:aa:bb:cc:00:02`），DHCP 稳定在 192.168.31.198 |
| | 屏花屏 / 不亮（后续排查参考） | 先查 `【正点原子】关于MIPI屏幕花屏或不亮的说明V1.0.pdf`；SDK 1.3.0 起自动识别 5.5 寸 | |
| | 无法枚举串口 | 检查 CH343 驱动 | 装 `CH343SER.EXE` |
