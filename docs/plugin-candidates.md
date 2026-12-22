# star_sg350h 可带插件候选清单（供挑选）

> 依据：fxfall/ZWRT `next`（当前 HEAD `94fd828`）源码树 + 四个 feed 固定提交
> （luci `f912581` / packages `3f37537` / routing `bfe1c69` / telephony `c58ec5a`）实际存在的包名逐一核对。
> 选中后写进 `configs/my.config`：`CONFIG_PACKAGE_<包名>=y`（一条一行）。
> `CONFIG_LUCI_LANG_zh_Hans=y` 由 `default-settings` 默认拉起，**加一个 luci-app 会自动带上它的简体中文翻译包**，不用单列 i18n。

## 0. 机型默认已经带的（不用选）

- **NPU / 硬件加速**：`kmod-zte-npu` `kmod-npu-tun` `kmod-zte-fnoffload` `kmod-nf-flow` `kmod-nft-offload` `kmod-nft-compat` `kmod-tcp-bbr` `kmod-nft-xfrm`
- **PON 管理**：`zte-pon-tools` + `luci-app-zte-pon`（+中文）
- **硬件 QoS**：`npu-qos` `sqm-npu-policy` + `luci-app-zte-sqm`（+中文）
- **硬件加密 / 安全**：`zx-sec-ctl` `kmod-tls` `libopenssl-devcrypto` `openssl-util` `kmod-crypto-*`（AES/SM4/SHA 全套）`kmod-ipsec*` `xfrm` `luci-proto-xfrm`
- **VPN 协议**：`kmod-wireguard` + `wireguard-tools` + `luci-proto-wireguard`；`ds-lite` `6in4` `6rd` `gre` `wireguard-tools`；`luci-proto-ipv6` `luci-proto-gre`
- **网络基础**：`dnsmasq-full` `firewall4` `nftables-json` `ip-full` `ip-bridge` `ppp` `ppp-mod-pppoe` `odhcpd-ipv6only` `odhcp6c` `dropbear` `uhttpd`(+ubus/ucode) `openssh-sftp-server` `mdio-tools` `i2c-tools` `ethtool` `mtd` `ubi-utils` `nand-utils`
- **USB**：`kmod-usb-core` `kmod-usb-storage` `kmod-usb-storage-uas` `kmod-loop` `kmod-usb-ledtrig-usbport`
- **LuCI / 系统**：`luci-base` `luci-mod-admin-full` `luci-app-firewall` `luci-theme-design` `luci-theme-bootstrap` `autocore` `cpufreq` `luci-app-cpufreq`

---

## A. ZWRT 仓库自带可选插件（`package/zte`、`package/fxfall`、`package/utils`）

| 编号 | 包名 | 说明 |
|---|---|---|
| A1 | `luci-app-fwupdate`（+`fwupdate`） | 检测本仓库 Releases 并在线升级固件（刷好之后靠它 OTA，**强烈建议**） |
| A2 | `luci-app-zte-audit`（+`zte-audit`） | NPU 协同 L7 审计：TLS SNI（含后量子分片）、HTTP Host、QUIC 解密，UBIFS 快照持久化；不启用零开销 |
| A3 | `luci-app-zte-iptv`（自动带 `zte-iptv-omcproxy` `zte-iptv-msd`） | IPTV 专网持久 PPPoE / 纯二层桥（zfp-l2b）/ IGMPv2-v3 & MLDv2 组播代理 / 组播转 HTTP 单播 |
| A4 | `luci-app-prism` | Prism 智能分流 + NPU TUN 直通（透明代理控制面，联动 `kmod-npu-tun`） |
| A5 | `luci-app-flowproxy` | FlowProxy 分流 + 4KiB 共享内存遥测面板 |
| A6 | `luci-app-lumen` | 纯 C 轻量网关：DDNS + ACME 证书 + 反向代理 + 端口转发 |
| A7 | `dae`（可选 `luci-app-dae` 面板） | eBPF 透明代理核心 v2.1.1 |
| A8 | `mcfast` | eBPF 组播入口高速转发 |
| A9 | `luci-app-lxc`（+`lxc`） | LXC 容器 Web 管理（512M 内存，谨慎） |
| A10 | `luci-theme-aerowrt` | AeroWRT 主题 |
| A11 | `luci-app-zmesh`（+`zmesh` 等） | EasyMesh 主控（本机无 Wi-Fi，**不建议**） |

---

## B. 官方 feeds 常用 LuCI 插件（自动拉后端依赖）

