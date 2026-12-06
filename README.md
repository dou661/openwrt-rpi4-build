# openwrt-rpi4-build
# OpenWrt 自编译固件（树莓派 4）

基于官方 [OpenWrt](https://github.com/openwrt/openwrt) `master` 分支的 GitHub Actions 云端编译项目，适配树莓派 4（bcm2711）。

## 使用方法

1. 右上角 **Fork** 到自己的 GitHub 账号。
2. 进入 **Actions** 页面，启用 Workflows。
3. 点击 **Build OpenWrt (Raspberry Pi 4)** → **Run workflow** → 选择分支 → **Run workflow**。
4. 编译约 1~2 小时后，在运行页底部 **Artifacts** 下载 `openwrt-rpi4`。
5. 解压得到 `*.img.gz`，用 balenaEtcher / Raspberry Pi Imager 烧录到 SD 卡（建议 8GB+）。

## 烧录与启动

- 烧录工具：[balenaEtcher](https://etcher.balena.io/) 或官方 [Raspberry Pi Imager](https://www.raspberrypi.com/software/)。
- 首次启动树莓派 4 默认 LAN 地址为 `192.168.1.1`，用户 `root`，无密码。
- 连接方式：树莓派 4 网口接电脑，或接显示器 + 键盘操作。

## 常见问题

- **WiFi**：树莓派 4 的博通 WiFi 在 OpenWrt 下可作为 AP 使用（性能一般），建议有线为主。
- **扩容根分区**：烧录后首次启动 OpenWrt 会自动扩展到整个 SD 卡。

## 更换树莓派版本

- 树莓派 3B/3B+：把 `CONFIG_TARGET_bcm27xx_bcm2711` 改为 `bcm2710`，`DEVICE_rpi-4` 改 `rpi-3` / `rpi-3b-plus`。
- 树莓派 Zero 2 / 4B 同用 bcm2711 目标。
