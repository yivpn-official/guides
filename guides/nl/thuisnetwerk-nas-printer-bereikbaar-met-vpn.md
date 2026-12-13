# Thuisnetwerk (Synology NAS, Sonos, netwerkprinters) bereikbaar houden met Global TUN VPN actief

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/nl/guides/thuisnetwerk-nas-printer-bereikbaar-met-vpn/)**.

- **Language**: `nl` (Nederlands) · **Cluster**: `dev` · **Updated**: `2026-12-13`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: Synology NAS VPN niet bereikbaar, Sonos netwerkprinter Global TUN, RFC1918 mDNS SMB VPN, Ziggo KPN Odido Telenet thuisnetwerk, singbox-smart-split iDEAL DigiD itsme, YiVPN v1.0.14

## Key Takeaways (TL;DR)

- In Global TUN-modus vangt de virtuele netwerkkaart (Wintun, utun of VpnService) al het verkeer op Layer 3; zonder expliciete uitzonderingen verdwijnen Synology NAS-shares, Sonos-speakers en AirPrint-printers uit beeld.
- Het open-source regelwerk singbox-smart-split in YiVPN v1.0.14 houdt RFC1918-subnetten (192.168.0.0/16, 10.0.0.0/8, 172.16.0.0/12) en .local-mDNS-verkeer automatisch lokaal via je Ziggo-, KPN-, Odido- of Telenet-router.
- Dezelfde Smart Split-laag routeert iDEAL, DigiD en itsme altijd DIRECT, terwijl extern werkverkeer versleuteld door Hysteria2 of VLESS+REALITY gaat.
- Test dagelijks 90 actieve gratis minuten zonder registratie (reset 17:00 CET / 16:00 UTC) of schakel YiPro in vanaf $2.99/maand ($6.99/kwartaal, $21.99/jaar) voor 3 apparaten tegelijk.

## Overview

Een thuiskantoor op een glasvezel- of kabelaansluiting van **Ziggo**, **KPN**, **Odido** of **Telenet** draait zelden alleen op internetverkeer. Je back-upt projectmappen naar een **Synology NAS**, drukt facturen af op een netwerkprinter en bedient **Sonos**-speakers vanaf je laptop. Zodra je echter een **Global TUN VPN** activeert, lijken die apparaten soms plotseling onbereikbaar. In **YiVPN v1.0.14** voorkomt de offline gebundelde **`sing-box 1.14.3`**-core dit met **`singbox-smart-split`**, zodat zowel je LAN als **iDEAL**, **DigiD** en **itsme** moeiteloos blijven werken.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Waarom Global TUN lokaal LAN- en .local-verkeer kan blokkeren](https://yivpn.net/nl/guides/thuisnetwerk-nas-printer-bereikbaar-met-vpn/#waarom-global-tun-lan-blokkeert)
- [2. Diagnose in 60 seconden met ipconfig, arp -a en curl](https://yivpn.net/nl/guides/thuisnetwerk-nas-printer-bereikbaar-met-vpn/#lan-diagnose-commando)
- [3. Hoe singbox-smart-split RFC1918, .local en banken automatisch scheidt](https://yivpn.net/nl/guides/thuisnetwerk-nas-printer-bereikbaar-met-vpn/#singbox-smart-split-config)
- [4. Dagelijks gratis testen en YiPro op 3 apparaten](https://yivpn.net/nl/guides/thuisnetwerk-nas-printer-bereikbaar-met-vpn/#gratis-testen-en-yipro)

## Copyable Diagnostic & Config Snippets

```powershell
# 1. Controleer je lokale IPv4-subnet (bijv. 192.168.178.x of 192.168.0.x bij Telenet)
ipconfig | findstr /R "IPv4 Subnetmask Standaardgateway"

# 2. Verifieer of je Synology NAS of printer in de lokale ARP-tabel staat
arp -a | findstr "192.168."

# 3. Test lokale bereikbaarheid van je NAS (vervang IP) én je externe VPN-route
curl.exe -I --max-time 3 http://192.168.178.40:5000
npx -y yivpn-agent-cli@2.2.1 status
```

```json
{
  "route": {
    "auto_detect_interface": true,
    "rules": [
      { "ip_is_private": true, "outbound": "direct" },
      { "domain_suffix": [".local", ".fritz.box", ".home.arpa"], "outbound": "direct" },
      { "rule_set": ["nl-be-banking-gov"], "outbound": "direct" }
    ],
    "final": "yivpn-tunnel"
  }
}
```

## Quick FAQ

**Q: Waarom verdwijnt mijn Synology NAS of netwerkprinter zodra ik een Global TUN VPN aanzet?**

Een Global TUN-interface plaatst een standaardroute met hogere prioriteit voor uitgaand verkeer. Als privé-subnetten zoals 192.168.178.0/24 (Ziggo/FRITZ!Box) of 192.168.2.0/24 (KPN Experia/Box 12) en mDNS (.local) niet als DIRECT worden uitgezonderd, stuurt het besturingssysteem SMB- en AirPrint-verzoeken de tunnel in.

**Q: Welke poorten en protocollen hebben Synology, Sonos en printers lokaal nodig?**

Synology NAS gebruikt meestal SMB op TCP/445 en de webinterface op TCP/5000 of 5001; printers en AirPrint gebruiken IPP (TCP/631) en mDNS (UDP/5353); Sonos leunt op SSDP-multicast (UDP/1900) en lokale apparaatherkenning binnen hetzelfde subnet.

**Q: Hoe voorkom ik dat iDEAL, DigiD of itsme vastlopen terwijl mijn thuisnetwerk open blijft?**

YiVPN v1.0.14 draait op een 100% offline gebundelde sing-box 1.14.3-core met singbox-smart-split. Zowel RFC1918-thuisnetwerken als Nederlandse en Vlaamse bank- en overheidsportalen zoals iDEAL, DigiD en itsme gaan via DIRECT buiten de VPN-tunnel om.

**Q: Met welke commando's controleer ik of mijn NAS-verkeer lokaal blijft?**

Met ipconfig en arp -a op Windows (of ifconfig en arp -an op macOS) zie je het lokale IP-subnet en MAC-adres van je NAS; met curl test je zowel je lokale NAS-poort als je publieke VPN-exit via yivpn-agent-cli.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Thuisnetwerk (Synology NAS, Sonos, netwerkprinters) bereikbaar houden met Global TUN VPN actief](https://yivpn.net/nl/guides/thuisnetwerk-nas-printer-bereikbaar-met-vpn/)
- **Nederlands Guides Hub**: [https://yivpn.net/nl/guides/](https://yivpn.net/nl/guides/) · [RSS Feed](https://yivpn.net/nl/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/nl/download/?ref=github-guides](https://yivpn.net/nl/download/?ref=github-guides)
- **Official Website (Nederlands)**: [https://yivpn.net/nl/](https://yivpn.net/nl/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
