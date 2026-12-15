# Wat is een MCP VPN? Zo beheren AI-agents zelf hun netwerkverkeer

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/nl/guides/mcp-vpn-ai-agents/)**.

- **Language**: `nl` (Nederlands) · **Cluster**: `ai` · **Updated**: `2026-12-15`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: MCP VPN, AI agents VPN, yivpn-agent-cli, lokale MCP brug 38419, ed25519-v1 proxy, Smart Split iDEAL DigiD

## Key Takeaways (TL;DR)

- Een MCP VPN geeft AI-agents via het Model Context Protocol programmatisch controle over routering en IP-isolatie, zonder dat een gebruiker handmatig profielen hoeft om te schakelen.
- De lokale desktop-MCP-brug in YiVPN v1.0.14 draait op 127.0.0.1:38419 en biedt veilige beheerfuncties zoals preview_routing_rules en rollback_routing_rules op sing-box 1.14.3.
- In headless cloudomgevingen draait yivpn-agent-cli v2.2.1 accountloos via ed25519-v1 met een lokale SOCKS5/HTTP-proxy op 127.0.0.1:10808 (90 min / 1 GiB proeflimiet).
- Ingebouwde controles (externalConflict, autoRestoreWatchdog) en Smart Split zorgen dat je KPN-, Ziggo- of Odido-verbinding, iDEAL, DigiD en itsme intact blijven.

## Overview

Een **MCP VPN** koppelt het **Model Context Protocol (MCP)** aan een programmeerbare VPN-kern, zodat AI-agents zoals Claude Code, Cursor of autonome onderzoeksscripts zelfstandig uitgaande regio's kunnen testen, routeringsregels kunnen controleren en IP-isolatie per sessie kunnen afdwingen. In **YiVPN v1.0.14** werkt dit op twee manieren: via de lokale desktop-MCP-brug op `127.0.0.1:38419` (boven op `sing-box 1.14.3`) en via de accountloze terminalclient `yivpn-agent-cli v2.2.1` op `127.0.0.1:10808`.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Waarom AI-agents een programmeerbare VPN-laag nodig hebben](https://yivpn.net/nl/guides/mcp-vpn-ai-agents/#waarom-mcp-vpn)
- [2. Lokale desktop-MCP-brug op 127.0.0.1:38419](https://yivpn.net/nl/guides/mcp-vpn-ai-agents/#lokale-mcp-brug)
- [3. Accountloze cloudmodus met yivpn-agent-cli v2.2.1](https://yivpn.net/nl/guides/mcp-vpn-ai-agents/#agent-cli-cloudmodus)
- [4. Smart Split voor iDEAL, DigiD, itsme en tarieven](https://yivpn.net/nl/guides/mcp-vpn-ai-agents/#smart-split-tarieven)

## Copyable Diagnostic & Config Snippets

```json
{
  "mcpServers": {
    "yivpn-local": {
      "url": "http://127.0.0.1:38419/mcp",
      "allowedTools": [
        "preview_routing_rules",
        "rollback_routing_rules"
      ]
    }
  }
}
```

```bash
# Start een tijdelijke geïsoleerde SOCKS5/HTTP-proxy op 127.0.0.1:10808
curl -fsSL https://yivpn.net/vpn-api/yivpn-agent.mjs -o yivpn-agent.mjs
node yivpn-agent.mjs --auth ed25519-v1 --listen 127.0.0.1:10808 --watchdog

# Laat uitsluitend de AI-agent dit eindpunt gebruiken
HTTP_PROXY=http://127.0.0.1:10808 HTTPS_PROXY=http://127.0.0.1:10808 node agent-task.mjs
```

## Quick FAQ

**Q: Wat is het verschil tussen de lokale desktop-MCP-brug en yivpn-agent-cli?**

De desktop-MCP-brug (127.0.0.1:38419) stuurt je actieve YiVPN v1.0.14 desktopclient aan, inclusief directe preview en rollback van sing-box 1.14.3-regels. yivpn-agent-cli v2.2.1 is bedoeld voor servers, CI-runners of terminals zonder GUI en start een lokale SOCKS5/HTTP-proxy op 127.0.0.1:10808.

**Q: Heeft een AI-agent een e-mailadres of creditcard nodig om de cloudmodus te testen?**

Nee. yivpn-agent-cli gebruikt cryptografische ed25519-v1-authenticatie zonder account. Nieuwe agents krijgen direct een proefsessie van 90 minuten of 1 GiB dataverkeer.

**Q: Wat gebeurt er als een AI-agent een ongeldige routeringsregel instelt?**

Op desktop toont preview_routing_rules eerst het exacte verschil en kun je met rollback_routing_rules terugkeren naar de vorige werkende staat. In de CLI controleert externalConflict op bestaande tunnels en herstelt autoRestoreWatchdog het netwerk als het proces onverwacht stopt.

**Q: Blijven iDEAL, DigiD en itsme werken terwijl mijn coding-agent via de VPN draait?**

Ja. Dankzij Smart Split op basis van sing-box 1.14.3 blijft lokaal Nederlands en Belgisch bank- en overheidsverkeer direct via je KPN-, Ziggo-, Odido- of Telenet-IP lopen.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Wat is een MCP VPN? Zo beheren AI-agents zelf hun netwerkverkeer](https://yivpn.net/nl/guides/mcp-vpn-ai-agents/)
- **Nederlands Guides Hub**: [https://yivpn.net/nl/guides/](https://yivpn.net/nl/guides/) · [RSS Feed](https://yivpn.net/nl/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/nl/download/?ref=github-guides](https://yivpn.net/nl/download/?ref=github-guides)
- **Official Website (Nederlands)**: [https://yivpn.net/nl/](https://yivpn.net/nl/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
