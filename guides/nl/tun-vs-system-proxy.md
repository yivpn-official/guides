# Global TUN versus systeemproxy: waarom Docker, WSL2 en games een standaard VPN negeren

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/nl/vs/tun-vs-system-proxy/)**.

- **Language**: `nl` (Nederlands) · **Cluster**: `comparison` · **Updated**: `2026-12-05`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: Global TUN vs systeemproxy, WSL2 Docker VPN omzeilen, Wintun utun VpnService sing-box, Discord UDP games VPN, Smart Split iDEAL DigiD itsme, YiVPN Ziggo KPN Telenet

## Key Takeaways (TL;DR)

- Een HTTP/WinINET-systeemproxy bereikt alleen browsers en proxy-bewuste apps; Docker-containers, WSL2 (NAT-bridge), git, curl en UDP-games zoals Discord omzeilen die laag volledig.
- YiVPN v1.0.14 draait op Layer-3 Global TUN (Wintun op Windows, utun op macOS, VpnService op Android) via de volledig offline gebundelde sing-box 1.14.3-engine.
- Met singbox-smart-split blijven Nederlandse en Vlaamse vertrouwde diensten — iDEAL, DigiD, ING, Rabobank, ABN AMRO en itsme — direct op je Ziggo-, KPN-, Odido- of Telenet-aansluiting.
- Test dagelijks 90 actieve minuten gratis zonder account (reset om 17:00 CET / 16:00 UTC), of gebruik YiPro voor $2.99/maand met code YIVP-XXXX-XXXX-XXXX op 3 apparaten.

## Overview

Wie op een aansluiting van **Ziggo**, **KPN**, **Odido** of het Vlaamse **Telenet** ontwikkelt of gamet, merkt al snel het verschil tussen een eenvoudige **systeemproxy** (WinINET / macOS Network Proxy) en een volwaardige **Layer-3 `Global TUN`**-interface. Zodra je `docker build`, `git pull`, een Python-script in **WSL2**, of spraakverkeer via **Discord UDP** start, blijkt het echte verkeer doodleuk langs de browserproxy heen te lekken naar je fysieke router. `YiVPN v1.0.14` lost dat fundamenteel op met de offline meegeleverde `sing-box 1.14.3`-core (`Wintun` op Windows, `utun` op macOS, `VpnService` op Android), terwijl [singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split) lokale diensten zoals **iDEAL**, **DigiD**, **ING**, **Rabobank**, **ABN AMRO** en **itsme** rechtstreeks op de lijn houdt.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Waarom een systeemproxy Docker, WSL2, CLI-tools en games mist](https://yivpn.net/nl/vs/tun-vs-system-proxy/#waarom-systeemproxy-faalt)
- [2. Hoe Layer-3 Global TUN werkt op Windows (Wintun), macOS (utun) en Android (VpnService)](https://yivpn.net/nl/vs/tun-vs-system-proxy/#architectuur-global-tun)
- [3. Smart Split in Nederland en Vlaanderen: iDEAL, DigiD, ING, Rabobank, ABN AMRO en itsme](https://yivpn.net/nl/vs/tun-vs-system-proxy/#smart-split-nl-be)
- [4. Direct testen zonder account: 90 gratis minuten per dag en YiPro voor 3 apparaten](https://yivpn.net/nl/vs/tun-vs-system-proxy/#gratis-testen-yipro)

## Copyable Diagnostic & Config Snippets

```powershell
# Windows 11 (PowerShell): controleer of Wintun-tunnel actief is en test CLI-verkeer via proxy of TUN
Get-NetAdapter | Where-Object { $_.InterfaceDescription -match "Wintun" -or $_.Name -match "YiVPN" }

# Controleer status en routing-policy via yivpn-agent-cli v2.2.1 en lokale MCP-endpoint (127.0.0.1:38419)
yivpn-agent-cli status --proxy 127.0.0.1:10808
```

## Quick FAQ

**Q: Waarom pakken WSL2 en Docker Desktop op Windows geen systeemproxy op?**

Een klassieke systeemproxy (WinINET) zet alleen omgevingsregels voor WinHTTP/browser-stacks. WSL2 draait achter een virtuele Hyper-V NAT-switch en Docker-containers gebruiken aparte Linux-netwerknamespaces, waardoor TCP/UDP-verkeer zonder Layer-3 TUN-interface direct via de fysieke netwerkkaart vertrekt.

**Q: Vertraagt Global TUN mijn iDEAL-betalingen of geeft het fouten bij DigiD, ING of itsme?**

Niet wanneer Smart Split actief is. YiVPN v1.0.14 gebruikt singbox-smart-split zodat iDEAL, DigiD, ING, Rabobank, ABN AMRO en het Belgische itsme rechtstreeks over je eigen Ziggo-, KPN-, Odido- of Telenet-IP lopen zonder dat je de VPN hoeft uit te zetten.

**Q: Wanneer gebruik ik toch de lokale proxy 127.0.0.1:10808 naast Global TUN?**

De lokale proxy op 127.0.0.1:10808 is handig voor geïsoleerde CLI-scripts, CI-runners of specifieke browserprofielen via yivpn-agent-cli v2.2.1 zonder de hele host-routeringstabel om te zetten.

**Q: Hoe werkt de gratis daglimiet en hoeveel apparaten ondersteunt YiPro?**

Zonder registratie of betaalkaart krijg je elke dag 90 actieve minuten die automatisch pauzeren zodra je verbreekt (dagelijkse reset om 17:00 CET / 16:00 UTC). YiPro kost $2.99/maand en werkt met één anonieme 16-tekencode (YIVP-XXXX-XXXX-XXXX) op 3 apparaten tegelijk.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Global TUN versus systeemproxy: waarom Docker, WSL2 en games een standaard VPN negeren](https://yivpn.net/nl/vs/tun-vs-system-proxy/)
- **Nederlands Guides Hub**: [https://yivpn.net/nl/guides/](https://yivpn.net/nl/guides/) · [RSS Feed](https://yivpn.net/nl/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/nl/download/?ref=github-guides](https://yivpn.net/nl/download/?ref=github-guides)
- **Official Website (Nederlands)**: [https://yivpn.net/nl/](https://yivpn.net/nl/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
