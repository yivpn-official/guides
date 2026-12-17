# Slik sjekker og stopper du DNS- og WebRTC-lekkasjer i Chrome, Edge, Brave og Firefox

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/no/guides/stopp-dns-og-webrtc-lekkasjer-nettleser/)**.

- **Language**: `no` (Norsk) · **Cluster**: `crossborder` · **Updated**: `2026-12-17`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3) · yivpn-agent-cli v2.2.1
- **Keywords**: DNS-lekkasje test Norge, WebRTC lekkasje Chrome Firefox, stoppe WebRTC Edge Brave, Telenor Telia Altibox DNS, sing-box Global TUN VPN, YiVPN Norge

## Key Takeaways (TL;DR)

- En vanlig nettleserproxy fanger bare HTTP/HTTPS-faner og lar ofte systemets DNS-oppslag og UDP-baserte WebRTC STUN-kall gå rett ut via Telenor, Telia eller Altibox.
- Ved å konfigurere WebRTC-policy i Chrome, Edge, Brave og Firefox sammen med YiVPN v1.0.14 (sing-box 1.14.3 Global TUN) tettes både IPv4-, IPv6- og DNS-lekkasjer.
- Ønsker du lekksikret internasjonal trafikk uten at norske tjenester stopper, lar Smart Split deg holde Vipps, BankID, Altinn og Helsenorge direkte på linjen.
- Test løsningen med 90 aktive gratisminutter daglig uten konto (nullstilles kl. 17:00 CET / 16:00 UTC), eller velg YiPro fra $2.99/mnd ($6.99/kvartal, $21.99/år) på opptil 3 samtidige enheter.

## Overview

Mange norske VPN-brukere tror de er skjermet så snart nettsiden viser en utenlandsk IP, men i praksis lekker både **system-DNS** og **WebRTC STUN-pakker** ofte rett forbi enkle nettleserutvidelser på **Telenor**, **Telia** og **Altibox**. Ved å kombinere riktige nettleserinnstillinger med Layer-3 **Global TUN** i **YiVPN v1.0.14** (`sing-box 1.14.3`) stopper du lekkasjene på operativsystemnivå, samtidig som **Smart Split** kan holde **Vipps**, **BankID**, **Altinn** og **Helsenorge** direkte når du trenger det.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Hvorfor DNS- og WebRTC-lekkasjer oppstår i norske nettverk](https://yivpn.net/no/guides/stopp-dns-og-webrtc-lekkasjer-nettleser/#hvorfor-lekkasjer-oppstaar)
- [2. Slik tetter du WebRTC i Chrome, Edge, Brave og Firefox](https://yivpn.net/no/guides/stopp-dns-og-webrtc-lekkasjer-nettleser/#nettleser-innstillinger-webrtc)
- [3. Verifiseringskommandoer for DNS- og IPv6-lekkasjer](https://yivpn.net/no/guides/stopp-dns-og-webrtc-lekkasjer-nettleser/#verifiseringskommandoer-terminal)
- [4. Global TUN vs Smart Split for Vipps, BankID, Altinn og Helsenorge](https://yivpn.net/no/guides/stopp-dns-og-webrtc-lekkasjer-nettleser/#global-tun-vs-smart-split)

## Copyable Diagnostic & Config Snippets

```bash
# 1. Sjekk utgående IPv4 og IPv6 fra terminalen (utenfor nettleserens cache)
curl -4 -sS https://ifconfig.co && curl -6 -sS https://ifconfig.co || echo "Ingen IPv6-lekkasje"

# 2. Spør hvilken DNS-resolver som faktisk svarer på oppslag
dig +short TXT whoami.ds.akahelp.net
```

```powershell
# Windows 11 PowerShell: vis aktiv DNS-server for alle grensesnitt og test oppkobling
Get-DnsClientServerAddress -AddressFamily IPv4,IPv6 | Where-Object { $_.ServerAddresses.Count -gt 0 } | Format-Table InterfaceAlias, AddressFamily, ServerAddresses
Resolve-DnsName -Name "whoami.ds.akahelp.net" -Type TXT
```

## Quick FAQ

**Q: Hvordan oppdager jeg om Chrome, Edge eller Firefox lekker min norske IP via WebRTC?**

Når en nettside kjører et WebRTC ICE/STUN-kall over UDP, kan nettleseren hente ut både din lokale ruteradresse (192.168.x.x) og din offentlige IP-adresse fra Telenor, Telia eller Altibox. Du ser dette raskt ved at STUN-responsen viser et annet ASN eller en annen IP enn VPN-utgangen din.

**Q: Hvorfor er det ikke nok å slå på Sikker DNS (DoH) i nettleseren?**

Nettleserens innebygde DNS-over-HTTPS gjelder bare trafikk inne i den ene nettleseren. Operativsystemet, bakgrunnsoppdateringer, terminalverktøy og andre apper sender fortsatt sine DNS-spørringer til internettleverandørens resolver med mindre trafikken styres gjennom en Global TUN-adapter som sing-box 1.14.3.

**Q: Vil Vipps, BankID, Altinn og Helsenorge slutte å virke hvis jeg tetter DNS- og WebRTC-lekkasjer?**

Hvis du slår på full Global TUN gjennom en utenlandsk server, kan norske tjenester reagere på utenlandsk IP. Med Smart Split i YiVPN v1.0.14 holdes Vipps, BankID, Altinn og Helsenorge direkte gjennom din norske ISP (Telenor, Telia eller Altibox), mens all øvrig trafikk og ekstern DNS krypteres i tunnelen.

**Q: Hvor mye koster YiVPN, og hvordan fungerer gratisminuttene i Norge?**

Alle får 90 aktive gratisminutter hver dag uten registrering, e-post eller kort; telleren pauser når du kobler fra og nullstilles daglig kl. 17:00 CET (16:00 UTC). YiPro koster $2.99/mnd, $6.99/kvartal eller $21.99/år for 3 samtidige enheter, med valgfri dedikert bolig-IP fra $4.29/mnd.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Slik sjekker og stopper du DNS- og WebRTC-lekkasjer i Chrome, Edge, Brave og Firefox](https://yivpn.net/no/guides/stopp-dns-og-webrtc-lekkasjer-nettleser/)
- **Norsk Guides Hub**: [https://yivpn.net/no/guides/](https://yivpn.net/no/guides/) · [RSS Feed](https://yivpn.net/no/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/no/download/?ref=github-guides](https://yivpn.net/no/download/?ref=github-guides)
- **Official Website (Norsk)**: [https://yivpn.net/no/](https://yivpn.net/no/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
