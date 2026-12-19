# Muse Desktop for Windows（x86-64 / 64 位）

Windows 版，适用于 x86-64（64 位）系统：把 muse.ai 装进桌面应用，在 Windows 上以桌面应用方式使用 Muse。/ Windows edition for x86-64 (64-bit) systems: bring muse.ai into a desktop app and use Muse as a desktop application on Windows.

**平台 / Platform：Windows，x86-64（64 位 / 64-bit）**

本仓库只发布更新包，不公开源码。/ This repository only publishes update packages; the source code is not made public.

## 截图 / Screenshots

1. 主窗口（多账号） / Main window (multi-account)

![主窗口 / Main window](images/02-main.png)

2. 控制面板 / Control panel

![控制面板 / Control panel](images/03-control.png)

3. 深色模式 / Dark mode

![深色模式 / Dark mode](images/04-dark.png)

## 功能 / Features

1. 多页签：同时打开多个页签，互不干扰。/ Multi-tab: open multiple tabs at the same time without interfering with each other.
2. 延时徽标：页签实时显示延时（ms），约 3 秒刷新一次；绿色 <150，黄色 150–400，红色 >400。/ Latency badge: each tab shows latency (ms) in real time, refreshed about every 3 seconds; green <150, yellow 150–400, red >400.
3. 下载侧边栏：在侧边栏集中查看和管理下载。/ Download sidebar: view and manage downloads in a dedicated sidebar.
4. 框选截图：支持画笔、箭头、矩形、椭圆、文字标注和四档马赛克，可撤销；双击将截图放入剪贴板，输出原尺寸无损 PNG。/ Region screenshot: brush, arrow, rectangle, ellipse, text annotations and four-level mosaic, with undo; double-click to copy the screenshot to the clipboard, exported as an original-size lossless PNG.
5. 临时锁定：临时锁定应用，离开时保护当前会话。/ Temporary lock: temporarily lock the app to protect the current session while you are away.
6. 消息时间：显示消息时间，方便回看对话。/ Message timestamps: show message times to make conversations easier to review.
7. 缓存封顶 200MB：缓存上限为 200 MB，避免无限占用磁盘空间。/ Cache capped at 200 MB: the cache is limited to 200 MB so it does not grow without bound.
8. 注销：可注销当前账号并退出登录。/ Sign out: sign out of the current account.
9. 邀请码：支持使用邀请码。/ Invite code: invite codes are supported.
10. OTA 签名校验：在线更新包会进行签名校验后再安装。/ OTA signature verification: over-the-air update packages are signature-verified before installation.
11. 连接修复（强制 TCP）：连接异常时可修复连接并强制使用 TCP。/ Connection repair (forced TCP): repair the connection and force TCP when connectivity fails.
12. 托盘常驻：关闭窗口后常驻系统托盘，随时唤回。/ System tray residency: stays in the system tray after the window is closed and can be brought back at any time.
13. 中英日语言：界面支持中文、English、日本語。/ Chinese, English and Japanese: the interface is available in Chinese, English and Japanese.
14. 锁定修复：修复临时锁定相关问题。/ Lock fix: fixes issues related to temporary lock.
15. 增量更新：只下载变化部分，更新更快。/ Incremental updates: only the changed parts are downloaded, making updates faster.
16. 多账号：左侧账号列表，多个账号同时在线互不串号，卡片显示剩余额度和在线状态。/ Multi-account: account list on the left, multiple accounts online at once without mixing, cards show remaining quota and online status.
17. 深色模式：跟随系统 / 浅色 / 深色可选。/ Dark mode: follow system, light, or dark.
18. 登录加密导入导出：设密码加密导出登录，换电脑导入免重新登录。/ Encrypted sign-in export/import: export with a password, import on another PC without signing in again.
19. 账号改名：双击账号卡片名字或点铅笔按钮改名（比如改成助手的名字），额度读取失败可点重试。/ Account rename: double-click an account card name or use the pencil button to rename it (for example to your assistant's name); tap to retry if quota loading fails.
20. 外观切换修复：深色 / 浅色点选立即生效。/ Appearance fix: dark / light switching now applies immediately.

## 下载哪个（Windows x86-64 / 64 位）/ Which one should I download? (Windows x86-64 / 64-bit)

以下均为 Windows 版、x86-64（64 位）文件。/ All files below are the Windows edition for x86-64 (64-bit).

1. 安装包（推荐，支持 OTA）：`Muse-1.6.21-setup-x64.exe`，Windows x86-64（64 位）安装包，支持 OTA 在线更新。/ Installer (recommended, OTA supported): `Muse-1.6.21-setup-x64.exe`, the Windows x86-64 (64-bit) installer with OTA update support.
2. 绿色版（解压运行）：`Muse-1.6.21-win-x64.zip`，Windows x86-64（64 位）绿色版，解压后直接运行，无需安装。/ Portable version (unzip and run): `Muse-1.6.21-win-x64.zip`, the Windows x86-64 (64-bit) portable version; unzip and run it directly, no installation required.
3. 增量更新包：`Muse-1.6.21-app.asar`，一般无需手动下载。/ Incremental update package: `Muse-1.6.21-app.asar`, normally no need to download manually.
4. 更新清单：`update.json` 为 OTA 更新清单文件，一般无需手动下载。/ Update manifest: `update.json` is the OTA update manifest and normally does not need to be downloaded manually.

请到本仓库的 Releases 页面下载最新版本。/ Download the latest version from this repository's Releases page.

## 说明 / Notes

1. 本应用为 Windows 版，适用于 x86-64（64 位）系统。/ This is the Windows edition for x86-64 (64-bit) systems.
2. 本应用非 Meta 官方产品。/ This app is not an official Meta product.
3. 使用前需能正常访问 muse.ai。/ You must be able to access muse.ai to use this app.

## 反馈 / Feedback

有意见建议欢迎到 [Issues](https://github.com/adcak12/muse-desktop-releases/issues) 留言。/ Feedback and suggestions are welcome in [Issues](https://github.com/adcak12/muse-desktop-releases/issues).

## 支持 / Support

> [!CAUTION]
> 🔴 **<span style="color:red">如果你支持我的项目，请填写我的邀请码 `W176OD`，确保我能更新下去的动力，谢谢。</span>**
>
> 🔴 **<span style="color:red">If you support this project, please use my invite code `W176OD` to keep me motivated to keep updating. Thank you.</span>**
