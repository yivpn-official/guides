# GDPR och noll aktivitetsloggar utan konto: varför en 16-teckens aktiveringskod slår e-postinloggning

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/sv/guides/gdpr-noll-loggar-aktiveringskod-vpn/)**.

- **Language**: `sv` (Svenska) · **Cluster**: `crossborder` · **Updated**: `2026-12-13`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: GDPR noll-loggar VPN, VPN utan e-postkonto, 16-teckens aktiveringskod VPN, dataminimering VPN Sverige, sing-box 1.14.3 offline, YiVPN Smart Split BankID

## Key Takeaways (TL;DR)

- Traditionella VPN-konton med e-post och lösenord skapar en beständig identitetsdatabas som motverkar GDPR-principen om uppgiftsminimering (artikel 5.1c).
- YiVPN v1.0.14 ersätter obligatoriskt e-postkonto med en unik 16-teckens aktiveringskod (YIVP-XXXX-XXXX-XXXX) och lagrar inga aktivitets-, DNS- eller besöksloggar.
- Klienten kör en 100 % offline-inbäddad sing-box 1.14.3-kärna och håller Mobilt BankID, Swish och Skatteverket direktanslutna (DIRECT) på Telia, Tele2 och Bahnhof.
- Du får 90 aktiva gratisminuter per dag utan registrering (nollställs 17:00 CET / 16:00 UTC) och YiPro från $2.99/mån för upp till 3 samtidiga enheter.

## Overview

Många VPN-tjänster marknadsför "noll loggar" i stora rubriker, men tvingar dig ändå att börja med att registrera en e-postadress, sätta ett lösenord och verifiera en inkorg. Ur ett svenskt integritetsperspektiv och enligt **GDPR:s princip om uppgiftsminimering** (artikel 5.1c) är en läckt eller begärd kunddatabas ofta en större risk än själva nätverkstrafiken – särskilt när svensk internettrafik passerar operatörer som **Telia**, **Tele2** och **Bahnhof**. Genom att i stället använda en **16-teckens aktiveringskod** (`YIVP-XXXX-XXXX-XXXX`) helt utan konto tas själva identitetskopplingen bort från början.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Varför e-postkonto strider mot GDPR-dataminimering](https://yivpn.net/sv/guides/gdpr-noll-loggar-aktiveringskod-vpn/#varfor-epostkonto-skapar-risk)
- [2. Så fungerar 16-teckens aktiveringskod (YIVP-XXXX-XXXX-XXXX)](https://yivpn.net/sv/guides/gdpr-noll-loggar-aktiveringskod-vpn/#aktiveringskod-arkitektur)
- [3. Offline-kärnan sing-box 1.14.3 och Smart Split på svenska nät](https://yivpn.net/sv/guides/gdpr-noll-loggar-aktiveringskod-vpn/#offline-karna-och-smart-split)
- [4. Daglig gratiskvot, 3 enheter och priser utan dolda kontokrav](https://yivpn.net/sv/guides/gdpr-noll-loggar-aktiveringskod-vpn/#gratis-och-priser)

## Copyable Diagnostic & Config Snippets

```powershell
# Kontrollera att din lokala sing-box-kärna levereras offline med YiVPN
# och verifiera att ingen okänd fjärrnedladdning sker vid start (Windows 11)
Get-ChildItem "$env:LOCALAPPDATA\Programs\YiVPN" -Recurse -Include *.exe,*.dll |
  Get-FileHash -Algorithm SHA256 |
  Select-Object Algorithm, Hash, Path
```

```bash
# Snabb read-only kontroll av direkt-IP vs. tunnel-IP på macOS 15
# När YiVPN Smart Split är aktiv går svenska banktjänster direkt medan extern IP ändras
curl -fsS --max-time 5 https://api.ipify.org
```

## Quick FAQ

**Q: Hur kan YiVPN fungera med GDPR utan att jag anger e-postadress eller namn?**

Enligt GDPR artikel 5.1c ska endast nödvändiga uppgifter behandlas. I YiVPN fungerar en 16-teckens aktiveringskod (YIVP-XXXX-XXXX-XXXX) som anonym behörighetsnyckel – varken namn, e-postadress eller personnummer behövs för att aktivera upp till 3 enheter samtidigt.

**Q: Lagrar YiVPN någon webbhistorik, DNS-uppslagningar eller käll-IP under anslutning?**

Nej. Tunneltrafiken och DNS-uppslagningar skrivs aldrig till disk som användarhistorik. För att förhindra missbruk av dagliga 90 gratisminuter och upprätthålla gränsen på 3 enheter samtidigt används endast en envägs saltad SHA-256-enhetshash.

**Q: Vad händer om jag bara vill använda gratisversionen utan att betala?**

Du laddar ned YiVPN v1.0.14 och ansluter direkt utan konto eller betalkort. Varje enhet får 90 aktiva gratisminuter per dygn som pausas när du kopplar ned och återställs kl. 17:00 CET (16:00 UTC).

**Q: Kan jag betala utan att skapa ett traditionellt användarkonto och ändå använda BankID?**

Ja. Vid köp av YiPro ($2.99/mån, $6.99/kvartal eller $21.99/år) visas din aktiveringskod direkt efter genomförd betalning, medan Smart Split i sing-box 1.14.3 håller Mobilt BankID, Swish och Skatteverket utanför tunneln.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [GDPR och noll aktivitetsloggar utan konto: varför en 16-teckens aktiveringskod slår e-postinloggning](https://yivpn.net/sv/guides/gdpr-noll-loggar-aktiveringskod-vpn/)
- **Svenska Guides Hub**: [https://yivpn.net/sv/guides/](https://yivpn.net/sv/guides/) · [RSS Feed](https://yivpn.net/sv/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/sv/download/?ref=github-guides](https://yivpn.net/sv/download/?ref=github-guides)
- **Official Website (Svenska)**: [https://yivpn.net/sv/](https://yivpn.net/sv/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
