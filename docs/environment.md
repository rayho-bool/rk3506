# 开发环境

> 环境一变就更新这里。第 8 周写 README 的「复现步骤」时，全靠这份文件。
> 最近一次实测核对：2026-11-27（通过 `ssh vm` 从 Windows 侧采集）。

## 主机

| 项 | 值 |
| --- | --- |
| Windows 版本 | Windows 10 Enterprise 26H2（10.0.26300） |
| CPU / 核数 | 12th Gen Intel Core i5-12500H（12C/16T） |
| 内存 | 15.8 GB |
| 虚拟化软件 | VMware Workstation **17.6.4 build-24832109** |
| VM 文件位置 | `E:\ubuntu 20\Ubuntu20.vmx` |
| TF 卡读卡器 | 待填 |

## 虚拟机

| 项 | 值 |
| --- | --- |
| 客户机系统 | Ubuntu **20.04.6 LTS**（内核 5.15.0-139-generic） |
| 系统盘 / 数据盘 | 系统盘 40G（`/dev/sda5`，thin，实占约 17G）/ 数据盘 150G（`/dev/sdb`，ext4，label `data`，thin） |
| 内存 / vCPU | 8 GB / 4 |
| 网络模式 | **桥接**（`ens33`），与主机同网段 |
| IP | **192.168.31.121/24**（DHCP 获得；建议在路由器按 MAC `00:0c:29:27:e1:e5` 绑定为固定，否则重启可能变） |
| 3D 加速 | 关闭 |
| 时间同步 | 开启；不用「挂起」，直接关机 |
| 桌面启动 | 默认 `multi-user.target`，需要时 `sudo systemctl start gdm3` |
| SSH | `openssh-server` 已启用；Windows 侧 `~/.ssh/config` 配了 `Host vm`，免密登录可用 |

## 数据盘与目录规划

```bash
# 设备与文件系统（实测）
# /dev/sdb  label=data  UUID=23b29190-00e9-4256-a23b-e159ad1d2d93
# 挂载点 /data，容量 147G，已用 18G（2026-11-27）
```

`/etc/fstab` 中对应行（**注意 UUID 不带尖括号，且必须带 `nofail`**）：

```
UUID=23b29190-00e9-4256-a23b-e159ad1d2d93  /data  ext4  defaults,nofail  0  2
```

| 路径 | 用途 |
| --- | --- |
| `/data/work/atk_dlrk3506_linux6.1_release_v1.3.1_20260326` | **SDK 源码根**（13G），所有编译在这里做 |
| `/data/work/atk_dlrk3506_linux6.1_release_v1.3.1_20260326.tar.gz` | 原始 SDK 包（5.0G），保留作基线，`snap1-src` 验证无误后可删 |
| `/data/work/manifest-snap1.xml` | 检出时刻的精确版本清单（`repo manifest -r`），源码可据此复现 |
| `/data/lost+found` | `mkfs.ext4` 自动生成，忽略 |

> 硬规则：**SDK 不能放 `/mnt/hgfs` 共享文件夹**（丢符号链接/可执行位）；所有源码与产物只放 ext4 数据盘。

## SDK 源码状态

| 项 | 值 |
| --- | --- |
| 包名 | `atk_dlrk3506_linux6.1_release_v1.3.1_20260326.tar.gz` |
| 检出方式 | `./repo.sh`（`repo sync`），输出 `repo sync has finished successfully` |
| 大小 | 13G |
| kernel | `kernel -> kernel-6.1` 符号链接，HEAD tag `atk-dlrk3506-release-v1.1` |
| u-boot | HEAD tag `atk-dlrk3506-release-v1.0` |
| 浅克隆 | 是（commit 显示 `grafted`），查早期历史需 `git fetch --unshallow` |
| 本地分支 | 未建（detached HEAD）；动手改代码前先 `repo start mydev --all` |

## 安装记录

| 日期 | 做了什么 | 命令 / 结果 |
| --- | --- | --- |
| 11/27 | 装 VMware 17.6.4 + Ubuntu 20.04.6 desktop（A 盘 ISO） | 8G/4vCPU/桥接，关 3D 加速 |
| 11/27 | 装依赖 + `repo` | `sudo apt install -y build-essential ...` 见计划第 0 周；`repo` 在 `~/bin/repo` |
| 11/27 | 新增 150G 数据盘、挂 `/data` | 修了一次 fstab（见「已知问题」），最终 `df -hT /data` → `/dev/sdb ext4 147G` |
| 11/27 | 解压 SDK + `./repo.sh` 检出 | `/data/work/...`，13G，`repo sync has finished successfully` |
| 11/27 | 打快照 `snap0-clean`、`snap1-src` | VMware 快照管理器可见 2 个 |

