# 三国 · 烽火行

桃花坞一夜少了三十七个人。陆青只有妹妹留下的半块绣帕，驿卒石榴却说她认得那条路。她开价一座烽台一张葱饼，说送完最后一封信就回来收账。

[直接在浏览器里玩](https://150.158.83.85/sanguo-wind/)　·　[安装包与更新记录](https://github.com/lippchan-cloud/sanguo-wind/releases)　·　[Lipp 的个人站](https://lippchan-cloud.github.io/)

![桃林初战，挥出青龙偃月刀](peach-grove.webp)

## 下载桌面版

| 系统 | 下载 |
| --- | --- |
| macOS 13 或更新，Apple 芯片和 Intel 通用 | [Mac 通用版 DMG](https://github.com/lippchan-cloud/sanguo-wind/releases/download/v1.0.0/Fenghuoxing-1.0.0-macos-universal.dmg) |
| Windows 10 / 11，Intel 或 AMD 64 位 | [Windows x64 安装程序](https://github.com/lippchan-cloud/sanguo-wind/releases/download/v1.0.0/Fenghuoxing-1.0.0-windows-x64-setup.exe) |
| Windows 11，ARM 处理器 | [Windows ARM64 安装程序](https://github.com/lippchan-cloud/sanguo-wind/releases/download/v1.0.0/Fenghuoxing-1.0.0-windows-arm64-setup.exe) |

Mac 打开 DMG 后把游戏拖进「应用程序」。Windows 运行安装程序，首次安装缺少 WebView2 时需联网。Mac 应用为本机临时签名，未经 Apple 公证。Windows 应用未使用商业签名。请从本仓库的 [Releases](https://github.com/lippchan-cloud/sanguo-wind/releases/latest) 下载，并核对同一版本的 SHA256SUMS.txt。

## 从桃林出发

用 61 级角色和满强化的青龙偃月刀体验第一关。第一次胜利后，保留战绩、铜钱和战利品，从 2 级开始自己的旅程。按 T 也能直接上擂台，试用武将技，挑战 30 位名将。擂台和主线的存档各自独立。

| 操作 | 按键 |
| --- | --- |
| 移动、跳跃、下穿平台 | A / D、空格、S 加空格 |
| 连击、闪避、武将技、药水 | 长按 J、K、U / I / O、H |
| 战役地图、背包、配招、擂台 | M、B、N、T |
| 暂停、切换全屏、静音 | Esc、F11、V |

十章共 60 关，100 件装备，24 招武将技。沿途的高台上还有十封家书，错过后可以重玩寻找。

## 进度保存

游客可以离线玩，在暂停菜单导出或导入存档。注册仅需账号名和密码。登录后与网页版共用云存档，换设备前可在「我的账号」确认同步状态。使用已有账号会载入云端进度，原游客档留在本机。请妥善保管密码，目前没有自助找回功能。

桌面版使用 Rust、WebAssembly 和 Tauri 2，画面由 Canvas 绘制。本仓库用于发布游戏和安装说明。
