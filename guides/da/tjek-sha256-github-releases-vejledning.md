# Sådan tjekker du SHA-256-kontrolsummer på Windows og macOS via officielle GitHub Releases

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/da/guides/tjek-sha256-github-releases-vejledning/)**.

- **Language**: `da` (Dansk) · **Cluster**: `dev` · **Updated**: `2026-12-19`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3) · yivpn-agent-cli v2.2.1
- **Keywords**: tjek SHA-256 VPN, GitHub Releases YiVPN, Get-FileHash PowerShell, shasum macOS kontrolsum, Windows SmartScreen VPN, sing-box 1.14.3

## Key Takeaways (TL;DR)

- Hent kun YiVPN v1.0.14 fra den officielle downloadside eller yivpn-official/yivpn på GitHub Releases.
- Bekræft SHA-256 med Get-FileHash i PowerShell på Windows eller shasum -a 256 i macOS Terminal, før du starter installationsfilen.
- Klik først videre forbi Windows SmartScreen (Flere oplysninger -> Kør alligevel), når kontrolsummen matcher tabellen 100 % — eller vælg portable.zip.
- YiVPN v1.0.14 indeholder sing-box 1.14.3 helt offline, holder MitID, MobilePay, e-Boks og Borger.dk direkte med Smart Split og giver 90 gratis minutter dagligt (nulstilles 17:00 CET) eller YiPro til op til 3 enheder ($2.99/md.).

## Overview

Den sikreste måde at bekræfte, at en VPN-installationsfil er ægte og uændret, er at tjekke dens **SHA-256**-kontrolsum mod officielle GitHub Releases, før du åbner den. **YiVPN v1.0.14** udgives gennem to parallelle kanaler med identiske kontrolsummer, en 100 % offline-indbygget `sing-box 1.14.3`-kerne og **Smart Split** til danske tjenester.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. To verificerbare downloadkanaler til YiVPN v1.0.14](https://yivpn.net/da/guides/tjek-sha256-github-releases-vejledning/#to-verificerbare-kanaler)
- [2. Officielle SHA-256-kontrolsummer for YiVPN v1.0.14](https://yivpn.net/da/guides/tjek-sha256-github-releases-vejledning/#officielle-sha256-kontrolsummer)
- [3. Tjek Windows-installationsfilen med PowerShell og forstå SmartScreen](https://yivpn.net/da/guides/tjek-sha256-github-releases-vejledning/#windows-powershell-smartscreen)
- [4. Tjek macOS universal.dmg og Android APK via Terminal](https://yivpn.net/da/guides/tjek-sha256-github-releases-vejledning/#macos-android-kontrol)
- [5. Første opstart: Smart Split, gratis kvote og op til 3 enheder](https://yivpn.net/da/guides/tjek-sha256-github-releases-vejledning/#foerste-opstart-danmark)

## Copyable Diagnostic & Config Snippets

```powershell
# Beregn og sammenlign SHA-256 for MSI-filen i Overførsler
$expected = "412b78aa4affea582e04dc0ce0cb88bff765e0496e5be47e7479edfce9bbbdd2"
$actual = (Get-FileHash "$HOME\Downloads\YIVPN_1.0.14_x64.msi" -Algorithm SHA256).Hash.ToLower()

if ($actual -eq $expected) {
    Write-Host "OK: Kontrolsummen matcher ($actual)" -ForegroundColor Green
} else {
    Write-Error "FEJL: Filen matcher ikke! Forventet $expected, fik $actual"
}
```

```bash
# macOS: kontroller YIVPN_1.0.14_universal.dmg
shasum -a 256 ~/Downloads/YIVPN_1.0.14_universal.dmg
# Forventet output:
# 71fdabf0ca5303e1f45a4d8ea7376ebcf65fe308c9ae3cc754f3bda67bcff2fe

# Android APK: kontroller inden overførsel til mobil
shasum -a 256 ~/Downloads/YIVPN-Android-1.0.14-arm64-v8a.apk
# Forventet output:
# 33247b7f13b20b96be1e7968f1e31b2b05f9845b2976807d74c9be3c1d072e54
```

## Quick FAQ

**Q: Hvorfor skal jeg tjekke SHA-256, før jeg installerer en VPN-klient?**

En SHA-256-kontrolsum er et kryptografisk fingeraftryk af hele filen. Hvis blot én byte er ændret under download eller stammer fra en uofficiel side, stemmer kontrolsummen ikke længere overens med den officielle værdi på GitHub Releases.

**Q: Hvad gør jeg, hvis Windows SmartScreen advarer mod YIVPN_1.0.14_x64.msi?**

Helt nye udgivelser kan udløse SmartScreen, før Microsofts omdømmefilter har opbygget historik. Kontroller altid SHA-256 med Get-FileHash først; kun hvis værdien matcher nøjagtigt, vælger du Flere oplysninger og Kør alligevel, eller benytter YIVPN_1.0.14_x64_portable.zip.

**Q: Downloader YiVPN ekstra kerner eller binære filer efter installationen?**

Nej. YiVPN v1.0.14 pakker hele sing-box 1.14.3-kernen 100 procent offline i installationsfilen, så klienten ikke henter uverificerede tredjepartsbinærer ved første opstart.

**Q: Virker MitID, MobilePay, e-Boks og Borger.dk efter installation af den verificerede klient?**

Ja. Med Smart Split aktiveret dirigeres MitID, MobilePay, e-Boks og Borger.dk direkte gennem din danske udbyder (YouSee, Norlys, Hiper eller Telenor), mens øvrig trafik krypteres. YiPro dækker op til 3 samtidige enheder fra $2.99/md. ($6.99/kvartal, $21.99/år), og alle får 90 aktive gratisminutter dagligt med nulstilling kl. 17:00 CET.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Sådan tjekker du SHA-256-kontrolsummer på Windows og macOS via officielle GitHub Releases](https://yivpn.net/da/guides/tjek-sha256-github-releases-vejledning/)
- **Dansk Guides Hub**: [https://yivpn.net/da/guides/](https://yivpn.net/da/guides/) · [RSS Feed](https://yivpn.net/da/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/da/download/?ref=github-guides](https://yivpn.net/da/download/?ref=github-guides)
- **Official Website (Dansk)**: [https://yivpn.net/da/](https://yivpn.net/da/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
