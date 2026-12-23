# 把 OPPO R17 加入 LineageOS 源码树

[`pbem00.xml`](pbem00.xml) 是一份 **本地 manifest**。它只补充 PBEM00 的三个项目，需要配合已经初始化的 LineageOS 24.0 源码树使用，不能代替平台 manifest。

| 源码树中的路径 | 仓库 | 用途 |
| --- | --- | --- |
| `device/oppo/PBEM00` | [android_device_oppo_PBEM00](https://github.com/PBEM00-ACK-7-3-project/android_device_oppo_PBEM00) | 产品、板级配置和 HAL |
| `vendor/oppo/PBEM00` | [proprietary_vendor_oppo_PBEM00](https://github.com/PBEM00-ACK-7-3-project/proprietary_vendor_oppo_PBEM00) | 厂商文件和源码组件 |
| `device/oppo/PBEM00-kernel` | [sdm670-kernel-prebuilts](https://github.com/PBEM00-ACK-7-3-project/sdm670-kernel-prebuilts) | `Image.gz` 和 `dtbs/soc.dtb` |

三个项目均跟踪 `lineage-24.0` 分支，**没有锁定到某一次提交**。[内核源码](https://github.com/PBEM00-ACK-7-3-project/android-linux-7.3-kernel-sdm670) 单独检出和构建。

## 添加清单

在装有 `repo`、Git 和 `curl` 的 Linux 环境中，进入 LineageOS 源码树根目录。先确认其他本地清单没有声明上述路径，已有的独立 Git 工作树也不要直接覆盖。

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

## 只同步这三个项目

```sh
repo list | grep -E '^(device/oppo/PBEM00(-kernel)?|vendor/oppo/PBEM00) : '
repo sync -c -j3 device/oppo/PBEM00 vendor/oppo/PBEM00 device/oppo/PBEM00-kernel
```

`repo list` 应显示表中的三条路径。如果出现 `duplicate path`，先检查 `.repo/local_manifests/` 中的重复声明，不要靠强制同步解决。上面的命令不会补齐缺失的 Android 平台源码。

## 记录本次检出

```sh
for p in device/oppo/PBEM00 vendor/oppo/PBEM00 device/oppo/PBEM00-kernel; do
  printf '%s  ' "$p"
  git -C "$p" rev-parse HEAD
done
```

需要复现某次集成时，请一并保存平台版本和这三条提交号。清单使用复制方式安装；更新时先比较仓库中的 XML 与本地副本，再决定是否替换。
