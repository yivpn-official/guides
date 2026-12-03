# Proxy en lokale MCP instellen voor Claude Code, Cursor en Codex (Terminal & IDE handleiding)

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/nl/guides/ai-coding-tools-proxy/)**.

- **Language**: `nl` (Nederlands) · **Cluster**: `ai` · **Updated**: `2026-12-03`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: Claude Code proxy instellen, Cursor AI VPN Ziggo KPN, OpenAI Codex CLI proxy NL, yivpn-agent-cli 10808, lokale MCP server 38419 YiVPN, Smart Split iDEAL DigiD itsme

## Key Takeaways (TL;DR)

- Omgevingsvariabelen zoals HTTP_PROXY en HTTPS_PROXY worden vaak genegeerd door Docker, WSL2-containers en native gRPC/QUIC-bibliotheken in moderne AI-coding-tools.
- Modus A (yivpn-agent-cli v2.2.1 op 127.0.0.1:10808) levert een lichtgewicht HTTP/SOCKS5-eindpunt met Ed25519-verificatie en SSH-veilige autoRestoreWatchdog voor terminals en CI-runners.
- Modus B (YiVPN Desktop v1.0.14 met sing-box 1.14.3) vangt al het verkeer via Layer-3 Global TUN (Wintun/utun) en biedt een lokale MCP-server op 127.0.0.1:38419 met preview_routing_rules en rollback_routing_rules.
- Smart Split houdt iDEAL, DigiD, ING, Rabobank, ABN AMRO en itsme direct via Ziggo, KPN, Odido of Telenet/Proximus; 90 gratis minuten/dag (reset 17:00 CET) en YiPro vanaf $2.99/maand voor 3 apparaten.

## Overview

Softwareontwikkelaars in Amsterdam, Eindhoven, Utrecht en Antwerpen die dagelijks met **Claude Code**, **Cursor** of **OpenAI Codex** werken, merken dat standaard proxy-instellingen snel scheuren zodra er meerdere lagen meedraaien: een bedrijfsproxy of strenge firewall op kantoor, **WSL2** onder Windows 11, of piekdrukte en routeringsvertraging bij **Ziggo**, **KPN**, **Odido**, **Telenet** of **Proximus**. `YiVPN v1.0.14` (met de offline `sing-box 1.14.3`-core) lost dit op met twee duidelijke patronen: **Modus A** (`yivpn-agent-cli v2.2.1` op `127.0.0.1:10808`) voor geïsoleerde CLI-sessies, en **Modus B** (`Global TUN` + lokale MCP-bridge op `127.0.0.1:38419`) voor complete werkstations — inclusief **90 actieve gratis minuten per dag** zonder registratie (reset om **17:00 CET** / `16:00 UTC`).

## Full Guide Outline (Deep Links to yivpn.net)

- [1. OS-proxyvariabelen vs. Layer-3 Global TUN voor AI-coding-tools](https://yivpn.net/nl/guides/ai-coding-tools-proxy/#os-proxy-vs-global-tun)
- [2. Modus A: yivpn-agent-cli v2.2.1 op 127.0.0.1:10808 voor terminal en CI](https://yivpn.net/nl/guides/ai-coding-tools-proxy/#modus-a-agent-cli)
- [3. Modus B: Layer-3 Global TUN + lokale MCP-bridge (127.0.0.1:38419)](https://yivpn.net/nl/guides/ai-coding-tools-proxy/#modus-b-lokale-mcp)
- [4. Gratis 90 minuten per dag en YiPro op 3 apparaten](https://yivpn.net/nl/guides/ai-coding-tools-proxy/#gratis-limiet-en-yipro)

## Copyable Diagnostic & Config Snippets

```bash
# Modus A starten op loopback 127.0.0.1:10808 met SSH-veilige watchdog
yivpn-agent-cli up --listen 127.0.0.1:10808 --watchdog autoRestoreWatchdog

# AI-coding-tools laten werken met remote DNS-resolutie (socks5h)
export HTTP_PROXY="http://127.0.0.1:10808"
export HTTPS_PROXY="http://127.0.0.1:10808"
export ALL_PROXY="socks5h://127.0.0.1:10808"
export NO_PROXY="localhost,127.0.0.1,192.168.0.0/16,.local"

claude --print "Controleer proxy- en DNS-bereikbaarheid"
```

```json
{
  "mcpServers": {
    "yivpn-routing": {
      "url": "http://127.0.0.1:38419/mcp",
      "headers": {
        "Authorization": "Bearer ${YIVPN_MCP_TOKEN}"
      }
    }
  }
}
```

## Quick FAQ

**Q: Waarom werken HTTP_PROXY en HTTPS_PROXY niet altijd in Claude Code, Cursor of WSL2?**

Sommige sub-processen (zoals Docker builds, Rust/Go-binaries of WSL2 in NAT-modus) negeren shell-proxyvariabelen of sturen DNS-aanvragen buiten de proxy om. Layer-3 Global TUN (Wintun op Windows 11, utun op macOS 15) onderschept het volledige IP-verkeer op kernelniveau zonder per-tool configuratie.

**Q: Hoe voorkomt de lokale MCP-bridge (127.0.0.1:38419) dat een AI-agent mijn verbinding breekt?**

De lokale MCP-interface is beveiligd met YIVPN_MCP_TOKEN en dwingt wijzigingen af via preview_routing_rules, gecontroleerde policyVersion-toepassing en directe rollback_routing_rules als een lokaal domein onbereikbaar blijkt.

**Q: Blijven iDEAL, DigiD, ING, Rabobank, ABN AMRO en itsme werken met Global TUN?**

Ja. Het regelwerk singbox-smart-split routeert iDEAL, DigiD, Nederlandse banken en het Belgische itsme rechtstreeks via uw Ziggo-, KPN-, Odido-, Telenet- of Proximus-verbinding, terwijl AI-API's en buitenlandse registries door de tunnel gaan.

**Q: Wat is inbegrepen bij het gratis plan en hoeveel apparaten ondersteunt YiPro?**

U krijgt dagelijks 90 actieve gratis minuten zonder e-mailadres of creditcard; de timer pauzeert bij loskoppelen en wordt om 17:00 CET (16:00 UTC) gereset. YiPro ($2.99/maand, $6.99/kwartaal of $21.99/jaar) werkt met een anonieme activatiecode (YIVP-XXXX-XXXX-XXXX) op maximaal 3 gelijktijdige apparaten.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Proxy en lokale MCP instellen voor Claude Code, Cursor en Codex (Terminal & IDE handleiding)](https://yivpn.net/nl/guides/ai-coding-tools-proxy/)
- **Nederlands Guides Hub**: [https://yivpn.net/nl/guides/](https://yivpn.net/nl/guides/) · [RSS Feed](https://yivpn.net/nl/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/nl/download/?ref=github-guides](https://yivpn.net/nl/download/?ref=github-guides)
- **Official Website (Nederlands)**: [https://yivpn.net/nl/](https://yivpn.net/nl/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
