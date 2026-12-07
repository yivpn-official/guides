# Hysteria2 vs. WireGuard vs. VLESS+REALITY: hvilken protokol er mest stabil på 5G og hotel-Wi-Fi?

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/da/guides/hysteria2-vs-wireguard-vs-reality/)**.

- **Language**: `da` (Dansk) · **Cluster**: `comparison` · **Updated**: `2026-12-07`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3) · yivpn-agent-cli v2.2.1
- **Keywords**: Hysteria2 vs WireGuard, VLESS REALITY Danmark, VPN DSB tog 5G, pakketab YouSee Norlys Telenor Hiper, Smart Split MitID MobilePay, YiVPN protokoller

## Key Takeaways (TL;DR)

- På stabil Hiper- eller Norlys-fiber med 0 % pakketab er WireGuard lynhurtig, men på DSB-tog over Storebælt og svingende 5G-master falder klassiske UDP-tunneler hurtigt ved 5–30 % pakketab.
- Hysteria2 i YiVPN v1.0.14 (sing-box 1.14.3) kombinerer QUIC/UDP med ISRG Root X2 kort certifikatkæde, disablePathMTUDiscovery: true og mode: auto for at bevare hastigheden under pakketab.
- Når restriktive hotel-Wi-Fi-netværk eller gæsteroutere drosler UDP, overtager VLESS+REALITY på TCP/443 med Vision og BBR+fq som almindelig TLS 1.3-trafik.
- Indbygget singbox-smart-split sender MitID, MobilePay, e-Boks, Borger.dk og .dk-domæner DIRECT via YouSee, Norlys, Telenor DK eller Hiper — med 90 min/dag gratis eller YiPro til $2.99/mo på 3 enheder.

## Overview

Hjemme på en kablet fiberforbindelse fra **Hiper**, **Norlys** eller **YouSee (TDC)** leverer de fleste moderne VPN-protokoller upåklagelig fart. Billedet ændrer sig hurtigt, så snart du arbejder fra et **DSB-tog over Storebælt**, skifter mellem 4G/5G-master hos **Telenor DK**, eller logger på et **begrænset hotel-Wi-Fi** på farten. Her bliver transportlaget afgørende for, om videomøder, SSH-sessioner og kodeassistenter kører glat eller fryser.

Denne tekniske gennemgang sammenligner **WireGuard**, **`Hysteria2`** og **`VLESS+REALITY`** på tværs af pakketab og UDP-begrænsede hotspots — og viser, hvordan **YiVPN v1.0.14** (`sing-box 1.14.3` helt offline) kombinerer protokollerne med dansk **`singbox-smart-split`**.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Hvorfor danske 5G-togstrækninger og hotel-Wi-Fi udfordrer VPN-tunneler](https://yivpn.net/da/guides/hysteria2-vs-wireguard-vs-reality/#danske-netvaerksudfordringer)
- [2. Teknisk benchmark: 0–30 % pakketab og UDP-begrænsning](https://yivpn.net/da/guides/hysteria2-vs-wireguard-vs-reality/#protokol-benchmark)
- [3. Sådan tuner YiVPN Hysteria2 og VLESS+REALITY](https://yivpn.net/da/guides/hysteria2-vs-wireguard-vs-reality/#tuning-i-yivpn)
- [4. Smart Split for MitID, MobilePay, e-Boks og Borger.dk](https://yivpn.net/da/guides/hysteria2-vs-wireguard-vs-reality/#smart-split-mitid-mobilepay)
- [5. Pris, 90 gratis minutter dagligt og 3 enheder](https://yivpn.net/da/guides/hysteria2-vs-wireguard-vs-reality/#pris-og-kom-i-gang)

## Copyable Diagnostic & Config Snippets

```json
{
  "outbounds": [
    {
      "type": "hysteria2",
      "tag": "yivpn-hy2-dk",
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
      "tag": "yivpn-reality-dk",
      "server_port": 443,
      "flow": "xtls-rprx-vision",
      "congestion_control": "bbr+fq"
    }
  ]
}
```

```bash
# Verificer dansk Smart Split-ruting med yivpn-agent-cli v2.2.1
yivpn-agent-cli status --json
yivpn-agent-cli routes check mitid.dk
yivpn-agent-cli routes check mobilepay.dk
yivpn-agent-cli routes check borger.dk
```

## Quick FAQ

**Q: Hvorfor går WireGuard i stå i DSB-toget over Storebælt eller på svagt 5G?**

WireGuard kører uden egen hastighedsstyring for den indlejrede TCP-trafik. Når toget skifter mellem master eller kører gennem Storebæltstunnelen med 5–30 % pakketab, opfatter de indre TCP-strømme tabene som netværkskø og sænker vinduet markant.

**Q: Hvad betyder ISRG Root X2, disablePathMTUDiscovery: true og mode: auto i Hysteria2?**

ISRG Root X2 giver en kompakt certifikatkæde, så QUIC-handshake holder sig inden for RFC 9000-grænsen på én rundtur. disablePathMTUDiscovery: true forhindrer MTU-sorte huller bag mobiloperatørers CGNAT, mens mode: auto tilpasser sendetakten dynamisk.

**Q: Hvornår bør jeg vælge VLESS+REALITY frem for Hysteria2?**

Skift til VLESS+REALITY på TCP/443 med Vision, når du sidder på hotel-Wi-Fi, konferencecentre eller firmagæstenet, der blokerer eller nedprioriterer UDP-porte. På åbne 5G-forbindelser med høj jitter er Hysteria2 hurtigst.

**Q: Virker MitID, MobilePay, e-Boks og Borger.dk, mens YiVPN er slået til?**

Ja. YiVPN v1.0.14 kører singbox-smart-split lokalt i sing-box 1.14.3-kernen, så MitID, MobilePay, e-Boks, Borger.dk og danske .dk-tjenester sendes DIRECT med din danske IP-adresse.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Hysteria2 vs. WireGuard vs. VLESS+REALITY: hvilken protokol er mest stabil på 5G og hotel-Wi-Fi?](https://yivpn.net/da/guides/hysteria2-vs-wireguard-vs-reality/)
- **Dansk Guides Hub**: [https://yivpn.net/da/guides/](https://yivpn.net/da/guides/) · [RSS Feed](https://yivpn.net/da/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/da/download/?ref=github-guides](https://yivpn.net/da/download/?ref=github-guides)
- **Official Website (Dansk)**: [https://yivpn.net/da/](https://yivpn.net/da/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