## apt 源

当前（11/27）**未改旧归档源**，用的是中科大镜像，`apt update` 正常：

```
deb https://mirrors.ustc.edu.cn/ubuntu/ focal main restricted universe multiverse
deb https://mirrors.ustc.edu.cn/ubuntu/ focal-updates main restricted universe multiverse
deb https://mirrors.ustc.edu.cn/ubuntu/ focal-security main restricted universe multiverse
deb https://mirrors.ustc.edu.cn/ubuntu/ focal-backports main restricted universe multiverse
```

若哪天 `apt update` 报 `404` / `Release file expired`，改成旧归档源：

```bash
sudo cp /etc/apt/sources.list /etc/apt/sources.list.bak
sudo sed -i 's|https\?://[a-z.]*ubuntu.com/ubuntu/|http://old-releases.ubuntu.com/ubuntu/|g; \
             s|https\?://mirrors.ustc.edu.cn/ubuntu/|http://old-releases.ubuntu.com/ubuntu/|g' \
  /etc/apt/sources.list
sudo apt update
```

| 日期 | 是否改动 | 结果 |
| --- | --- | --- |
| 11/27 | 否（USTC 镜像可用） | `apt update` 正常 |

## 工具链

| 工具 | 版本 / 来源 | 路径 |
| --- | --- | --- |
| gcc（主机） | 9.4.0（Ubuntu 9.4.0-1ubuntu1~20.04.2） | `/usr/bin/gcc` |
| make | GNU Make 4.2.1 | `/usr/bin/make` |
| git | 2.25.1 | `/usr/bin/git` |
| python | 3.8.10（`python` 已指向 python3，靠 `python-is-python3`） | `/usr/bin/python` |
| repo | google repo，已 `chmod a+x` | `~/bin/repo`（`~/bin` 不在非交互 PATH 里，脚本里请用绝对路径） |
| 交叉编译器（SDK 自带） | 由 SDK `prebuilts/` 提供，`build.sh` 自动调用 | `/data/work/atk_dlrk3506_.../prebuilts/gcc/` |
| 交叉编译器（A 盘独立包） | `atk-dlrk3506-toolchain-...-v1.2.run`，**尚未安装**，仅备份 | `D:\tools\`（A 盘 `05、开发工具\03、交叉编译工具`） |
| upgrade_tool（Windows） | v2.36（A 盘 `RKTools\windows\upgrade_tool_v2.36.zip`） | `D:\tools\upgrade_tool\upgrade_tool_v2.36\upgrade_tool.exe` |
| RKDevTool（Windows） | v3.32 | `D:\tools\RKDevTool\RKDevTool_Release\RKDevTool.exe`（选文件偶报“创建IMAGE对象失败”，优先用 upgrade_tool） |
| platform-tools（adb） | r33.0.3 | `D:\tools\platform-tools\adb.exe`；板子 USB 口正常模式下是 ADB gadget，`adb devices` 可见 |

## 快照

| 快照名 | 时间点 | 内容 | 备注 |
| --- | --- | --- | --- |
| `snap0-clean` | 装完系统 + 依赖 | 干净可编译环境 | 只含系统盘 `scsi0:0` |
| `snap1-src` | `repo.sh` 检出完成 | 源码就绪 | 含内存镜像（约 8G `vmem`），体积偏大 |

> ⚠️ **两个快照都是在 `/data` 挂载修复之前打的。** 回滚 `snap0-clean` / `snap1-src` 会把 `/etc/fstab` 一起回滚，`/data` 又会挂不上。回滚后必须重做一次修复（2 条命令）：
>
> ```bash
> sudo sed -i 's|UUID=<23b29190-00e9-4256-a23b-e159ad1d2d93>|UUID=23b29190-00e9-4256-a23b-e159ad1d2d93|' /etc/fstab
> sudo sed -i 's|/data  ext4  defaults  0  2|/data  ext4  defaults,nofail  0  2|' /etc/fstab
> sudo systemctl daemon-reload && sudo mount /data && df -hT /data
> ```
>
> 环境搞坏了先回滚快照，别修；修一次两小时，回滚两分钟。

## 常用命令

```bash
# ---- Windows → VM（Windows PowerShell 里）----
ssh vm                                        # 已在 ~/.ssh/config 里配好免密
scp -r ./src vm:/data/work/                   # 传到 VM
scp vm:/data/work/manifest-snap1.xml D:/a_rk3506/docs/   # 拉回 Windows

