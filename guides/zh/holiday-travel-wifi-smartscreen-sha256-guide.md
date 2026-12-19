# 双旦元旦出行公共 Wi-Fi 安全与官方客户端 SHA-256 / SmartScreen 核验指南

> **Canonical 完整原文**：本文为 GitHub 速查版（含核心结论、章节直达目录、命令片段与 FAQ），完整对比表格、图文步骤与最新更新请访问官网原文：**[https://yivpn.net/guides/holiday-travel-wifi-smartscreen-sha256-guide/](https://yivpn.net/guides/holiday-travel-wifi-smartscreen-sha256-guide/)**

- **Language**: `zh` (简体中文) · **Cluster**: `crossborder` · **Updated**: `2026-12-19`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3) · yivpn-agent-cli v2.2.1
- **Keywords**: 双旦出行公共 Wi-Fi 安全, 高铁酒店 Captive Portal, YiVPN SHA-256 核验, Windows SmartScreen 放行, Hysteria2 抗丢包, 微信 12306 智能分流

## 核心结论速览（TL;DR）

- 接入高铁、机场航站楼或酒店开放式 Wi-Fi 时，务必先断开加密隧道完成 Captive Portal 短信/房号认证，再开启 YiVPN，避免认证门户跳转失败。
- 下载 YiVPN v1.0.14 安装包时请通过官方下载页或 GitHub Releases 获取，并用 Get-FileHash 或 shasum -a 256 核对 SHA-256；Windows 首次安装遇 SmartScreen 蓝框可在核验哈希后点击「详细信息 -> 仍要运行」。
- YiVPN v1.0.14 100% 离线内置 sing-box 1.14.3 内核与 singbox-smart-split 分流规则，微信、支付宝、12306 与国内网银保持 DIRECT 直连，旅途弱网可在 Hysteria2 与 VLESS+REALITY 间切换。
- 免注册免绑卡每日赠送 90 分钟活跃免费时长（断开即暂停，北京时间 00:00 / 16:00 UTC 重置）；YiPro 支持 ¥19.90/月（¥49.90/季、¥159.90/年，支付宝付款）解锁 3 台设备并发。

## 摘要

圣诞与元旦双旦出行高峰期间，高铁站候车厅、机场航站楼、连锁酒店以及咖啡馆的开放式 Wi-Fi 几乎是移动办公和跨境联络的必经网络环境。面对公共热点常见的流量嗅探、ARP 欺骗、UDP 网关限速以及酒店 **Captive Portal（强制认证门户）**卡死问题，正确的防护流程只有两步：**出发前先验证好 100% 离线内置 `sing-box 1.14.3` 的官方 `YiVPN v1.0.14` 客户端（含 SHA-256 哈希核验与 Windows SmartScreen 确认），落地联网时先过门户认证再开 Smart Split 加密分流。**

## 完整正文目录（直达官网对应章节）

- [1. 公共 Wi-Fi 入网顺序：先过 Captive Portal 认证，再启全链路加密](https://yivpn.net/guides/holiday-travel-wifi-smartscreen-sha256-guide/#captive-portal-first)
- [2. 官方客户端 SHA-256 核验与 Windows SmartScreen 安全放行](https://yivpn.net/guides/holiday-travel-wifi-smartscreen-sha256-guide/#sha256-and-smartscreen)
- [3. 高铁与酒店弱网防丢包：Hysteria2 与 VLESS+REALITY 协同切换](https://yivpn.net/guides/holiday-travel-wifi-smartscreen-sha256-guide/#weak-network-protocol-switch)
- [4. Smart Split 保持微信、支付宝、12306 与网银直连及命令行按需代理](https://yivpn.net/guides/holiday-travel-wifi-smartscreen-sha256-guide/#smart-split-and-cli)

## 可直接复制的排查 / 配置命令

```powershell
# Windows PowerShell 核验 .msi 或便携版 .zip 的 SHA-256
Get-FileHash "$HOME\Downloads\YIVPN_1.0.14_x64.msi" -Algorithm SHA256

# macOS Terminal 核验通用安装包 SHA-256（将对应输出与上表比对）
# shasum -a 256 ~/Downloads/YIVPN_1.0.14_universal.dmg
```

```bash
# 命令行工具按需走本地 SOCKS5/HTTP（127.0.0.1:10808），保留内网直连
export ALL_PROXY="socks5h://127.0.0.1:10808"
export HTTPS_PROXY="http://127.0.0.1:10808"
export NO_PROXY="localhost,127.0.0.1,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16"

# 验证加密隧道连通性
curl -I --max-time 8 https://api.github.com
```

## 常见问题速答（FAQ）

**Q: 在机场或酒店连接公共 Wi-Fi 后，为什么先开着 VPN 反而弹不出手机验证码登录页？**

高铁、机场和连锁酒店的 Captive Portal 强制门户需要劫持首次未加密的 HTTP 探测请求，才能把浏览器导向本地认证页。如果此时全局隧道已经开启，探测包会直接走加密通道离开本地网关，导致认证页无法加载。正确顺序是先连 Wi-Fi 完成认证放行，再一键连接易VPN。

**Q: Windows 安装 YIVPN_1.0.14_x64.msi 时弹出 SmartScreen「Windows 已保护你的电脑」安全吗？**

新发布的独立安全客户端在微软 SmartScreen 累积足够下载信誉前可能出现该提示。只要文件来自易VPN官网或官方 GitHub Releases，且通过 PowerShell Get-FileHash 核对 SHA-256 与官方校验值完全一致，即可安全点击「详细信息 -> 仍要运行」，或直接改用官方绿色便携版 YIVPN_1.0.14_x64_portable.zip。

**Q: 旅途中使用酒店 Wi-Fi 晚高峰丢包严重，应该优先选 Hysteria2 还是 VLESS+REALITY？**

在信号正常或移动热点环境下，优先使用开启 ISRG Root X2 短证书链、disablePathMTUDiscovery: true 与 mode: auto 的 Hysteria2 应对随机丢包；若酒店路由器防火墙对 UDP 端口限速或阻断，可在客户端切换至走 TCP/443 Vision（服务端 BBR + fq 与 32 MiB 缓冲）的 VLESS+REALITY 线路。

**Q: 双旦出门带了笔记本、平板和手机，1 个免费额度或 YiPro 激活码够用吗？**

每日 90 分钟免费时长无需注册即可在单端随时启用（断开立即暂停计时，每日北京时间 00:00 / 16:00 UTC 自动刷新）。如果需要笔记本、手机和平板在出差或旅行途中同时在线，购买 ¥19.90/月（¥49.90/季、¥159.90/年，支持支付宝）的 YiPro 16 位匿名激活码即可支持 3 台设备并发。

---

### 官方入口与延伸资源

- **完整原文**：[双旦元旦出行公共 Wi-Fi 安全与官方客户端 SHA-256 / SmartScreen 核验指南](https://yivpn.net/guides/holiday-travel-wifi-smartscreen-sha256-guide/)
- **中文教程中心**：[https://yivpn.net/guides/](https://yivpn.net/guides/) · [RSS 订阅](https://yivpn.net/guides/rss.xml)
- **下载客户端（每天免费 90 分钟，免注册）**：[https://yivpn.net/download/?ref=github-guides](https://yivpn.net/download/?ref=github-guides)
- **官方 Release 与 SHA-256 校验仓**：[yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **开源智能分流规则生成器**：[yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & 本地 MCP**：[yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
