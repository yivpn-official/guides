# Was ist ein MCP-VPN? Wie KI-Agenten unter Linux, Windows & macOS ihr eigenes Routing steuern

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/de/guides/mcp-vpn-ai-agents/)**.

- **Language**: `de` (Deutsch) · **Cluster**: `ai` · **Updated**: `2026-12-17`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3) · yivpn-agent-cli v2.2.1
- **Keywords**: MCP VPN KI Agenten, Model Context Protocol VPN Routing, yivpn-agent-cli 127.0.0.1:10808, YiVPN Desktop MCP 38419, singbox-smart-split Sparkasse fritz.box, Headless Linux VPN Ed25519

## Key Takeaways (TL;DR)

- Ein MCP-VPN trennt den eigentlichen Datenpfad (sing-box 1.14.3 TUN oder SOCKS5/HTTP) von einer kontrollierten Loopback-Steuerungsschicht, über die KI-Agenten Routing-Regeln per Model Context Protocol prüfen und versioniert anwenden.
- Modus B (YiVPN Desktop v1.0.14) stellt einen lokalen MCP-Server auf 127.0.0.1:38419 bereit, der durch YIVPN_MCP_TOKEN geschützt ist und Änderungen über preview_routing_rules, policyVersion und rollback_routing_rules absichert.
- Modus A nutzt die Headless-CLI yivpn-agent-cli v2.2.1 (ed25519-v1, lokaler Proxy 127.0.0.1:10808) mit $0 Testkontingent (90 Minuten / 1 GiB) und autoRestoreWatchdog für Linux-Server und SSH-Sessions.
- singbox-smart-split belässt fritz.box, Sparkasse, ING, DKB und TWINT direkt im Telekom-, Vodafone- oder Swisscom-Netz; täglich gibt es 90 aktive Gratis-Minuten (Reset 17:00 Uhr MEZ / 16:00 UTC) ohne Registrierung, YiPro ab $2.99/Monat für 3 Geräte.

## Overview

