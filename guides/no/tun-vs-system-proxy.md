# Global TUN vs. systemproxy: hvorfor terminal, Docker og stemmesamtaler ignorerer vanlig VPN

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/no/vs/tun-vs-system-proxy/)**.

- **Language**: `no` (Norsk) · **Cluster**: `comparison` · **Updated**: `2026-12-01`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: Global TUN vs systemproxy, VPN virker ikke i terminal, Docker WSL2 VPN proxy, Smart Split Vipps BankID, Hysteria2 vs VLESS REALITY, YiVPN Norge

## Key Takeaways (TL;DR)

- OS-systemproxy fungerer bare på applikasjonslaget (HTTP/SOCKS5) og blir ignorert av terminalverktøy, Docker, WSL2, spill og Discord WebRTC UDP-lyd.
- Lag-3 Global TUN (Wintun, utun og VpnService) i YiVPN v1.0.14 fanger opp alle IP- og UDP-pakker direkte i operativsystemets kjerne uten ekstra miljøvariabler.
- Smart Split via singbox-smart-split holder Vipps, BankID, Altinn, Helsenorge og .no-domener på direkte linje gjennom Telenor, Telia eller Altibox.
- Hysteria2 med kort ISRG Root X2-kjede og disablePathMTUDiscovery gir lav forsinkelse på UDP, mens VLESS+REALITY over TCP/443 omgår strenge firmabrannmurer.

## Overview

Mange brukere hos **Telenor**, **Telia** og **Altibox** opplever det samme paradokset: nettleseren viser at VPN-tilkoblingen er aktiv, men så snart man åpner PowerShell, kjører `docker pull`, starter **WSL2**, eller blir med i en stemmekanal på **Discord**, går trafikken utenom proxyen – eller stopper helt opp. Årsaken er forskjellen mellom **operativsystemets systemproxy** og **lag-3 Global TUN**. I denne tekniske sammenligningen ser vi på hvorfor applikasjonsproxyer svikter, og hvordan **YiVPN v1.0.14** (`sing-box 1.14.3`) kombinerer **Global TUN** med **Smart Split** for å gi full dekning uten å ødelegge **Vipps**, **BankID**, **Altinn** eller **Helsenorge**.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Systemproxy vs. Global TUN: lag 7 mot lag 3](https://yivpn.net/no/vs/tun-vs-system-proxy/#layer7-vs-layer3)
- [2. Smart Split: behold Vipps, BankID, Altinn og Helsenorge direkte](https://yivpn.net/no/vs/tun-vs-system-proxy/#smart-split-norway)
- [3. Protokollvalg under Global TUN: Hysteria2 vs. VLESS+REALITY](https://yivpn.net/no/vs/tun-vs-system-proxy/#hysteria2-vs-vless-reality)
- [4. Slik kommer du i gang på under to minutter](https://yivpn.net/no/vs/tun-vs-system-proxy/#getting-started-norway)

## Copyable Diagnostic & Config Snippets

```bash
# Kontroller lokalt grensesnitt og aktiv Smart Split-ruting i terminalen (macOS / Linux)
ip route get 1.1.1.1
dig +short bankid.no
curl -I https://api.openai.com/v1/models
```

## Quick FAQ

**Q: Hvorfor får nettleseren ny IP-adresse, mens git, curl og Docker fortsatt bruker min norske ISP-IP?**

Vanlige nettlesere leser operativsystemets systemproxy-innstilling, men CLI-programmer, Docker-containere og WSL2 åpner rå TCP- og UDP-tilkoblinger direkte mot nettverkskortet. Kun lag-3 Global TUN fanger opp all slik trafikk automatisk.

**Q: Vil Global TUN bryte Vipps, BankID, Altinn eller Helsenorge?**

Ikke når Smart Split er aktivert. YiVPN v1.0.14 bruker singbox-smart-split til å sende norske offentlige tjenester, banker, BankID, Vipps og .no-domener direkte via Telenor, Telia eller Altibox uten omvei.

**Q: Når bør jeg velge Hysteria2 fremfor VLESS+REALITY på TCP/443?**

Hysteria2 gir best hastighet og lavest forsinkelse for stemmesamtaler og ustabile mobilnett takket være QUIC, kort ISRG Root X2-kjede og disablePathMTUDiscovery. VLESS+REALITY over TCP/443 er tryggest på kontor- eller hotellnett som blokkerer UDP.

**Q: Hvor mye koster YiVPN, og hvordan fungerer gratisperioden i Norge?**

Du får 90 aktive gratisminutter hver dag uten konto eller betalingskort – telleren pauser når du kobler fra og nullstilles kl. 17:00 CET (16:00 UTC) i Oslo. Abonnement koster $2.99/mnd, $6.99/kvartal eller $21.99/år for inntil 3 samtidige enheter.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Global TUN vs. systemproxy: hvorfor terminal, Docker og stemmesamtaler ignorerer vanlig VPN](https://yivpn.net/no/vs/tun-vs-system-proxy/)
- **Norsk Guides Hub**: [https://yivpn.net/no/guides/](https://yivpn.net/no/guides/) · [RSS Feed](https://yivpn.net/no/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/no/download/?ref=github-guides](https://yivpn.net/no/download/?ref=github-guides)
- **Official Website (Norsk)**: [https://yivpn.net/no/](https://yivpn.net/no/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
