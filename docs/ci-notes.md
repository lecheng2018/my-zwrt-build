# CI 踩坑记录

## 2026-12-22 · 配置校验正则漏字符导致 19 个包"被丢掉"（实为误报）

**现象**：选包后的第一次构建（run `50991138528`）在 `Apply .config` 步骤失败，报

```
丢失: CONFIG_PACKAGE_luci-app-fwupdate
丢失: CONFIG_PACKAGE_kmod-usb-net-rtl8152
丢失: CONFIG_PACKAGE_arp-scan
... 共 19 条
```

但存活的只有 `iperf3 / htop / iftop / nano / curl`。

**误诊过程**：一度以为是 `make defconfig` 把不满足依赖的包静默关掉，或 kconfig 的
`recursive dependency detected`（dnsdist / snort3 / wechat / knot-resolver / openappid，
这 6 条在基线 run 1 里同样存在、与本次无关）。加了 `dry_run` 输入 +
`Diagnostics (dry_run)` 步骤（失败也执行）后取到真相：

```
===== 我方选中符号在 .config 中的实际值 =====
PACKAGE_luci-app-fwupdate     CONFIG_PACKAGE_luci-app-fwupdate=y
PACKAGE_kmod-usb-net-rtl8152  CONFIG_PACKAGE_kmod-usb-net-rtl8152=y
...
```

即 `make defconfig` **完全正常**，所有包都在 `.config` 里 =y。

**真因**：校验脚本自己的解析正则写窄了：

```python
m = re.match(r'^(CONFIG_[A-Za-z0-9_]+)=(.*)$', line.strip())
```

Kconfig 符号名允许 `-`（和 `.`）。`CONFIG_PACKAGE_luci-app-fwupdate`、
`CONFIG_PACKAGE_kmod-usb-net-rtl8152`、`CONFIG_PACKAGE_arp-scan` 这些含 `-` 的符号
全都没被 `got` 收进去 → 一律被当成"丢失"；恰好名字不含 `-` 的 `iperf3/htop/iftop/nano/curl`
才能匹配上，所以只有它们"存活"。

**修复**：

```python
m = re.match(r'^(CONFIG_[A-Za-z0-9_.\-]+)=(.*)$', line.strip())
```

修完重跑（run `51005670765`），`Apply .config` 一步即通过。

**教训**：
1. 校验脚本本身也要回归测试——用 `.config` 的真实符号格式（含 `-`）跑一遍再上线。
2. 「失败信息要能自证」：把 `make defconfig` 的输出 `tee` 到日志、让诊断步骤在失败时也执行，
   否则只剩一个结论（"丢了"）而没有证据（"丢没丢、丢在哪"）。
3. 上游 feed 的 `recursive dependency detected` 报错是常态噪声（run 1 基线同样有 6 条），
   不要拿它当根因。

## 排障用的两个工作流入口

- `build-zwrt.yml` 的 `dry_run=true`：只跑到 `make defconfig` + 打印符号解析诊断，不编译（约 5 分钟）
- `debug-config.yml`：独立的极简版 defconfig 排查（不装全套依赖、不动缓存），用于对照
