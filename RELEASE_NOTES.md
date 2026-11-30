## v0.9.0-beta.4

### FTTR 主光猫（OLT）并入固件

上游 fengUi/PonWRT-TYFZA1-FTTR 把 FTTR 主光猫做成一个**独立预编译 .ipk**，
刷完固件还要手动传到 `/tmp` 再 `opkg install`。这一版把它直接编进 rootfs，
刷机即用，不再有第二步。

- 新增包 `port/packages/tyfza1-fttr-olt`，把 fengUi 的
  `tyfza1-fttr-olt_2026.11.29-5` 载荷整体收进仓库：
  `fttrd`（Rust 控制器）、`fttrctl`、`tyfza1-fttr-ni.ko`、
  `fpga_tool` / `fttr_link_repair` / 两个 probe、`/etc/init.d/fttr-olt`、
  `/etc/config/fttr`，以及 `luci-app-fttr` 的 9 个视图、菜单、ACL 和
  简体中文语言包。
- **内核模块对得上**：`.ko` 的 vermagic 是
  `6.18.55 SMP mod_unload aarch64`，与本固件内核 6.18.55 完全一致，
  构建时也不会被二次 strip（`RSTRIP:=:`）。
- 原 .ipk 标注 `aarch64_cortex-a53`，本机是 `cortex-a55`。收进构建后
  这个标注不再有任何作用——包由本 target 自己产出，opkg/apk 不会因为
  架构字符串拒绝安装；a53 的 ARMv8.0 基线指令在 a55 上正常执行。
- 服务默认开机启动（`/etc/rc.d/S95fttr-olt`），与上游文档里
  `enable && restart` 的装完状态一致。启动时依次做：加载 `ni.ko`、
  取光学校准、按需修复 Cane FPGA 与 RTL9617C Port 6 的 SerDes/XGE6、
  然后由 procd 拉起 `fttrd`。
- **如果本机没有 FTTR FPGA，或者发现上联异常**，执行
  `/etc/init.d/fttr-olt disable` 后重启即可完全退出，不影响原有
  PON 上联与 Wi-Fi。
- LuCI 里新增「网络 → FTTR」，含状态、拓扑、配置、同步、HL202、
  硬件、NPU、光学校准、关于九页；配置项 `/etc/config/fttr` 作为
  conffiles 保留。

### 未包含的部分

- fengUi 同一提交里的 PE0 上行批处理优化（`rtl9617c-radio-uplink.h`、
  `rx.c`、`traffic.h`、`amsdu-queue.h`）属于 Wi-Fi 吞吐改动，与 FTTR
  功能无关，这一版没有并入，避免在没有实测的情况下动无线数据面。

## v0.9.0-beta.3

### 新增 nginx-full

- 引入 `nginx-full`（全模块编译，1.30.x）与 `nginx-ssl-util`。
- LuCI 继续由 uhttpd 占用 80/443，nginx 因此在首次启动被移到
  **8080（HTTP）/ 8443（HTTPS）**——两者都想要 80 的话，总有一个起不来。
  由 `61-tyfza1-nginx-ports` 写入 `/etc/config/nginx`：`_lan` 监听
  `8443 ssl`，`_redirect2ssl` 监听 `8080` 并 302 到 `https://$host:8443`。
  nginx-ssl-util 每次启动都从 uci 重新生成 `/etc/nginx/uci.conf`，所以改
  uci 就够了，不需要覆盖包里的配置文件。
- 站点片段放 `/etc/nginx/conf.d/*.conf`，根目录 `/www`。

### 默认开启双频无线

- `03_wireless` 现在向 `/etc/board.json` 写入 `wlan.defaults.ssids`。
  `mac80211.uc` 只有在 `ssids` 能解析到当前频段时才把生成的 wifi-iface
  置为启用，否则 2.4 GHz 与 5 GHz 都是关闭状态、SSID 还是无加密的
  `OpenWrt`，必须进 LuCI 手动开。
