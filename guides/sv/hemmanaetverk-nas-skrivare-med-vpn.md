# Hemmanätverk med VPN påslaget: nå lokal NAS, Apple TV och nätverksskrivare utan avbrott

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/sv/guides/hemmanaetverk-nas-skrivare-med-vpn/)**.

- **Language**: `sv` (Svenska) · **Cluster**: `dev` · **Updated**: `2026-12-09`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: VPN lokal NAS Synology QNAP, Apple TV AirPlay VPN problem, nätverksskrivare VPN Smart Split, RFC1918 mDNS .local VPN, Telia Tele2 Bahnhof VPN LAN, YiVPN Smart Split

## Key Takeaways (TL;DR)

- En klassisk heltunnel-VPN fångar ofta även privata LAN-paket och blockerar SMB-monteringar mot Synology/QNAP NAS, AirPrint-skrivare samt mDNS-upptäckt för Apple TV och Sonos.
- YiVPN v1.0.14 med offline-inbäddad sing-box 1.14.3 och singbox-smart-split skickar RFC1918-näten (192.168.0.0/16, 10.0.0.0/8, 172.16.0.0/12) och .local-trafik som DIRECT.
- Samma regelmotor håller Mobilt BankID, Swish och Skatteverket direkt via Telia, Tele2 eller Bahnhof medan extern trafik krypteras med Hysteria2 eller VLESS+REALITY.
- Testa utan konto med 90 aktiva minuter/dag gratis (återställs 17:00 CET / 16:00 UTC) eller kör obegränsat på 3 enheter samtidigt från $2.99/mån.

## Overview

För att nå din lokala **Synology/QNAP NAS**, **Apple TV** och nätverksskrivare med VPN påslagen krävs det att **RFC1918**-subnät och `.local` **mDNS**-upptäckt undantas från tunneln på routingskiktet. **YiVPN v1.0.14** kör `sing-box 1.14.3` helt offline i klienten och kombinerar **Global TUN** (`Wintun`/`utun`/`VpnService`) med det öppna regelverket **singbox-smart-split** så att lokalt LAN plus **Mobilt BankID**, **Swish** och **Skatteverket** går som `DIRECT`. Samtidigt krypteras all extern internettrafik över **Hysteria2** eller **VLESS+REALITY** i upp till **3 enheter samtidigt**, eller med **90 aktiva minuter/dag** gratis (`17:00 CET` / `16:00 UTC`).

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Varför heltunnel-VPN bryter NAS, AirPlay och skrivare](https://yivpn.net/sv/guides/hemmanaetverk-nas-skrivare-med-vpn/#varfor-vpn-bryter-lan)
- [2. Så håller Smart Split RFC1918, .local och BankID som DIRECT](https://yivpn.net/sv/guides/hemmanaetverk-nas-skrivare-med-vpn/#smart-split-lan-regler)
- [3. Verifiera lokal NAS, mDNS och tunnel-IP i terminalen](https://yivpn.net/sv/guides/hemmanaetverk-nas-skrivare-med-vpn/#verifiera-nas-och-tunnel)
- [4. Vanliga routerfällor hos Telia, Tele2 och Bahnhof](https://yivpn.net/sv/guides/hemmanaetverk-nas-skrivare-med-vpn/#routerfallor-svenska-isp)
- [5. Kom igång med 90 min/dag gratis och upp till 3 enheter](https://yivpn.net/sv/guides/hemmanaetverk-nas-skrivare-med-vpn/#gratis-test-och-pris)

## Copyable Diagnostic & Config Snippets

```powershell
# 1. Kontrollera att extern trafik lämnar datorn via YiVPN-noden
(Invoke-RestMethod -Uri "https://api.ipify.org?format=json").ip

# 2. Verifiera direkt SMB-anslutning till Synology/QNAP NAS (byt till din NAS-IP)
Test-NetConnection -ComputerName 192.168.1.50 -Port 445 | Select-Object ComputerName, TcpTestSucceeded, PingReplyDetails

# 3. Kontrollera att lokal router och skrivare svarar direkt utan tunnelomväg
Test-Connection -ComputerName 192.168.1.1 -Count 3
Test-NetConnection -ComputerName 192.168.1.60 -Port 631 | Select-Object ComputerName, TcpTestSucceeded
```

```bash
# 1. Verifiera extern tunnel-IP
curl -sS https://api.ipify.org && echo " <- Extern YiVPN-IP"

# 2. Kontrollera att mDNS/.local ser din Apple TV eller skrivare lokalt (avbryt med Ctrl+C efter några rader)
dns-sd -B _airplay._tcp local.

# 3. Testa lokal svarstid till NAS och direkt TLS-handskakning mot Skatteverket
ping -c 3 192.168.1.50
curl -o /dev/null -sS -w "Skatteverket HTTP:%{http_code} TTFB:%{time_starttransfer}s\n" https://www.skatteverket.se
```

## Quick FAQ

**Q: Varför försvinner min Synology eller QNAP NAS så fort jag slår på VPN?**

När en traditionell VPN skapar en Global TUN-rutt utan lokala undantag skickas förfrågningar mot 192.168.x.x eller diskstation.local ut i den fjärranslutna VPN-tunneln i stället för till din hemmarouter. Med singbox-smart-split i YiVPN v1.0.14 går RFC1918-adresser och mDNS direkt på lokala nätverkskortet.

**Q: Fungerar Apple TV AirPlay, Sonos och trådlösa nätverksskrivare medan YiVPN är ansluten?**

Ja. AirPlay, Sonos och AirPrint använder mDNS/Bonjour på UDP-port 5353 och .local-namnuppslagning i samma subnät. Smart Split i sing-box 1.14.3 undantar lokala subnät och .local-frågor så att enheterna syns direkt i macOS, Windows och mobilen.

**Q: Måste jag ändå stänga av YiVPN när jag använder Mobilt BankID eller Swish?**

Nej. Utöver lokalt LAN har singbox-smart-split inbyggda DIRECT-regler för Mobilt BankID, Swish, Skatteverket och svenska banker, så att du slipper växla av och på tunneln på Telia, Tele2 eller Bahnhof.

**Q: Hur många enheter täcker ett abonnemang och vad kostar YiVPN?**

Du får 90 aktiva minuter gratis varje dag utan registrering (klockan pausar vid frånkoppling och återställs kl. 17:00 CET / 16:00 UTC). YiPro kostar $2.99/mån, $6.99/kvartal eller $21.99/år för 3 samtidiga enheter, med tillval för dedikerad bostads-IP från $4.29/mån.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Hemmanätverk med VPN påslaget: nå lokal NAS, Apple TV och nätverksskrivare utan avbrott](https://yivpn.net/sv/guides/hemmanaetverk-nas-skrivare-med-vpn/)
- **Svenska Guides Hub**: [https://yivpn.net/sv/guides/](https://yivpn.net/sv/guides/) · [RSS Feed](https://yivpn.net/sv/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/sv/download/?ref=github-guides](https://yivpn.net/sv/download/?ref=github-guides)
- **Official Website (Svenska)**: [https://yivpn.net/sv/](https://yivpn.net/sv/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