# ---- 板子（网线插 NET1 = eth1）----
# MAC 固定：eth0=02:aa:bb:cc:00:01 / eth1=02:aa:bb:cc:00:02
#   来自镜像内 /etc/init.d/S44fixmac（fs-overlay 固化，见 bringup.md）
# DHCP 稳定在 192.168.31.198
ssh root@192.168.31.198
scp hello root@192.168.31.198:/tmp/
scp root@192.168.31.198:/tmp/x.log D:/a_rk3506/logs/
adb devices                                   # 正常系统下是 ADB gadget（PID_0006）
# 若连不上：用串口 COM3（1500000）登进去看 `ip -4 a`

# ---- 编译（VM 内，SDK 根目录）----
cd /data/work/atk_dlrk3506_linux6.1_release_v1.3.1_20260326
./build.sh lunch                              # 按名字选：SD=20(automipi_sd) / NAND=41(automipi_nand_ubi_ubifs)
./build.sh                                    # 首次全量 ~2h；改 dts 用 ./build.sh kernel（2–3min）
./build.sh rootfs && ./build.sh updateimg     # 只改根文件系统：增量 2min + 打包 7s
sha256sum rockdev/update.img                  # rockdev/ 是软链 → output/firmware/

# ---- 图形界面按需开关 ----
sudo systemctl start gdm3                     # 需要 Qt / LVGL 模拟器时
sudo systemctl isolate multi-user.target      # 用完关掉

# ---- 串口（Windows 侧 PuTTY）----
# 端口：COMx（板载 CH343，需 CH343SER 驱动）  波特率：1500000  8N1  流控 None
# ⚠️ 不是 115200！SDK 设备树里是 rockchip,baudrate = <1500000>，console=ttyFIQ0
# 用 115200 会看到乱码（表现为“板子没输出”），实测 2026-11-29
# ⚠️ CH343 由板子供电：拔掉板子电源 = COM 口消失；要抓冷启动 log 必须给板子独立供电

