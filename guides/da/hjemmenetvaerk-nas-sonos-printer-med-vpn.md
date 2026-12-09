# Hjemmenetværk med VPN tændt: bevar lokal adgang til NAS, Sonos og netværksprintere

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/da/guides/hjemmenetvaerk-nas-sonos-printer-med-vpn/)**.

- **Language**: `da` (Dansk) · **Cluster**: `dev` · **Updated**: `2026-12-09`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: VPN lokal NAS Synology QNAP, Sonos AirPrint VPN problem, RFC1918 .local mDNS VPN, MitID MobilePay Smart Split, YouSee Norlys Hiper VPN LAN, YiVPN Smart Split

## Key Takeaways (TL;DR)

- En traditionel fuldtunnel-VPN fanger ofte lokal LAN-trafik i TUN-grænsefladen, så Synology/QNAP NAS, Sonos-højttalere og AirPrint-printere ikke længere kan findes.
- YiVPN v1.0.14 med 100 % offline sing-box 1.14.3 og singbox-smart-split undtager RFC1918-adresser (192.168.0.0/16, 10.0.0.0/8, 172.16.0.0/12) og .local mDNS som DIRECT.
- Samtidig dirigeres MitID, MobilePay, e-Boks og Borger.dk direkte via YouSee (TDC), Norlys eller Hiper, mens udgående trafik krypteres med Hysteria2 eller VLESS+REALITY.
- Prøv gratis 90 aktive minutter/dag uden oprettelse (nulstilles 17:00 CET / 16:00 UTC) eller YiPro for $2.99/md. på op til 3 enheder samtidigt.

## Overview

For at bevare lokal adgang til **Synology/QNAP NAS**, **Sonos** og netværksprintere med **Global TUN** tændt skal **RFC1918**-undernet og `.local` **mDNS**-opslag undtages fra VPN-tunnelen. **YiVPN v1.0.14** indlejrer `sing-box 1.14.3` 100 % offline og kombinerer Global TUN (`Wintun`/`utun`/`VpnService`) med det åbne regelsæt **singbox-smart-split**, så lokalt LAN samt **MitID**, **MobilePay**, **e-Boks** og **Borger.dk** forbliver `DIRECT` på **YouSee (TDC)**, **Norlys** og **Hiper**. Ekstern trafik krypteres via **Hysteria2** eller **VLESS+REALITY** på op til **3 enheder samtidigt** fra **`$2.99/md.`**, eller prøves gratis **90 aktive minutter/dag** (`17:00 CET` / `16:00 UTC`).

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Hvorfor fuldtunnel-VPN afbryder NAS, Sonos og printere](https://yivpn.net/da/guides/hjemmenetvaerk-nas-sonos-printer-med-vpn/#hvorfor-vpn-bryder-hjemmenet)
- [2. Sådan holder Smart Split LAN, .local og MitID uden for tunnelen](https://yivpn.net/da/guides/hjemmenetvaerk-nas-sonos-printer-med-vpn/#smart-split-hjemmenet)
- [3. Diagnosticér NAS, printer og MitID i PowerShell og macOS](https://yivpn.net/da/guides/hjemmenetvaerk-nas-sonos-printer-med-vpn/#diagnosticering-powershell-macos)
- [4. Typiske routerfælder hos YouSee, Norlys og Hiper](https://yivpn.net/da/guides/hjemmenetvaerk-nas-sonos-printer-med-vpn/#routerfaelder-danmark)
- [5. Gratis 90 min/dag uden konto og YiPro til 3 enheder](https://yivpn.net/da/guides/hjemmenetvaerk-nas-sonos-printer-med-vpn/#gratis-og-priser-danmark)

## Copyable Diagnostic & Config Snippets

```powershell
# 1. Bekræft at ekstern internettrafik bruger YiVPN-knudepunktets IP
(Invoke-RestMethod -Uri "https://api.ipify.org?format=json").ip

# 2. Test direkte SMB-adgang til Synology/QNAP NAS (tilpas IP til din NAS)
Test-NetConnection -ComputerName 192.168.1.50 -Port 445 | Select-Object ComputerName, TcpTestSucceeded, PingReplyDetails

# 3. Bekræft lav lokal latenstid til router og netværksprinter
Test-Connection -ComputerName 192.168.1.1 -Count 3
Test-NetConnection -ComputerName 192.168.1.60 -Port 631 | Select-Object ComputerName, TcpTestSucceeded
```

```bash
# 1. Vis den eksterne tunnel-IP for international trafik
curl -sS https://api.ipify.org && echo " <- Ekstern YiVPN-IP"

# 2. Tjek at lokal Bonjour/mDNS ser AirPrint-printere i nærheden (stop med Ctrl+C)
dns-sd -B _ipp._tcp local.

# 3. Verificér direkte LAN-ping til NAS og hurtig TLS-forbindelse til Borger.dk
ping -c 3 192.168.1.50
curl -o /dev/null -sS -w "Borger.dk HTTP:%{http_code} TTFB:%{time_starttransfer}s\n" https://www.borger.dk
```

## Quick FAQ

**Q: Hvorfor mister jeg forbindelsen til min Synology eller QNAP NAS, når jeg tænder for VPN?**

Når en VPN opretter Global TUN uden lokale undtagelser, sendes SMB-pakker til 192.168.x.x eller opslag på diskstation.local ud i VPN-tunnelen i stedet for til din router. YiVPN v1.0.14 bruger singbox-smart-split til at holde hele RFC1918-området og .local direkte på det lokale netværkskort.

**Q: Virker Sonos-appen og trådløse AirPrint-printere stadig på hjemmenettet med YiVPN slået til?**

Ja. Både Sonos (SSDP/mDNS) og AirPrint/IPP-printere (UDP 5353 og TCP 631) afhænger af lokal broadcast/multicast og .local-opslag. Smart Split i sing-box 1.14.3 lader disse protokoller gå direkte uden om tunnelen.

**Q: Bliver MitID, MobilePay eller e-Boks blokeret, mens Global TUN beskytter min browser?**

Nej. Med Smart Split aktiveret genkender YiVPN automatisk MitID, MobilePay, e-Boks og Borger.dk og sender dem DIRECT over din danske udbyder (YouSee, Norlys eller Hiper), så du ikke behøver slå VPN fra.

**Q: Hvad koster YiVPN, og hvor mange enheder kan være på samtidig?**

Alle får 90 aktive minutter gratis hver dag uden konto eller kort (timer pauser ved afbrydelse og nulstilles kl. 17:00 CET / 16:00 UTC). YiPro koster $2.99/md., $6.99/kvartal eller $21.99/år for 3 enheder samtidigt, med mulighed for dedikeret bolig-IP fra $4.29/md.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Hjemmenetværk med VPN tændt: bevar lokal adgang til NAS, Sonos og netværksprintere](https://yivpn.net/da/guides/hjemmenetvaerk-nas-sonos-printer-med-vpn/)
- **Dansk Guides Hub**: [https://yivpn.net/da/guides/](https://yivpn.net/da/guides/) · [RSS Feed](https://yivpn.net/da/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/da/download/?ref=github-guides](https://yivpn.net/da/download/?ref=github-guides)
- **Official Website (Dansk)**: [https://yivpn.net/da/](https://yivpn.net/da/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
