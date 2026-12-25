# proot-desktop-assets

DSH 插件「手机桌面（dsh-proot-desktop）」的环境资产仓库。

插件的安装向导会从这里下载脚本、中文语言包和 noVNC，自动尝试国内加速通道（gh-proxy.com → ghfast.top → ghproxy.net → mirror.ghproxy.com → 直连）。

## 仓库结构

```
repo-assets/
├── scripts/
│   ├── start-desktop.sh      # 一键启动 Xvnc + 中文 XFCE 桌面
│   ├── install-desktop.sh    # 安装桌面环境（含全部 proot 兼容修复）
│   ├── install-firefox.sh    # 安装 Firefox（arm64 原生 + 中文）
│   └── install-spark.sh      # 安装星火应用商店
├── i18n/                     # 25 个 XFCE 组件的中文翻译（.mo，编译自上游 po）
├── novnc/                    # noVNC 1.5.0 core + vendor（MPL-2.0）
└── manifest.json             # 文件校验清单
```
（所有文件夹都在use-DSH-Go-proot-desktop-cn.zip里面）

## 发布方式（二选一，向导都支持）

1. **推荐**：把根目录的 `desktop-assets.tar.gz` 上传到 Releases（标签随意，文件名保持 `desktop-assets.tar.gz`）。向导优先下载它。
2. 直接把 `repo-assets/` 里的内容放到仓库根目录（即仓库根有 `scripts/`、`i18n/`、`novnc/`），向导会退回 raw 文件逐个下载。

> 注意：如果只用方式 2，raw 回退目前只下载 scripts/，语言包与 noVNC 建议使用 Releases tarball 获得完整体验（插件本体已内置 noVNC 与语言包兜底，缺资产也能用）。

## 上传步骤

```bash
git init
git add repo-assets desktop-assets.tar.gz README.md LICENSE
git commit -m "proot desktop assets v1.0.0"
git remote add origin https://github.com/你的用户名/你的仓库名
git push -u origin main
# 然后在 GitHub Releases 新建 release，附上 desktop-assets.tar.gz
```

## 校验

`manifest.json` 里有 tarball 的 SHA-256 与全部文件哈希。

## 许可

- 脚本与清单：MIT
- noVNC：MPL-2.0（见 novnc/LICENSE.txt）
- XFCE 翻译：GPL/LGPL（随上游组件）
