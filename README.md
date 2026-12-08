# 仓库导航（Repository Index）

> 按 **游戏机种（模拟器 / 移植 / 破解 / 自制工具）** 与 **非模拟器项目** 分类整理。  
> 标有 ★ 为自建仓库，其余为 Fork 收藏或二次修改仓库（私有仓库已自动隐藏）。

### 快速目录
- [一、游戏机种项目](#一游戏机种项目模拟器移植破解与自制工具)
  - [OG Xbox（初代 Xbox）](#-og-xbox初代-xbox) · [Xbox 360](#-xbox-360) · [Xbox One](#-xbox-one)
  - [PS1](#-ps1playstation) · [PS3](#-ps3playstation-3) · [PS4](#-ps4playstation-4) · [PS5](#-ps5playstation-5)
  - [Wii U](#-wii-u) · [Switch 2](#-switch-2) · [跨平台模拟器与底层库](#-跨平台模拟器与主机底层库)
- [二、非模拟器项目（独立目录）](#二非模拟器项目独立目录)
  - [AI 与自动化工具](#ai-与自动化工具) · [桌面、微信与系统工具](#桌面微信与系统工具) · [路由器与网络工具](#路由器与网络工具) · [云盘、Office 与历史归档](#云盘office-与历史归档20192021)

---

## 一、游戏机种项目（模拟器、移植、破解与自制工具）

### 📁 OG Xbox（初代 Xbox）
| 仓库 | 类型 | 说明 |
| :--- | :--- | :--- |
| ★ [pcsxbox-ogxbox](https://github.com/liujiny/pcsxbox-ogxbox) | 模拟器 | PS1 模拟器 PCSXBox 四核完整源码、SubQ 扇区偏移修复与 XDK 构建脚本 |
| ★ [MAMEoXtras-2026-Raiden2-AB](https://github.com/liujiny/MAMEoXtras-2026-Raiden2-AB) | 模拟器 | 街机模拟器 MAMEoXtras 2026：《雷电 2》修复与 A/B 键自动连发 |

### 📁 Xbox 360
| 仓库 | 类型 | 说明 |
| :--- | :--- | :--- |
| ★ [Salvia](https://github.com/liujiny/Salvia) | 模拟器前端 | 面向 Xbox 360 / Windows 的轻量 libretro 前端 |
| [jellyfin360](https://github.com/liujiny/jellyfin360) | 自制应用 | RGH / JTAG Xbox 360 版 Jellyfin 客户端 |
| [netiso-srv](https://github.com/liujiny/netiso-srv) | 网络工具 | Xbox 360 NetISO 插件替代服务端（Rust） |
| [netISO_docker_xbox360](https://github.com/liujiny/netISO_docker_xbox360) | 网络工具 | NetISO Xbox 360 Docker 服务端容器 |

### 📁 Xbox One
| 仓库 | 类型 | 说明 |
| :--- | :--- | :--- |
| ★ [BalUnlock](https://github.com/liujiny/BalUnlock) | 破解/工具 | Xbox One gameOS 漏洞与游戏提取工具 |

### 📁 PS1（PlayStation）
| 仓库 | 类型 | 说明 |
| :--- | :--- | :--- |
| [PICOSTATION-PU8-PU18](https://github.com/liujiny/PICOSTATION-PU8-PU18) | 硬件改造 | PS1 光驱模拟硬件项目（PU-8 / PU-18 主板） |
| [pico-universal-flash-nuke](https://github.com/liujiny/pico-universal-flash-nuke) | 硬件工具 | RP2040 闪存通用清空工具 |

### 📁 PS3（PlayStation 3）
| 仓库 | 类型 | 说明 |
| :--- | :--- | :--- |
| ★ [retroarch-ps3-unified](https://github.com/liujiny/retroarch-ps3-unified) | 模拟器 | PS3 版 RetroArch 统一构建 |
| ★ [mame2003-plus-libretro-ps3](https://github.com/liujiny/mame2003-plus-libretro-ps3) | 模拟器核心 | PS3 版 MAME 2003-Plus 街机核心 |
| ★ [fbneo-libretro-ps3](https://github.com/liujiny/fbneo-libretro-ps3) | 模拟器核心 | PS3 版 FBNeo 街机核心 |
| [BadWDSD](https://github.com/liujiny/BadWDSD) | 硬件破解 | PS3 超薄机（NOR）硬件直读芯片项目 |
| [cell-xdr-overclocking-reupload](https://github.com/liujiny/cell-xdr-overclocking-reupload) | 超频/工具 | PS3 Cell CPU 与 XDR 内存超频研究与工具 |
| [ps3-dev](https://github.com/liujiny/ps3-dev) | 开发环境 | PS3 自制程序开发套件与工具 |
| [webMAN-MOD](https://github.com/liujiny/webMAN-MOD) | 系统插件 | PS3 后台扩展服务插件（Web / FTP / NetISO / NTFS） |

### 📁 PS4（PlayStation 4）
| 仓库 | 类型 | 说明 |
| :--- | :--- | :--- |
| [505](https://github.com/liujiny/505) | 破解/工具 | PS4 5.05 离线折腾页与 GoldHEN Payload 集合 |
| [ps4debug-NG](https://github.com/liujiny/ps4debug-NG) | 调试工具 | PS4 次世代内存调试器 |

### 📁 PS5（PlayStation 5）
| 仓库 | 类型 | 说明 |
| :--- | :--- | :--- |
| [PS5_Longshot](https://github.com/liujiny/PS5_Longshot) | 游戏移植 | Longshot 静态重编译 PS5 原生移植 |
| [kodi-ps5](https://github.com/liujiny/kodi-ps5) | 自制应用 | 越狱 PS5 非官方 Kodi 22 移植 |

### 📁 Wii U
| 仓库 | 类型 | 说明 |
| :--- | :--- | :--- |
| [minute_minute](https://github.com/liujiny/minute_minute) | 底层引导 | Wii U `boot1` 替换引导程序 |

### 📁 Switch 2
| 仓库 | 类型 | 说明 |
| :--- | :--- | :--- |
| [Lichii](https://github.com/liujiny/Lichii) | 模拟器 | 实验性 Nintendo Switch 2 模拟器 |

### 📁 跨平台模拟器与主机底层库
| 仓库 | 类型 | 说明 |
| :--- | :--- | :--- |
| [pemu](https://github.com/liujiny/pemu) | 模拟器套件 | 多机种模拟器前端与核心（含 FBNeo 子模块） |
| [RetroArch](https://github.com/liujiny/RetroArch) | 模拟器前端 | 跨平台 libretro 前端 |
| [FBNeo](https://github.com/liujiny/FBNeo) | 街机模拟器 | FinalBurn Neo 街机模拟器 |
| [mame2003-plus-libretro](https://github.com/liujiny/mame2003-plus-libretro) | 模拟器核心 | MAME 2003-Plus libretro 核心 |
| [pcsx_rearmed](https://github.com/liujiny/pcsx_rearmed) | 模拟器 | ARM 优化版 PS1 模拟器 |
| [ppsspp](https://github.com/liujiny/ppsspp) | 模拟器 | 跨平台 PSP 模拟器 |
| [libcross2d](https://github.com/liujiny/libcross2d) | 图形库 | 多主机跨平台 2D 渲染与输入库 |
| [pplay](https://github.com/liujiny/pplay) | 媒体播放器 | 基于 libcross2d 的主机视频播放器 |

---

## 二、非模拟器项目（独立目录）

### AI 与自动化工具
- [agent-desktop](https://github.com/liujiny/agent-desktop) — 基于 Rust 与系统无障碍树的桌面 Agent 操控工具
- [craft-anything](https://github.com/liujiny/craft-anything) — 软件逆向理解与复刻工具
- [whisperX](https://github.com/liujiny/whisperX) — 支持词级时间戳与说话人分离的语音识别
- [DragGAN](https://github.com/liujiny/DragGAN) — 交互式图像拖拽编辑模型
- [jev-chat-JARVIS](https://github.com/liujiny/jev-chat-JARVIS) — 对话助手项目
- [OBLITERATUS](https://github.com/liujiny/OBLITERATUS) / [dsh-purge](https://github.com/liujiny/dsh-purge) / [jailbreaks](https://github.com/liujiny/jailbreaks) — 模型提示词与越狱研究
- [Cursor-free-student](https://github.com/liujiny/Cursor-free-student) — Cursor 学生认证脚本

### 桌面、微信与系统工具
- **微信生态**：[wechat-selkies](https://github.com/liujiny/wechat-selkies)（Linux 网页版微信/QQ）、[wx-cli](https://github.com/liujiny/wx-cli)、[wx-cli-again](https://github.com/liujiny/wx-cli-again)（本地数据查询/导出）、[wxa-runner](https://github.com/liujiny/wxa-runner)（浏览器运行小程序）
- **效率与多媒体**：[Concat](https://github.com/liujiny/Concat)（开源剪辑工具）、[GeZi-downloader](https://github.com/liujiny/GeZi-downloader)（Windows 多网盘下载器）、[rustdesk](https://github.com/liujiny/rustdesk)（开源远程桌面）、[liujiny.github.io](https://github.com/liujiny/liujiny.github.io)（个人静态页）
- **浏览器、系统与安全**：[CloakBrowser](https://github.com/liujiny/CloakBrowser)、[google-qr-sms-helper](https://github.com/liujiny/google-qr-sms-helper)、[Mocreak](https://github.com/liujiny/Mocreak)、[diamond](https://github.com/liujiny/diamond)、[Kernel_VADInjector](https://github.com/liujiny/Kernel_VADInjector)、[Depix](https://github.com/liujiny/Depix)、[sheeridVerify](https://github.com/liujiny/sheeridVerify)

### 路由器与网络工具
- **OpenWrt / ImmortalWrt 固件编译**：[Actions-RAX3000M-EMMC](https://github.com/liujiny/Actions-RAX3000M-EMMC)、[actions-op](https://github.com/liujiny/actions-op)、[Actions-OpenWrt](https://github.com/liujiny/Actions-OpenWrt)、[immortalwrt-mt798x-packages](https://github.com/liujiny/immortalwrt-mt798x-packages)、[immortalwrt-mt798x-23.05](https://github.com/liujiny/immortalwrt-mt798x-23.05)、[lede](https://github.com/liujiny/lede)
- **代理与网络加速**：[hysteria](https://github.com/liujiny/hysteria)、[luci-app-ssr-plus-Jo](https://github.com/liujiny/luci-app-ssr-plus-Jo)、[luci-app-vssr](https://github.com/liujiny/luci-app-vssr)、[forwordpanel](https://github.com/liujiny/forwordpanel)、[lotServer](https://github.com/liujiny/lotServer)、[lotServer-1](https://github.com/liujiny/lotServer-1)、[LotServer_KeyGen](https://github.com/liujiny/LotServer_KeyGen)、[serverSpeeder_Install](https://github.com/liujiny/serverSpeeder_Install)、[serverSpeeder_kernel](https://github.com/liujiny/serverSpeeder_kernel)

### 云盘、Office 与历史归档（2019–2021）
<details>
<summary>点击展开早期云服务、网盘与杂项归档（共 28 个仓库）</summary>

- **云与 Office 管理**：[azure-manager](https://github.com/liujiny/azure-manager)、[AzurePortalPCE](https://github.com/liujiny/AzurePortalPCE)、[cloudpods](https://github.com/liujiny/cloudpods)、[OfficeAdmin](https://github.com/liujiny/OfficeAdmin)、[o365](https://github.com/liujiny/o365)、[Microsoft-365-Admin](https://github.com/liujiny/Microsoft-365-Admin)、[O365-UC](https://github.com/liujiny/O365-UC)、[Office-User-Bot](https://github.com/liujiny/Office-User-Bot)、[msautocreate](https://github.com/liujiny/msautocreate)、[msautocreate-1](https://github.com/liujiny/msautocreate-1)、[gsuite-user-auto-create](https://github.com/liujiny/gsuite-user-auto-create)
- **网盘与下载**：[OneDriveUploader](https://github.com/liujiny/OneDriveUploader)、[gclone](https://github.com/liujiny/gclone)、[gd-utils](https://github.com/liujiny/gd-utils)、[telegram_gcloner](https://github.com/liujiny/telegram_gcloner)、[GDIndex](https://github.com/liujiny/GDIndex)、[oneindex](https://github.com/liujiny/oneindex)、[SCFOnedrive.github.io](https://github.com/liujiny/SCFOnedrive.github.io)、[DriveDirectLink](https://github.com/liujiny/DriveDirectLink)、[baiduwp-php](https://github.com/liujiny/baiduwp-php)
- **其他杂项**：[kamiFaka](https://github.com/liujiny/kamiFaka)、[card-system](https://github.com/liujiny/card-system)、[tg_faka_bot](https://github.com/liujiny/tg_faka_bot)、[cnnyzm](https://github.com/liujiny/cnnyzm)、[tjupt](https://github.com/liujiny/tjupt)、[helloworld](https://github.com/liujiny/helloworld)、[Lpc59jJHBUnvl4jZ](https://github.com/liujiny/Lpc59jJHBUnvl4jZ)、[WAEQySRL64fXpNGL](https://github.com/liujiny/WAEQySRL64fXpNGL)

</details>