# ---- 烧写（Windows 侧，2026-11-29 实测）----
# 进 Loader：12V 保持，按住 RECOVER + 按 RESET，2 秒后松手 → PID_350F
upgrade_tool ld                              # 看设备：Mode=Loader
upgrade_tool PL                              # 读 GPT（boot 在 0x0000ba00）
upgrade_tool DI -b D:\a_rk3506\out\boot-720p-cma64.img   # 只烧 boot 分区（~10 秒）
upgrade_tool UF D:\a_rk3506\out\update.img   # 整包烧写（救砖/换系统）
# GUI 备选：RKDevTool（选文件报“创建IMAGE对象失败”时改用 upgrade_tool）
# SD 卡：SD_Firmware_Tool 勾「SD 启动」选 update.img（整卡格式化，结束后别再格式化）
# 软件进 Loader：串口边发 CTRL+C 边复位，打断 U-Boot 后敲 download
#   系统里 `reboot loader` 无效 —— busybox reboot 只认 -d/-n/-f
```

## 已知问题

| 日期 | 现象 | 原因 | 解决 |
| --- | --- | --- | --- |
| 11/27 | `/data` 开机不挂载，`df -h /data` 落在 `/dev/sda5`（根分区） | fstab 里 UUID 写成 `UUID=<23b2...>`，尖括号是占位符没删；systemd 解析失败且缓存了旧挂载单元 | 去掉尖括号 + `defaults,nofail` → `sudo systemctl daemon-reload` → `sudo mount /data`。**只改 fstab 不 daemon-reload 无效** |
| 11/27 | 根分区被占掉 5G，`/data/work` 下出现第二个同名 tar 包 | 数据盘挂载前 `scp` 过一次，文件落在根分区 | 挂载确认后删除根分区副本（`rm -f /data/work/*.tar.gz && rmdir /data/work`），根分区从 22G 降到 17G |
| 11/27 | `ssh vm` 下 `repo` 命令找不到 | `~/bin` 只写进了 `~/.bashrc`，非交互/非登录 shell 不读 | 脚本里用绝对路径 `~/bin/repo`，或写进 `~/.profile` |
| 12/01 | 板子每次重启 IP 都变（.122 → .151 → .198） | 内核读不到 efuse 里的 MAC，gmac 生成随机本地管理地址；`S44fixmac` 只写在 SD 卡 rootfs 上，重刷卡即丢 | 把脚本放进 `buildroot/board/alientek/atk-dlrk3506/fs-overlay/etc/init.d/S44fixmac`，随镜像固化；脚本里先 `ip link set down` 再改地址，否则部分驱动静默失败 |
| 12/01 | `adb shell "cat > 脚本 << EOF"` 写进去的脚本开机报 `unexpected EOF while looking for matching '"'` | PowerShell 双引号字符串里 `$1` 被 PS 先展开成空，脚本变成 `case " \ in` | 别用 heredoc 穿 PowerShell：本地写好文件 → `adb push` → `sh -n` 语法检查 → `cp` 到目标位置 |
| 12/01 | `adb shell reboot loader` 不进 Loader，只普通重启 | 这套 buildroot 的 `/sbin/reboot` 是 busybox 软链，只支持 `-d/-n/-f`，没有 `loader` 子命令 | 用按键（RECOVER+RESET），或串口在复位瞬间连发 CTRL+C 打断 U-Boot 后敲 `download` |
| 12/02 | VM 里 `sudo ./rkflash.sh uboot` 报 `parameter is invalid` / `Read flash ID Fail` | 用的是串口 `download` 造出来的“哑” rockusb：能连上 `350f`，但读不到 GPT 和 flash ID，`DI`/`WL` 都不行 | 改用 **RECOVER+RESET** 让 BootROM 加载 MiniLoader；判据是 `sudo ./upgrade_tool pl` 能打印 GPT。哑模式只够 `UF` 整包 |
| 12/02 | 板子从 ADB 重新枚举成 Rockusb 时，设备跑回 Windows，VM 里 `lsusb` 看不到 | VMware 的 USB 热插拔默认把新设备交给主机 | 手动 VM → Removable Devices → Rockusb → Connect；或 `Edit → Preferences → USB → Connect new devices to: 虚拟机` |
| 12/02 | 串口日志里只有 `Hit key to stop autoboot('CTRL+C'): 0`，以为 `CONFIG_BOOTDELAY` 没生效 | U-Boot 倒计时用 `\b\b\b` 原地刷新（`3\b\b\b2\b\b\b1\b\b\b0`），MobaXterm/PuTTY 的日志保存的是渲染后屏幕，退格被吃掉 | 抓原始字节数 `0x08`（3 帧 ×3 = 9 个），或上电 3 秒内按键看能否停在 `=>`。详见 bringup.md「串口日志的退格陷阱」 |

## 校验记录

2026-11-27 重启后（boot 20:35）自动核对，全部通过：

| 检查 | 结果 |
| --- | --- |
| `/data` 开机自动挂载 | ✅ `data.mount` active since boot，`/dev/sdb 147G` |
| 源码完整性 | ✅ `repo status` 无改动；manifest 40 个 project = `.repo` 里 40 个 git 仓 |
| 符号链接/权限 | ✅ `kernel -> kernel-6.1`；`build.sh`、`rkflash.sh` 均为软链且可执行 |
| 空间 | ✅ `/data` 147G，用 18G，余 122G；inode 用 3% |
| 快照 | ✅ `snap0-clean` + `snap1-src`（`vmrun listSnapshots`） |
| 版本 | ✅ repo v2.27、gcc 9.4.0、make 4.2.1、git 2.25.1、python 3.8.10 |
| 网络 | ✅ 桥接 192.168.31.121，重启后 IP 未变 |

### week1 的 lunch 选择（defconfig 共 42 个，前缀号即菜单号）

| 号 | 配置 | 用途 |
| --- | --- | --- |
| **41** | `atk_dlrk3506b_automipi_nand_ubi_ubifs` | **NAND + 可读写（ubifs）**，手册推荐；MIPI 屏自动识别（5.5" 720×1280 / 10.1" 800×1280） |
| 19 | `atk_dlrk3506b_automipi_nand_ubi_squashfs` | NAND 但 **squashfs 只读**，`push` 不进文件——别选它 |
| 20 | `atk_dlrk3506b_automipi_sd` | **SD 卡启动**，前 3 周开发优先用这个（写坏重刷卡即可） |
| 05 | `atk_dlrk3506b_mipi720x1280_nand_ubi_ubifs` | 固定 5.5" 屏 + NAND 可读写（不用 automipi 时的等价选择） |
