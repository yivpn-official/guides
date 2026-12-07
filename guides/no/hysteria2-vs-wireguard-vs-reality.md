# Hysteria2 vs. WireGuard vs. VLESS+REALITY: hvilken protokoll er raskest på mobilnett og hotell-Wi-Fi?

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/no/guides/hysteria2-vs-wireguard-vs-reality/)**.

- **Language**: `no` (Norsk) · **Cluster**: `comparison` · **Updated**: `2026-12-07`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3) · yivpn-agent-cli v2.2.1
- **Keywords**: Hysteria2 vs WireGuard, VLESS REALITY Norge, VPN på hytta 5G, pakketap Telenor Telia Altibox, Smart Split Vipps BankID, YiVPN protokoller

## Key Takeaways (TL;DR)

- På Altibox-fiber med 0 % pakketap gir WireGuard lavest CPU-bruk, men allerede ved 5–30 % pakketap på fjellhytte-4G/5G eller Vy-tog faller tradisjonelle tunneler kraftig i hastighet.
- Hysteria2 i YiVPN v1.0.14 (sing-box 1.14.3) bruker QUIC/UDP med ISRG Root X2 kort sertifikatkjede, disablePathMTUDiscovery: true og mode: auto for å holde jevn fart ved høyt pakketap.
- Når strengt hotell-Wi-Fi eller gjestenett stryper UDP, kobler VLESS+REALITY (TCP/443, Vision, BBR+fq) seg gjennom uten portblokkering eller ekstra håndtrykksforsinkelse.
- Med singbox-smart-split går Vipps, BankID, Altinn, Helsenorge og .no direkte via Telenor, Telia eller Altibox — med 90 min/dag gratis eller YiPro for $2.99/mo på 3 samtidige enheter.

## Overview

Hjemme på stabil **Altibox**-fiber med null pakketap leverer nesten alle moderne VPN-protokoller høy hastighet. Situasjonen snur brått når du jobber fra en **4G/5G-ruter på hytta** i fjellet eller ved fjorden, pendler med **Vy-toget** gjennom tunneler, eller logger på et **begrenset hotell-Wi-Fi** via **Telenor** eller **Telia**. Da avgjør transportlaget om videosamtaler, SSH og skyverktøy flyter eller fryser.

I denne tekniske gjennomgangen sammenligner vi **WireGuard**, **`Hysteria2`** og **`VLESS+REALITY`** fra **0 % til 30 % pakketap**, og viser hvordan **YiVPN v1.0.14** (`sing-box 1.14.3` helt offline) kombinerer protokollene med norsk **`singbox-smart-split`**.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Hvorfor norsk mobilnett og hotell-Wi-Fi utfordrer klassiske tunneler](https://yivpn.net/no/guides/hysteria2-vs-wireguard-vs-reality/#utfordringer-norsk-nett)
- [2. Protokollbenchmark: 0 %, 5 %, 15 % og 30 % pakketap](https://yivpn.net/no/guides/hysteria2-vs-wireguard-vs-reality/#benchmark-pakketap)
- [3. Slik optimaliserer YiVPN Hysteria2 og VLESS+REALITY](https://yivpn.net/no/guides/hysteria2-vs-wireguard-vs-reality/#teknisk-konfigurasjon)
- [4. Smart Split for Vipps, BankID, Altinn og Helsenorge](https://yivpn.net/no/guides/hysteria2-vs-wireguard-vs-reality/#smart-split-vipps-bankid)
- [5. Pris, 90 gratisminutter daglig og 3 enheter](https://yivpn.net/no/guides/hysteria2-vs-wireguard-vs-reality/#pris-og-oppstart)

## Copyable Diagnostic & Config Snippets

```json
{
  "outbounds": [
    {
      "type": "hysteria2",
      "tag": "yivpn-hy2-no",
      "tls": {
        "enabled": true,
        "certificate_chain": "ISRG Root X2"
      },
      "quic": {
        "disablePathMTUDiscovery": true,
        "mode": "auto"
      }
    },
    {
      "type": "vless",
      "tag": "yivpn-reality-no",
      "server_port": 443,
      "flow": "xtls-rprx-vision",
      "congestion_control": "bbr+fq"
    }
  ]
}
```

```bash
# Test Smart Split-status og lokal proxy med yivpn-agent-cli v2.2.1
yivpn-agent-cli status --json
yivpn-agent-cli routes check vipps.no
yivpn-agent-cli routes check altinn.no
yivpn-agent-cli routes check helsenorge.no
```

## Quick FAQ

**Q: Hvorfor mister WireGuard fart når det blir pakketap på hytta eller på Vy-toget?**

WireGuard kapsler inn TCP-trafikk i en UDP-tunnel uten aktiv køkontroll på selve tunnelnivået. Når dekningen mellom basestasjoner i fjell og fjord faller og pakketapet når 5–30 %, tolker den indre TCP-økten tapte pakker som nettkø og struper vinduet hardt.

**Q: Hva gjør ISRG Root X2, disablePathMTUDiscovery: true og mode: auto i Hysteria2?**

ISRG Root X2 gir en kompakt sertifikatkjede slik at QUIC-håndtrykket holder seg innenfor RFC 9000 sin forsterkningsgrense. disablePathMTUDiscovery: true hindrer tyst pakketap over CGNAT-mobillenker hos Telenor og Telia, mens mode: auto tilpasser sendehastigheten fortløpende.

**Q: Når lønner det seg å bytte fra Hysteria2 til VLESS+REALITY?**

Velg VLESS+REALITY på TCP/443 med Vision og BBR+fq når du sitter på hotell-Wi-Fi, flyplassnett eller bedriftsbrannmur som blokkerer eller struper UDP/443. På åpne 5G-nett med høy jitter og pakketap er Hysteria2 raskere.

**Q: Kan jeg bruke Vipps, BankID, Altinn og Helsenorge mens tunnelen kjører?**

Ja. YiVPN v1.0.14 leveres med singbox-smart-split innebygd i sing-box 1.14.3-kjernen, slik at Vipps, BankID, Altinn, Helsenorge og .no-domener rutes DIRECT via din norske internettlinje.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Hysteria2 vs. WireGuard vs. VLESS+REALITY: hvilken protokoll er raskest på mobilnett og hotell-Wi-Fi?](https://yivpn.net/no/guides/hysteria2-vs-wireguard-vs-reality/)
- **Norsk Guides Hub**: [https://yivpn.net/no/guides/](https://yivpn.net/no/guides/) · [RSS Feed](https://yivpn.net/no/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/no/download/?ref=github-guides](https://yivpn.net/no/download/?ref=github-guides)
- **Official Website (Norsk)**: [https://yivpn.net/no/](https://yivpn.net/no/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