- 现在首次启动两频段同时可用：共用 SSID `PonWRT`，`WPA2-PSK`，
  初始密码 `12345678`，国家码 `CN`（5 GHz 会被 `mac80211.uc` 的监管
  判据丢弃，前提是没有国家码）。
- **刷机后请立刻修改密码与 SSID。** 这两处默认值只在首次生成
  `/etc/config/wireless` 时生效；保配置升级不会覆盖已经改过的设置。

### Lucky 固定 3.0.0

- 二进制改为随仓库发布（`port/packages/lucky/files/lucky`），不再从
  GitHub Release 下载，`PKG_SOURCE`/`PKG_HASH` 一并移除。
- 版本 **3.0.0**，linux arm64，go1.26.5，2026-07-09 15:35:45 构建，
  sha256 `cd1c8dc35221f787abc29795b7d49eb562734d2f401bf46a314dd9262716ed10`。
- 已用该二进制实测 `-setconf -key AdminWebListenPort -value 16601 -cd`
  成功写出 `lucky_base.lkcf`，init 脚本用到的 CLI 契约仍然成立。
- 安装后默认不启动（`lucky.lucky.enabled=0`），需要时在 LuCI 或
  `uci set lucky.lucky.enabled=1` 打开。

### 验证

- `03_wireless` 与真实 `jshn`、`mac80211.uc` 联跑：两个射频均生成
  `ssid='PonWRT'`、`encryption='psk2'`、`key='12345678'`、`disabled='0'`。
- `test_wireless_country.py` 同步改为断言新默认值。

## v0.9.0-beta.2

- 修复 v0.9.0-beta.1 构建在 `package/install` 阶段失败：
  `ERROR: lucky-2.27.2-r1: trying to overwrite lib/upgrade/keep.d/lucky
  owned by base-files-1~79bc56c`。lucky 包在 `conffiles` 里声明了
  `/etc/config/lucky` 与 `/etc/lucky/*`，OpenWrt 会据此自动生成
  `lib/upgrade/keep.d/lucky`；而我在 base-files overlay 里手写的同名
  文件与它抢占同一路径。移除 overlay 中的那一份即可，升级时配置仍会被
  保留——自动生成的条目已包含这两个路径。
- 其余内容与 v0.9.0-beta.1 相同（同步上游 v0.9.0-beta、rtp2httpd 采用
  本仓库 fork 687c125c）。

## v0.9.0-beta.1

