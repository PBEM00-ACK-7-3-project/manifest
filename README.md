# PBEM00 LineageOS 24.0 仓库清单

本仓提供 OPPO R17（PBEM00）LineageOS 24.0 构建使用的本地 manifest，将设备树、vendor 仓和内核预编译件映射到源码树的固定路径。平台与 LineageOS 代码由上游 manifest 管理，本仓只包含本项目的三个仓库。

## 仓库

| 仓库 | 检出路径 | 说明 |
|---|---|---|
| `android_device_oppo_PBEM00` | `device/oppo/PBEM00` | 设备树、板级配置与 HAL 源码 |
| `proprietary_vendor_oppo_PBEM00` | `vendor/oppo/PBEM00` | 原厂提取件与 `opensource/` 下的源码构建组件 |
| `sdm670-kernel-prebuilts` | `device/oppo/PBEM00-kernel` | 预编译内核 `Image.gz` 与设备树 `dtbs/soc.dtb` |

`sdm670-kernel-prebuilts` 固定检出到 `device/oppo/PBEM00-kernel`，设备树 `Android.mk` 按该路径引用内核与设备树文件。

内核源码单独维护在 [android-linux-7.3-kernel-sdm670](https://github.com/PBEM00-ACK-7-3-project/android-linux-7.3-kernel-sdm670)，不随 ROM 树同步。

## 同步源码

在 LineageOS 24.0 源码树根目录执行：

```sh
repo init -u https://github.com/LineageOS/android.git -b lineage-24.0 --git-lfs
git clone https://github.com/PBEM00-ACK-7-3-project/manifest .repo/local_manifests
repo sync -c --force-sync --no-clone-bundle --no-tags -j$(nproc)
```

`repo` 会自动读取 `.repo/local_manifests/` 下的 `pbem00.xml`。清单更新后，在该目录执行 `git pull` 并重新 `repo sync`。

## 构建

```sh
source build/envsetup.sh
lunch lineage_PBEM00-userdebug
m bacon
```

构建目标为 `lineage_PBEM00`，可选变体 `user`、`userdebug`、`eng`。产物位于 `out/target/product/PBEM00/`。

## 相关仓库

- [android_device_oppo_PBEM00](https://github.com/PBEM00-ACK-7-3-project/android_device_oppo_PBEM00)：设备树与板级组件说明
- [proprietary_vendor_oppo_PBEM00](https://github.com/PBEM00-ACK-7-3-project/proprietary_vendor_oppo_PBEM00)：vendor 文件与源码交付规则（`CONTRIBUTING.md`）
- [android-linux-7.3-kernel-sdm670](https://github.com/PBEM00-ACK-7-3-project/android-linux-7.3-kernel-sdm670)：7.3 内核源码
- [sdm670-kernel-prebuilts](https://github.com/PBEM00-ACK-7-3-project/sdm670-kernel-prebuilts)：预编译内核与设备树
