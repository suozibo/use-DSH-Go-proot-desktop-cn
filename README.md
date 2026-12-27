# use-DSH-Go-proot-desktop-cn

> 手机 proot Ubuntu 一键中文桌面 + 内置 noVNC，DSH Go 网页直接操作 | XFCE arm64 国内特化

把 DSH Go 手机 App 自带的 proot Ubuntu 24.04 变成一台**完整中文 Linux 电脑**，并且**直接在 DSH 网页里显示和操作桌面**——不需要安装任何第三方 VNC 客户端。

![icon](dsh-proot-desktop/icon.svg)

## ✨ 功能

- 🧙 **安装向导**：环境检测（Ubuntu 24.04 LTS + arm64-v8a）→ 许可协议 → 下载资产 → 安装 → 启动即连，全程点几下
- 🇨🇳 **国内特化**：资产下载自动依次尝试 gh-proxy.com / ghfast.top / ghproxy.net / mirror.ghproxy.com / 直连；apt 换清华源；界面仅简体中文
- 🖥️ **内置 noVNC**：浏览器里直接操作桌面，支持**一键全屏（自动横屏）**、**三种输入模式（实体键鼠 / 触摸屏 / 触控板）**、自适应缩放、仅观看、扩展按键栏
- 🈶 **完整汉化**：XFCE 全家 25 个组件的中文语言包（从上游 po 编译）+ Noto CJK 字体 + 中文用户目录
- 🛠️ **proot 专项修复**：TCP dbus 绕过凭据限制、Thunar 双击 I/O 错误修复、关闭合成特效防卡顿、setsid 防 Android 回收连坐
- 📦 **应用面板**：一键加装 Firefox（arm64 原生 + 中文）和星火应用商店

## 📋 前提

- DSH Go 手机 App 自带的 Ubuntu 24.04（arm64）proot 环境
- 约 1GB 空闲磁盘、可用网络

## 🚀 安装（三选一）

### 方式一：一键安装命令（Python 3，推荐）

在 DSH Go 的 Ubuntu 终端里粘贴这一行（自动试国内加速通道，下载并解压插件）：

```bash
python3 <(curl -fsSL https://gh-proxy.com/https://raw.githubusercontent.com/suozibo/use-DSH-Go-proot-desktop-cn/main/repo-assets/install.py)
```

跑完后按提示到 DSH 网页 **插件 → 添加插件** 选择 `~/dsh-plugins/dsh-proot-desktop` 即可。

> 也可以先下载 [repo-assets/install.py](repo-assets/install.py) 再 `python3 install.py`，支持 `--dir` 指定位置。

### 方式二：一键安装提示词（发给 DSH 的 AI）

把这段话直接发给 DSH Go 里的 AI 助手：

```text
请帮我安装「手机桌面」插件：从 https://github.com/suozibo/use-DSH-Go-proot-desktop-cn
下载 use-DSH-Go-proot-desktop-cn.zip（GitHub 不通就用 gh-proxy.com 等加速前缀），
解压出 dsh-proot-desktop 目录放到 ~/dsh-plugins/，然后用 plugin_manager 安装该本地目录，
装好后确认侧栏出现「手机桌面」面板，并告诉我向导怎么用。
```

### 方式三：手动

1. 下载本仓库的 [`use-DSH-Go-proot-desktop-cn.zip`](use-DSH-Go-proot-desktop-cn.zip) 并解压，得到 `dsh-proot-desktop/` 插件目录
2. DSH 网页 → **插件 → 添加插件** → 选择 `dsh-proot-desktop` 目录

### 装好之后

3. 侧栏出现「**手机桌面**」→ 打开 → 跟随向导（仓库地址已预填本仓库）
4. 装好后点「进入桌面」，默认 VNC 密码 `170624`

> 引擎被杀重启后，在面板点「启动桌面并连接」即可复活。
> Android 杀后台会冻结桌面，建议把 DSH Go **挂小窗**保活。

## 📁 仓库结构

```
├── dsh-proot-desktop/        # 插件本体（Host + 浏览器面板 + 内置 noVNC + 离线兜底）
├── repo-assets/              # 环境资产源
│   ├── scripts/              # 安装/启动/Firefox/星火商店脚本
│   ├── i18n/                 # 25 个 XFCE 中文语言包 (.mo)
│   ├── novnc/                # noVNC 1.5.0 (MPL-2.0)
│   └── manifest.json         # SHA-256 校验清单
├── desktop-assets.tar.gz     # Releases 用完整资产包
└── use-DSH-Go-proot-desktop-cn.zip  # 全仓库备份
```

Releases 里的 `desktop-assets.tar.gz` 是插件向导的下载目标，**文件名请勿改动**。

## ⚠️ 安全须知

- VNC 监听 `0.0.0.0:5901`，传统 VNC 弱加密 + 弱密码。**同一局域网设备可能访问你的桌面**，请勿在不可信网络使用；不用时在面板停止桌面
- 换密码：`printf '新密码\n' | vncpasswd -f > ~/.vnc/passwd`
- 纯软件渲染，无 GPU 加速，看文字办公够用，视频游戏别指望


## 🔧 故障排查（proot 特有）

### 星火商店能下载不能安装 / 安装没反应
proot 里没有 systemd/polkit，商店的提权链会静默失败。v1.2.0 安装脚本已自动修复
（pkexec 直通、who/loginctl 兜底、sudo 免密、zenity 走 TCP dbus）。
旧环境手动修复：重跑一次安装向导的「安装桌面」，或执行最新版 `install-desktop.sh`。

### 微信 / QQ / VSCode 等打不开（点了没窗口）
这类 Electron/Chromium 应用的沙箱需要内核命名空间，proot 不支持，必须 --no-sandbox 启动：

```bash
proot-launch /opt/apps/com.tencent.wechat/files/wechat
```

`proot-launch` 是随插件安装的通用兼容启动器（自动注入 --no-sandbox、SwiftShader 软件 GL、TCP dbus）。

**白屏特例（如希沃白板5）**：窗口出来但内容全白 = GPU 渲染路径失效，需强制 SwiftShader：
`--use-gl=angle --use-angle=swiftshader`（新版 proot-launch 已默认带上）。
要让它常驻菜单，把对应 .desktop 文件的 Exec 行前面加上 `proot-launch `。

### 双击文件夹报「输入/输出错误」
Thunar GApplication 握手问题，安装脚本已修（thunar-open 包装）。复发时重跑安装脚本。

### 桌面整个卡住/黑屏但鼠标能动
多为 Android 冻结了 DSH Go 后台。把 DSH Go 挂小窗保活。

## 📄 许可

- 插件与脚本：MIT
- noVNC：MPL-2.0（随资产分发许可文本）
- XFCE 翻译：GPL/LGPL（随上游组件）

## 🔗 相关

- 默认资产仓库：https://github.com/suozibo/use-DSH-Go-proot-desktop-cn
- tarball SHA-256：`b22999a24cdc211ddfd52c6f77ee7ccfa28573db14445fb1ff3347742485cd23`
