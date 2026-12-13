# GDPR og nul aktivitetslogs uden brugerkonto: sådan fungerer en 16-tegns aktiveringskode på 3 enheder

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/da/guides/gdpr-nul-logs-aktiveringskode-5-enheder/)**.

- **Language**: `da` (Dansk) · **Cluster**: `crossborder` · **Updated**: `2026-12-13`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: GDPR nul logs VPN Danmark, VPN uden brugerkonto e-mail, 16-tegns aktiveringskode VPN, teledatalogning privatliv YouSee Norlys, sing-box 1.14.3 offline, YiVPN Smart Split MitID 3 enheder

## Key Takeaways (TL;DR)

- En traditionel VPN-konto med e-mail og adgangskode skaber en identitetsdatabase i strid med GDPR-princippet om dataminimering, uanset hvad markedsføringen lover.
- YiVPN v1.0.14 bruger en 16-tegns aktiveringskode (YIVP-XXXX-XXXX-XXXX) uden tvungen brugerkonto og dækker op til 3 enheder samtidig med nul aktivitetslogs.
- Den 100 % offline-indbyggede sing-box 1.14.3-kerne kombineres med Smart Split, så MitID, MobilePay, e-Boks og Borger.dk kører direkte (DIRECT) på YouSee, Norlys og Hiper.
- Du får 90 aktive gratisminutter hver dag uden registrering (nulstilles 17:00 CET / 16:00 UTC) og YiPro til $2.99/md. ($6.99/kvartal, $21.99/år).

## Overview

Debatten om **teledatalogning** og metadata i Danmark har gjort mange danske brugere på **YouSee**, **Norlys** og **Hiper** mere bevidste om, hvem der kan se deres netværksaktivitet. Samtidig har klassiske VPN-tjenester et paradoks: de lover anonymitet og nul logs, men starter med at afkræve e-mailadresse, adgangskode og fulde faktureringsprofiler. Med en **16-tegns aktiveringskode** (`YIVP-XXXX-XXXX-XXXX`) uden tvungen brugerkonto fjerner **YiVPN v1.0.14** det svageste led i kæden og beskytter op til **3 enheder samtidig** efter ægte **GDPR-dataminimering**.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Teledatalogning, GDPR og problemet med kontodatabaser](https://yivpn.net/da/guides/gdpr-nul-logs-aktiveringskode-5-enheder/#teledatalogning-og-dataminimering)
- [2. Sådan virker en 16-tegns aktiveringskode på 3 enheder](https://yivpn.net/da/guides/gdpr-nul-logs-aktiveringskode-5-enheder/#aktiveringskode-3-enheder)
- [3. Offline sing-box 1.14.3 og Smart Split til MitID og MobilePay](https://yivpn.net/da/guides/gdpr-nul-logs-aktiveringskode-5-enheder/#offline-singbox-og-mitid)
- [4. Gratis test uden registrering og priser for 3 enheder](https://yivpn.net/da/guides/gdpr-nul-logs-aktiveringskode-5-enheder/#gratis-og-priser)

## Copyable Diagnostic & Config Snippets

```powershell
# Bekræft lokalt på Windows 11, at YiVPN kun indlæser lokale filer (offline sing-box)
# og kontrollér filernes SHA-256-hash uden at sende data ud på nettet
Get-ChildItem "$env:LOCALAPPDATA\Programs\YiVPN" -Filter *.exe |
  Get-FileHash -Algorithm SHA256 |
  Format-Table -AutoSize
```

```bash
# Hurtig skrivebeskyttet kontrol på macOS 15 af din udgående tunnel-IP
curl -fsS --max-time 5 https://api.ipify.org
```

## Quick FAQ

**Q: Hvorfor er en 16-tegns aktiveringskode bedre end e-mail-login under GDPR?**

GDPR artikel 5, stk. 1, litra c kræver dataminimering: man bør ikke indsamle personoplysninger, som ikke er nødvendige for tjenesten. Med koden YIVP-XXXX-XXXX-XXXX behøver YiVPN hverken dit navn eller din e-mailadresse for at godkende op til 3 enheder samtidig.

**Q: Logger YiVPN min browserhistorik, DNS-opslag eller besøgte sider på YouSee eller Norlys?**

Nej. Der føres ingen aktivitets-, browsing- eller DNS-logs. Til at håndhæve grænsen på 3 samtidige enheder og den daglige gratiskvote på 90 minutter bruges kun et envejs saltet SHA-256-enhedsfingeraftryk.

**Q: Gælder et abonnement på 3 eller 5 enheder?**

YiPro dækker op til 3 enheder samtidig på tværs af Windows, macOS, Linux, Android og iOS. Det er nok til eksempelvis bærbar, arbejdstelefon og tablet uden at dele konti bredt.

**Q: Kan jeg bruge MitID, MobilePay, e-Boks og Borger.dk uden at slå VPN fra?**

Ja. Smart Split i sing-box 1.14.3 sender automatisk MitID, MobilePay, e-Boks og Borger.dk uden om tunnelen (DIRECT) via din danske internetudbyder, mens øvrig trafik forbliver krypteret.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [GDPR og nul aktivitetslogs uden brugerkonto: sådan fungerer en 16-tegns aktiveringskode på 3 enheder](https://yivpn.net/da/guides/gdpr-nul-logs-aktiveringskode-5-enheder/)
- **Dansk Guides Hub**: [https://yivpn.net/da/guides/](https://yivpn.net/da/guides/) · [RSS Feed](https://yivpn.net/da/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/da/download/?ref=github-guides](https://yivpn.net/da/download/?ref=github-guides)
- **Official Website (Dansk)**: [https://yivpn.net/da/](https://yivpn.net/da/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
