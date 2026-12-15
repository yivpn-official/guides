# 16 Haneli Aktivasyon Kodu ile Kayıtsız VPN Kullanımı: 3 Cihaz, Smart Split ve Güvenlik

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/tr/guides/aktivasyon-kodu-ile-kayitsiz-vpn-kullanimi/)**.

- **Language**: `tr` (Türkçe) · **Cluster**: `crossborder` · **Updated**: `2026-12-15`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: kayıtsız VPN, aktivasyon kodu ile VPN, e-postasız VPN, YiVPN 3 cihaz, e-Devlet Smart Split, sing-box 1.14.3

## Key Takeaways (TL;DR)

- YiVPN, e-posta, telefon numarası veya şifre istemez; ücretsiz kullanım anında başlar, YiPro ise 16 haneli aktivasyon kodu (YIVP-XXXX-XXXX-XXXX) ile etkinleşir.
- Ücretsiz katmanda günlük 90 aktif dakika sunulur, bağlantı kesildiğinde sayaç durur ve her gün saat 19:00 TRT (16:00 UTC) itibarıyla yenilenir.
- YiPro ($2.99/ay, $6.99/3 ay veya $21.99/yıl) aynı anda 3 cihaz desteği verir; Superonline ve Türk Telekom hatlarında Hysteria2 ile VLESS+REALITY arasında geçiş yapar.
- Dahili Smart Split sayesinde e-Devlet, Garanti BBVA, İşCep, Ziraat Mobil ve Trendyol doğrudan Türkiye IP'si üzerinden kalırken kurulum dosyaları SHA-256 ile doğrulanabilir.

## Overview

Klasik VPN servislerinin aksine e-posta adresi, telefon numarası veya parola oluşturmadan çalışmak üzere tasarlanan **YiVPN v1.0.14**, uygulamayı indirdiğiniz anda kayıt olmadan **günlük 90 aktif dakika** ücretsiz kullanım sunar ve saat **19:00 TRT** (**16:00 UTC**) itibarıyla kotayı yeniler. Kesintisiz kullanım için sunulan **YiPro** planı ise hesap açma zorunluluğu olmadan **16 haneli aktivasyon kodu (`YIVP-XXXX-XXXX-XXXX`)** ile etkinleşir; aylık **$2.99/ay** (**$6.99/3 ay**, **$21.99/yıl**) karşılığında aynı anda **3 cihaz** üzerinde paylaşılabilir ve dahili `sing-box 1.14.3` çekirdeği ile **e-Devlet** ya da bankacılık uygulamalarını bozmaz.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. E-Postasız 16 Haneli Aktivasyon Kodu Nasıl Çalışır?](https://yivpn.net/tr/guides/aktivasyon-kodu-ile-kayitsiz-vpn-kullanimi/#anonymous-activation-code)
- [2. Superonline ve Türk Telekom Hatlarında Çift Protokol Performansı](https://yivpn.net/tr/guides/aktivasyon-kodu-ile-kayitsiz-vpn-kullanimi/#turkish-isp-performance)
- [3. e-Devlet, Bankalar ve Trendyol İçin Smart Split Kuralları](https://yivpn.net/tr/guides/aktivasyon-kodu-ile-kayitsiz-vpn-kullanimi/#smart-split-turkish-apps)
- [4. Resmi GitHub Releases Üzerinden SHA-256 Doğrulama](https://yivpn.net/tr/guides/aktivasyon-kodu-ile-kayitsiz-vpn-kullanimi/#sha256-verification)

## Copyable Diagnostic & Config Snippets

```json
{
  "route": {
    "rules": [
      { "domain_suffix": ["gov.tr", "garantibbva.com.tr", "isbank.com.tr", "ziraatbank.com.tr", "trendyol.com"], "outbound": "direct" }
    ]
  }
}
```

```powershell
# Windows PowerShell üzerinde indirilen yükleyicinin SHA-256 doğrulaması
Get-FileHash .\YIVPN_1.0.14_x64.msi -Algorithm SHA256
```

## Quick FAQ

**Q: Aktivasyon kodunu kaybedersem veya cihaz değiştirirsem ne olur?**

E-posta ve kullanıcı hesabı tutulmadığı için 16 haneli YIVP-XXXX-XXXX-XXXX kodunuz anahtarınız sayılır. Kodu güvenli bir parola yöneticisine kaydettiğinizde mevcut bir cihazdan çıkış yapıp aynı anda en fazla 3 cihaz sınırını aşmadan yeni cihazınıza taşıyabilirsiniz.

**Q: Günlük 90 dakika ücretsiz süre nasıl işler ve ne zaman sıfırlanır?**

Kayıt veya kredi kartı olmadan uygulamayı açıp bağlanabilirsiniz. Sayaç yalnızca tünel aktifken azalır, bağlantıyı kestiğinizde duraklatılır ve her gün Türkiye saatiyle 19:00 TRT (16:00 UTC) saatinde yeniden 90 dakikaya tamamlanır.

**Q: YiPro planı aynı anda kaç cihazda kullanılabilir?**

YiPro, aynı anda 3 cihaz (örneğin bir Windows/macOS bilgisayar, bir Android telefon ve bir tablet) üzerinde eşzamanlı oturumu destekler. Fiyatlandırma $2.99/ay, $6.99/3 ay veya $21.99/yıl şeklindedir.

**Q: VPN açıkken e-Devlet veya banka uygulamaları oturumu kapatır mı?**

YiVPN v1.0.14 içindeki sing-box 1.14.3 tabanlı Smart Split açıkken e-Devlet, Garanti BBVA, İşCep, Ziraat Mobil ve Trendyol trafiği doğrudan yerel bağlantınızdan geçer; böylece ek SMS/doğrulama uyarıları yaşamazsınız.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [16 Haneli Aktivasyon Kodu ile Kayıtsız VPN Kullanımı: 3 Cihaz, Smart Split ve Güvenlik](https://yivpn.net/tr/guides/aktivasyon-kodu-ile-kayitsiz-vpn-kullanimi/)
- **Türkçe Guides Hub**: [https://yivpn.net/tr/guides/](https://yivpn.net/tr/guides/) · [RSS Feed](https://yivpn.net/tr/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/tr/download/?ref=github-guides](https://yivpn.net/tr/download/?ref=github-guides)
- **Official Website (Türkçe)**: [https://yivpn.net/tr/](https://yivpn.net/tr/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