本版基于上游 [LeoooChen/PonWRT-TYFZA1](https://github.com/LeoooChen/PonWRT-TYFZA1)
v0.9.0-beta，保留本仓库原有的预装功能栈。

### 本仓库改动

- **rtp2httpd 全部采用本仓库 fork**：源码固定到
  [mayipashu/rtp2httpd](https://github.com/mayipashu/rtp2httpd) 的 `687c125c`，
  包含相对上游 `v3.17.2` 的两项增强——`--proxy-logo` 让频道台标经由本机
  `/http/` 代理加载（避免 HTTPS 页面被混合内容规则拦掉台标），以及 OpenWrt
  包默认启用该选项（init、LuCI「高级」页开关、中文翻译）。
- 保留 Lucky、FileBrowser、HomeProxy、FRPC、Samba4、EasyTier、Syncthing、
  n2n、tinc、时间控制等预装功能。

### 上游 v0.9.0-beta

本版重点是 5 GHz Wi-Fi 6：在 160 MHz 频宽下，单流 20 秒实测 TCP 最高 **1766.2 Mbps**、UDP 最高 **1985.5 Mbps**。此外，LuCI 新增 MACVLAN 配置支持，IPTV 可使用运营商分配的多个组播通道。

**CPU 频率：** 首次安装或清空配置后使用原厂的 **1000 MHz**；保留配置升级沿用已有频率。可在 LuCI「系统 → CPU 频率」手动选择其他档位。

### 新增功能

- **MACVLAN**：在 LuCI「网络 → 接口 → 设备」选择「MAC VLAN」，即可在同一父接口上创建具有独立 MAC 地址的虚拟接口并选择工作模式。命令行也可通过 `ip link` 配置。
- **SFTP 文件传输**：固件内置 SFTP 服务端，使用现有 SSH 账号即可上传固件或下载备份。
- **内核工具支持**：启用内核 BTF 和性能事件，内置 `kmod-veth` 与 `kmod-sched-bpf` 模块。

### Wi-Fi 性能与稳定性

- 调整 5 GHz HE160 的发送聚合与队列调度，减少大流量上传时的反向发包开销，改善多台客户端同时传输时尾包等待过长的问题。
- 修复无线驱动暂停失败后停止发包的问题；修正共享数据页和 A-MSDU 聚合包在校验和处理后的报文布局。
- 修复 LuCI 加入上级 Wi-Fi 时未识别已有射频配置、导致原 AP 仍占用同一射频的问题。
- 改进驱动对信号强度（RSSI）和频偏（CFO）的采样；发送路径保留 UDP 时间戳和独立请求 ID。

### 光口、IPTV 与转发

- **IPTV 组播**：以前只配置主 GEM 通道。现在按 OLT 下发的 IPv4 组播地址范围使用对应的 GEM；更新地址范围不再中断数据链路，PPPoE 封装的组播也按同一规则过滤。见 [#22](https://github.com/LeoooChen/PonWRT-TYFZA1/issues/22)。
- **光链路恢复**：修复 XG-PON / XGS-PON 在恢复早期失败后丢失原有使能状态的问题。EPON 关闭硬件卸载时，即使清理失败，业务流量也保持走 CPU 转发。
- **VLAN 转发**：修复流量卸载路径转发报文时未保留正确外层 VLAN 标签的问题。

### 性能实测

#### iperf3 单流吞吐

Mac 通过 5 GHz Wi-Fi 6（160 MHz）连接 TYFZA1。iperf3 为**单流 20 秒测速**，取正式固件记录的最高接收端均值。

| 协议 | 上行 · Mac → TYFZA1（Mbps） | 下行 · TYFZA1 → Mac（Mbps） |
| :--- | ---: | ---: |
| TCP | 1710.6 | 1766.2 |
| UDP | 1920.5 | 1985.5 |

#### LibreSpeed 测速

下载 **1848 Mbps** · 上传 **1825 Mbps** · 延迟 **2.80 ms** · 抖动 **0.10 ms**

<a href="https://raw.githubusercontent.com/LeoooChen/PonWRT-TYFZA1/main/assets/librespeed-0.9.0-beta.png"><img src="https://raw.githubusercontent.com/LeoooChen/PonWRT-TYFZA1/main/assets/librespeed-0.9.0-beta.png" width="360" alt="LibreSpeed：下载 1848 Mbps，上传 1825 Mbps，延迟 2.80 ms，抖动 0.10 ms"></a>

### 已知问题

- 本机发出的 IPv4 UDP 流量进入快速发送路径时，部分出站策略可能不生效。

[查看自 v0.8.5-beta 以来的固件源码变更](https://github.com/LeoooChen/PonWRT-TYFZA1/compare/v0.8.5-beta...7ffbed1fdd49927fd82cb2e7e4c9ef6fa6d0573e)

## v0.8.5-beta.3

- 真正修复 Lucky 在 LuCI 中没有入口的问题。前两次尝试都没成功：
  v0.8.5-beta.1 用 `BuildPackage` 显式定义包，v0.8.5-beta.2 改用
  `feeds/luci/luci.mk`，两次构建日志里 `make[1] world` 的目标列表都
  **完全没有** `luci-app-lucky`——包被静默丢弃，既不报错也不进镜像。
  守护进程装上了（`rc.d/S99lucky`），但 `menu.d`、`acl.d`、rpcd ucode
  处理脚本和两个视图都没有，LuCI 里看不到 Lucky。
- 本版改为通过 target `base-files` overlay 投放界面文件，与
  `luci-app-timecontrol` 走同一条路径（该机制已在固件中验证有效）：
  菜单、ACL、ucode 后端、控制面板与基础设置两个视图，以及用 `po2lmo`
  编译的中文翻译 `lucky.zh-cn.lmo`。
- 该缺陷在 v0.1.3 中已存在，不是 v0.8.5 合并引入的回归。
- 其余内容与 v0.8.5-beta.1 相同（802.11s Mesh、STA 模式、预装功能栈）。

## v0.8.5-beta.2

- 修复 Lucky 在 LuCI 中没有入口的问题。`luci-app-lucky` 之前用
  `BuildPackage` 声明 `+luci-base +luci-compat`，而 `sync-overlay.sh` 在
  `scripts/feeds` 之前就把包放进 `package/`，依赖扫描解析不到这两个
  feed 包名，包被 `make world` 静默丢弃：lucky 守护进程装上了
  （`rc.d/S99lucky` 存在），但 `menu.d`、`acl.d`、rpcd ucode 处理脚本和
  两个视图都没有进镜像。改用 `feeds/luci/luci.mk`（与
  luci-app-easytier / syncthing / rtp2httpd / tyfza1-pon 一致）后，
  菜单、ACL、ucode 和视图随包安装，并从 `po/zh_Hans` 自动生成
  `luci-i18n-lucky-zh-cn`。
- 该问题在 v0.1.3 中已存在，不是 v0.8.5 合并引入的回归。
- 其余内容与 v0.8.5-beta.1 相同。

## v0.8.5-beta.1

本版基于上游 [LeoooChen/PonWRT-TYFZA1](https://github.com/LeoooChen/PonWRT-TYFZA1)
v0.8.5-beta，保留本仓库原有的预装功能栈。

### 上游 v0.8.5-beta


- 新增 Client / STA 模式，支持连接上级 Wi-Fi，并可配合另一频段组成无线中继。
- 新增 802.11s Mesh 组网支持。无线中继与 Mesh 仍需进一步实机验证。
- 修复多处 Wi-Fi 收发、聚合和硬件加速问题，改善无线启停、休眠唤醒及重连时的稳定性。
- 修复硬件流量卸载、流表清理及缓冲回收中的多处异常。
- 修复无线扫描可能卡住管理页面的问题，扫描结果按信号强弱排序。
- 修复软件包安装、升级时日志显示异常及操作超时的问题。
- 修复默认时区不正确的问题，默认使用北京时间，保留用户自定义时区。
- 增加部分 2.5G 生产批次使用的 DS35Q2GBS、FM25G02D NAND 支持；相关批次的实机兼容性仍待验证。
- 已知问题：Wi-Fi 上下行吞吐仍存在问题，后续继续修复。

### 内核与驱动

- `CONFIG_MAC80211_MESH=y`：内核层启用 802.11s，与上游一致。
- 合并上游 `133-rpcd-async-scan.patch`，扫描不再阻塞管理页面。

### 预装功能（本仓库）

面向天翼 TYFZA1（rtl9617c，aarch64）的路由器固件。LuCI「服务」菜单与命令行
提供以下功能：

- **时间控制**：按设定的时间段控制接入设备的入网时间，可允许或禁止
  指定设备（MAC）在指定时段上网，含日志页
- **Lucky**：DDNS、IPv4/IPv6 端口转发、反向代理、ACME 证书、WebDAV、
  内网穿透、IoT 网络唤醒等一体化工具，提供控制面板与设置页
- **Syncthing**：设备间 P2P 文件同步
- **FileBrowser**：网页文件管理器（默认端口 8989），支持上传下载、
  在线终端与反向代理 Base URL 设置
- **HomeProxy**：sing-box 代理客户端，策略组、订阅与分流配置
- **FRPC**：frp 内网穿透客户端
- **Samba4**：Windows 网络文件共享
- **EasyTier**：去中心化 Mesh VPN，异地组网
- **Mesh 网络**：IEEE 802.11s / batman-adv 无线组网管理
- **RTP/Web 视频**：rtp2httpd，把 RTSP 摄像头流转为 HTTP MJPEG 网页

命令行工具（无菜单）：n2n、tinc、curl / jq / sshpass / timeout。

## v0.1.3

面向天翼 TYFZA1（rtl9617c，aarch64）的路由器固件。LuCI「服务」菜单与命令行
提供以下功能：

### 服务菜单

- **时间控制**：按设定的时间段控制接入设备的入网时间，可允许或禁止
  指定设备（MAC）在指定时段上网，含日志页
- **Lucky**：DDNS、IPv4/IPv6 端口转发、反向代理、ACME 证书、WebDAV、
  内网穿透、IoT 网络唤醒等一体化工具，提供控制面板与设置页
- **Syncthing**：设备间 P2P 文件同步
- **FileBrowser**：网页文件管理器（默认端口 8989），支持上传下载、
  在线终端与反向代理 Base URL 设置
- **HomeProxy**：sing-box 代理客户端，策略组、订阅与分流配置
- **FRPC**：frp 内网穿透客户端
- **Samba4**：Windows 网络文件共享
- **EasyTier**：去中心化 Mesh VPN，异地组网
- **Mesh 网络**：IEEE 802.11s / batman-adv 无线组网管理
- **RTP/Web 视频**：rtp2httpd，把 RTSP 摄像头流转为 HTTP MJPEG 网页

### 命令行工具（无菜单）

- **n2n**：P2P VPN（edge / supernode，3.0），配置见 `/etc/config/n2n`
- **tinc**：全网状 VPN，配置见 `/etc/tinc`
- **curl / jq / sshpass / timeout**（coreutils-timeout）

### VPN 与网络

- 内置 OpenVPN、WireGuard、zram 交换与常用诊断工具（iperf3、
  ethtool、tcpdump、lsof 等）

## v0.1.1

### 修复

- 修复 FileBrowser 在 LuCI 中找不到的问题：`luci-app-filebrowser` 实际是
  luci feed 提供的「上传文件到路由器文件系统」小工具，与 FileBrowser 服务
  （Go 守护进程，端口 8989）无关
- 从固件中移除该无用小工具（连同 40 个翻译文件），不再出现在
  「系统 → File Browser」
- 新增 `luci-app-filebrowser-service`：在 **服务 → FileBrowser** 提供
  启用开关、端口、根目录、反向代理 Base URL、Shell 命令开关与直达链接
- FileBrowser 服务默认启用并开机自启
- 修复 `luci-app-homeproxy` 与 sing-box 变体的 Kconfig 递归依赖
  （`+sing-box` 改为普通运行依赖，避免 sing-box / sing-box-tiny 互相选择）
- 其余 8 项预装功能与 v0.9.1-beta 保持一致

## v0.9.0-beta

### 新增预装功能

固件默认集成以下软件包，全部随系统启动即用：

| 功能 | 包名 | 用途 |
| --- | --- | --- |
| HomeProxy | `luci-app-homeproxy` | 科学上网代理平台，sing-box 后端 |
| frpc | `frpc` `luci-app-frpc` | FRP 内网穿透客户端 |
| FileBrowser | `filebrowser` `luci-app-filebrowser` | Web 文件管理器 |
| rtp2httpd | `rtp2httpd` `luci-app-rtp2httpd` | 组播 RTP/RTSP → HTTP 流媒体服务（IPTV播放器） |
| Syncthing | `syncthing` `luci-app-syncthing` | P2P 文件同步 |
| Samba4 | `samba4-server` `luci-app-samba4` | Windows 文件共享 |
| EasyTier | `easytier` `luci-app-easytier` | 去中心化 Mesh VPN |
| Mesh 组网 | `luci-app-mesh` | IEEE 802.11s / batman-adv 无线组网管理 |

### 变更

- 新增 rtp2httpd IPTV 流媒体服务，Web 播放器标题"IPTV播放器"
- 新增 HomeProxy 代理平台（sing-box v1.14.0 后端）
- 新增 FRP 内网穿透（frpc v0.71.0）
- 新增 FileBrowser 文件管理器（v2.43.0，预编译 arm64）
- 新增 Syncthing P2P 文件同步（v2.1.3）
- 新增 Samba4 Windows 文件共享（v4.24.5）
- 新增 EasyTier Mesh VPN（v2.7.0，预编译 aarch64）
- 新增 Mesh 组网管理界面（batman-adv + 802.11k/v 漫游引导）
- 新增 ucode-mod-digest 模块支持（HomeProxy 依赖）
- 更新预装依赖配置，涵盖所有新增功能的运行时依赖


## v0.8.4-beta

- 修复硬件流量卸载时可能触发的内核崩溃和自动重启。
- 修复 Wi-Fi 发送描述符过早复用导致的无线收发卡住问题。
- 修复双频扫描信号全部显示 -256 dBm，改为上报真实信号强度。
- 修复 DFS / 160 MHz 下 5 GHz 扫描空白，支持确认后暂停 AP 扫描并自动恢复。
- 修复无线扫描提示和按钮错位，简化操作提示。

## v0.8.3-beta

- 优化双频 Wi-Fi 硬件加速与数据收发，提升单向和双向吞吐。
- 改进无线信号和接收稳定性，修复切换带宽后的接收异常。
- 修复无线省电、重连和漫游时可能出现的丢包或连接异常。
- 修复无线关闭时无法扫描周边网络的问题。
- 修复本机接收 5 GHz UDP 突发流量时可能丢包的问题。
- 修复部分网桥和 VLAN 场景下的 PON 业务及硬件转发异常。
- 修复切换 PON 协议时未自动读取本机 MAC 导致初始化失败的问题。
- 校正两种机型的 LAN1–LAN4 与机身标号，2.5G 版蓝口为 LAN1；升级后网口配置按新的机身编号生效。
- 修复 2.5G 版旧配置升级时的网口引用问题。
- 修复部分原厂 Active Ethernet 设备首次迁移时无法正常启动的问题。
- 修复安装部分 LuCI 插件后页面无法正常显示的问题。

## v0.8.2-beta

### 无线与硬件加速

- 双频无线采用对称双 PE 路径：上行 PE0 接收、PE1 处理；下行 PE1 选包聚合、PE0 构建发送描述符。
- 更新黑白架构图，标明对称数据路径和缓冲回收分工。
- 限制 PN/SN 快照尝试次数，退出锁保护后重试，修复同步时无限等待。
- 修复 RX DMA 标签未就绪时的中断重启，完善 RDU 和接收批次衔接。
- RXBD 按批次归还，完善无线启停、BA 会话切换及缓冲所有权交接。
- 修复 NI 预取描述符过早复用，保留末两项描述符及其载荷。
- 统一 ARM 与 PE 的 QM 缓冲布局、报文偏移和长度边界，修正 EQ/EPP AXI 属性及队列信用配置。
- 提前归还 NI 接收信用，修复接收环快照时序和 TCP/UDP 硬件校验状态处理。
- 修复跨 TID 重排序、捕获批次衔接及控制帧穿插时的快路径处理。
- 优化批次内目的站点查找和空接收队列调度。
- 补齐 HT/VHT RX LDPC 能力，修正 RTL8852C RFE54 的 LNA 待机配置。
- 修复 Wi-Fi 接口标识和 IPv4/IPv6 硬件流表匹配。
- 完善 160 MHz DFS 子频段过滤、CAC 状态和动态检测参数。
- 调整 NI 中断与无线接收的 CPU 分配，减少额外 RPS 转发。

### 有线、PON 与系统

- 2.5G LAN4 改为异步初始化，修复接口提前打开时的 RTNL 死锁。
- 对齐原厂 S3 PHY 下电位掩码，保留 PCIe/USB 控制位，补齐两种机型的端口隔离与速率切换检查。
- 恢复 L2QM 端口私有缓冲预留，改善共享缓冲拥塞时的收发。
- 修复 VLAN 接口加入网桥后本地 PON 业务匹配失效。
- 将光学及无线校准链接预置到固件，修复只读根文件系统下的校准加载。
- 修复 CPU 调频错误处理、并发访问及同频率重试。
- 修复发射功率 0 dBm 设置、设置失败上报及未知功率显示。
- 固定平台定制软件包版本，避免升级覆盖 LuCI、无线和功率适配。
- 补充 APK 架构兼容说明。

### 构建与测试

- 构建时从当前源码生成 PE 固件，同步内核、驱动和软件包版本。
- 增加原厂寄存器、缓冲归还、双 PE 交接和报文完整性检查。
- 完善 TCP/UDP 测试端点及双向 GRO 处理，隔离造流量进程与 NI 接收核。
- 补齐 LAN 异步初始化、QSPI 和百兆链路的 GitHub Actions 检查。
- 完成单流、双流及双向 TCP/UDP 实机测试，更新吞吐、丢包、RDU 和长尾记录。
- 长期稳定性：待测试。

### 存储扩容

- 全千兆版和 2.5G 版增加单系统存储布局，移除原厂系统卷，剩余空间分配给 OpenWrt。
- 原厂配置、应用数据及校准保存为两份压缩副本，保留 MAC、SN 和设备授权信息。
- 支持迁移中断恢复、升级配置恢复及工厂数据备用副本读取。
- 修复首次迁移缺少 UBI 设备节点而进入 failsafe 的问题。
- 修复 GPON/XG-PON/XGS-PON 配置中 EPON 身份表为空时的工厂数据导入。
- 全千兆版实机 Overlay 容量约 188.7 MiB、可用约 183.8 MiB；2.5G 版模拟可用约 191.1 MiB，实机待测试。

## v0.8.1-beta

- 修复 2.5G 版升级时误报 invalid sysupgrade file 的问题。
- 修复 2.5G 版蓝口连接百兆网卡时有链路却无法收发、获取 IP 的问题。
- 增加 OMCC 版本选择，支持默认 0xb0 与兼容模式 0x86。
- 增加独立的 Class 332 增强认证开关，默认保持启用。

## v0.8.0-beta

- 同一镜像兼容全千兆版和 2.5G 口版，两种机型都提供四个 LAN 口。
- 网口统一为 LAN1–LAN4；2.5G 版最左侧蓝口对应 LAN4。
- 修复 RTL8221B 冷启动和 HiSGMII 初始化，包括应答超时后的请求释放。
- 单个网口初始化失败不再拖掉全部网口；灯控、诊断或无线通知器出错也不会撤销有线接口。
- 修正 2.5G 口的计数器、PON 统计和界面端口显示。
- 校正两种机型的 LAN、USB 灯位。
- 恢复 LAN 与双频 Wi-Fi 出厂 MAC。
- 补齐 WPA3/PMF 能力声明与管理帧保护。
- 修正 2.4 GHz HT40、HE40 配置，完善 DFS 停止与重新启用时的状态处理。
- 优化 Wi-Fi 硬件加速，5 GHz UDP 实测吞吐约 1.34 Gbps。
- 改进 PE 批量收发与 HE 聚合，减少无线传输开销。
- 修复无线入桥后的流表衔接和小包长度处理。
- 新增无线发射功率设置。
- 加入 CPU 调频页面，修正温度读取和平台信息显示。
- 重整 ONU 管理界面，集中展示线路、业务、加速和诊断状态。
- 集成 Argon 主题与简体中文。
- 处理升级后的 LuCI、Argon 资源缓存。
- 从原厂配置恢复 PON 模式及设备身份。
- 接入带签名校验的 OpenWrt 官方软件源，预装常用插件所需的内核模块和依赖。
- 调整可写数据卷，新装后可用空间约 34.6 MiB；保留原厂配置及回退所需卷。
- 支持原生 U-Boot 安装、标准 sysupgrade，以及早期 alpha 固件直接升级。
- 更新 Telnet 安装包和安装说明。
- GitHub Actions 支持同版本重新构建，并加入双板型端口、故障隔离和统计映射检查。

## v0.7.0-alpha

### 本版更新

- 同一固件兼容全千兆版和 2.5G 口版，修正网口初始化、协商及两种机型的指示灯。
- 修正 WPA3/PMF、2.4GHz HE40 配置及 LAN、双频 Wi-Fi 出厂 MAC 地址恢复。
- 修复无线入桥后的硬件卸载衔接、数据收发处理和 DFS 生命周期。
- 更新 ONU 管理界面，集成 Argon 主题及简体中文。

### 待验证与待处理

- 两种板型的冷启动、灯态、2.5G 持续双向收发及 WPA3/HE40 仍待实机验证。
- 开启 Wi-Fi 流量硬件加速后，Wi-Fi 最高吞吐只有约 500 Mbps，待进一步修复。

## v0.6.0-alpha

### 实测进展

- **XG-PON 线路 PPPoE 拨号成功，千兆带宽跑满，CPU 占用约 4.5%。** 以上为本次测试环境下的实测结果。

### 本版更新

- 修复 PPPoE/PON 双向硬件转发和小包封装异常，降低转发时的 CPU 开销。
- 修复 VLAN WAN 业务入口及防火墙流表的设备识别，完善 PPPoE 拨号与硬件卸载衔接。
- 网口统一命名为 `lan1`–`lan5`，PON 业务口改为 `pon0`；保留配置升级时自动迁移原有设备引用。
- 修正硬件转发流量统计，完善转发关闭、重新启用后的恢复。

### 已知问题与待验证项

- VLAN WAN 启动修复仍待重启实测。
- 2.5G 网口及 USB 面板指示灯状态异常，仍待排查。

## v0.5.0-alpha

- 新增原生指示灯和灯光开关，接入 PON、网口、USB 与双频 Wi-Fi 状态。
- 接入 USB 2.0/3.0、U 盘自动挂载及常见文件系统，完善 2.5G 网口。
- 修复保留配置升级后的指示灯初始化，完善 PON 认证灯态。
- 修复硬件转发初始化、流表匹配及 Wi-Fi 上行处理异常。

## v0.4.2-alpha

- 修复 PON 上行繁忙时的 VLAN 处理及 PPPoE 重试异常。

## v0.4.1-alpha

- 修复 PON 多业务及 VLAN 处理异常
- 修复 Wi-Fi 自动选信道失败
- 无线默认地区调整为中国

## v0.4.0-alpha

- 新增 5 GHz Wi-Fi 160 MHz 支持，已实测双天线连接；完善信道切换和雷达避让。
- 优化 Wi-Fi 收发和双向硬件加速，修复暂停传输、省电及加密密钥更新时的数据处理问题。
- 加入无线温度监测和自动校准。
- 完善各类 PON 模式的认证、业务配置及切换流程，修复原厂配置读取和不同模式相互影响的问题。
- 改进光纤短时断线及设备异常后的恢复，修复重新连接时业务配置、加密和硬件转发的衔接问题。
- 增加光口故障监测、异常发光保护和断电通知的驱动支持。
- 修正内存启动镜像的大小检查，补充原厂 USB 识别与挂载分析，以及 PON/Wi-Fi 测试工具。

## v0.3.1-alpha

- 光学、射频校准数据改为每次启动从原厂配置卷加载到 `/tmp`，修复读取失败后沿用旧校准文件的问题。
- 补充原厂系统槽、配置卷保留和校准数据自动加载说明。

## v0.3.0-alpha

- 修复启动时射频校准数据未及时加载，导致找不到 Wi-Fi 设备、无线页面出现 404 的问题。
- 优化双频 Wi-Fi 6 与双向硬件加速的数据收发、动态速率和省电调度。
- 完善 PON 的 OMCI 业务配置、VLAN 映射及硬件转发联动。
- 改进 PON、网络转发和 PCIe 的启停与资源管理。
- 重整 PON 管理页面，集中展示线路、认证和业务状态，保留原生 OpenWrt 网络配置入口。
- 改进自定义软件包选择、增量构建同步和 GitHub Actions 发布流程。

PON 各模式的 OLT 互通与 Wi-Fi 兼容性待测试；持续高负载丢包待优化。各项进度与安装方法见 README。
