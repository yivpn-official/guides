# VPN siteleri açılmadığında güvenli kurulum: Resmi GitHub Releases üzerinden SHA-256 doğrulamalı indirme

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/tr/guides/github-uzerinden-guvenli-vpn-indirme-rehberi/)**.

- **Language**: `tr` (Türkçe) · **Cluster**: `dev` · **Updated**: `2026-12-03`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: GitHub Releases VPN indirme, SHA-256 doğrulama Windows PowerShell, YiVPN v1.0.14 offline kurulum, sing-box 1.14.3 çevrimdışı çekirdek, Windows SmartScreen doğrulama, e-Devlet Smart Split VPN

## Key Takeaways (TL;DR)

- Ana indirme sayfalarına erişimde yavaşlık veya önbellek sorunu yaşandığında, aynı imzalı YiVPN v1.0.14 paketlerini doğrudan resmi GitHub Releases (yivpn-official/yivpn) üzerinden indirebilirsiniz.
- Kurulum öncesi PowerShell Get-FileHash veya macOS/Linux shasum -a 256 komutuyla 64 karakterlik SHA-256 özetini doğrulamak, üçüncü taraf ayna dosyalarına karşı tam bütünlük güvencesi sağlar.
- YiVPN v1.0.14 kurulum dosyaları %100 çevrimdışı gömülü sing-box 1.14.3 çekirdeği ve singbox-smart-split kurallarıyla gelir; ilk açılışta harici çekirdek indirmesi beklemeden e-Devlet, Garanti BBVA, İşCep, Ziraat ve Trendyol'u doğrudan hatta bırakır.
- Kayıt veya e-posta olmadan her gün 90 aktif dakika ücretsiz kullanım sunulur (19:00 TRT / 16:00 UTC yenilenir); YiPro $2.99/ay ile 3 cihaza kadar eşzamanlı destek sağlar.

## Overview

Yeni bir bilgisayara veya telefona kurulum yaparken indirme sayfalarına geçici erişim sorunları yaşandığında, doğrulama yapılmamış üçüncü taraf paylaşım sitelerinden dosya indirmek ciddi güvenlik riskleri taşır. **YiVPN**, tüm istemci sürümlerini çift kanallı olarak hem [resmi indirme sayfasında](/tr/download/?ref=blog-tr-github-sha256) hem de doğrudan resmi [**GitHub Releases (`v1.0.14`)**](https://github.com/yivpn-official/yivpn/releases/tag/v1.0.14) deposunda yayınlar. Her paket **`%100` çevrimdışı gömülü `sing-box 1.14.3` çekirdeği** içerir ve çalıştırılmadan önce **`SHA-256`** özetiyle saniyeler içinde doğrulanabilir.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Resmi YiVPN v1.0.14 Paketleri ve SHA-256 Özet Tablosu](https://yivpn.net/tr/guides/github-uzerinden-guvenli-vpn-indirme-rehberi/#official-packages-sha256)
- [2. PowerShell ve Terminal Üzerinden SHA-256 Doğrulaması](https://yivpn.net/tr/guides/github-uzerinden-guvenli-vpn-indirme-rehberi/#checksum-verification-steps)
- [3. Windows SmartScreen Uyarısını Güvenle Doğrulama Adımları](https://yivpn.net/tr/guides/github-uzerinden-guvenli-vpn-indirme-rehberi/#windows-smartscreen-verification)
- [4. Çevrimdışı sing-box 1.14.3 Çekirdeği, Smart Split ve Günlük Kota](https://yivpn.net/tr/guides/github-uzerinden-guvenli-vpn-indirme-rehberi/#offline-core-and-smart-split)

## Copyable Diagnostic & Config Snippets

```powershell
# Windows PowerShell: İndirilen MSI ve taşınabilir ZIP dosyalarının SHA-256 doğrulaması
Get-FileHash "$HOME\Downloads\YIVPN_1.0.14_x64.msi" -Algorithm SHA256
Get-FileHash "$HOME\Downloads\YIVPN_1.0.14_x64_portable.zip" -Algorithm SHA256
```

```bash
# macOS ve Linux: DMG ve APK dosyalarının SHA-256 doğrulaması
shasum -a 256 ~/Downloads/YIVPN_1.0.14_universal.dmg
shasum -a 256 ~/Downloads/YIVPN-Android-1.0.14-arm64-v8a.apk
```

## Quick FAQ

**Q: GitHub Releases üzerinden indirilen YiVPN kurulum paketi resmi web sitesindeki ile birebir aynı mı?**

Evet. Çift kanallı dağıtım modeli gereği resmi web sitesindeki paketler ile github.com/yivpn-official/yivpn/releases/tag/v1.0.14 altındaki dosyalar aynı derlemeden çıkar ve birebir aynı SHA-256 özetine sahiptir.

**Q: Windows SmartScreen uyarısı çıktığında dosyanın güvenli olduğunu nasıl doğrularım?**

Yeni derlenen imzalı paketlerde Windows SmartScreen geçici itibar uyarısı gösterebilir. Çalıştırmadan önce PowerShell ile Get-FileHash -Algorithm SHA256 çıktısını resmi tabloyla karşılaştırın; özet birebir eşleşiyorsa Ek bilgi > Yine de çalıştır adımını güvenle kullanabilirsiniz.

**Q: Kurulumdan sonra uygulamanın çekirdek veya kural dosyası indirmesi gerekiyor mu?**

Hayır. YiVPN v1.0.14, sing-box 1.14.3 çekirdeğini, Wintun/utun/VpnService bileşenlerini ve temel singbox-smart-split tablolarını %100 çevrimdışı olarak paketin içinde taşır.

**Q: Ücretsiz 90 dakika kotası ve YiPro cihaz limiti nasıl çalışıyor?**

Kurulum sonrası hesap açmadan her gün 90 aktif dakika ücretsiz kullanabilirsiniz; bağlantıyı kestiğinizde sayaç durur ve her gün 19:00 TRT (16:00 UTC) saatinde sıfırlanır. YiPro ($2.99/ay, $6.99/3 ay veya $21.99/yıl) YIVP-XXXX-XXXX-XXXX koduyla aynı anda 3 cihazı destekler.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [VPN siteleri açılmadığında güvenli kurulum: Resmi GitHub Releases üzerinden SHA-256 doğrulamalı indirme](https://yivpn.net/tr/guides/github-uzerinden-guvenli-vpn-indirme-rehberi/)
- **Türkçe Guides Hub**: [https://yivpn.net/tr/guides/](https://yivpn.net/tr/guides/) · [RSS Feed](https://yivpn.net/tr/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/tr/download/?ref=github-guides](https://yivpn.net/tr/download/?ref=github-guides)
- **Official Website (Türkçe)**: [https://yivpn.net/tr/](https://yivpn.net/tr/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
