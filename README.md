# di-codex-update

「暗黑不朽图鉴」（di-codex）的**自更新资产仓库**，与代码仓库分开存放。

程序按 `update.json` 清单自我更新：读清单 → 比版本 → 下载变化的部分 → 校验 SHA-256 → 替换 → 重启。

## 目录

```
update.json                     当前版本的清单（程序默认入口）
history/update-<版本>.json      每次发布的清单存档（回滚用）
di-codex-<v>-exe.zip            程序本体
di-codex-<v>-data-<指纹>.zip    图鉴数据（seed.json，纯文本）
assets-<块名>-<指纹>.zip        图标资源，按目录分块
```

## 分块策略

图标资源按 `assets/` 下的**子目录**分块，单块超过 40 MB 再按文件名哈希拆成几块：

| 块 | 体积 |
|---|---|
| `cbg/essence/part1..4` | 121 MB → 拆 4 块，最大 33 MB |
| `cbg/inventory` | 36 MB |
| `legendgear` | 28 MB |
| `icons` | 12 MB |
| `cbg/shizhuang` | 6.4 MB |
| 其余 13 块 | 各 < 4 MB |

程序在本地 `assets/VERSION` 里按块记账，只下变了的那几块。

## 保留策略（控制仓库体积）

- **文本类全留**：`seed.json` 数据包只有 ~166 KB，exe 包 ~3.5 MB，历史全部保留，可回滚到任意旧数据
- **图片类只留最近两代**：`assets-*` 是体积大头，发布时用 `--keep 2 --prune` 清掉更早的
- 历史清单永久保留在 `history/`

## 发布新版本

在 di-codex 代码仓库里：

```bash
tools\build.ps1                                                  # 构建 dist/
python tools/make_update.py 0.9.0 --publish <本仓库路径> --keep 2 --prune
```

## 镜像

程序内置多个镜像并按顺序探测（Gitee 主源 → jsDelivr / gitmirror / ghproxy → GitHub 源站），
第一个可用的就用。任一镜像能访问到本仓库的 `update.json` 即可。

## 校验

清单里每个包都带 `sha256` 与字节数，程序下载后先校验再解包；解包时拒绝绝对路径与 `..`，
并逐个文件校验 zip 内的 CRC32。
