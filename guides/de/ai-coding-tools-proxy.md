# Claude Code, Cursor & Codex hinter Proxy und Global TUN: Lokales MCP- & CLI-Setup für Entwickler

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/de/guides/ai-coding-tools-proxy/)**.

- **Language**: `de` (Deutsch) · **Cluster**: `ai` · **Updated**: `2026-12-03`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: Claude Code Proxy WSL2, Cursor AI VPN Telekom Peering, OpenAI Codex CLI Proxy Setup, yivpn-agent-cli 10808, YiVPN lokaler MCP Server 38419, sing-box Smart Split Sparkasse

## Key Takeaways (TL;DR)

- Abendliche Peering-Engpässe bei Telekom/Vodafone, WSL2-NAT-Brücken und strikte Firmen-Proxys bremsen Streaming-Antworten von Claude Code, Cursor und OpenAI Codex oft durch Timeouts oder HTTP/2-Abbrüche aus.
- Modus A nutzt yivpn-agent-cli v2.2.1 auf 127.0.0.1:10808 mit Ed25519-Authentifizierung und SSH-sicherem autoRestoreWatchdog — ideal für Headless-Server, CI-Runner und isolierte Terminals.
- Modus B kombiniert den Layer-3-Global-TUN (Wintun/utun) von YiVPN v1.0.14 mit der lokalen MCP-Bridge auf 127.0.0.1:38419 (YIVPN_MCP_TOKEN, preview_routing_rules, policyVersion, rollback_routing_rules).
- Smart Split hält fritz.box, 192.168.178.0/24, Sparkasse, ING und DKB direkt; 90 aktive Gratis-Minuten täglich (Reset 17:00 Uhr MEZ / 16:00 UTC), optional YiPro ab $2.99/Monat für 3 Geräte.

## Overview

