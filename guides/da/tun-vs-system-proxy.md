# Global TUN vs. systemproxy: hvorfor Docker, WSL2 og kommandolinjen ignorerer almindelig VPN

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/da/vs/tun-vs-system-proxy/)**.

- **Language**: `da` (Dansk) · **Cluster**: `comparison` · **Updated**: `2026-12-01`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: Global TUN vs systemproxy, Docker WSL2 VPN problem, kommandolinje ignorerer VPN, Smart Split MitID MobilePay, Hysteria2 vs VLESS REALITY, YiVPN Danmark

## Key Takeaways (TL;DR)

- En almindelig OS-systemproxy styrer kun HTTP/SOCKS5 for browsere og bliver ignoreret af Docker, WSL2, CLI-værktøjer, Steam-spil og Discord UDP-lyd.
- Lag-3 Global TUN (Wintun, utun og VpnService) i YiVPN v1.0.14 opfanger al TCP- og UDP-trafik direkte i operativsystemets netværksstak uden miljøvariabler.
- Smart Split via sing-box 1.14.3 holder MitID, MobilePay, e-Boks, Borger.dk og .dk-domæner på direkte forbindelse gennem YouSee, Norlys eller Hiper.
- Hysteria2 med kort ISRG Root X2-certifikatkæde og disablePathMTUDiscovery leverer lav ping på UDP, mens VLESS+REALITY på TCP/443 klarer stramme firmabrandmure.

## Overview

Mange udviklere og gamere på fiber eller coax hos **YouSee**, **Norlys** og **Hiper** støder på det samme problem: browseren viser, at VPN-forbindelsen er aktiv, men så snart man kører `docker compose up`, henter pakker i **WSL2**, starter et **Steam**-spil eller hopper på en **Discord**-talekanal, går trafikken direkte uden om – eller fryser helt. Forskellen ligger i, om din klient bruger en simpel **systemproxy** på applikationslaget eller en ægte **lag-3 Global TUN**-tunnel. Her gennemgår vi arkitekturen og viser, hvordan **YiVPN v1.0.14** (`sing-box 1.14.3`) kombinerer **Global TUN** og **Smart Split**, så både terminalen og **MitID** virker problemfrit.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Systemproxy vs. Global TUN: hvorfor kommandolinjen springer proxyen over](https://yivpn.net/da/vs/tun-vs-system-proxy/#system-proxy-vs-tun)
- [2. Smart Split: direkte adgang til MitID, MobilePay og e-Boks](https://yivpn.net/da/vs/tun-vs-system-proxy/#smart-split-denmark)
- [3. Hysteria2 og VLESS+REALITY: stabil transport under Global TUN](https://yivpn.net/da/vs/tun-vs-system-proxy/#protocols-comparison)
- [4. Test gratis i dag uden konto eller betalingskort](https://yivpn.net/da/vs/tun-vs-system-proxy/#getting-started-denmark)

## Copyable Diagnostic & Config Snippets

```powershell
# Verificér aktiv TUN-adapter og direkte .dk-opslag i Windows PowerShell
Get-NetAdapter | Where-Object { $_.InterfaceDescription -match "Wintun" }
Resolve-DnsName mitid.dk
curl.exe -I https://api.github.com
```

## Quick FAQ

**Q: Hvorfor skifter min IP i Chrome, mens Docker, git og curl stadig bruger min danske YouSee- eller Hiper-forbindelse?**

Browsere spørger operativsystemets systemproxy, men Docker-containere, WSL2 og kommandolinjeværktøjer åbner direkte sockets uden om applikationsproxyen. Kun lag-3 Global TUN fanger denne trafik automatisk.

**Q: Fungerer MitID, MobilePay, e-Boks og Borger.dk stadig, når Global TUN er slået til?**

Ja. Med Smart Split i YiVPN v1.0.14 dirigeres MitID, MobilePay, e-Boks, Borger.dk, danske banker og .dk-domæner direkte via din danske udbyder (YouSee, Norlys eller Hiper), så NemLog-in ikke udløser sikkerhedsadvarsler.

**Q: Hvornår skal jeg vælge Hysteria2 frem for VLESS+REALITY på TCP/443?**

Vælg Hysteria2 til Discord-stemmekanaler, Steam-spil og mobilnetværk, da QUIC med kort ISRG Root X2-kæde og disablePathMTUDiscovery minimerer pakketab og jitter. Vælg VLESS+REALITY over TCP/443 på arbejds- eller hotelnetværk, hvor UDP er blokeret.

**Q: Hvad koster YiVPN, og hvordan virker de daglige gratis minutter i Danmark?**

Du får 90 aktive gratis minutter hver dag uden oprettelse eller betalingskort – timeren pauser ved afbrydelse og nulstilles kl. 17:00 CET (16:00 UTC) i København. Betalte planer koster $2.99/md., $6.99/kvartal eller $21.99/år for op til 3 samtidige enheder.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Global TUN vs. systemproxy: hvorfor Docker, WSL2 og kommandolinjen ignorerer almindelig VPN](https://yivpn.net/da/vs/tun-vs-system-proxy/)
- **Dansk Guides Hub**: [https://yivpn.net/da/guides/](https://yivpn.net/da/guides/) · [RSS Feed](https://yivpn.net/da/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/da/download/?ref=github-guides](https://yivpn.net/da/download/?ref=github-guides)
- **Official Website (Dansk)**: [https://yivpn.net/da/](https://yivpn.net/da/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
