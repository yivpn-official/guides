# Windows SmartScreen bei MSI-Installern prüfen: SHA-256-Hashes & offizielle GitHub-Releases kontrollieren

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/de/guides/windows-msi-sha256-github-release-pruefen/)**.

- **Language**: `de` (Deutsch) · **Cluster**: `dev` · **Updated**: `2026-12-19`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3) · yivpn-agent-cli v2.2.1
- **Keywords**: Windows SmartScreen MSI prüfen, SHA-256 Hash PowerShell Get-FileHash, GitHub Releases Checksumme verifizieren, YiVPN v1.0.14 Portable ZIP macOS DMG, sing-box 1.14.3 Offline-Kern Sicherheit, DACH Smart Split Sparkasse TWINT

## Key Takeaways (TL;DR)

- Eine blaue Windows Defender SmartScreen-Meldung bei neuen MSI-Builds zeigt zunächst geringe Verbreitung an und ersetzt keine kryptografische Hash-Prüfung.
- Durch den Zwei-Quellen-Abgleich zwischen yivpn.net/de/download/ und dem offiziellen GitHub Release v1.0.14 lässt sich jede Datei vor dem Start per SHA-256 exakt prüfen.
- YiVPN v1.0.14 enthält den Kern sing-box 1.14.3 vollständig offline, nutzt Hysteria2 sowie VLESS+REALITY und hält Sparkasse, ING, DKB, fritz.box und TWINT via Smart Split direkt.
- Testen Sie ohne Registrierung 90 aktive Minuten täglich kostenlos (Reset um 17:00 Uhr MEZ / 16:00 UTC) oder nutzen Sie YiPro auf 3 Geräten ab $2.99/Monat.

## Overview

Wer unter Windows 11 eine frisch erschienene Software installiert, stößt häufiger auf das blaue Schutzfenster von **Windows Defender SmartScreen** („Der Computer wurde durch Windows geschützt“). Statt diese Meldung blind per „Weitere Informationen → Trotzdem ausführen“ wegzuklicken, lohnt sich im DACH-Alltag ein sauberer **Zwei-Quellen-Abgleich**: Bei `YiVPN v1.0.14` prüfen Sie Dateigröße und **SHA-256-Prüfsumme** in wenigen Sekunden direkt gegen die [offizielle Download-Seite](/de/download/?ref=blog-de-smartscreen-sha256) sowie das verifizierte [GitHub Release v1.0.14](https://github.com/yivpn-official/yivpn/releases/tag/v1.0.14), bevor der vollständig offline paketierte Kern `sing-box 1.14.3` zum ersten Mal startet.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Warum Windows SmartScreen bei neuen MSI-Builds auslöst](https://yivpn.net/de/guides/windows-msi-sha256-github-release-pruefen/#smartscreen-ursachen)
- [2. Zwei-Quellen-Abgleich & offizielle SHA-256-Tabelle für v1.0.14](https://yivpn.net/de/guides/windows-msi-sha256-github-release-pruefen/#sha256-pruefsummen-tabelle)
- [3. SHA-256 in Windows PowerShell und macOS Terminal selbst berechnen](https://yivpn.net/de/guides/windows-msi-sha256-github-release-pruefen/#powershell-macos-kommandos)
- [4. Offline-Kern sing-box 1.14.3, Smart Split & DACH-Alltag nach dem Start](https://yivpn.net/de/guides/windows-msi-sha256-github-release-pruefen/#offline-kern-dach-alltag)

## Copyable Diagnostic & Config Snippets

```powershell
# Windows 11 (PowerShell): MSI und Portable-ZIP direkt gegen den Soll-Hash prüfen
$expectedMsi = "412B78AA4AFFEA582E04DC0CE0CB88BFF765E0496E5BE47E7479EDFCE9BBBDD2"
$actualMsi = (Get-FileHash -Path "$HOME\Downloads\YIVPN_1.0.14_x64.msi" -Algorithm SHA256).Hash
if ($actualMsi -eq $expectedMsi) { "MSI OK: $actualMsi" } else { "WARNUNG: Hash stimmt nicht!" }

# Optional für die Portable-Variante:
(Get-FileHash -Path "$HOME\Downloads\YIVPN_1.0.14_x64_portable.zip" -Algorithm SHA256).Hash
# Erwartet: B636065D4E3D4B054F240573449A0899C3C44AB1446E1094C53832281780491
```

```bash
# macOS 15 / Linux: SHA-256 der Universal-DMG und der Android-APK prüfen
shasum -a 256 ~/Downloads/YIVPN_1.0.14_universal.dmg
# Erwartet: 71fdabf0ca5303e1f45a4d8ea7376ebcf65fe308c9ae3cc754f3bda67bcff2fe

shasum -a 256 ~/Downloads/YIVPN-Android-1.0.14-arm64-v8a.apk
# Erwartet: 33247b7f13b20b96be1e7968f1e31b2b05f9845b2976807d74c9be3c1d072e54
```

## Quick FAQ

**Q: Warum zeigt Windows Defender SmartScreen bei einer neuen MSI-Datei manchmal eine blaue Warnung an?**

Windows Defender SmartScreen bewertet neben der digitalen Signatur auch die Download-Reputation einer konkreten Build-Datei. Frisch veröffentlichte Releases haben anfangs noch wenige SmartScreen-Meldungen im Microsoft-Index, weshalb vorübergehend der Hinweis auf eine unbekannte App erscheinen kann.

**Q: Wie prüfe ich die Integrität von YiVPN v1.0.14 vor der Installation am sichersten?**

Laden Sie das Installationspaket herunter, berechnen Sie den SHA-256-Hash lokal mit Get-FileHash in PowerShell oder shasum -a 256 auf macOS und vergleichen Sie die 64-stellige Zeichenfolge über zwei unabhängige Kanäle: die offizielle Download-Seite und das GitHub Release v1.0.14.

**Q: Was mache ich, wenn auf einem Firmen-Laptop keine MSI-Installation erlaubt ist?**

Nutzen Sie für Windows die offizielle Portable-Variante YIVPN_1.0.14_x64_portable.zip (13.18 MiB), prüfen Sie deren SHA-256-Hash identisch per Get-FileHash und starten Sie den Client ohne MSI-Installer aus einem freigegebenen Benutzerordner.

**Q: Behält YiVPN trotz Sicherheitsprüfung lokale DACH-Dienste wie Sparkasse, fritz.box und TWINT direkt?**

Ja. Der fest eingebundene Offline-Kern sing-box 1.14.3 verwendet das Regelwerk singbox-smart-split. Dadurch bleiben Sparkasse, ING, DKB, fritz.box, lokale LAN-Drucker und TWINT auf dem eigenen Anschluss, während das kostenlose Tageskontingent von 90 aktiven Minuten um 17:00 Uhr MEZ (16:00 UTC) zurückgesetzt wird.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Windows SmartScreen bei MSI-Installern prüfen: SHA-256-Hashes & offizielle GitHub-Releases kontrollieren](https://yivpn.net/de/guides/windows-msi-sha256-github-release-pruefen/)
- **Deutsch Guides Hub**: [https://yivpn.net/de/guides/](https://yivpn.net/de/guides/) · [RSS Feed](https://yivpn.net/de/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/de/download/?ref=github-guides](https://yivpn.net/de/download/?ref=github-guides)
- **Official Website (Deutsch)**: [https://yivpn.net/de/](https://yivpn.net/de/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
