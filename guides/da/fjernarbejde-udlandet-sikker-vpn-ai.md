# Fjernarbejde på forretningsrejse og ferie i udlandet: sikker krypteret adgang til GitHub, cloud-SSH og AI-værktøjer

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/da/guides/fjernarbejde-udlandet-sikker-vpn-ai/)**.

- **Language**: `da` (Dansk) · **Cluster**: `crossborder` · **Updated**: `2026-12-15`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: VPN fjernarbejde udlandet, sikker VPN GitHub SSH, VLESS REALITY hotel Wi-Fi, Hysteria2 pakketab udland, Smart Split MitID MobilePay, YiVPN ferie arbejde

## Key Takeaways (TL;DR)

- Hotel-, lufthavns- og café-Wi-Fi i udlandet udsætter ofte cloud-SSH, GitHub-tokens og AI-sessioner for lokal aflytning, mens restriktive firewalls blokerer standard-VPN og UDP.
- YiVPN v1.0.14 har en 100 % offline sing-box 1.14.3-kerne med Hysteria2 (ISRG Root X2 og disablePathMTUDiscovery: true) mod pakketab og VLESS+REALITY på TCP/443 ved UDP-spærringer.
- Smart Split (singbox-smart-split) holder MitID, MobilePay, e-Boks og Borger.dk kørende uden unødvendige blokeringer, mens Global TUN beskytter 100 % på ukendte netværk.
- Start uden konto med 90 aktive gratisminutter dagligt (nulstilles 17:00 CET / 16:00 UTC) eller beskyt op til 3 enheder samtidig med YiPro fra $2.99/md.

## Overview

Når du arbejder fra udlandet på forretningsrejse eller ferie, kræver sikker adgang til **GitHub**, **cloud-SSH** og **AI-værktøjer** mere end en almindelig VPN, der let fryser eller bliver blokeret på hotel-Wi-Fi. **YiVPN v1.0.14** leveres med en 100 % offline `sing-box 1.14.3`-kerne, der kombinerer **Hysteria2** (mod pakketab) og **VLESS+REALITY** på `TCP/443` (når hoteller begrænser UDP), mens **Smart Split** lader **MitID**, **MobilePay**, **e-Boks** og **Borger.dk** fungere uden friktion. Alle får **90 aktive gratisminutter dagligt** (nulstilles `17:00 CET` / `16:00 UTC`), og YiPro dækker **3 enheder samtidig** fra `$2.99/md.`.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. De typiske netværksfælder ved fjernarbejde fra udlandet](https://yivpn.net/da/guides/fjernarbejde-udlandet-sikker-vpn-ai/#netvaerksfaelder-udland)
- [2. Hysteria2 mod pakketab og VLESS+REALITY på TCP/443 bag hotellets firewall](https://yivpn.net/da/guides/fjernarbejde-udlandet-sikker-vpn-ai/#hysteria2-og-vless-reality)
- [3. Smart Split for MitID, MobilePay, e-Boks og Borger.dk samt sikker AI-adgang](https://yivpn.net/da/guides/fjernarbejde-udlandet-sikker-vpn-ai/#smart-split-mitid-ai)
- [4. Test SSH til GitHub, tunnel-IP og port 443 før mødet starter](https://yivpn.net/da/guides/fjernarbejde-udlandet-sikker-vpn-ai/#test-github-ssh-terminal)
- [5. Kom gratis i gang med 90 minutter dagligt eller vælg YiPro til 3 enheder](https://yivpn.net/da/guides/fjernarbejde-udlandet-sikker-vpn-ai/#priser-gratis-minutter)

## Copyable Diagnostic & Config Snippets

```bash
# 1. Kontroller aktiv YiVPN-udgangs-IP og TLS-forbindelse til GitHub
curl -sS https://api.ipify.org && echo " <- Aktiv tunnel-IP"
curl -o /dev/null -sS -w "GitHub HTTP:%{http_code} TLS:%{time_appconnect}s TTFB:%{time_starttransfer}s\n" https://github.com

# 2. Test SSH-forbindelse til GitHub over port 443 hvis hotellets firewall lukker port 22
ssh -T -p 443 git@ssh.github.com
```

```powershell
# Verificer offentlig tunnel-IP og TCP/443-rækkevidde til GitHub og cloud-endpoints
(Invoke-RestMethod -Uri "https://api.ipify.org?format=json").ip
Test-NetConnection -ComputerName github.com -Port 443 | Select-Object ComputerName, RemoteAddress, TcpTestSucceeded
```

## Quick FAQ

**Q: Hvad gør jeg, hvis hotellets Wi-Fi blokerer UDP eller afbryder min VPN-forbindelse?**

Start med Hysteria2 på overfyldte hotelnetværk med pakketab. Hvis hotellets firewall filtrerer UDP-trafik helt, skifter du i YiVPN v1.0.14 til VLESS+REALITY over TCP/443 (Vision med BBR/fq og 32 MiB-buffere), som ligner almindelig krypteret webtrafik og passerer de fleste portbegrænsninger.

**Q: Hvordan får jeg hotellets velkomstside (Captive Portal) frem, når jeg bruger YiVPN?**

Sæt YiVPN på pause, før du forbinder til hotellets eller lufthavnens Wi-Fi. Åbn browseren og godkend vilkårene eller indtast værelsesnummeret, så forbindelsen aktiveres, og tænd derefter YiVPN med det samme, før du åbner GitHub, SSH eller AI-værktøjer.

**Q: Kan jeg bruge MitID, MobilePay, e-Boks og Borger.dk fra udlandet uden at slukke for sikkerheden?**

Ja. Med Smart Split aktiveret i YiVPN v1.0.14 adskiller de åbne singbox-smart-split-regler dansk selvbetjening og banktrafik fra den krypterede arbejdstunnel. Har du brug for fuld beskyttelse på et helt utroværdigt netværk, kan du med ét klik skifte til Global TUN.

**Q: Hvor meget koster YiVPN, og hvor mange enheder kan jeg bruge på rejsen?**

Du får 90 aktive gratisminutter hver dag uden e-mail eller betalingskort (tælleren pauser ved afbrydelse og nulstilles kl. 17:00 CET / 16:00 UTC). YiPro dækker op til 3 enheder samtidig for $2.99/md., $6.99/kvartal eller $21.99/år, med valgfri dedikeret bolig-IP fra $4.29/md.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Fjernarbejde på forretningsrejse og ferie i udlandet: sikker krypteret adgang til GitHub, cloud-SSH og AI-værktøjer](https://yivpn.net/da/guides/fjernarbejde-udlandet-sikker-vpn-ai/)
- **Dansk Guides Hub**: [https://yivpn.net/da/guides/](https://yivpn.net/da/guides/) · [RSS Feed](https://yivpn.net/da/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/da/download/?ref=github-guides](https://yivpn.net/da/download/?ref=github-guides)
- **Official Website (Dansk)**: [https://yivpn.net/da/](https://yivpn.net/da/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
