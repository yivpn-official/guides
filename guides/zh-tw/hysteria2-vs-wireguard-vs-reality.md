# Hysteria2 vs WireGuard vs VLESS+REALITY：海纜擠塞與流動 5G 環境下邊種協定最穩？

> **Canonical 完整原文**：本頁為 GitHub 速查版（含核心重點、章節直達目錄、指令範例與 FAQ），完整對比表格與最新更新請瀏覽官網原文：**[https://yivpn.net/zh-tw/guides/hysteria2-vs-wireguard-vs-reality/](https://yivpn.net/zh-tw/guides/hysteria2-vs-wireguard-vs-reality/)**

- **Language**: `zh-tw` (繁體中文) · **Cluster**: `comparison` · **Updated**: `2026-12-09`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: Hysteria2 WireGuard 比較, VLESS REALITY 測速, 中華電信 HiNet 海纜擠塞, HKBN 網上行 5G 丟包, Smart Split PayMe LINE Pay, YiVPN

## 核心结论速览（TL;DR）

- 香港寬頻 HKBN、網上行（Netvigator）及台灣中華電信 HiNet 在晚間高峰海纜擠塞或 5G 流動網路切換時，常出現 5%–15% 封包遺失與 UDP 限速，傳統 WireGuard 的實測吞吐量與響應穩定度會明顯下滑。
- YiVPN v1.0.14 的 Hysteria2 採用 Let's Encrypt ISRG Root X2 短憑證鏈（控制在 RFC 9000 3× 放大限制內），並啟用 disablePathMTUDiscovery: true 與 mode: auto，在高丟包與 CGNAT 環境仍能維持流暢連線。
- 遇上公司防火牆、飯店或咖啡廳封鎖 UDP 連接埠時，一鍵切換至偽裝標準 HTTPS 流量的 VLESS+REALITY（TCP/443 Vision + BBR/fq），即可無縫保持遠端工作與開發連線。
- 透過 100% 離線內建 sing-box 1.14.3 核心與開源 singbox-smart-split，PayMe、轉數快 FPS、八達通、LINE Pay、街口支付及港台網銀自動本地直連（DIRECT）；免註冊每日免費 90 分鐘（00:00 HKT/TST 重置），YiPro $2.99/月支援 3 部裝置同時在線。

## 摘要

無論是在香港使用 **香港寬頻 HKBN**、**網上行（Netvigator）**，還是在台灣使用 **中華電信 HiNet** 光世代，不少用戶都遇過同一種困擾：本地 Speedtest 隨便跑出數百 Mbps，但一到晚上 8 點至深夜海纜擠塞時段，或者外出切換成 **5G 流動網路** 時，海外雲端工具、SSH 終端與串流媒體便開始轉圈甚至斷線。究竟是 **WireGuard**、**Hysteria2** 還是 **VLESS+REALITY** 最能扛住真實跨境丟包？以下結合 `0%`、`5%`、`15%` 丟包率模擬實測，從協定底層與港台本地支付相容性一次拆解。

## 完整正文目录（直达官网对应章节）

- [1. 海纜擠塞與 5G 流動網路點解會令傳統 VPN「假死」？](https://yivpn.net/zh-tw/guides/hysteria2-vs-wireguard-vs-reality/#cable-congestion-and-5g-loss)
- [2. 0% / 5% / 15% 丟包實測：Hysteria2 vs WireGuard vs VLESS+REALITY](https://yivpn.net/zh-tw/guides/hysteria2-vs-wireguard-vs-reality/#protocol-packet-loss-benchmark)
- [3. YiVPN 底層調校：短憑證鏈、MTU 黑洞防護與 BBR/fq](https://yivpn.net/zh-tw/guides/hysteria2-vs-wireguard-vs-reality/#protocol-engineering-details)
- [4. Smart Split 保護本地生活：PayMe、FPS、LINE Pay 與網銀直連](https://yivpn.net/zh-tw/guides/hysteria2-vs-wireguard-vs-reality/#smart-split-hk-tw-direct)
- [5. 免費實測與多裝置方案選擇建議](https://yivpn.net/zh-tw/guides/hysteria2-vs-wireguard-vs-reality/#free-trial-and-plans)

## 可直接复制的排查 / 配置命令

```bash
# 1. 檢查出口 IP 與 TLS/HTTP 協議握手狀態
curl -s https://www.cloudflare.com/cdn-cgi/trace | grep -E "ip=|loc=|http=|tls="

# 2. 驗證香港與台灣本地重要金融／網域是否維持直連低延遲（TTFB 應在數十毫秒內）
curl -o /dev/null -s -w "HK_FPS_Ping: %{time_starttransfer}s\n" https://fps.hkicl.com.hk
curl -o /dev/null -s -w "TW_Bank_Ping: %{time_starttransfer}s\n" https://www.bot.com.tw
```

```json
{
  "route": {
    "rules": [
      { "ip_is_private": true, "outbound": "direct" },
      { "domain_suffix": ["payme.hsbc.com.hk", "octopus.com.hk", "line.me", "jkopay.com", "gov.hk", "gov.tw"], "outbound": "direct" },
      { "rule_set": ["geosite-hk", "geosite-tw", "geoip-hk", "geoip-tw"], "outbound": "direct" }
    ],
    "final": "proxy"
  }
}
```

## 常见问题速答（FAQ）

**Q: 為何屋企用緊 1000M HKBN、網上行或者中華電信 HiNet，夜晚連去海外 AI 或 GitHub 依然會卡頓斷線？**

本地測速只反映香港或台灣境內機房頻寬；晚間 20:00–24:00 跨海纜出口擠塞時，會出現 5% 至 15% 的隨機封包遺失與延遲抖動，加上電訊商對標準 UDP 流量較容易限速，導致一般 VPN 觸發頻繁重傳與連線假死。

**Q: Hysteria2 的 ISRG Root X2 短憑證鏈和 disablePathMTUDiscovery: true 有咩實際作用？**

QUIC 連線建立初期有 RFC 9000 規定的 3 倍（3×）位址驗證放大限制，ISRG Root X2 短憑證鏈能縮減握手封包體積，提升丟包環境下的首次連線成功率；而 disablePathMTUDiscovery: true（搭配 mode: auto）則可繞過 5G CGNAT 與家用路由器封鎖 ICMP 導致的 MTU 黑洞停擺問題。

**Q: 開著 VPN 買嘢用 PayMe、轉數快 FPS、八達通或者 LINE Pay、街口支付會唔會被鎖帳戶？**

唔會。YiVPN 內建開源 singbox-smart-split 分流規則與 Global TUN 虛擬網卡，會將 PayMe、轉數快 FPS、八達通、LINE Pay、街口支付，以及香港與台灣各大銀行的網銀及 .hk / .tw 網域自動維持在本地直連（DIRECT），唔會誤判為海外異常登入。

**Q: 每日 90 分鐘免費額度點樣計算？YiPro 付費方案支援幾多部裝置？**

免費版無需註冊電郵或綁定信用卡，僅計算實際連線的活躍分鐘數（斷線即暫停計時），每日於香港／台北時間 00:00（即 16:00 UTC）重置。若需要全天候多裝置連線，YiPro 方案為 $2.99/月（$6.99/季、$21.99/年），憑匿名啟用碼 YIVP-XXXX-XXXX-XXXX 支援 3 部裝置同時在線，另可加購 $4.29/月起的獨立住宅 IP。

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Hysteria2 vs WireGuard vs VLESS+REALITY：海纜擠塞與流動 5G 環境下邊種協定最穩？](https://yivpn.net/zh-tw/guides/hysteria2-vs-wireguard-vs-reality/)
- **繁體中文 Guides Hub**: [https://yivpn.net/zh-tw/guides/](https://yivpn.net/zh-tw/guides/) · [RSS Feed](https://yivpn.net/zh-tw/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/zh-tw/download/?ref=github-guides](https://yivpn.net/zh-tw/download/?ref=github-guides)
- **Official Website (繁體中文)**: [https://yivpn.net/zh-tw/](https://yivpn.net/zh-tw/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
