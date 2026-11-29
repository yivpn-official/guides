# VPN açıkken e-Devlet, mobil bankacılık (Garanti, İşCep, Ziraat) ve Trendyol’a doğrudan bağlanma: Smart Split

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/tr/guides/edevlet-bankacilik-smart-split-ayarlari/)**.

- **Language**: `tr` (Türkçe) · **Cluster**: `crossborder` · **Updated**: `2026-11-29`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: e-Devlet VPN Smart Split, Garanti BBVA İşCep Ziraat Mobil VPN, Trendyol doğrudan bağlantı VPN, Turkcell Superonline Türk Telekom Smart Split, Discord GitHub VLESS REALITY Hysteria2, YiVPN v1.0.14 sing-box

## Key Takeaways (TL;DR)

- Tüm trafiği tünele alan klasik VPN'ler e-Devlet (turkiye.gov.tr), Garanti BBVA, İşCep, Ziraat Mobil ve Trendyol oturumlarında yurtdışı IP nedeniyle güvenlik bekletmesi ve tekrarlayan SMS OTP döngüsü tetikler.
- YiVPN v1.0.14, Katman-3 Global TUN (Wintun / utun / VpnService) ile açık kaynaklı singbox-smart-split kurallarını %100 çevrimdışı sing-box 1.14.3 çekirdeği içinde birleştirerek .tr servislerini doğrudan yerel İSS hattından geçirir.
- Turkcell Superonline, Türk Telekom ve Vodafone TR hatlarında Discord, GitHub ve yapay zeka araçları VLESS+REALITY (TCP/443) veya Hysteria2 (ISRG Root X2 kısa zincir + disablePathMTUDiscovery) üzerinden kesintisiz akar.
- Kayıt veya kredi kartı olmadan günlük 90 aktif dakika ücretsiz denenebilir (19:00 TRT / 16:00 UTC yenilenir); YiPro $2.99/ay ile 3 cihaza kadar eşzamanlı çalışır.

## Overview

**Turkcell Superonline**, **Türk Telekom** veya **Vodafone TR** hatlarında çalışırken uluslararası araçlara kesintisiz erişmek isteyen geliştiriciler ve uzaktan çalışanlar için en büyük günlük zahmet, sürekli VPN açıp kapatmaktır. Tam tünelli (`Full Tunnel`) bir VPN açık kaldığında **e-Devlet (`turkiye.gov.tr`)**, **Garanti BBVA**, **İşCep**, **Ziraat Mobil** ve **Trendyol** gibi yerli servisler yurtdışı kaynaklı oturum algılayıp güvenlik bekletmesine geçer. **YiVPN v1.0.14**, **`Katman-3 Global TUN`** ve **`singbox-smart-split`** mimarisiyle yerli trafiği doğrudan Türkiye IP'nizde tutarken **Discord**, **GitHub** ve **yapay zeka araçlarını** şifreli tünele yönlendirir.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Tam Tünelli VPN'ler e-Devlet ve Türk Bankalarında Neden Oturum Sorunu Çıkarır?](https://yivpn.net/tr/guides/edevlet-bankacilik-smart-split-ayarlari/#neden-tam-tunel-sorun-cikarir)
- [2. Layer-3 Global TUN + singbox-smart-split Mimarisi Nasıl Çalışır?](https://yivpn.net/tr/guides/edevlet-bankacilik-smart-split-ayarlari/#global-tun-ve-smart-split)
- [3. Adım Adım Kurulum ve Terminalden Doğrulama](https://yivpn.net/tr/guides/edevlet-bankacilik-smart-split-ayarlari/#kurulum-ve-dogrulama)
- [4. Ücretsiz Günlük 90 Dakika (19:00 TRT) ve YiPro Çoklu Cihaz Planı](https://yivpn.net/tr/guides/edevlet-bankacilik-smart-split-ayarlari/#ucretsiz-kota-ve-yipro)

## Copyable Diagnostic & Config Snippets

```powershell
# 1. Tünel üzerinden yurtdışı geliştirme uç noktasını kontrol edin
curl.exe -I -s -o $null -w "github_status=%{http_code} ttfb=%{time_starttransfer}s\n" https://api.github.com

# 2. e-Devlet (turkiye.gov.tr) bağlantısının doğrudan Türkiye hattından geçtiğini doğrulayın
curl.exe -I -s -o $null -w "edevlet_status=%{http_code} ttfb=%{time_starttransfer}s\n" https://www.turkiye.gov.tr
```

## Quick FAQ

**Q: VPN açıkken Garanti BBVA, İşCep, Ziraat Mobil veya e-Devlet neden güvenlik uyarısı veriyor?**

Kamu portalları ve Türk bankacılık altyapıları oturum açma sırasında IP coğrafi konumunu, ASN bilgisini ve cihaz tutarlılığını kontrol eder. Yurtdışı sunucu IP'si görüldüğünde ek SMS OTP doğrulaması veya geçici güvenlik kilidi devreye girer.

**Q: Tarayıcı eklentisi yerine Katman-3 Global TUN ve Smart Split kullanmanın farkı nedir?**

Tarayıcı eklentileri yalnızca web sayfalarını yönetir; masaüstü Discord uygulaması, mobil bankacılık uygulamaları veya terminal araçları üzerinde etkili olmaz. Katman-3 Global TUN tüm işletim sistemi trafiğini yakalar ve Smart Split ile yerel .tr uygulamalarını doğrudan Türkiye hattınızda bırakır.

**Q: Turkcell Superonline, Türk Telekom veya Vodafone TR hattında hangi protokol daha kararlıdır?**

Sabit fiber veya LTE hatlarda yüksek hız ve düşük gecikme için Hysteria2 (QUIC, disablePathMTUDiscovery açık) önerilir. Yoğun saatlerde UDP trafik şekillendirmesi yaşanıyorsa VLESS+REALITY (TCP/443) doğrudan standart TLS 1.3 üzerinden istikrarlı bağlantı sağlar.

**Q: Ücretsiz günlük 90 dakika nasıl işliyor ve YiPro planı kaç cihazı destekliyor?**

Her gün kayıt veya kart bilgisi vermeden 90 aktif dakika ücretsiz kullanabilirsiniz; bağlantıyı kestiğinizde sayaç durur ve kota her gün 19:00 TRT (16:00 UTC) saatinde sıfırlanır. YiPro ($2.99/ay, $6.99/3 ay veya $21.99/yıl) aynı anda 3 cihazı kapsar.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [VPN açıkken e-Devlet, mobil bankacılık (Garanti, İşCep, Ziraat) ve Trendyol’a doğrudan bağlanma: Smart Split](https://yivpn.net/tr/guides/edevlet-bankacilik-smart-split-ayarlari/)
- **Türkçe Guides Hub**: [https://yivpn.net/tr/guides/](https://yivpn.net/tr/guides/) · [RSS Feed](https://yivpn.net/tr/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/tr/download/?ref=github-guides](https://yivpn.net/tr/download/?ref=github-guides)
- **Official Website (Türkçe)**: [https://yivpn.net/tr/](https://yivpn.net/tr/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
