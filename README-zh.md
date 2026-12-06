# 兰桥远控（LanBridge）— 支持浏览器免安装直控与授权式 AI 排障的跨平台远程桌面

[![中文官网](https://img.shields.io/badge/%E4%B8%AD%E6%96%87%E5%AE%98%E7%BD%91-lanbridge.com.cn-4f46e5)](https://lanbridge.com.cn/)
[![International](https://img.shields.io/badge/Global-lanbridge.cc-6d28d9)](https://lanbridge.cc/)
[![最新版本](https://img.shields.io/badge/%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC-v4.2.0%20(Build%20168)-1e293b)](https://github.com/JackieJLZW/lanbridge/releases/latest)
[![被控系统](https://img.shields.io/badge/%E8%A2%AB%E6%8E%A7%E7%AB%AF-Windows%2010%2B%20x64%20%7C%20macOS%2014%2B%20Apple%20%E8%8A%AF%E7%89%87-0f766e)](https://lanbridge.com.cn/#download)
[![控制方式](https://img.shields.io/badge/%E6%8E%A7%E5%88%B6%E7%AB%AF-%E6%A1%8C%E9%9D%A2%E5%AE%A2%E6%88%B7%E7%AB%AF%20%7C%20%E7%BD%91%E9%A1%B5%E6%B5%8F%E8%A7%88%E5%99%A8-2563eb)](https://lanbridge.com.cn/web-remote.html)

**[English](./README.md) | [简体中文（兰桥远控）](./README-zh.md)**

**兰桥远控**（英文名 **LanBridge**，简称兰桥，曾用名兰桥远程）是由**杭州见兰知微科技有限公司**开发的跨平台远程桌面、大文件传输与可控 AI 故障排查软件。只需在被控电脑安装 Windows 10+（x64）或 macOS 14+（Apple 芯片 ARM64）客户端并保持在线，另一台电脑、平板或手机即可通过原生客户端或**任意现代浏览器免安装远程控制**。

> **说明与品牌消歧：** 本仓库为「兰桥远控（LanBridge）」官方公开文档、版本更新日志、安全权限架构说明与问题反馈（Issues）仓库。兰桥远控是电脑远程桌面与远程控制软件，与局域网硬件桥接、工业遥控器及“蓝桥云课 / 蓝桥杯”等教育竞赛平台无关（若输入法同音检索“蓝桥远控”寻找远控软件，正确名称为**兰桥远控**，国内唯一官网 `https://lanbridge.com.cn/`）。

---

## 核心特性（v4.2.0）

- **`v4.2.0` 最新升级（2026-12-05）：** 推出**挂机看守与远程值守套件**——支持 Windows / macOS 进程退出监测、画面卡死检测与**本地只读 OCR 关键词盯盘（不耗模型额度）**、不占并发槽位的**零连接「瞄一眼」与最多 4 台在线设备的 `2×2` 多机监控墙**（含 960px 高清大图灯箱）、常驻隐屏锁键鼠与一键值守、异常邮件告警，以及远控窗口一键切换置顶半透明「隐身小窗」与老板键快速藏窗；新增版本更新图文弹窗，并修复 Windows 中文输入法选词中断与无硬件 H.264 主机远控黑屏问题。
- **`v4.1.0` 网络 QoS 与 3 天 VIP 自动 2K 体验：** 跨平台远控网络 **QoS 优先调度与抗缓冲膨胀机制**（Windows 与 macOS 系统/Wi-Fi WMM/DSCP 流量优先级标记 + 丢包守护 WebRTC 带宽回收），在被控端大文件上传或控制端高带宽占用时优先保障流畅操控；免费账号首次公网连接高分屏设备稳定后自动解锁**一次性 3 天 VIP 2K 清晰度试用**（桌面端与网页端同步生效）。
- **桌面端与网页端统一的「截取远端」交互式截图编辑器：** 远控画面一键截取默认框选全屏，支持自由裁切、矩形、箭头、画笔、文字、马赛克打码与撤销重做，确认即写入本机剪贴板并支持单独保存 PNG。
- **控制端浏览器 10 秒免安装直连：** 出门忘带电脑或临时借用他人设备时，无需在主控端安装体积庞大的软件。打开 `https://lanbridge.com.cn/app/` 登录并验证授权，即可在电脑、iPad 或手机浏览器中远程控制家里的电脑或公司工位机（手机网页支持**直接点按**与**虚拟触控板**双模式切换；VIP 支持 Safari 网页只读**画中画**悬浮盯进度）。
- **原生 WebRTC 低延迟直连 + 复杂网络自动中继：** 端到端加密协商，优先建立低延迟点对点直连；遇到校园网、对称型 NAT 或跨运营商弱网时自动无感切换加密中继节点，无需自建云服务器或配置路由器端口转发。
- **干净无弹窗广告、日常可用的免费版（`¥0`）：**
  - 无开屏弹窗推销，不玩使用中途黑盒突然踢线；
  - 免费支持同一账号同时控制 1 台设备、公网最高 **1920 像素宽 · 30 FPS**（原生桌面端局域网可选 **4K · 30 FPS**）；
  - 免费含 **1 条进程退出应用内告警**、**540p 挂机省流与自定义快捷按键栏**、独立通道**文件传输**（网页文件管理器单文件最高 **1 GiB**，支持重连手动续传）、剪贴板同步、**远程系统传声**、带水印隐私屏，以及按月滚动刷新的免费**小兰 AI** 排障额度（**每月 48 万输入 / 2.4 万输出 Token**）。
- **内置“先只读检查、经批准才动手”的小兰 AI 排障助手：** 远程连上电脑遇到软件闪退打不开、系统更新卡住或 C 盘爆满标红时，可让小兰 AI 先执行只读日志与目录诊断并说清原因；涉及修改配置、提权或执行命令的操作**必须经用户本人点击确认后才执行**，全程可随时中断或一键人工接管。
- **Windows 重启登录前连接 & 局域网代发远程开机（WoL）：** 启用兰桥 Windows 系统服务与长期验证码后，电脑重启停留在系统锁屏登录页也可直连解锁；支持通过同一局域网内另一台登录同账号的在线兰桥设备跨网代发魔术包唤醒主机。
- **VIP 进阶体验（首发特惠 `¥12.90/月`、`¥129/年`，支付宝已开通）：** 支持同时控制 2 台设备、公网最高 **2K（`2560px · 30 FPS`）**、局域网 `1080p` 可选 **`45 / 60 FPS`**、**挂机看守完整套件**（最多 8 个进程 + 画面静止 + 本地只读 OCR + 邮件告警 + 零连接瞄一眼 + `2×2` 监控墙 + 透明置顶隐身小窗 + 一键值守）、全黑隐屏防窥、本地任务录制、Safari 网页只读画中画、**Windows 1080p 无物理显示器虚拟桌面**（免插显卡欺骗器）及国内站实返**每月 480 万输入 / 20 万输出**小兰 AI 额度（国际站为 `4.8M / 240K`）。
- **「我来帮你」免费赠月卡活动：** 在桌面端或网页版生成协助链接，首次帮一位新用户注册、登录客户端并成功连出远端画面，邀请人即可获赠 **1 个自然月 VIP**（详情见 [活动说明](https://lanbridge.com.cn/invite.html)）。

---

## 平台支持与透明边界

| 角色 | 支持范围与说明 |
| --- | --- |
| **被控端（必须安装并在线）** | **Windows 10 及以上（64 位 x64）**、**macOS 14 及以上（Apple Silicon M 系列 ARM64）** |
| **控制端** | Windows / macOS 原生桌面客户端，以及电脑、平板、手机现代浏览器网页版（`https://lanbridge.com.cn/app/`） |
| **明确边界说明** | 1. 网页浏览器受系统沙箱限制**仅可作为控制端，不能被远程反控**；<br>2. 当前暂未提供 Linux 被控端、Intel 旧款 Mac 被控端或手机被控端。 |

---

## 官方入口与文档

- **国内官网与客户端下载：** [https://lanbridge.com.cn/](https://lanbridge.com.cn/)
- **浏览器免安装远控指南：** [https://lanbridge.com.cn/web-remote.html](https://lanbridge.com.cn/web-remote.html)
- **常见问题与免费/VIP对比（FAQ）：** [https://lanbridge.com.cn/faq.html](https://lanbridge.com.cn/faq.html)
- **定价明细：** [https://lanbridge.com.cn/pricing.html](https://lanbridge.com.cn/pricing.html)
- **使用配置与无头虚拟屏说明：** [docs/browser-remote-control-guide.md](./docs/browser-remote-control-guide.md)
- **安全与权限边界说明：** [SECURITY.md](./SECURITY.md)
- **版本更新记录：** [CHANGELOG.md](./CHANGELOG.md)
- **问题反馈与建议：** [提交 GitHub Issue](https://github.com/JackieJLZW/lanbridge/issues) 或发信至 `support@lanbridge.com.cn`
