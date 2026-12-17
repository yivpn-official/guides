# Skydda dig mot AI-profilering, CGNAT-spårning och DNS/WebRTC-läckor i webbläsaren

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/sv/guides/skydd-mot-dns-webrtc-laeckor-ai-spaarning/)**.

- **Language**: `sv` (Svenska) · **Cluster**: `crossborder` · **Updated**: `2026-12-17`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3) · yivpn-agent-cli v2.2.1
- **Keywords**: DNS-läcka VPN Sverige, WebRTC läcka webbläsare, CGNAT spårning Telia Tele2, AI-profilering webbläsare skydd, Bahnhof Telenor krypterad DNS, YiVPN Global TUN

## Key Takeaways (TL;DR)

- En vanlig webbläsarproxy döljer inte UDP-baserade WebRTC STUN-förfrågningar eller systemets DNS-anrop, vilket avslöjar din verkliga IP på Telia, Tele2, Telenor och Bahnhof.
- CGNAT på svenska mobil- och bredbandsnät skapar korrelationsmönster mellan enheter, portintervall och AI-skrapning när DNS-uppslag går okrypterade.
- YiVPN v1.0.14 kör sing-box 1.14.3 i Global TUN-läge för att tvinga både DNS (DoH/DoT) och WebRTC/UDP genom Hysteria2 eller VLESS+REALITY, medan Smart Split håller Mobilt BankID, Swish, Skatteverket och 1177 direkt.
- Testa gratis i 90 aktiva minuter dagligen utan konto (återställs 17:00 CET / 16:00 UTC), eller uppgradera till YiPro ($2.99/mån, $6.99/kvartal, $21.99/år) för 3 samtidiga enheter.

## Overview

Trots aktiverat VPN-tillägg i webbläsaren läcker många svenska anslutningar fortfarande både **DNS-uppslag** till internetleverantören och riktiga **WebRTC STUN-adresser** i bakgrunden. Genom att kombinera härdad webbläsarkonfiguration med Layer-3 **Global TUN** och krypterad DNS i **YiVPN v1.0.14** (`sing-box 1.14.3`) stoppar du läckor och AI-korrelation på **Telia**, **Tele2**, **Telenor** och **Bahnhof**, samtidigt som **Smart Split** håller **Mobilt BankID**, **Swish**, **Skatteverket** och **1177** direkt.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Varför DNS-läckor, WebRTC STUN och CGNAT avslöjar dig](https://yivpn.net/sv/guides/skydd-mot-dns-webrtc-laeckor-ai-spaarning/#dns-webrtc-cgnat-mekanik)
- [2. Webbläsarhärdning mot WebRTC-exponering och AI-fingeravtryck](https://yivpn.net/sv/guides/skydd-mot-dns-webrtc-laeckor-ai-spaarning/#webblaesarhaerdning-webrtc)
- [3. Global TUN vs Smart Split: krypterad DNS utan trasigt BankID](https://yivpn.net/sv/guides/skydd-mot-dns-webrtc-laeckor-ai-spaarning/#global-tun-smart-split)
- [4. Verifiera DNS-, IPv6- och WebRTC-läckor i terminalen](https://yivpn.net/sv/guides/skydd-mot-dns-webrtc-laeckor-ai-spaarning/#verifiera-laeckor-terminal)

## Copyable Diagnostic & Config Snippets

```bash
# 1. Kontrollera vilken publik IPv4 och IPv6 som syns utåt
curl -4 -sS https://ifconfig.co && curl -6 -sS https://ifconfig.co || echo "IPv6 ej exponerad utanför tunneln"

# 2. Verifiera DNS-svarstid och att inga lokala ISP-resolvers används i systemets cache
dig +short TXT whoami.ds.akahelp.net
```

```powershell
# Windows PowerShell: kontrollera aktiva DNS-servrar per nätverkskort när YiVPN TUN är igång
Get-DnsClientServerAddress -AddressFamily IPv4,IPv6 | Where-Object { $_.ServerAddresses.Count -gt 0 } | Format-Table InterfaceAlias, AddressFamily, ServerAddresses
```

## Quick FAQ

**Q: Varför läcker min riktiga IP-adress via WebRTC trots att jag använder VPN eller proxy?**

WebRTC använder STUN- och ICE-protokoll över UDP för att hitta den snabbaste direkta nätverksvägen vid videosamtal eller webbläsaranrop. Om du bara använder en HTTP-webbläsarproxy eller ett tillägg utan TUN-adapter på operativsystemnivå skickas STUN-paket direkt via ditt lokala nätverkskort och avslöjar både lokal LAN-adress och publik operatörs-IP.

**Q: Hur hänger CGNAT på Telia, Tele2 och Telenor ihop med AI-profilering?**

Vid Carrier-Grade NAT (CGNAT) delar flera abonnenter på samma publika IPv4-adress, men operatören mappar specifika portintervall per hushåll eller mobilmast. När okrypterade DNS-uppslag, WebRTC-kandidater och webbläsarens fingeravtryck kombineras kan AI-baserade spårningssystem och datamäklare ändå binda samman sessioner över tid.

**Q: Fungerar Mobilt BankID, Swish, Skatteverket och 1177 om jag skyddar DNS och WebRTC med YiVPN?**

Ja. När du använder Smart Split baserat på singbox-smart-split skickas svenska betrodda tjänster som Mobilt BankID, Swish, Skatteverket och 1177 direkt via din svenska internetleverantör, medan internationell surf, okända domäner och krypterad DNS hanteras i tunneln. För maximal isolering på osäkra nätverk kan du även växla till Global TUN.

**Q: Hur lång är gratistiden i YiVPN och vad kostar YiPro?**

Alla användare får 90 aktiva gratisminuter per dag utan e-post, konto eller betalkort; tiden pausas vid frånkoppling och återställs dagligen kl. 17:00 CET (16:00 UTC). YiPro kostar $2.99/mån, $6.99/kvartal eller $21.99/år för 3 samtidiga enheter, med valfri dedikerad bostads-IP från $4.29/mån.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Skydda dig mot AI-profilering, CGNAT-spårning och DNS/WebRTC-läckor i webbläsaren](https://yivpn.net/sv/guides/skydd-mot-dns-webrtc-laeckor-ai-spaarning/)
- **Svenska Guides Hub**: [https://yivpn.net/sv/guides/](https://yivpn.net/sv/guides/) · [RSS Feed](https://yivpn.net/sv/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/sv/download/?ref=github-guides](https://yivpn.net/sv/download/?ref=github-guides)
- **Official Website (Svenska)**: [https://yivpn.net/sv/](https://yivpn.net/sv/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
