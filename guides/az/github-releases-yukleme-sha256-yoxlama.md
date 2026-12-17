# Rəsmi GitHub Releases üzərindən təhlükəsiz yükləmə və SHA-256 bütövlük yoxlaması (Windows, Mac, Android)

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/az/guides/github-releases-yukleme-sha256-yoxlama/)**.

- **Language**: `az` (Azərbaycan) · **Cluster**: `dev` · **Updated**: `2026-12-17`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3) · yivpn-agent-cli v2.2.1
- **Keywords**: YiVPN GitHub Releases yüklə, SHA-256 yoxlama Windows Mac Android, sing-box 1.14.3 oflayn nüvə, Windows SmartScreen təhlükəsizlik, Aztelekom CityNet Azercell VPN, Smart Split ABB Birbank myGov

## Key Takeaways (TL;DR)

- YiVPN v1.0.14 iki rəsmi mənbədən — yivpn.net/az/download/ və GitHub Releases (yivpn-official/yivpn) üzərindən paylanır və 100% oflayn sing-box 1.14.3 nüvəsi ilə gəlir.
- Quraşdırmadan əvvəl Get-FileHash (Windows), shasum -a 256 (macOS) və ya sha256sum (Linux/Android Termux) əmri ilə faylın SHA-256 heşini yoxlamaq dəyişdirilmiş paket riskini sıfıra endirir.
- Windows SmartScreen xəbərdarlığını yalnız rəsmi mənbədən yüklənmiş və SHA-256 cəmi dəqiq uyğun gələn .msi faylında «Ətraflı» -> «Yenə də icra et» seçimi ilə keçin.
- Daxili Smart Split ABB Mobile, Birbank, m10 və myGov-u birbaşa saxlayır; gündəlik 90 aktiv pulsuz dəqiqə 20:00 AZT-də yenilənir, YiPro isə $2.99/ay-dan 3 eyni vaxtda cihaz dəstəkləyir.

## Overview

Azərbaycanda **Aztelekom**, **CityNet**, **Azercell**, **Bakcell** və ya **Nar** şəbəkələrindən istifadə edərkən proqram təminatını üçüncü tərəf Telegram kanallarından və ya naməlum saytlardan yükləmək cihaz təhlükəsizliyi üçün ciddi risk yaradır. **YiVPN v1.0.14** iki rəsmi paylanma kanalından — [yivpn.net/az/download/](/az/download/?ref=blog-az-sha256-github) və [`github.com/yivpn-official/yivpn/releases/tag/v1.0.14`](https://github.com/yivpn-official/yivpn/releases/tag/v1.0.14) səhifəsindən — təqdim olunur və **100% oflayn `sing-box 1.14.3`** nüvəsi ilə birlikdə gəlir. Aşağıda bütün platformalar üçün fayl bütövlüyünü **SHA-256** ilə yoxlamaq qaydası verilib.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. İki rəsmi yükləmə kanalı və 100% oflayn sing-box 1.14.3](https://yivpn.net/az/guides/github-releases-yukleme-sha256-yoxlama/#dual-channel-offline-core)
- [2. YiVPN v1.0.14 üçün rəsmi SHA-256 yoxlama cədvəli](https://yivpn.net/az/guides/github-releases-yukleme-sha256-yoxlama/#sha256-reference-table)
- [3. Windows, macOS və Android/Linux-da SHA-256 yoxlama əmrləri](https://yivpn.net/az/guides/github-releases-yukleme-sha256-yoxlama/#os-verification-commands)
- [4. Windows SmartScreen izahı, Smart Split və pulsuz kvota](https://yivpn.net/az/guides/github-releases-yukleme-sha256-yoxlama/#smartscreen-and-smart-split)

## Copyable Diagnostic & Config Snippets

```powershell
# Windows (PowerShell): Downloads qovluğunda .msi və ya .zip faylını yoxlayın
cd $HOME\Downloads
Get-FileHash .\YIVPN_1.0.14_x64.msi -Algorithm SHA256
Get-FileHash .\YIVPN_1.0.14_x64_portable.zip -Algorithm SHA256
```

```bash
# macOS (Terminal)
shasum -a 256 ~/Downloads/YIVPN_1.0.14_universal.dmg

# Linux / Android (Termux və ya ADB shell)
sha256sum ~/Downloads/YIVPN-Android-1.0.14-arm64-v8a.apk
```

## Quick FAQ

**Q: Niyə YiVPN v1.0.14-də sing-box 1.14.3 nüvəsinin tam oflayn daxil edilməsi vacibdir?**

Bir çox proksi tətbiqləri quraşdırıldıqdan sonra nüvə fayllarını və ya marşrut bazalarını xarici serverdən yükləməyə çalışır. Aztelekom, CityNet və ya mobil şəbəkədə xarici kanal ləngidikdə ilk işəsalma yarımçıq qalır. YiVPN v1.0.14-də sing-box 1.14.3 və Smart Split qaydaları paketə əvvəlcədən yerləşdirilib.

**Q: Windows SmartScreen pəncərəsi çıxanda faylı işə salmaq təhlükəsizdirmi?**

Bəli, lakin yalnız iki şərt ödənildikdə: faylı rəsmi yivpn.net/az/download/ səhifəsindən və ya github.com/yivpn-official/yivpn/releases/tag/v1.0.14 ünvanından endirmisinizsə və PowerShell Get-FileHash nəticəsi rəsmi SHA-256 cədvəli ilə simvolba-simvol eynidirsə. İstəsəniz quraşdırmasız portable .zip versiyasını da seçə bilərsiniz.

**Q: Smart Split açıqkən ABB Mobile, Birbank, m10 və myGov işləməyə davam edəcəkmi?**

Bəli. YiVPN v1.0.14-dəki açıq mənbəli singbox-smart-split profili ABB Mobile, Birbank, m10, myGov, .az domenləri və lokal LAN ünvanlarını birbaşa Aztelekom, CityNet, Azercell, Bakcell və Nar IP-sində saxlayır.

**Q: Pulsuz limit nə vaxt yenilənir və YiPro planında neçə cihaz işləyir?**

Qeydiyyatsız və kartsız gündəlik 90 aktiv pulsuz dəqiqə qoşulma dayandırıldıqda saxlanılır və hər gün saat 20:00 AZT-də (16:00 UTC) yenilənir. YiPro planı $2.99/ay ($6.99/rüb, $21.99/il) qiymətinə 3 eyni vaxtda cihazı dəstəkləyir.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Rəsmi GitHub Releases üzərindən təhlükəsiz yükləmə və SHA-256 bütövlük yoxlaması (Windows, Mac, Android)](https://yivpn.net/az/guides/github-releases-yukleme-sha256-yoxlama/)
- **Azərbaycan Guides Hub**: [https://yivpn.net/az/guides/](https://yivpn.net/az/guides/) · [RSS Feed](https://yivpn.net/az/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/az/download/?ref=github-guides](https://yivpn.net/az/download/?ref=github-guides)
- **Official Website (Azərbaycan)**: [https://yivpn.net/az/](https://yivpn.net/az/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
