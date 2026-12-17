# 什麼是 MCP VPN？讓 AI Agent 自動管理桌面與無頭伺服器網路路由

> **Canonical 完整原文**：本頁為 GitHub 速查版（含核心重點、章節直達目錄、指令範例與 FAQ），完整對比表格與最新更新請瀏覽官網原文：**[https://yivpn.net/zh-tw/guides/mcp-vpn-ai-agents/](https://yivpn.net/zh-tw/guides/mcp-vpn-ai-agents/)**

- **Language**: `zh-tw` (繁體中文) · **Cluster**: `ai` · **Updated**: `2026-12-17`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3) · yivpn-agent-cli v2.2.1
- **Keywords**: MCP VPN, 127.0.0.1:38419, yivpn-agent-cli, Claude Code MCP 代理, singbox-smart-split, YiVPN

## 核心结论速览（TL;DR）

- MCP VPN 將 VPN 連線狀態、節點診斷與 Smart Split 分流規則封裝為標準 Model Context Protocol（MCP）工具，讓 Claude Desktop、Cursor 與 Claude Code 能在安全邊界內自行排錯與調整路由。
- 桌面端 YiVPN v1.0.14（離線內建 sing-box 1.14.3）提供受 YIVPN_MCP_TOKEN 保護的本地 MCP 橋接（127.0.0.1:38419），支援 preview_routing_rules、帶 policyVersion 鎖的 apply_routing_rules 與 rollback_routing_rules。
- 無頭 Linux / Docker 主機可使用 yivpn-agent-cli v2.2.1（ed25519-v1 金鑰驗證），僅監聽 127.0.0.1:10808 不中斷既有 SSH，內建 autoRestoreWatchdog 與 $0（90 分鐘 / 1 GiB）即時試用。
- 香港與台灣開發者在啟用 AI 代理分流時，內建 singbox-smart-split 仍讓 PayMe、轉數快 FPS、八達通、台灣網銀與 LINE Pay 維持 HiNet / HKBN 本地直連；YiPro $2.99/月起支援 3 部裝置併發。

## 摘要

無論是在香港透過 HKBN 開發卻頻繁遭遇 Claude API 地區封鎖，還是在台灣使用中華電信 HiNet 進行跨區 CI/CD 建置時遇到海外依賴套件超時，AI 編程代理停擺的原因往往不是模型能力不足，而是網路出口與路由規則未能即時配合。**MCP VPN** 正是將離線內建 `sing-box 1.14.3` 的網路連線、延遲診斷與分流規則管理，標準化為 **Model Context Protocol（MCP）** 工具介面——讓 **Claude Desktop**、**Cursor** 與 **Claude Code** 能在嚴格的安全護欄下自動偵測並修復連線問題。

## 完整正文目录（直达官网对应章节）

- [1. 什麼是 MCP VPN？雙模式架構總覽](https://yivpn.net/zh-tw/guides/mcp-vpn-ai-agents/#what-is-mcp-vpn)
- [2. Mode B 桌面端實戰：127.0.0.1:38419 的三段式安全路由控管](https://yivpn.net/zh-tw/guides/mcp-vpn-ai-agents/#desktop-local-mcp-bridge)
- [3. Mode A 無頭伺服器實戰：yivpn-agent-cli v2.2.1 與 SSH 防斷線設計](https://yivpn.net/zh-tw/guides/mcp-vpn-ai-agents/#headless-yivpn-agent-cli)
- [4. 香港與台灣開發環境：保住 PayMe、FPS、LINE Pay 與雙協議調優](https://yivpn.net/zh-tw/guides/mcp-vpn-ai-agents/#hk-tw-smart-split-and-protocols)

## 可直接复制的排查 / 配置命令

```json
{
  "mcpServers": {
    "yivpn-desktop": {
      "url": "http://127.0.0.1:38419/mcp",
      "headers": {
        "Authorization": "Bearer ${YIVPN_MCP_TOKEN}"
      }
    }
  }
}
```

```bash
# 下載 yivpn-agent-cli v2.2.1 單檔腳本並啟動 $0 免註冊試用（90 分鐘 / 1 GiB）
curl -fsSL https://yivpn.net/vpn-api/yivpn-agent.mjs -o ~/.yivpn-agent/yivpn-agent.mjs
node ~/.yivpn-agent/yivpn-agent.mjs connect --auto-trial --port 10808

# 作為 Claude Code 或 Cursor 的 MCP stdio 伺服器掛載
npx -y github:yivpn-official/yivpn-agent-cli mcp
```

## 常见问题速答（FAQ）

**Q: 傳統 VPN CLI 跟「MCP VPN」有什麼實質差別？**

傳統 CLI 需要開發者自行翻看日誌、手動切換節點或改寫複雜的 JSON 路由表；MCP VPN 則把狀態查詢、連線診斷與分流預覽暴露為結構化 MCP 工具，讓 AI Agent 在執行建置或 API 呼叫遇阻時，能以「先預覽、帶版本鎖套用、異常自動回滾」的安全流程自我修復。

**Q: 香港或台灣開發者讓 AI Agent 修改分流規則，會不會誤把 PayMe、LINE Pay 或本地網銀切走？**

不會。YiVPN v1.0.14 內建開源 singbox-smart-split 規則庫，香港的 PayMe、轉數快 FPS、八達通及匯豐/中銀香港網銀，以及台灣的 LINE Pay、國泰/中信/玉山網銀皆預設走直連（DIRECT）通道，本地 MCP 修改規則前亦可透過 preview_routing_rules 確認影響範圍。

**Q: 在遠端 Ubuntu 或 Docker 容器執行 yivpn-agent-cli v2.2.1 會斷開 SSH 連線嗎？**

不會。無頭模式僅於本地迴圈 127.0.0.1:10808 開啟 SOCKS5 / HTTP 代理閘道，不會接管主機的預設路由表（0.0.0.0/0），且具備衝突防護與 autoRestoreWatchdog 看門狗，異常退出時會自動恢復原環境設定。

**Q: 免費用戶或團隊多設備如何體驗 MCP VPN？**

YiVPN 桌面端免註冊即享每日 90 分鐘活躍免費額度（香港與台北時間每日 00:00 / 16:00 UTC 重置，斷線即暫停）；無頭 CLI 亦提供 $0（90 分鐘 / 1 GiB）試用。若需全天候開發，升級 YiPro 僅 $2.99/月（$6.99/季、$21.99/年）即可支援 3 部裝置同時在線，另可選配專屬住宅 IP（$4.29/月起）。

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [什麼是 MCP VPN？讓 AI Agent 自動管理桌面與無頭伺服器網路路由](https://yivpn.net/zh-tw/guides/mcp-vpn-ai-agents/)
- **繁體中文 Guides Hub**: [https://yivpn.net/zh-tw/guides/](https://yivpn.net/zh-tw/guides/) · [RSS Feed](https://yivpn.net/zh-tw/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/zh-tw/download/?ref=github-guides](https://yivpn.net/zh-tw/download/?ref=github-guides)
- **Official Website (繁體中文)**: [https://yivpn.net/zh-tw/](https://yivpn.net/zh-tw/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
