# Flipper ESP32-C5 固件发布物

版本：**2.0.0-alpha.13**

本仓库只存放给最终用户的 **release** 二进制与文档，**不包含源码、构建密钥、明文固件或 dev 固件**。
dev 固件与 dev SDK 只在源码仓的 Release/CI artifact 中提供。

## 目录

| 目录 | 内容 |
|---|---|
| `firmware/` | 预加密 + Secure Boot V2 签名固件（`flipperc5-<ver>-firmware.bin`） |
| `sdk/` | FAP SDK（闭源固件配套开发包） |
| `sdcard/` | SD 卡基础资源包（动画 / 红外库 / 随包应用） |
| `apps/<分类>/` | 全部随包 FAP（含 `Debug`、`Examples`） |
| `fal/` | 插件（含 JS 模块） |

## 使用

1. **首次刷机**：`sdcard/` 解压到 FAT32 SD 卡根目录，按固件发布页说明烧录 `firmware/` 镜像。
2. **更新**：把 `firmware/flipperc5-<ver>-firmware.bin` 放到 SD 卡 `/ext/update/`，
   在 `设置 → 固件更新 → 从 SD 卡更新` 中选择安装（应用商店开发中）。
3. **开发 FAP**：解压 `sdk/`，运行 `./ufbt update` 安装工具链，然后 `./ufbt create APPID=myapp`。
4. 校验完整性：`sha256sum -c SHA256SUMS`。

> 固件镜像已签名并预加密，不能直接用 esptool 刷写到未量产开发板。
