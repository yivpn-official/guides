# Kostenloses VPN für Windows & macOS ohne Anmeldung: 90 Minuten täglich im Praxistest (2026)

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/de/guides/free-pc-vpn-no-signup/)**.

- **Language**: `de` (Deutsch) · **Cluster**: `comparison` · **Updated**: `2026-12-01`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: kostenloses VPN Windows ohne Anmeldung, VPN Mac ohne Kreditkarte, VPN ohne Registrierung kostenlos, YiVPN 90 Minuten täglich, Smart Split Sparkasse ING DKB fritz.box, sing-box 1.14.3 SHA-256 Prüfung

## Key Takeaways (TL;DR)

- Viele angeblich kostenlose VPN-Testphasen verlangen vorab Kreditkartendaten mit stillschweigender Verlängerung oder monetarisieren bei Gratis-Browser-Erweiterungen die eigene Bandbreite.
- YiVPN v1.0.14 bietet täglich 90 aktive Minuten auf Windows 11, macOS 15 und Android 15 ohne E-Mail und ohne Karte; der Timer pausiert beim Trennen und wird um 17:00 Uhr MEZ (CET) / 16:00 UTC zurückgesetzt.
- Smart Split (singbox-smart-split) hält Sparkasse, ING, DKB, fritz.box und lokale .de/.ch-Dienste auf Telekom, Vodafone und Swisscom direkt, während internationaler Traffic verschlüsselt wird.
- Der Client enthält den Offline-Core sing-box 1.14.3 mit prüfbarem SHA-256-Hash; das optionale YiPro-Upgrade ($2.99/Monat für 3 Geräte) nutzt einen anonymen 16-stelligen Aktivierungscode.

## Overview

Wer auf Windows 11, macOS 15 oder Android 15 ein kostenloses VPN ohne E-Mail-Zwang und ohne hinterlegte Kreditkarte sucht, landet in der Praxis meist bei zwei unsauberen Modellen: zeitlich befristeten „Gratis-Testwochen“ mit automatischer Abofalle oder kostenlosen Browser-Erweiterungen, die Systemverkehr ungeschützt lassen und Bandbreite zu Geld machen. `YiVPN v1.0.14` setzt stattdessen auf ein nachprüfbares Tagesmodell: **90 aktive Minuten pro Tag** ohne Registrierung (automatische Pause beim Trennen, Reset täglich um **17:00 Uhr MEZ (CET)** bzw. `16:00 UTC`), einen vollständig offline gebündelten `sing-box 1.14.3`-Kern mit öffentlichem SHA-256-Prüfwert sowie `Smart Split` für **Sparkasse**, **ING**, **DKB** und `fritz.box`.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Testabo-Fallen vs. Gratis-Erweiterungen: Wo das Risiko wirklich liegt](https://yivpn.net/de/guides/free-pc-vpn-no-signup/#abo-fallen-und-extensions)
- [2. 90 aktive Minuten täglich ohne Konto: Pause-Mechanik und 17:00 Uhr MEZ Reset](https://yivpn.net/de/guides/free-pc-vpn-no-signup/#tageskontingent-90-minuten)
- [3. Smart Split für Telekom, Vodafone & Swisscom: Sparkasse, ING, DKB und fritz.box bleiben direkt](https://yivpn.net/de/guides/free-pc-vpn-no-signup/#smart-split-dach)
- [4. Offline-Core sing-box 1.14.3 & SHA-256-Prüfung auf Windows 11 und macOS 15](https://yivpn.net/de/guides/free-pc-vpn-no-signup/#sha256-verifikation)
- [5. Wann sich das optionale YiPro-Upgrade für 3 Geräte lohnt](https://yivpn.net/de/guides/free-pc-vpn-no-signup/#yipro-aktivierungscode)

## Copyable Diagnostic & Config Snippets

```powershell
# Windows 11 (PowerShell): SHA-256-Prüfung für Installer oder Portable-ZIP
Get-FileHash .\YIVPN_1.0.14_x64.msi -Algorithm SHA256
# Erwartet: 412B78AA4AFFEA582E04DC0CE0CB88BFF765E0496E5BE47E7479EDFCE9BBBDD2

Get-FileHash .\YIVPN_1.0.14_x64_portable.zip -Algorithm SHA256
# Erwartet: B636065D4E3D4B054F240573449A0899C3C44AB41446E1094C53832281780491

# Prüfen, ob fritz.box lokal bleibt und externe Ziele über den Tunnel laufen
Resolve-DnsName fritz.box -Type A
(Invoke-RestMethod -Uri "https://api.ipify.org?format=json").ip
```

```bash
# macOS 15 (Terminal): SHA-256 der universellen DMG-Datei prüfen
shasum -a 256 ~/Downloads/YIVPN_1.0.14_universal.dmg
# Erwartet: 71fdabf0ca5303e1f45a4d8ea7376ebcf65fe308c9ae3cc754f3bda67bcff2fe

# Aktive Tunnel-Exit-IP über Cloudflare Trace kontrollieren
curl -4 -sS https://cloudflare.com/cdn-cgi/trace | grep -E "^(ip|loc|colo)="
```

## Quick FAQ

**Q: Läuft der 90-Minuten-Timer weiter, wenn ich die Verbindung trenne oder den Laptop zuklappe?**

Nein. Gezählt werden ausschließlich aktive Verbindungsminuten. Sobald Sie im Client auf Trennen klicken oder das Gerät in den Ruhezustand geht, pausiert das Restkontingent automatisch bis zur nächsten Sitzung.

**Q: Wann genau wird das tägliche Gratis-Kontingent im DACH-Raum zurückgesetzt?**

Der tägliche Reset erfolgt fest um 16:00 UTC. Das entspricht exakt 17:00 Uhr MEZ (CET) in Deutschland, Österreich und der Schweiz.

**Q: Warum bleiben Sparkasse, ING, DKB und fritz.box trotz aktiviertem VPN erreichbar?**

YiVPN arbeitet auf Layer 3 (Global TUN) mit dem Regelwerk singbox-smart-split. Private Heimnetze wie 192.168.178.0/24 sowie vertrauenswürdige .de- und .ch-Banking-Ziele werden direkt über Ihren Telekom-, Vodafone- oder Swisscom-Anschluss geroutet.

**Q: Wie aktiviere ich YiPro ohne E-Mail-Adresse, und wie viele Geräte sind abgedeckt?**

YiPro ($2.99/Monat, $6.99/Quartal oder $21.99/Jahr) funktioniert über einen anonymen 16-stelligen Aktivierungscode im Format YIVP-XXXX-XXXX-XXXX ohne Konto oder E-Mail und deckt gleichzeitig bis zu 3 Geräte ab.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Kostenloses VPN für Windows & macOS ohne Anmeldung: 90 Minuten täglich im Praxistest (2026)](https://yivpn.net/de/guides/free-pc-vpn-no-signup/)
- **Deutsch Guides Hub**: [https://yivpn.net/de/guides/](https://yivpn.net/de/guides/) · [RSS Feed](https://yivpn.net/de/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/de/download/?ref=github-guides](https://yivpn.net/de/download/?ref=github-guides)
- **Official Website (Deutsch)**: [https://yivpn.net/de/](https://yivpn.net/de/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
