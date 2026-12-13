# Behold tilgang til lokal NAS, Chromecast og nettverksskriver mens Global TUN er aktivert

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/no/guides/lokal-nas-skriver-tilgang-med-global-tun/)**.

- **Language**: `no` (Norsk) · **Cluster**: `dev` · **Updated**: `2026-12-13`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: Global TUN lokal NAS, Synology QNAP VPN tilgang, Chromecast skriver VPN problem, RFC1918 mDNS .local VPN, singbox-smart-split Telenor Altibox, YiVPN Smart Split Vipps BankID

## Key Takeaways (TL;DR)

- Global TUN fanger all lag-3-trafikk på Windows og macOS, og kutter ofte Synology/QNAP NAS, Chromecast og AirPrint-skrivere hvis private subnett ikke unntas.
- YiVPN v1.0.14 med 100 % offline sing-box 1.14.3 og singbox-smart-split sender RFC1918-adresser (192.168.0.0/16, 10.0.0.0/8, 172.16.0.0/12) og .local mDNS som DIRECT.
- Norske brukere på Telenor, Telia og Altibox beholder samtidig direkte rute for Vipps, BankID, Altinn og Helsenorge mens ekstern trafikk krypteres.
- Prøv gratis med 90 aktive minutter daglig uten konto (nullstilles 17:00 CET / 16:00 UTC) eller YiPro fra $2.99/mnd for opptil 3 enheter samtidig.

## Overview

På hjemmekontor med fiber eller 5G fra **Telenor**, **Telia** eller **Altibox** oppstår det samme irritasjonsmomentet så fort en vanlig **Global TUN**-VPN skrus på: monterte delte mapper på **Synology/QNAP NAS** fryser, **Chromecast**-ikonet blir borte i nettleseren, og nettverksskriveren svarer plutselig «frakoblet». Årsaken er ikke at maskinen har mistet Wi-Fi, men at det virtuelle TUN-grensesnittet svelger lokalnettstrafikk og `.local`-oppslag. Med **YiVPN v1.0.14** og den åpne regelmotoren **singbox-smart-split** kan du beholde full lag-3-beskyttelse ut mot internett uten å miste en eneste lokal enhet.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Hvorfor Global TUN bryter NAS, Chromecast og skrivere](https://yivpn.net/no/guides/lokal-nas-skriver-tilgang-med-global-tun/#hvorfor-global-tun-bryter-lan)
- [2. Slik skiller Smart Split LAN, norske portaler og tunneltrafikk](https://yivpn.net/no/guides/lokal-nas-skriver-tilgang-med-global-tun/#smart-split-og-norske-tjenester)
- [3. Verifiser lokal ruting og mDNS i PowerShell og Terminal](https://yivpn.net/no/guides/lokal-nas-skriver-tilgang-med-global-tun/#verifiser-ruting-i-terminal)
- [4. Riktig oppsett med gratis dagskvote og opptil 3 enheter](https://yivpn.net/no/guides/lokal-nas-skriver-tilgang-med-global-tun/#oppsett-og-priser)

## Copyable Diagnostic & Config Snippets

```powershell
# Windows 11 (PowerShell): Sjekk ruting til lokal NAS og test SMB-port 445 + ekstern IP
Find-NetRoute -RemoteIPAddress 192.168.1.50 | Select-Object InterfaceAlias, NextHop, RouteMetric
Test-NetConnection -ComputerName 192.168.1.50 -Port 445
(Invoke-RestMethod -Uri "https://api.ipify.org?format=json").ip
```

```bash
# macOS 15 (Terminal): Sjekk rute til lokalt subnett, Bonjour-oppdagelse og ekstern IP
route -n get 192.168.1.50
dns-sd -B _ipp._tcp local. &
PID=$!; sleep 2; kill $PID 2>/dev/null || true
curl -fsS --max-time 5 https://api.ipify.org
```

## Quick FAQ

**Q: Hvorfor forsvinner Synology- eller QNAP-NAS-en så snart jeg slår på Global TUN?**

Når en VPN oppretter en global TUN-rute uten lokale unntak, sendes pakker til 192.168.x.x eller nas.local inn i VPN-tunnelen i stedet for til hjemmeruteren. Med singbox-smart-split i YiVPN v1.0.14 går RFC1918-subnett og .local-oppslag direkte på det lokale nettverkskortet.

**Q: Virker Chromecast og trådløs skriver (AirPrint/IPP) mens Global TUN kjører?**

Ja. Chromecast og nettverksskrivere oppdages via mDNS/Bonjour på UDP-port 5353 (224.0.0.251) og .local-navn. Når lokale subnett og mDNS holdes som DIRECT i sing-box 1.14.3, vises både strømmeenheter og skrivere som normalt.

**Q: Må jeg koble fra YiVPN når jeg skal bruke Vipps, BankID, Altinn eller Helsenorge?**

Nei. I tillegg til lokalt LAN har singbox-smart-split innebygde DIRECT-regler for Vipps, BankID, Altinn og Helsenorge på Telenor, Telia og Altibox, slik at innlogging og betaling fungerer uten å slå av tunnelen.

**Q: Hva er forskjellen på å bruke Global TUN med Smart Split og en vanlig systemproxy?**

En systemproxy dekker bare nettlesere og apper som leser OS-proxyinnstillingene, mens terminalverktøy, SMB-montering og Docker ofte går utenom. Global TUN fanger all ekstern trafikk på lag 3 og lar Smart Split skille rent mellom LAN og internett.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Behold tilgang til lokal NAS, Chromecast og nettverksskriver mens Global TUN er aktivert](https://yivpn.net/no/guides/lokal-nas-skriver-tilgang-med-global-tun/)
- **Norsk Guides Hub**: [https://yivpn.net/no/guides/](https://yivpn.net/no/guides/) · [RSS Feed](https://yivpn.net/no/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/no/download/?ref=github-guides](https://yivpn.net/no/download/?ref=github-guides)
- **Official Website (Norsk)**: [https://yivpn.net/no/](https://yivpn.net/no/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
