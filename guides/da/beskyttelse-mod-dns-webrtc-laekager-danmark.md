# Beskyt dig mod DNS-lækager, WebRTC-eksponering og AI-datascraping i danske netværk

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/da/guides/beskyttelse-mod-dns-webrtc-laekager-danmark/)**.

- **Language**: `da` (Dansk) · **Cluster**: `crossborder` · **Updated**: `2026-12-17`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3) · yivpn-agent-cli v2.2.1
- **Keywords**: DNS-lækage test Danmark, WebRTC eksponering VPN, AI datascraping beskyttelse, teledatalogning YouSee Norlys Hiper, MitID MobilePay Smart Split, YiVPN Danmark

## Key Takeaways (TL;DR)

- Danske internetudbydere som YouSee/TDC, Norlys, Hiper og Telenor DK er underlagt tekniske registrerings- og metadata-rammer, hvor ukrypterede DNS-opslag let afslører besøgte domæner.
- Selv med en browserproxy kan WebRTC STUN-forespørgsler og IPv6-fallback lække din danske IP-adresse til reklame- og AI-datascraping-netværk.
- YiVPN v1.0.14 bruger indbygget sing-box 1.14.3 Global TUN til at kryptere al DNS og UDP/WebRTC, mens Smart Split holder MitID, MobilePay, e-Boks og Borger.dk direkte.
- Prøv gratis 90 aktive minutter dagligt uden e-mail eller kort (nulstilles kl. 17:00 CET / 16:00 UTC), eller vælg YiPro ($2.99/md., $6.99/kvartal, $21.99/år) på 3 samtidige enheder.

## Overview

I Danmark bruger både teleselskaber og kommercielle datamæglere tekniske signaler til henholdsvis netværkslogning og automatiseret **AI-datascraping**, hvor **DNS-lækager** og **WebRTC-eksponering** ofte er de svageste led i browseren. Med **YiVPN v1.0.14** (`sing-box 1.14.3` **Global TUN**) samles al system-DNS og UDP-trafik i én krypteret tunnel på **YouSee/TDC**, **Norlys**, **Hiper** og **Telenor DK**, mens **Smart Split** kan holde **MitID**, **MobilePay**, **e-Boks** og **Borger.dk** direkte.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Dansk netværkstelemetri, AI-scraping og usynlige lækager](https://yivpn.net/da/guides/beskyttelse-mod-dns-webrtc-laekager-danmark/#dansk-telemetri-og-laekager)
- [2. Trinvis DNS- og WebRTC-lækagetest på Windows og macOS](https://yivpn.net/da/guides/beskyttelse-mod-dns-webrtc-laekager-danmark/#trinvis-laekagetest-terminal)
- [3. Global TUN med krypteret DNS vs Smart Split til MitID og MobilePay](https://yivpn.net/da/guides/beskyttelse-mod-dns-webrtc-laekager-danmark/#global-tun-smart-split)
- [4. Hurtig tjekliste: kom sikkert i gang uden konto eller e-mail](https://yivpn.net/da/guides/beskyttelse-mod-dns-webrtc-laekager-danmark/#kom-godt-i-gang)

## Copyable Diagnostic & Config Snippets

```bash
# macOS / Linux: kontroller udgående IPv4/IPv6 samt hvilken DNS-resolver der besvarer forespørgsler
curl -4 -sS https://ifconfig.co && curl -6 -sS https://ifconfig.co || echo "IPv6 ikke eksponeret uden for tunnelen"
dig +short TXT whoami.ds.akahelp.net
```

```powershell
# Windows 11 PowerShell: tjek aktive DNS-servere pr. netværksadapter og verificer resolver
Get-DnsClientServerAddress -AddressFamily IPv4,IPv6 | Where-Object { $_.ServerAddresses.Count -gt 0 } | Format-Table InterfaceAlias, AddressFamily, ServerAddresses
Resolve-DnsName -Name "whoami.ds.akahelp.net" -Type TXT
```

## Quick FAQ

**Q: Hvorfor er DNS-lækager ekstra relevante på danske netværk som YouSee/TDC, Norlys, Hiper og Telenor DK?**

Danske teleselskaber driver omfattende netværkstelemetri og lovpligtige registreringsrammer for sessionsmetadata. Når enhedens DNS-opslag sendes ukrypteret til udbyderens standardresolver i stedet for gennem en VPN-tunnel, kan domæneforespørgsler kobles til din forbindelse, selv hvis HTTPS-indholdet er krypteret.

**Q: Hvordan afslører WebRTC min rigtige IP til AI-datascraping og trackers?**

WebRTC er indbygget i Chrome, Edge, Brave og Firefox og bruger UDP-baserede STUN-servere til at finde netværksadresser. Hvis din VPN kun fungerer som HTTP-browserudvidelse uden systemomfattende TUN-adapter, kan et script på en webside udløse et direkte STUN-kald uden om proxyen og aflæse både lokal LAN-IP og din danske udbyder-IP.

**Q: Kan jeg tætne DNS og WebRTC uden at ødelægge MitID, MobilePay, e-Boks og Borger.dk?**

Ja. I YiVPN v1.0.14 giver Smart Split (baseret på singbox-smart-split) mulighed for at sende udvalgte danske tillidsdomæner som MitID, MobilePay, e-Boks og Borger.dk direkte via din danske linje, mens international trafik, trackers og ekstern DNS krypteres. På helt usikre netværk kan du med ét klik skifte til Global TUN.

**Q: Hvad koster YiVPN i Danmark, og hvordan fungerer de 90 gratis minutter?**

Hver enhed får 90 aktive gratisminutter dagligt uden registrering, e-mail eller betalingskort; uret pauser ved afbrydelse og nulstilles dagligt kl. 17:00 CET (16:00 UTC). YiPro koster $2.99/md., $6.99/kvartal eller $21.99/år for 3 samtidige enheder, med mulighed for dedikeret bolig-IP fra $4.29/md.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Beskyt dig mod DNS-lækager, WebRTC-eksponering og AI-datascraping i danske netværk](https://yivpn.net/da/guides/beskyttelse-mod-dns-webrtc-laekager-danmark/)
- **Dansk Guides Hub**: [https://yivpn.net/da/guides/](https://yivpn.net/da/guides/) · [RSS Feed](https://yivpn.net/da/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/da/download/?ref=github-guides](https://yivpn.net/da/download/?ref=github-guides)
- **Official Website (Dansk)**: [https://yivpn.net/da/](https://yivpn.net/da/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
