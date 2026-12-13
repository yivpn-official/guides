# Hysteria2 vs. WireGuard vs. VLESS+REALITY: Welches Protokoll gewinnt bei Mobilfunk und Hotel-WLAN?

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/de/guides/hysteria2-vs-wireguard-vs-reality/)**.

- **Language**: `de` (Deutsch) · **Cluster**: `comparison` · **Updated**: `2026-12-13`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: Hysteria2 vs WireGuard vs VLESS REALITY, VPN ICE WLAN Hotel, Telekom Vodafone O2 5G Paketverlust, sing-box 1.14.3 ISRG Root X2, Smart Split Sparkasse ING DKB TWINT fritz.box, YiVPN Protokolle

## Key Takeaways (TL;DR)

- Am stabilen Glasfaser- oder Kabelanschluss mit 0 % Paketverlust erreicht WireGuard nahezu Leitungsgeschwindigkeit, doch bei 5–15 % Paketverlust auf Telekom-, Vodafone- oder O2-5G im ICE bricht TCP-über-UDP sichtbar ein.
- Hysteria2 (QUIC/UDP) in YiVPN v1.0.14 nutzt eine kompakte Let's-Encrypt-ISRG-Root-X2-Zertifikatskette, disablePathMTUDiscovery: true und mode: auto, um Funkzellenwechsel und enge CGNAT-MTUs sauber abzufedern.
- Sobald Hotel-Captive-Portale oder Firmen-Hotspots ausgehendes UDP drosseln oder sperren, weicht VLESS+REALITY über TCP/443 (Vision + serverseitiges BBR/fq) nahtlos auf ein reguläres TLS-1.3-Muster aus.
- Der zu 100 % offline gebündelte Kern sing-box 1.14.3 trennt via Smart Split Sparkasse, ING, DKB, TWINT und fritz.box direkt ab; täglich 90 aktive Gratis-Minuten (Reset 17:00 MEZ / 16:00 UTC) oder YiPro ab $2.99/Monat für 3 Geräte.

## Overview

Zuhause am Glasfaser- oder VDSL-Anschluss wirken die meisten VPN-Protokolle auf dem Papier ähnlich schnell. Die eigentliche Bewährungsprobe beginnt unterwegs: beim 5G-Zellwechsel entlang von ICE-Schnellfahrstrecken im Netz von **Telekom**, **Vodafone** oder **O2** sowie im stark gefilterten **Hotel-WLAN** mit Captive-Portal. Dort entscheiden nicht Labor-Maximalwerte, sondern **Paketverlust, MTU-Fragmentierung und UDP-Drosselung** darüber, ob Video-Calls und SSH-Sitzungen stabil bleiben. **YiVPN v1.0.14** integriert dafür einen **100 % offline gebündelten Kern (`sing-box 1.14.3`)**, der **`Hysteria2`** und **`VLESS+REALITY`** mit **`Smart Split`** kombiniert.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Praxisvergleich bei 0 %, 5 % und 15 % Paketverlust](https://yivpn.net/de/guides/hysteria2-vs-wireguard-vs-reality/#protokoll-benchmark-paketverlust)
- [2. Warum WireGuard beim Funkzellenwechsel und im Hotel-WLAN schwächelt](https://yivpn.net/de/guides/hysteria2-vs-wireguard-vs-reality/#warum-wireguard-abbricht)
- [3. Hysteria2 vs. VLESS+REALITY im Offline-Kern sing-box 1.14.3](https://yivpn.net/de/guides/hysteria2-vs-wireguard-vs-reality/#hysteria2-und-reality-architektur)
- [4. Sparkasse, ING, DKB, TWINT & fritz.box direkt halten via Smart Split](https://yivpn.net/de/guides/hysteria2-vs-wireguard-vs-reality/#smart-split-dach-alltag)

## Copyable Diagnostic & Config Snippets

```json
{
  "type": "hysteria2",
  "quic": {
    "disablePathMTUDiscovery": true,
    "mode": "auto"
  },
  "tls": {
    "alpn": ["h3"],
    "certificate_chain": "ISRG Root X2 (short chain)"
  }
}
```

```bash
# Prüfen der aktiven Ausgangsroute mit yivpn-agent-cli v2.2.1 (read-only Check)
npx -y yivpn-agent-cli@2.2.1 status
curl -x http://127.0.0.1:10808 -s https://www.cloudflare.com/cdn-cgi/trace | grep -E "ip=|loc="
```

## Quick FAQ

**Q: Warum friert mein WireGuard-Tunnel im ICE oder beim 5G-Zellwechsel oft ein?**

WireGuard verzichtet bewusst auf eine eigene Staukontrolle für den äußeren UDP-Tunnel. Kommt es auf Bahnstrecken bei Telekom, Vodafone oder O2 zu 5–15 % Paketverlust oder MTU-Sprüngen über CGNAT, halbiert das innere TCP immer wieder sein Sendefenster – Webseiten und SSH-Sitzungen hängen trotz vollem Balkensymbol.

**Q: Was bewirken ISRG Root X2, disablePathMTUDiscovery: true und mode: auto bei Hysteria2?**

Die kurze ISRG-Root-X2-Kette hält das QUIC-Initial-Paket klein und innerhalb strenger RFC-Verstärkungsgrenzen. Mit disablePathMTUDiscovery: true und mode: auto verhindert YiVPN v1.0.14 zudem, dass strenge Mobilfunk-Gateways übergroße UDP-Datagramme lautlos verwerfen.

**Q: Wann ist VLESS+REALITY auf TCP/443 die bessere Wahl als Hysteria2?**

In vielen Hotel-WLANs, Messehallen und ICE-Bordportalen sind UDP-Ports außerhalb von DNS blockiert oder stark gedrosselt. VLESS+REALITY nutzt TCP/443 mit Vision und serverseitigem BBR/fq, sodass der Datenstrom wie gewöhnlicher HTTPS-Verkehr durch die Firewall gelangt.

**Q: Funktionieren Sparkasse, ING, DKB, TWINT und meine FRITZ!Box trotz aktivem Global-TUN-VPN?**

Ja. Durch singbox-smart-split im offline eingebetteten sing-box-1.14.3-Kern laufen Sparkasse, ING, DKB, TWINT und lokale Adressen wie fritz.box (192.168.178.0/24) direkt über Ihre reguläre Verbindung, während öffentliches WLAN- oder Mobilfunk-Routing verschlüsselt bleibt.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Hysteria2 vs. WireGuard vs. VLESS+REALITY: Welches Protokoll gewinnt bei Mobilfunk und Hotel-WLAN?](https://yivpn.net/de/guides/hysteria2-vs-wireguard-vs-reality/)
- **Deutsch Guides Hub**: [https://yivpn.net/de/guides/](https://yivpn.net/de/guides/) · [RSS Feed](https://yivpn.net/de/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/de/download/?ref=github-guides](https://yivpn.net/de/download/?ref=github-guides)
- **Official Website (Deutsch)**: [https://yivpn.net/de/](https://yivpn.net/de/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