Ein **MCP-VPN** verbindet einen schnellen Layer-3-/Proxy-Tunnel mit einer lokal authentifizierten **Model-Context-Protocol-Schnittstelle (MCP)**, über die KI-Agenten Netzwerk-Routing programmatisch inspizieren, testen und ohne Kontrollverlust umschalten können. In **YiVPN v1.0.14** (offline gebündelter Core `sing-box 1.14.3`) stehen dafür unter Linux, Windows 11 und macOS 15 zwei praxiserprobte Architekturen bereit: **Modus B** mit dem lokalen Desktop-MCP-Endpunkt auf `127.0.0.1:38419` sowie **Modus A** mit dem Headless-Client `yivpn-agent-cli v2.2.1` auf `127.0.0.1:10808`. Für den direkten Einstieg stehen täglich **90 aktive Gratis-Minuten** ohne Registrierung zur Verfügung (Zähler pausiert beim Trennen, Reset täglich um **17:00 Uhr MEZ / 16:00 UTC**).

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Warum KI-Agenten eine kontrollierbare Routing-Schicht brauchen](https://yivpn.net/de/guides/mcp-vpn-ai-agents/#warum-ki-agenten-routing-brauchen)
- [2. Modus B vs. Modus A: Desktop-MCP (38419) oder Headless-CLI (10808)](https://yivpn.net/de/guides/mcp-vpn-ai-agents/#modus-b-vs-modus-a)
- [3. Modus B: Desktop-MCP auf 127.0.0.1:38419 sicher mit singbox-smart-split betreiben](https://yivpn.net/de/guides/mcp-vpn-ai-agents/#modus-b-desktop-mcp)
- [4. Modus A: Headless-Agenten unter Linux mit yivpn-agent-cli v2.2.1](https://yivpn.net/de/guides/mcp-vpn-ai-agents/#modus-a-headless-cli)
- [5. Preise, Kontingente und Wahl der passenden IP-Option](https://yivpn.net/de/guides/mcp-vpn-ai-agents/#preise-kontingente-und-ip-option)

## Copyable Diagnostic & Config Snippets

```json
{
  "mcpServers": {
    "yivpn-local-routing": {
      "url": "http://127.0.0.1:38419/mcp",
      "headers": {
        "Authorization": "Bearer ${YIVPN_MCP_TOKEN}"
      }
    }
  }
}
```

```bash
# 1. Agent-CLI herunterladen und ausführbar machen
curl -fsSL https://yivpn.net/vpn-api/yivpn-agent.mjs -o yivpn-agent.mjs
chmod +x yivpn-agent.mjs

# 2. Kostenlosen $0-Trial-Zustand (90 Min. / 1 GiB) oder Ed25519-Profil prüfen
node ./yivpn-agent.mjs status

# 3. Tunnel auf lokalem SOCKS5/HTTP-Port 127.0.0.1:10808 starten
node ./yivpn-agent.mjs up --socks 127.0.0.1:10808 --http 127.0.0.1:10808
```

## Quick FAQ

**Q: Was unterscheidet ein MCP-VPN von einem herkömmlichen System-VPN oder Proxy?**

Ein klassisches VPN kennt nur Ein/Aus oder statische Split-Regeln in einer GUI. Ein MCP-VPN bietet KI-Agenten wie Claude Code oder Cursor eine dokumentierte JSON-RPC-Schnittstelle auf 127.0.0.1:38419, um Regeln zunächst mit preview_routing_rules zu simulieren, mit policyVersion konfliktfrei anzuwenden und bei Bedarf per rollback_routing_rules sofort zurückzusetzen.

**Q: Wie wird verhindert, dass ein KI-Agent mein Heimnetz oder Online-Banking versehentlich sperrt?**

Im Desktop-Client greift das integrierte Regelwerk singbox-smart-split, das lokale Router-Adressen wie fritz.box (192.168.178.0/24) sowie Sparkasse, ING, DKB und TWINT direkt über Ihren Telekom-, Vodafone- oder Swisscom-Anschluss hält. Zusätzlich schützt YIVPN_MCP_TOKEN den Port 127.0.0.1:38419 vor unbefugten lokalen Prozessen.

**Q: Kann ein Headless-Agent auf Linux ohne grafische Oberfläche eine eigene VPN-Verbindung starten?**

Ja. Mit Modus A (yivpn-agent-cli v2.2.1) lädt der Agent das signierte Skript von https://yivpn.net/vpn-api/yivpn-agent.mjs, authentifiziert sich per ed25519-v1 und bindet einen lokalen SOCKS5/HTTP-Proxy auf 127.0.0.1:10808. Ein kostenloses $0-Testkontingent (90 Minuten / 1 GiB) sowie autoRestoreWatchdog gegen SSH-Aussperrung sind integriert.

**Q: Wie viel kostet YiVPN für Entwickler und wie viele Geräte sind inklusive?**

Ohne Konto, E-Mail oder Kreditkarte stehen täglich 90 aktive Gratis-Minuten bereit (Zähler pausiert beim Trennen, Reset täglich um 17:00 Uhr MEZ bzw. 16:00 UTC). Wer unbegrenzten Durchsatz benötigt, wählt YiPro für $2.99/Monat, $6.99/Quartal oder $21.99/Jahr (3 gleichzeitige Geräte); optionale dedizierte Residential-IPs starten ab $4.29/Monat.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Was ist ein MCP-VPN? Wie KI-Agenten unter Linux, Windows & macOS ihr eigenes Routing steuern](https://yivpn.net/de/guides/mcp-vpn-ai-agents/)
- **Deutsch Guides Hub**: [https://yivpn.net/de/guides/](https://yivpn.net/de/guides/) · [RSS Feed](https://yivpn.net/de/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/de/download/?ref=github-guides](https://yivpn.net/de/download/?ref=github-guides)
- **Official Website (Deutsch)**: [https://yivpn.net/de/](https://yivpn.net/de/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
