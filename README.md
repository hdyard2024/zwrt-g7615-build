# ZWRT G7615 固件自动编译

本仓库是 **ZTE ZXHN G7615 V1 电信版（ZX279132）** 的 ZWRT 固件自动化编译与发布仓库。仓库本身只保存差异化配置与少量附加文件，编译时从上游浅克隆源码，不整仓 fork。

## 项目上游

| 项 | 值 |
|---|---|
| 上游源码 | [fxfall/ZWRT](https://github.com/fxfall/ZWRT) 的 `master` 分支 |
| 上游架构 | **NNP**（单体 `kmod-nnp` + 独立微码 `nnp.bin` / `nnp-eth.bin`，direct-FT v5 三层卸载） |
| 上游文档 | [README](https://github.com/fxfall/ZWRT/blob/master/README.md)、[刷机须知](https://github.com/fxfall/ZWRT/blob/master/docs/flashing/README.md)、[G7615 TTL 刷机](https://github.com/fxfall/ZWRT/blob/master/docs/flashing/ttl-flash-g7615.md) |
| 历史说明 | 旧 `next` 分支（ZFP V4.0，23 个内核 NPU 补丁）已于 2026-12-31 被上游删除；本仓库同日从 `next@0202a35` 迁移至 `master`。新旧架构内核栈不同，**不能直接互刷回退** |

## 目标设备与编译配置

- 目标：`CONFIG_TARGET_zte_zx279132_DEVICE_zte_g7615`，对应上游 `Device/zte_g7615`（Syzygy `prod-single-104`，`kernel 12M` + `rootfs 104M` + `rootfs_data 125M` 布局）。
- 现网设备需为 **Syzygy U-Boot**；原厂 U-Boot 2016.01 会被 `platform.sh` 拒绝直刷以防软砖。
- 内置插件：`luci-app-zte-sqm`、`luci-app-fwupdate`、`luci-app-zte-iptv`；开启 ccache。

## 仓库结构

| 路径 | 用途 |
|---|---|
| `configs/g7615.config` | 机型与插件配置 |
| `files/etc/sqm-npu/oaf.db` | 编译时注入固件的 SQM/NPU 分类库 |
| `.github/workflows/build-zwrt.yml` | 定时检查、编译、发布与清理 |

## 构建与发布规则

- **定时**：`cron: '17 18 * * *'` = UTC 18:17 = 北京 02:17（非整点错峰）。`check` job 比对上游 `master` 最新 7 位 SHA 与最近 release body 中的 `Source`，无新提交则跳过编译。
- **手动触发**（`workflow_dispatch`）：`config_file`（默认 `configs/g7615.config`）、`enable_ccache`（默认 true）、`all_kmods`（默认 false）。
- **流程**：浅克隆 `master` → 注入 `/etc/config/fwupdate`（指向本仓库）与 `oaf.db` → 更新 feeds → `make defconfig` → ccache/dl 缓存 → 编译 → 校验产物内 `version.buildinfo` → 从 `bin/targets/zte/zx279132/` 收集镜像与 `sha256sums` 并发布 Release。
- **保留策略**：发布后按 `published_at` 倒序仅保留最新 **5 个** release 及其 tag。

## 固件内在线升级

固件预置 `luci-app-fwupdate` 与 `/etc/config/fwupdate`，自动检查本仓库 GitHub Releases 并调用 `sysupgrade` 升级。

## 刷机安全提示

- 上游 README 标注 `master` 仍处于测试阶段，`zte_g7615` 为测试中机型；主验证机为 G7615AV5。建议先用 `*-initramfs.itb` 内存引导验证（`zwrt-ppu-selftest --all`、PPPoE、IPTV、Wi-Fi），再落盘。
- 严禁擦除 `parameter tags`、`wlan`、`wlan_ext`、`usercfg`、`bbt_reserved`；电信 CT 光校准位于 `wlan` 分区，擦除后光口无法注册。
- `nnp-firmware` 微码使用 `LicenseRef-ZWRT-NNP-Firmware`：允许免费非商业使用与原样再分发，禁止商用、篡改与反编译。
- 请勿公开上传原厂完整闪存备份（含 SN、MAC、LOID、宽带密码与校准私密信息）。
