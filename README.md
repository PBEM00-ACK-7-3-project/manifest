# 把 OPPO R17 加入 LineageOS 源码树

[`pbem00.xml`](pbem00.xml) 是一份 **本地 manifest**。它补充 PBEM00 的三个设备项目，并在平台原路径替换 TinyALSA 新版源码，需要配合已经初始化的 LineageOS 24.0 源码树使用，不能代替平台 manifest。

| 源码树中的路径 | 仓库 | 用途 |
| --- | --- | --- |
| `device/oppo/PBEM00` | [android_device_oppo_PBEM00](https://github.com/PBEM00-ACK-7-3-project/android_device_oppo_PBEM00) | 产品、板级配置和 HAL |
| `vendor/oppo/PBEM00` | [proprietary_vendor_oppo_PBEM00](https://github.com/PBEM00-ACK-7-3-project/proprietary_vendor_oppo_PBEM00) | 厂商文件和源码组件 |
| `device/oppo/PBEM00-kernel` | [sdm670-kernel-prebuilts](https://github.com/PBEM00-ACK-7-3-project/sdm670-kernel-prebuilts) | `Image.gz` 和 `dtbs/soc.dtb` |
| `external/tinyalsa` | [android_external_tinyalsa](https://github.com/PBEM00-ACK-7-3-project/android_external_tinyalsa) | 新版 `libtinyalsa` 完整源码与 mixer 初始化修复 |

四个项目均跟踪 `lineage-24.0` 分支，**没有锁定到某一次提交**。[内核源码](https://github.com/PBEM00-ACK-7-3-project/android-linux-7.3-kernel-sdm670) 单独检出和构建。

## 添加清单

在装有 `repo`、Git 和 `curl` 的 Linux 环境中，进入 LineageOS 源码树根目录。先确认其他本地清单没有重复声明上述路径，已有的独立 Git 工作树也不要直接覆盖。

```sh
(
  set -eu
  test -d .repo || { printf '请先进入已初始化的源码树。\n' >&2; exit 1; }
  dir=.repo/local_manifests
  mkdir -p "$dir"
  tmp=$(mktemp "$dir/.pbem00.XXXXXX")
  trap 'rm -f "$tmp"' EXIT
  curl -fsSL https://raw.githubusercontent.com/PBEM00-ACK-7-3-project/manifest/main/pbem00.xml -o "$tmp"
  # 已有同名文件时停止，不覆盖本地修改。
  ln -T "$tmp" "$dir/pbem00.xml"
)
```

## TinyALSA 源码替换

平台项目 `LineageOS/android_external_tinyalsa` 被按名称和路径精确移除，再以 `external/tinyalsa` 路径加入新版完整源码仓。源码保留 AOSP `android-17.0.0_r1` 现代 TinyALSA 的历史和许可证，使用标准 `Android.bp` 构建；mixer 初始化修复直接体现在 C 源码中，不需要手工应用补丁。新版直接替换旧实现，不提供旧 ABI 兼容层，所有相关源码模块须使用新版头文件重新构建。平台已有的 `platform/external/tinyalsa_new` 映射不变，不由此清单覆盖。

标准库模块为 `libtinyalsa`，保留 host、vendor 和 product 变体；设备音频服务同时依赖匹配的 `libalsautils`，TinyALSA vendor 共享库安装到 `/vendor/lib64/libtinyalsa.so`。不使用私有运行库目录或重链接脚本。更换平台清单时，先核对被替换项目的名称与路径，不要通过忽略删除失败来掩盖项目变化。

## 只同步这四个项目

```sh
repo list | grep -E '^(device/oppo/PBEM00(-kernel)?|vendor/oppo/PBEM00|external/tinyalsa) : '
repo sync -c -j4 device/oppo/PBEM00 vendor/oppo/PBEM00 device/oppo/PBEM00-kernel external/tinyalsa
```

`repo list` 应显示表中的四条路径。如果出现 `duplicate path`，先检查 `.repo/local_manifests/` 中的重复声明，不要靠强制同步解决。上面的命令不会补齐缺失的 Android 平台源码。

## 记录本次检出

```sh
for p in device/oppo/PBEM00 vendor/oppo/PBEM00 device/oppo/PBEM00-kernel external/tinyalsa; do
  printf '%s  ' "$p"
  git -C "$p" rev-parse HEAD
done
```

需要复现某次集成时，请一并保存平台版本和这四条提交号。清单使用复制方式安装；更新时先比较仓库中的 XML 与本地副本，再决定是否替换。
