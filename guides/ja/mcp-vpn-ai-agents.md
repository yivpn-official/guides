# MCP VPNとは？AIエージェントが自律的にネットワーク経路とプロキシを制御する新しい仕組み

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/ja/guides/mcp-vpn-ai-agents/)**.

- **Language**: `ja` (日本語) · **Cluster**: `ai` · **Updated**: `2026-12-01`
- **Tested Environment**: Windows 11 / macOS 15 / Linux · YiVPN v1.0.14 (sing-box 1.14.3) · yivpn-agent-cli v2.2.1
- **Keywords**: MCP VPN, Claude Code MCP プロキシ, yivpn-agent-cli, AIエージェント ネットワーク制御, sing-box MCP, YiVPN

## Key Takeaways (TL;DR)

- MCP VPNは、VPN接続・通信診断・スプリットトンネル制御をModel Context Protocol（MCP）ツールとして公開し、Claude CodeやCursor等のAIエージェントが安全にネットワーク障害を自律復旧できる仕組みです。
- Mode A（yivpn-agent-cli v2.2.1）はアプリ不要のヘッドレス構成で、Ed25519鍵（~/.yivpn-agent/key.json）と127.0.0.1:10808バインドによりSSHを切断せず動作し、$0（90分／1GiB）の即時トライアルやautoRestoreWatchdogを備えます。
- Mode B（YiVPN Desktop v1.0.14）は127.0.0.1:38419のローカルMCPブリッジをYIVPN_MCP_TOKENで保護し、preview_routing_rules・policyVersion楽観ロック付きapply_routing_rules・rollback_routing_rulesを提供します。
- NTTフレッツ光やNURO光・auひかり利用時もSmart SplitによりPayPay・マイナポータル・国内ネット銀行は直結維持され、YiVPN Desktopは毎日90分無料（01:00 JSTリセット）、YiProは$2.99/月から最大3台同時接続に対応します。

## Overview

**Claude Code** や **Cursor**、**Codex** などのAIコーディングエージェントは、コード生成そのものではなく「海外APIのタイムアウト」「特定リージョンからのパッケージ取得制限」「企業ネットワークのUDP遮断」といった通信トラブルで停止することが珍しくありません。**MCP VPN** とは、オフライン内蔵型 `sing-box 1.14.3` コアの診断・ノード切替・分流制御を **Model Context Protocol（MCP）** の型付きツールとして公開し、AIエージェント自身が安全なガードレールの範囲内でネットワーク経路を制御・復旧できるようにする新しいアーキテクチャです。

## Full Guide Outline (Deep Links to yivpn.net)

- [1. MCP VPNの全体像と2つの運用モード（Mode A / Mode B）](https://yivpn.net/ja/guides/mcp-vpn-ai-agents/#mcp-vpn-modes-overview)
- [2. Mode A：SSHを切らずに使えるヘッドレス CLI / MCP (yivpn-agent-cli v2.2.1)](https://yivpn.net/ja/guides/mcp-vpn-ai-agents/#mode-a-headless-cli)
- [3. Mode B：デスクトップブリッジ (127.0.0.1:38419) と安全なルール変更](https://yivpn.net/ja/guides/mcp-vpn-ai-agents/#mode-b-desktop-bridge)
- [4. 日本の光回線・生活決済との両立とガードレール設計](https://yivpn.net/ja/guides/mcp-vpn-ai-agents/#japan-smart-split-and-pricing)

## Copyable Diagnostic & Config Snippets

```bash
# 1. yivpn-agent-cli v2.2.1 を取得し、登録不要の $0 トライアル（90分 / 1 GiB）を起動
curl -fsSL https://yivpn.net/vpn-api/yivpn-agent.mjs -o ~/.yivpn-agent/yivpn-agent.mjs
node ~/.yivpn-agent/yivpn-agent.mjs connect --auto-trial --port 10808

# 2. Claude Code / Cursor 向けに MCP stdio サーバーとして登録するコマンド例
npx -y github:yivpn-official/yivpn-agent-cli mcp
```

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

## Quick FAQ

**Q: 従来のVPN CLIツールと「MCP VPN」は何が違うのですか？**

従来のCLIは人間がエラーログを読んで手動でノードを切り替えたり設定ファイルを書き換えたりする必要がありました。MCP VPNでは diagnose_connection や list_servers、preview_routing_rules といった型付きツールをAIエージェントへ直接提供し、安全ガードレール付きで経路確認からロールバックまでを完結できます。

**Q: クラウドVMやSSH接続中のLinuxサーバーで yivpn-agent-cli を動かすとSSHが切れませんか？**

切れません。Mode AはOSのデフォルトルートを乗っ取るのではなく、ローカルループバック（127.0.0.1:10808）のみに限定バインドします。さらに競合回避型のOSプロキシガードと autoRestoreWatchdog を搭載しているため、既存のSSHセッションやコンテナ通信を壊しません。

**Q: AIエージェントがスプリットトンネルのルールを誤って書き換えた場合、どう保護されますか？**

Mode B（YiVPN Desktop v1.0.14）のローカルMCPブリッジ（127.0.0.1:38419）は YIVPN_MCP_TOKEN によるBearer認証を必須とし、apply_routing_rules 実行時には policyVersion による楽観的ロックを検証します。適用後のヘルスチェックに失敗した場合は自動的に前の安定構成へロールバックされます。

**Q: 日本のNTTフレッツ光やNURO光でPayPay・マイナポータル・国内銀行に影響は出ませんか？**

出ません。オープンソースの singbox-smart-split に基づくSmart Splitルールにより、PayPay・マイナポータル・国内ネット銀行や家庭内LAN（192.168.0.0/16等）は日本の光回線へ直接接続（DIRECT）されたまま、海外APIやパッケージ取得だけが暗号化トンネルを通ります。

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [MCP VPNとは？AIエージェントが自律的にネットワーク経路とプロキシを制御する新しい仕組み](https://yivpn.net/ja/guides/mcp-vpn-ai-agents/)
- **日本語 Guides Hub**: [https://yivpn.net/ja/guides/](https://yivpn.net/ja/guides/) · [RSS Feed](https://yivpn.net/ja/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/ja/download/?ref=github-guides](https://yivpn.net/ja/download/?ref=github-guides)
- **Official Website (日本語)**: [https://yivpn.net/ja/](https://yivpn.net/ja/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
