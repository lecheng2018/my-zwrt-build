# 刷机与刷后配置（STAR SG350H / ZX279133）

固件来自本仓库 **Releases**，产物名形如：

| 文件 | 用途 |
|---|---|
| `zwrt-zte-zx279133-star_sg350h-initramfs.itb` | 内存引导包（U-Boot 里 TFTP 载入，不进 flash） |
| `zwrt-zte-zx279133-star_sg350h-squashfs-sysupgrade.bin` | 正式持久化固件（在内存版里刷，或 LuCI 里升级） |
| `zwrt-star_sg350h-squashfs-sysupgrade-<CODE>.bin` | 与上一行**内容完全相同**，只是文件名尾部带 `r<提交数>-<sha>`，专供 fwupdate 在线升级识别（`<CODE>` 见 Release 说明里的 "Version code"） |
| `zwrt-zte-zx279133-star_sg350h.manifest` | 固件包清单（能核对每个插件版本） |
| `sha256sums` / `SHA256SUMS.txt` | 校验和 |

> 名字注意：ZWRT 官方文档里写的是 `immortalwrt-…`，本仓库产物前缀是 **`zwrt-`**，其余一致。

## 一、首次刷机顺序（详见 ZWRT `docs/flashing/ttl-flash-sg350h.md`）

1. TTL（3.3V，115200 8N1，只接 TX/RX/GND）+ TFTP，U-Boot 里 `tftpboot 0x88000000 …-initramfs.itb` → `bootm 0x88000000`
2. 内存版里备份只读分区：`boot` / `others` / `parameter tags` / `GN25L95_datas`
3. 刷正式包：LuCI → 系统 → 备份与升级 → 上传 `…-squashfs-sysupgrade.bin`（**取消勾选"保留配置"**），或 `sysupgrade -n /tmp/…-sysupgrade.bin`
4. 首次重启串口出现 `search kernel0 image failed` 属正常（原厂 kernel0 空间已并入 211 MiB UBI）

## 二、刷后第一件事：把在线升级（A1 fwupdate）指向本仓库

```sh
uci set fwupdate.main.repo='lecheng2018/my-zwrt-build'
uci commit fwupdate
fwupdate check && fwupdate status     # 看 update 字段
```

- LuCI 里也有入口：**系统 → 固件升级**（`luci-app-fwupdate`）
- 判新旧依据：固件里 `DISTRIB_REVISION`（`/etc/openwrt_release`）与 Release 资产名尾部的 `r<数字>-<sha>` 比大小，只有带该后缀的那个 `.bin` 会被选中
- 版本号规则：`r<epoch秒>-<7位短sha>`（例：`r1797931554-9db8370`）。用 epoch 秒是因为浅克隆算不出上游提交数、GitHub API 又会限流，而 fwupdate 只要前缀数字单调递增即可
- 校验植入是否成功：`grep DISTRIB_REVISION /etc/openwrt_release` 应输出如 `DISTRIB_REVISION='r1797931554-9db8370'`
- 说明：`/etc/build.version`（即 Release 里的 `version.buildinfo`）仍显示 `r0-<sha>`，那是上游 `scripts/getver.sh` 在浅克隆下算的，只作记录，fwupdate 不看它
- 刷完最新版后 `fwupdate status` 的 `update` 应为 `current`；上游有新提交时再次触发 Actions 就会变成 `available`

## 三、各插件首次使用要点

| 插件 | 备注 |
|---|---|
| A2 `luci-app-zte-audit` | 默认不抓，在界面里开启；数据落 UBIFS 快照 |
| A3 `luci-app-zte-iptv` | IPTV 专网拨号 / 二层桥 / 组播代理 / 组播转 HTTP 分模式配，按运营商场景选 |
| A4 `luci-app-prism` | 需要自己的订阅/配置；依赖 `kmod-npu-tun`、`kmod-nft-tproxy/socket` 已随包编入 |
| A5 `luci-app-flowproxy` | 分流规则 + 遥测面板 |
| A6 `luci-app-lumen` | DDNS / ACME 证书 / 反代 / 端口转发（配置持久在 `/etc/config/lumen`） |
| A11 `luci-app-zmesh` + `zmeshd` `zmeshd-ir` `zmesh-ctl` | 本机无 Wi-Fi，只能做有线侧/跨平台漫游控制；不用可在 LuCI 停服务 |
| C1/C2/C3 w 组 kmod | 插上 USB 网卡 / 手机共享 / 蜂窝模块后 `ifstatus` 或 LuCI 接口页应能看到新接口 |
| C4 kmod-fs-* | `mount /dev/sda1 /mnt` 挂 U 盘（exfat/vfat/ext4/ntfs3） |
| C6 小工具 | `iperf3 -s`、`htop`、`iftop -i br-lan`、`arp-scan -l` 等 |
