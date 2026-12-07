# Global TUN vs. System-Proxy erklärt: Warum Docker, WSL2 und CLI-Tools normales VPN ignorieren

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/de/vs/tun-vs-system-proxy/)**.

- **Language**: `de` (Deutsch) · **Cluster**: `comparison` · **Updated**: `2026-12-07`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3) · yivpn-agent-cli v2.2.1
- **Keywords**: Global TUN vs System-Proxy, WSL2 Docker VPN umgehen, Wintun utun VpnService sing-box, Smart Split Sparkasse fritz.box, yivpn-agent-cli MCP VPN

## Key Takeaways (TL;DR)

- Ein Layer-7-System-Proxy steuert nur proxy-bewusste Browser; Docker-Bridge-Netze (172.17.0.0/16), WSL2 (Hyper-V NAT), git, curl und Discord WebRTC UDP umgehen ihn direkt über Telekom, Vodafone oder O2.
- YiVPN v1.0.14 nutzt den offline gebündelten sing-box 1.14.3-Kern mit echtem Layer-3 Global TUN (Wintun unter Windows, utun unter macOS, VpnService unter Android) inklusive Hysteria2 und VLESS+REALITY.
- Mit singbox-smart-split bleiben fritz.box, 192.168.178.0/24, Sparkasse, ING, DKB, ELSTER sowie .de-Ziele direkt (DIRECT), während Entwicklungs- und Auslandsverkehr sauber durch den Tunnel läuft.
- DSGVO-freundlich ohne Konto: 90 aktive Minuten täglich kostenlos (Reset 17:00 CET / 16:00 UTC) oder YiPro ab $2.99/Monat per Code YIVP-XXXX-XXXX-XXXX auf 3 Geräten; CLI (127.0.0.1:10808) & MCP (127.0.0.1:38419) inklusive.

## Overview

Wer am deutschen Festnetz von **Telekom**, **Vodafone** oder **O2** entwickelt, containerisiert oder über **Discord** spricht, stößt bei klassischen Browser-Proxys schnell auf ein unsichtbares Routing-Loch: Der **Layer-7-System-Proxy** erfasst Chrome oder Edge, während **Docker Desktop** (`172.17.0.0/16`), **WSL2** (Hyper-V NAT), `git`, `curl` und **WebRTC-UDP** weiterhin ungeschützt über den lokalen Router ausbrechen. **YiVPN v1.0.14** schließt diese Lücke mit einem echten **Layer-3 `Global TUN`**-Adapter (`Wintun`, `utun`, `VpnService`) auf Basis des vollständig offline gebündelten `sing-box 1.14.3`-Kerns und hält gleichzeitig `fritz.box`, `192.168.178.0/24`, **Sparkasse**, **ING**, **DKB**, **ELSTER** und `.de`-Domains über [singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split) auf der direkten `DIRECT`-Leitung.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Layer-7-System-Proxy vs. Layer-3 Global TUN im Netzwerkvergleich](https://yivpn.net/de/vs/tun-vs-system-proxy/#layer7-vs-layer3-tun)
- [2. Warum Docker (172.17.0.0/16), WSL2, git und Discord UDP den Proxy umgehen](https://yivpn.net/de/vs/tun-vs-system-proxy/#docker-wsl2-cli-udp)
- [3. Smart Split für fritz.box, Sparkasse, ING, DKB und ELSTER](https://yivpn.net/de/vs/tun-vs-system-proxy/#smart-split-deutschland)
- [4. Praxistest: 90 Minuten täglich kostenlos nach DSGVO & YiPro für 3 Geräte](https://yivpn.net/de/vs/tun-vs-system-proxy/#test-und-preise)

## Copyable Diagnostic & Config Snippets

```bash
# 1. Status & lokales Agent-Proxy-Interface (Mode A: 127.0.0.1:10808) prüfen
yivpn-agent-cli status --json
curl -I -x socks5h://127.0.0.1:10808 https://api.github.com

# 2. Mode B Desktop-MCP (127.0.0.1:38419): Split-Regeln vorab prüfen und anwenden
curl -s -X POST http://127.0.0.1:38419/tools/preview_routing_rules \
  -H "Authorization: Bearer $YIVPN_MCP_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"directDomains":["fritz.box","sparkasse.de","ing.de","dkb.de","elster.de"],"directCidrs":["192.168.178.0/24"]}'
```

## Quick FAQ

**Q: Warum ignorieren Docker Desktop und WSL2 den Windows-System-Proxy?**

Der Windows-System-Proxy (WinINET) wirkt nur auf Layer 7 für Programme, die Proxy-Einstellungen aktiv abfragen. WSL2 läuft in einer eigenen Hyper-V-NAT-Umgebung und Docker-Container kommunizieren über das Bridge-Subnetz 172.17.0.0/16, sodass Pakete ohne Layer-3-TUN-Adapter direkt über die physische Netzwerkkarte an Telekom, Vodafone oder O2 gehen.

**Q: Funktionieren fritz.box, Sparkasse, ING, DKB und ELSTER bei aktivem Global TUN noch direkt?**

Ja. YiVPN v1.0.14 integriert singbox-smart-split direkt in den offline gebündelten sing-box 1.14.3-Kern. Dadurch bleiben Heimnetz-Bereiche wie fritz.box und 192.168.178.0/24 sowie deutsche Bank- und Behördenportale (Sparkasse, ING, DKB, ELSTER) und .de-Domains im DIRECT-Routing.

**Q: Wann sollte ich neben Global TUN die CLI-Schnittstelle 127.0.0.1:10808 oder Desktop-MCP 127.0.0.1:38419 nutzen?**

Wenn ein einzelner CI-Runner, Agent oder Terminal-Befehl gezielt per yivpn-agent-cli v2.2.1 (Mode A auf 127.0.0.1:10808) getestet werden soll oder KI-Workflows per Mode B Desktop-MCP (127.0.0.1:38419 mit YIVPN_MCP_TOKEN) Smart-Split-Regeln per preview_routing_rules und apply_routing_rules steuern.

**Q: Wie funktioniert das kostenlose Tageskontingent und was kostet YiPro für mehrere Geräte?**

Ohne E-Mail-Registrierung stehen jeden Tag 90 aktive Minuten zur Verfügung; der Timer pausiert beim Trennen und wird um 17:00 CET (16:00 UTC) zurückgesetzt. YiPro kostet $2.99/Monat ($6.99/Quartal, $21.99/Jahr; optionale dedizierte Residential-IP ab $4.29/Monat) und unterstützt 3 gleichzeitige Geräte.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Global TUN vs. System-Proxy erklärt: Warum Docker, WSL2 und CLI-Tools normales VPN ignorieren](https://yivpn.net/de/vs/tun-vs-system-proxy/)
- **Deutsch Guides Hub**: [https://yivpn.net/de/guides/](https://yivpn.net/de/guides/) · [RSS Feed](https://yivpn.net/de/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/de/download/?ref=github-guides](https://yivpn.net/de/download/?ref=github-guides)
- **Official Website (Deutsch)**: [https://yivpn.net/de/](https://yivpn.net/de/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
