# Vad är en MCP-VPN? Låt AI-agenter hantera sin egen nätverkstrafik säkert och automatiskt

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/sv/guides/mcp-vpn-ai-agents/)**.

- **Language**: `sv` (Svenska) · **Cluster**: `ai` · **Updated**: `2026-12-11`
- **Tested Environment**: Windows 11 / macOS 15 / Linux · YiVPN v1.0.14 (sing-box 1.14.3) · yivpn-agent-cli v2.2.1
- **Keywords**: MCP VPN, Claude Code MCP server VPN, yivpn-agent-cli, Cursor AI agent nätverk, sing-box lokal MCP, automatisk split-tunnel rollback

## Key Takeaways (TL;DR)

- En MCP-VPN exponerar nätverksdiagnostik, nodbyte och split-tunneling som typade Model Context Protocol-verktyg så att Claude Code, Cursor och Codex kan lösa blockerade anrop direkt i arbetsflödet.
- Läge A (yivpn-agent-cli v2.2.1) körs utan app i molnsandlådor, Docker eller SSH-terminaler med Ed25519-nycklar (~/.yivpn-agent/key.json), binder 127.0.0.1:10808 SSH-säkert och ger $0 90-min / 1 GiB-test med autoRestoreWatchdog.
- Läge B (YiVPN Desktop v1.0.14) öppnar en lokal MCP-brygga på 127.0.0.1:38419 skyddad med YIVPN_MCP_TOKEN samt preview_routing_rules, policyVersion-låst apply_routing_rules och rollback_routing_rules.
- YiVPN Desktop inkluderar 90 aktiva gratisminuter per dag utan konto (nollställs 17:00 CET) samt YiPro från $2.99/mån ($6.99/kvartal, $21.99/år) på upp till 3 enheter samtidigt.

## Overview

Autonoma kodverktyg som **Claude Code**, **Cursor** och **OpenAI Codex** fastnar ofta på problem som inte beror på koden: regionspärrade paketregister, IP-begränsade modell-API:er eller företagsbrandväggar på svenska nät via **Telia**, **Tele2** eller **Bahnhof**. **En MCP-VPN** löser detta genom att göra tunnelstatus, nätverksdiagnostik och split-tunneling till typade **Model Context Protocol (MCP)**-verktyg som AI-agenten kan anropa säkert – utan att du behöver lämna terminalen eller riskera trasiga nätverksinställningar.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Vad en MCP-VPN är och dess två driftlägen](https://yivpn.net/sv/guides/mcp-vpn-ai-agents/#vad-ar-en-mcp-vpn)
- [2. Läge A: Appfri CLI för molnsandlådor och SSH (yivpn-agent-cli v2.2.1)](https://yivpn.net/sv/guides/mcp-vpn-ai-agents/#lage-a-agent-cli)
- [3. Läge B: YiVPN Desktop (127.0.0.1:38419), Smart Split och svensk vardag](https://yivpn.net/sv/guides/mcp-vpn-ai-agents/#lage-b-desktop-brygga)
- [4. Skyddsräcken, daglig gratiskvot och priser](https://yivpn.net/sv/guides/mcp-vpn-ai-agents/#skyddsracken-och-priser)

## Copyable Diagnostic & Config Snippets

```bash
# Alternativ 1: Hämta appfri ESM-runtime och starta $0-test (90 min / 1 GiB) på 127.0.0.1:10808
curl -fsSL https://yivpn.net/vpn-api/yivpn-agent.mjs -o yivpn-agent.mjs
node yivpn-agent.mjs connect --auto-trial --port 10808

# Alternativ 2: Registrera som MCP stdio-server i Claude Code eller Cursor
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

**Q: Vad skiljer en vanlig VPN-klient från en MCP-VPN för AI-agenter?**

En traditionell VPN kräver att en människa manuellt byter nod eller redigerar konfigurationsfiler när curl eller ett API-anrop timar ut. En MCP-VPN ger AI-agenter 11 strukturerade verktyg i yivpn-agent-cli samt lokala regelverktyg i YiVPN Desktop v1.0.14 med inbyggda skyddsräcken och automatisk återställning.

**Q: Kan yivpn-agent-cli klippa min aktiva SSH-session i Docker eller på en fjärrserver?**

Nej. Läge A binder enbart till 127.0.0.1:10808 i stället för att ta över Linux- eller containerns standardrutt, använder ett konfliktsäkert OS-proxyskydd med autoRestoreWatchdog och lämnar befintlig SSH- och loopback-trafik orörd.

**Q: Hur skyddar YiVPN Desktop svenska bank- och myndighetstjänster när en agent ändrar regler?**

YiVPN Desktop v1.0.14 kombinerar singbox-smart-split – som håller Mobilt BankID, Swish och Skatteverket direktanslutna – med YIVPN_MCP_TOKEN på 127.0.0.1:38419 och ett optimistiskt policyVersion-lås i apply_routing_rules samt omedelbar rollback_routing_rules.

**Q: Behöver en autonom agent ett konto eller kreditkort för att börja?**

Nej. I Läge A genererar connect --auto-trial automatiskt ett lokalt Ed25519-nyckelpar (~/.yivpn-agent/key.json) och aktiverar en $0-testperiod på 90 minuter eller 1 GiB. På YiVPN Desktop ingår dessutom 90 aktiva gratisminuter varje dag utan registrering (nollställs 17:00 CET), medan YiPro kostar $2.99/mån för 3 enheter samtidigt.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Vad är en MCP-VPN? Låt AI-agenter hantera sin egen nätverkstrafik säkert och automatiskt](https://yivpn.net/sv/guides/mcp-vpn-ai-agents/)
- **Svenska Guides Hub**: [https://yivpn.net/sv/guides/](https://yivpn.net/sv/guides/) · [RSS Feed](https://yivpn.net/sv/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/sv/download/?ref=github-guides](https://yivpn.net/sv/download/?ref=github-guides)
- **Official Website (Svenska)**: [https://yivpn.net/sv/](https://yivpn.net/sv/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
