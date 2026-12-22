# my-zwrt-build

自用 ZWRT（fxfall/ZWRT）自动编译仓库 —— **STAR SG350H（ZX279133）**，按 [fxfall/ZWRT#269](https://github.com/fxfall/ZWRT/issues/269) 搭建。

```
my-zwrt-build/
├── configs/
│   └── my.config                  # 机型 + ccache + 插件清单
└── .github/
    └── workflows/
        └── build-zwrt.yml         # 同步上游 next → 编译 → 发布 Releases
```

## 用法

1. **Actions → Build ZWRT Firmware → Run workflow**
   - `config_file`：默认 `configs/my.config`
   - `enable_ccache`：默认开启（首次 45~90 分钟建缓存，之后 15~25 分钟）
   - `all_kmods`：默认关闭；勾选后会额外把全部 `kmod-*.apk` 打成 `zwrt-kmods-packages.tar.zst`（便于自建软件源）
   - `publish_release`：默认开启
2. 构建完成后在 **Releases** 取 `immortalwrt-zte-zx279133-star_sg350h-*`。

## 构建产物与刷机顺序（详见 ZWRT `docs/flashing/ttl-flash-sg350h.md`）

1. 先 TTL + TFTP 载入 `...-initramfs.itb`（内存引导包）进 U-Boot，或从官方固件直接刷
2. 在内存版里备份只读分区（`boot` / `others` / `parameter tags` / `GN25L95_datas`）
3. 再刷 `...-squashfs-sysupgrade.bin`（取消勾选"保留配置"）

> 已刷上 ZWRT 后升级：LuCI → 系统 → 备份与升级，直接上传新的 sysupgrade 包即可。

## 说明

- 已内置默认包：`zte-zx279133` target 默认的 NPU/硬件加密/PON 套件（`luci-app-zte-pon`、`luci-app-zte-sqm`、`luci-theme-design`、`dnsmasq-full`、`firewall4` 等），无需在 `my.config` 重复声明。
- 工作流在 `make defconfig` 之后会做一次**配置符号校验**：`my.config` 里点名的任何 `CONFIG_` 若被 defconfig 丢掉（包名写错 / 该包不适用于本机型），构建立即失败并列出，避免"静默少插件"。
- 上游 `next` 分支每次触发都会拉最新；要看某次固件对应的上游提交，看 Release 说明里的 SHA。