Wer in Berlin, München oder Zürich mit **Claude Code**, **Cursor** oder der **OpenAI Codex CLI** arbeitet, stößt bei langen Agent-Sessions auf ein wiederkehrendes Netzwerkmuster: tagsüber im Firmen-Proxy bleiben Server-Sent Events (SSE) hängen, unter **WSL2** greifen Windows-Proxy-Variablen nicht zuverlässig, und abends zwischen 19:00 und 22:30 Uhr führen Peering-Engpässe bei Deutsche Telekom oder Vodafone zu spürbaren Latenzen Richtung `api.anthropic.com` und `api.openai.com`. `YiVPN v1.0.14` (Offline-Core `sing-box 1.14.3`) bietet dafür zwei sauber getrennte Architekturen: **Modus A** mit `yivpn-agent-cli v2.2.1` auf `127.0.0.1:10808` und **Modus B** mit systemweitem Layer-3-`Global TUN` (`Wintun` / `utun`) plus lokaler MCP-Bridge auf `127.0.0.1:38419` — jeweils mit `90 aktiven Gratis-Minuten/Tag` ohne Anmeldung (Reset **17:00 Uhr MEZ / 16:00 UTC**).

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Warum KI-Coding-Tools an Firmen-Proxys, WSL2 und Abend-Peering scheitern](https://yivpn.net/de/guides/ai-coding-tools-proxy/#warum-ki-tools-scheitern)
- [2. Modus A vs. Modus B: Welche Architektur passt zu Ihrem Workflow?](https://yivpn.net/de/guides/ai-coding-tools-proxy/#modus-a-vs-modus-b)
- [3. Modus A einrichten: yivpn-agent-cli v2.2.1 für Claude Code & Codex CLI](https://yivpn.net/de/guides/ai-coding-tools-proxy/#modus-a-agent-cli)
- [4. Modus B mit lokalem MCP-Server (127.0.0.1:38419) und Smart Split](https://yivpn.net/de/guides/ai-coding-tools-proxy/#modus-b-mcp-smart-split)
- [5. Kostenlose 90 Minuten pro Tag & YiPro für Teams mit 3 Geräten](https://yivpn.net/de/guides/ai-coding-tools-proxy/#kontingent-und-yipro)

## Copyable Diagnostic & Config Snippets

```bash
# 1. Status und Ed25519-Bindung prüfen (Modus A auf 127.0.0.1:10808)
yivpn-agent-cli status --verify-ed25519

# 2. Tunnel mit SSH-sicherem autoRestoreWatchdog starten
yivpn-agent-cli up --listen 127.0.0.1:10808 --watchdog autoRestoreWatchdog

# 3. Claude Code und OpenAI Codex gezielt über den lokalen Proxy starten
export HTTP_PROXY="http://127.0.0.1:10808"
export HTTPS_PROXY="http://127.0.0.1:10808"
export ALL_PROXY="socks5h://127.0.0.1:10808"
export NO_PROXY="localhost,127.0.0.1,192.168.178.0/24,fritz.box,.local"

claude --version && codex --version
```

```json
{
  "mcpServers": {
    "yivpn-local": {
      "url": "http://127.0.0.1:38419/mcp",
      "headers": {
        "Authorization": "Bearer ${YIVPN_MCP_TOKEN}"
      }
    }
  }
}
```

## Quick FAQ

**Q: Wann sollte ich Modus A (yivpn-agent-cli auf 127.0.0.1:10808) statt Modus B (Global TUN + MCP) wählen?**

Modus A eignet sich für Linux-Build-Server, SSH-Arbeitsstationen ohne GUI oder einzelne CLI-Sessions, in denen nur Claude Code bzw. Codex über HTTP/SOCKS5 geroutet werden soll. Modus B ist auf Windows 11 und macOS 15 überlegen, sobald auch WSL2, Docker-Builds, Cursor-Extensions und gRPC-Streams systemweit über Wintun/utun laufen müssen.

**Q: Wie schützt der lokale MCP-Server (127.0.0.1:38419) vor fehlerhaften Routing-Änderungen durch KI-Agenten?**

Jede Anfrage benötigt das Header-Token YIVPN_MCP_TOKEN. Änderungen an Routing-Regeln durchlaufen zuerst preview_routing_rules, prüfen beim Anwenden die aktuelle policyVersion gegen Race Conditions und lassen sich über rollback_routing_rules sofort auf den vorherigen Zustand zurücksetzen.

**Q: Funktionieren fritz.box, Sparkasse, ING und DKB weiterhin ohne Blockaden?**

Ja. Das Regelwerk singbox-smart-split lässt das Heimnetz 192.168.178.0/24, fritz.box sowie deutsche Banking- und E-Government-Domains direkt über Ihren Telekom-, Vodafone- oder Swisscom-Anschluss laufen, sodass TAN-Verfahren und lokale Router-Oberflächen nicht gestört werden.

**Q: Wie funktioniert das kostenlose Kontingent und wie viele Geräte deckt YiPro ab?**

Ohne Registrierung, E-Mail oder Kreditkarte stehen täglich 90 aktive Minuten zur Verfügung; beim Trennen pausiert der Zähler und wird um 17:00 Uhr MEZ (CET) / 16:00 UTC zurückgesetzt. YiPro ($2.99/Monat, $6.99/Quartal oder $21.99/Jahr) aktiviert über einen anonymen Code (YIVP-XXXX-XXXX-XXXX) bis zu 3 Geräte gleichzeitig.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Claude Code, Cursor & Codex hinter Proxy und Global TUN: Lokales MCP- & CLI-Setup für Entwickler](https://yivpn.net/de/guides/ai-coding-tools-proxy/)
- **Deutsch Guides Hub**: [https://yivpn.net/de/guides/](https://yivpn.net/de/guides/) · [RSS Feed](https://yivpn.net/de/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/de/download/?ref=github-guides](https://yivpn.net/de/download/?ref=github-guides)
- **Official Website (Deutsch)**: [https://yivpn.net/de/](https://yivpn.net/de/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