| 编号 | 包名 | 说明 / 备注 |
|---|---|---|
| B1 | `luci-app-ttyd` | 网页终端（应急/救砖必备，+`ttyd`） |
| B2 | `luci-app-package-manager` | apk 软件包管理 GUI |
| B3 | `luci-app-nlbwmon` | 按设备/接口流量统计 |
| B4 | `luci-app-statistics` | collectd 系统监控图表（体积偏大） |
| B5 | `luci-app-vnstat2` | vnStat2 流量图 |
| B6 | `luci-app-adguardhome` | AdGuard Home 面板（Go 编译，首次很慢；NAS 已有 AGH 注意重复） |
| B7 | `luci-app-adblock-fast` | dnsmasq 广告过滤（轻量，推荐） |
| B8 | `luci-app-smartdns` | SmartDNS 本地 DNS 分流 |
| B9 | `luci-app-https-dns-proxy` | DoH 客户端 |
| B10 | `luci-app-nextdns` | NextDNS 客户端 |
| B11 | `luci-app-unbound` | 递归 DNS |
| B12 | `luci-app-banip` | IP 黑名单封禁 |
| B13 | `luci-app-upnp` | UPnP/NAT-PMP 端口映射（+`miniupnpd`） |
| B14 | `luci-app-ddns` | 动态域名（+`ddns-scripts`） |
| B15 | `luci-app-wol` | 网络唤醒 |
| B16 | `luci-app-watchcat` | 断网/挂死自动重启 |
| B17 | `luci-app-arpbind` | 静态 ARP / IP-MAC 绑定 |
| B18 | `luci-app-commands` | 自定义命令按钮 |
| B19 | `luci-app-acme` | Let's Encrypt 证书申请 |
| B20 | `luci-app-mwan3` | 多拨 / 多 WAN 负载均衡 |
| B21 | `luci-app-pbr` | 策略路由 |
| B22 | `luci-app-sqm` | CAKE SQM（与 ZWRT `npu-sqm` 定位重叠，二选一） |
| B23 | `luci-app-homeproxy` | 新一代透明代理平台（sing-box 内核，ARM64 优化） |
| B24 | `luci-app-passwall` | PassWall |
| B25 | `luci-app-openclash` | OpenClash（无中文 po） |
| B26 | `luci-app-daed` | dae 仪表盘 |
| B27 | `luci-app-zerotier` | ZeroTier 组网 |
| B28 | `luci-app-tailscale-community` | Tailscale |
| B29 | `luci-app-openvpn` | OpenVPN 客户端/服务端 |
| B30 | `luci-app-ipsec-vpnd` 或 `luci-app-strongswan-swanctl` | IPSec VPN 服务端 |
| B31 | `luci-app-frpc` / `luci-app-xfrpc` / `luci-app-cloudflared` | 内网穿透 |
| B32 | `luci-app-samba4` | SMB 共享（+`samba4-server`） |
| B33 | `luci-app-ksmbd` | 内核 SMB（另一种实现，二选一） |
| B34 | `luci-app-nfs` | NFS 服务 |
| B35 | `luci-app-diskman` / `luci-app-hd-idle` | 磁盘/分区管理、硬盘休眠 |
| B36 | `luci-app-minidlna` | DLNA 媒体服务 |
| B37 | `luci-app-aria2` / `luci-app-qbittorrent` / `luci-app-transmission` | 下载（512M 内存慎用） |
| B38 | `luci-app-openlist` / `luci-app-filebrowser-go` / `luci-app-filemanager` / `luci-app-dufs` | 网盘 / 文件管理 |
| B39 | `luci-app-rclone` / `luci-app-syncthing` | 云盘挂载 / 同步 |
| B40 | `luci-app-dockerman` | Docker 面板（+`dockerd`，512M 内存非常吃紧） |
| B41 | `luci-app-msd_lite` / `luci-app-udpxy` / `luci-app-rtp2httpd` | 组播转 HTTP 单播（IPTV 播放器用） |
| B42 | `luci-app-nut` | UPS 监控 |
| B43 | `luci-app-ser2net` | 串口转网络 |
| B44 | `luci-app-mosquitto` | MQTT 服务 |
| B45 | `luci-app-softethervpn` / `luci-app-ocserv` / `luci-app-microsocks` / `luci-app-gost` / `luci-app-sshtunnel` / `luci-app-nps` / `luci-app-rustdesk-server` | 各类 VPN / 代理 / 隧道 / 远控 |
| B46 | `luci-app-modemband` / `luci-app-3ginfo-lite` / `luci-app-sms-tool-js` | USB 蜂窝模块（信号/短信） |
| B47 | `luci-app-irqbalance` / `luci-app-ramfree` / `luci-app-cpulimit` | 性能小工具 |
| B48 | `luci-app-keepalived` / `luci-app-apinger` / `luci-app-lldpd` | 高可用 / 链路探测 / LLDP |
| B49 | `luci-theme-argon` / `luci-theme-footstrap` / `luci-theme-material` | 额外主题 |

---

## C. kmod / 驱动 / 小工具（要外设才选）

| 编号 | 包名 | 说明 |
|---|---|---|
| C1 | `kmod-usb-net-rtl8152` | USB 千兆/2.5G 网卡（RTL8152/8153/8156） |
| C2 | `kmod-usb-net-rndis` `kmod-usb-net-cdc-ncm` `kmod-usb-net-cdc-ether` | 手机 USB 共享 / 蜂窝网卡 |
| C3 | `kmod-usb-serial-option` `uqmi` `umbim` | 4G/5G 无线模块拨号管理 |
| C4 | `kmod-fs-ext4` `kmod-fs-vfat` `kmod-fs-exfat` `kmod-fs-ntfs3` | 挂 U 盘 / 移动硬盘 |
| C5 | `kmod-usb-storage-extras` | 更多 USB 存储设备 |
| C6 | `iperf3` `htop` `iftop` `nano` `curl` `arp-scan` | 诊断小工具 |

---

## 参考组合

- **方案 甲｜日常稳**：`A1 B1 B2 B3 B7 B13 B14 B15 B16`
- **方案 乙｜+ 网络观测与可维护性**：甲 + `B4 B5 B18 B19 B12 B21 B41`
- **方案 丙｜全功能**：乙 + `A2 A3 A4 A6 B23 B32 B38 B39`（体积/编译时间明显上升）
