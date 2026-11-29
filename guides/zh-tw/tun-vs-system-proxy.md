# Global TUN 虛擬網卡 vs 系統代理：點解開咗 VPN 終端機、遊戲同語音仲係連唔上？

> **Canonical 完整原文**：本頁為 GitHub 速查版（含核心重點、章節直達目錄、指令範例與 FAQ），完整對比表格與最新更新請瀏覽官網原文：**[https://yivpn.net/zh-tw/vs/tun-vs-system-proxy/](https://yivpn.net/zh-tw/vs/tun-vs-system-proxy/)**

- **Language**: `zh-tw` (繁體中文) · **Cluster**: `comparison` · **Updated**: `2026-11-29`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: Global TUN對比系統代理, 虛擬網卡模式, WSL2 VPN連唔上, Docker代理設定, Discord語音UDP, YiVPN

## 核心结论速览（TL;DR）

- OS 系統代理（HTTP / SOCKS5 System Proxy）僅屬於應用層提示，主要只有瀏覽器會主動讀取；WSL2、Docker、Git/npm、Claude Code 等 CLI 工具及遊戲客戶端往往直接繞過它連線。
- Global TUN 工作於作業系統第 3 層網絡層（Windows Wintun / macOS utun / Android VpnService），透過 YiVPN v1.0.14 離線內建的 sing-box 1.14.3 核心統一接管全機 TCP、UDP 與 QUIC 封包。
- 面對香港寬頻 HKBN、網上行（Netvigator）與台灣中華電信 HiNet 晚間跨海丟包，Hysteria2（ISRG Root X2 短憑證鏈 + disablePathMTUDiscovery）可保障 Discord 語音與遊戲封包流暢，嚴格防火牆環境則可切至 VLESS+REALITY（TCP/443）。
- 開啟 Global TUN 配合 Smart Split 智能分流，PayMe、轉數快 FPS、LINE Pay 及區網 NAS 依然維持毫秒直連；每日免費提供 90 分鐘免註冊連線，升級 YiPro 僅 $2.99/mo 起，支援 3 部裝置同時在線。

## 摘要

好多香港同台灣嘅開發者與玩家都遇過同一個怪現象：明明開咗 VPN 或者代理軟件，Chrome、Edge 全部網站都秒開，但一轉頭去終端機跑 `git push`、`npm install`、`claude`，或者開 **WSL2 / Docker**、**Discord 語音頻道**同跨區遊戲客戶端，結果卻依然不斷 `ETIMEDOUT` 甚至完全連唔上。問題嘅根源，幾乎都出喺 **「系統代理（System Proxy）」** 同 **「Global TUN 虛擬網卡」** 嘅底層運作差別。

## 完整正文目录（直达官网对应章节）

- [一、核心對比表：Global TUN 虛擬網卡 vs 系統代理](https://yivpn.net/zh-tw/vs/tun-vs-system-proxy/#tun-vs-proxy-table)
- [二、點解開咗系統代理，WSL2、Docker 同遊戲語音依然無視 VPN？](https://yivpn.net/zh-tw/vs/tun-vs-system-proxy/#why-system-proxy-fails-cli-containers)
- [三、Layer-3 Global TUN 點樣實現全機無死角接管？](https://yivpn.net/zh-tw/vs/tun-vs-system-proxy/#how-layer3-tun-works)
- [四、Smart Split 智能分流：PayMe、轉數快 FPS、LINE Pay 與區網全速直連](https://yivpn.net/zh-tw/vs/tun-vs-system-proxy/#smart-split-hk-tw-direct)
- [五、點揀最適合你的模式？立即免註冊實測](https://yivpn.net/zh-tw/vs/tun-vs-system-proxy/#how-to-choose-and-start)

## 可直接复制的排查 / 配置命令

```powershell
# 1. 驗證 YiVPN v1.0.14 Windows 安裝包 SHA-256（macOS DMG 為 71fdabf0ca5303e1f45a4d8ea7376ebcf65fe308c9ae3cc754f3bda67bcff2fe）
Get-FileHash "$env:USERPROFILE\Downloads\YIVPN_1.0.14_x64.msi" -Algorithm SHA256
# 預期雜湊值：412b78aa4affea582e04dc0ce0cb88bff765e0496e5be47e7479edfce9bbbdd2

# 2. 於 WSL2 或本機終端驗證出口 IP 與直連分流狀態
wsl -e curl -sI https://github.com | Select-Object -First 3
```

```bash
export HTTP_PROXY="http://127.0.0.1:10808"
export HTTPS_PROXY="http://127.0.0.1:10808"
export NO_PROXY="localhost,127.0.0.1,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16,.hk,.tw,.local"
```

## 常见问题速答（FAQ）

**Q: 點解開咗傳統 VPN 或代理軟件，Chrome 上到網，但 WSL2 同 Docker pull 依然 Timeout？**

因為 Windows「系統代理」只寫入本機 Internet Settings 登錄檔，並不會自動轉發 WSL2 虛擬 NAT 網卡或 Docker Daemon 的對外封包。改用 YiVPN 的 Layer-3 Global TUN 模式後，主機路由表會直接攔截並轉發來自 WSL2 與容器的流量，無須逐個修改環境變數。

**Q: 開咗 Global TUN 會唔會搞到 PayMe、轉數快 FPS 或者台灣 LINE Pay 轉唔到帳？**

唔會。Global TUN 嘅「Global」係指接管本機所有應用程式封包，而並非將所有網站強行繞去海外。YiVPN 內建開源 singbox-smart-split 分流規則，會自動將 PayMe、轉數快 FPS、八達通、LINE Pay、台港網上銀行同 192.168.x.x 區網維持本地直連。

**Q: 打機同 Discord 語音頻道，點解用普通 HTTP 系統代理經常斷線或無聲？**

Discord WebRTC 語音同絕大多數跨區線上遊戲都依賴低延遲 UDP 封包，而傳統 HTTP 系統代理根本唔支援原生 UDP 轉發。開啟 Global TUN 並搭配 Hysteria2 協定，即可完整承載 UDP 與 QUIC 實時語音及遊戲聯機。

**Q: 公司電腦無管理員權限裝唔到虛擬網卡點算？免費額度又幾點重置？**

如果受限公司機無法啟用 Wintun 或 utun 網卡，YiVPN 支援平滑回退至系統代理或 127.0.0.1:10808 本地端口給終端機使用。每日 90 分鐘免費版無須註冊電郵或綁卡，斷線即暫停計時，每日香港／台北時間 00:00（16:00 UTC）自動重置；YiPro 付費版為 $2.99/mo（$6.99/quarter、$21.99/yr），支援 3 部裝置。

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Global TUN 虛擬網卡 vs 系統代理：點解開咗 VPN 終端機、遊戲同語音仲係連唔上？](https://yivpn.net/zh-tw/vs/tun-vs-system-proxy/)
- **繁體中文 Guides Hub**: [https://yivpn.net/zh-tw/guides/](https://yivpn.net/zh-tw/guides/) · [RSS Feed](https://yivpn.net/zh-tw/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/zh-tw/download/?ref=github-guides](https://yivpn.net/zh-tw/download/?ref=github-guides)
- **Official Website (繁體中文)**: [https://yivpn.net/zh-tw/](https://yivpn.net/zh-tw/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
