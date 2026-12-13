# Kafe, üniversite (eduroam), havalimanı ve otel Wi-Fi ağlarında veri güvenliği: KVKK ve şifreleme rehberi

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/tr/guides/halka-acik-wifi-guvenligi-rehberi/)**.

- **Language**: `tr` (Türkçe) · **Cluster**: `crossborder` · **Updated**: `2026-12-13`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: halka açık Wi-Fi güvenliği KVKK, eduroam VPN bağlantı sırası, İstanbul Havalimanı İGA Sabiha Gökçen Wi-Fi, captive portal Global TUN VPN, Superonline Türk Telekom Vodafone TR Hysteria2, e-Devlet Garanti İşCep Smart Split

## Key Takeaways (TL;DR)

- İstanbul Havalimanı (İGA), Sabiha Gökçen, kafe ve otel Wi-Fi ağlarında SMS veya tarayıcı captive portal doğrulaması tamamlanmadan VPN açmak bağlantıyı kilitler; her zaman önce portal girişini bitirin.
- Tarayıcı eklentileri yalnızca HTTP/HTTPS sekmesini korurken, YiVPN v1.0.14 Katman-3 Global TUN (Wintun / utun / VpnService) ile eduroam ve halka açık ağlardaki tüm sistem trafiğini %100 çevrimdışı sing-box 1.14.3 çekirdeğiyle şifreler.
- KVKK veri minimizasyonu ilkesiyle uyumlu olarak YiVPN e-posta veya telefon istemez; günlük 90 aktif dakika ücretsiz (19:00 TRT / 16:00 UTC sıfırlanır) ve YiPro $2.99/ay planıyla 3 cihazda 16 haneli anonim kodla çalışır.
- Smart Split sayesinde e-Devlet, Garanti BBVA, İşCep, Ziraat Mobil ve Trendyol doğrudan Türkiye IP'nizle açılırken diğer uygulamalar Hysteria2 veya VLESS+REALITY üzerinden korunur.

## Overview

**İstanbul Havalimanı (İGA)**, **Sabiha Gökçen**, üniversite kampüslerindeki **`eduroam`**, zincir kafeler ve otel Wi-Fi ağları seyahat ederken pratik internet erişimi sunsa da paylaşılan kablosuz ortamlarda oturum çerezlerinin, DNS sorgularının ve şifrelenmemiş arka plan trafiğinin izlenmesi riskini taşır. Hem KVKK çerçevesinde kişisel veri maruziyetini en aza indirmek hem de **e-Devlet** veya mobil bankacılık uygulamalarını bozmadan çalışmak için doğru bağlantı sırasını ve Katman-3 şifrelemeyi uygulamak gerekir.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Halka Açık Wi-Fi Ağlarında Tarayıcı Eklentisi vs Katman-3 Global TUN](https://yivpn.net/tr/guides/halka-acik-wifi-guvenligi-rehberi/#browser-proxy-vs-global-tun)
- [2. Eduroam, Kafeler ve İSS Ağlarında Protokol Seçimi](https://yivpn.net/tr/guides/halka-acik-wifi-guvenligi-rehberi/#eduroam-and-isp-protocols)
- [3. KVKK Veri Minimizasyonu, E-Postasız Kod ve Smart Split](https://yivpn.net/tr/guides/halka-acik-wifi-guvenligi-rehberi/#kvkk-and-smart-split)
- [4. Çift Kanallı İndirme ve SHA-256 Bütünlük Doğrulaması](https://yivpn.net/tr/guides/halka-acik-wifi-guvenligi-rehberi/#dual-channel-sha256-verify)

## Copyable Diagnostic & Config Snippets

```powershell
# İndirilen YiVPN Windows yükleyicisinin SHA-256 özetini doğrula
Get-FileHash "$env:USERPROFILE\Downloads\YIVPN_1.0.14_x64.msi" -Algorithm SHA256
```

## Quick FAQ

**Q: İstanbul Havalimanı veya otel Wi-Fi ağında SMS doğrulama ekranı neden VPN açıkken açılmıyor?**

Captive portal giriş sayfaları yerel ağ geçidine (RFC1918 veya yerel DNS yönlendirmesi) dayanır. VPN tüneli aktifken DNS ve HTTP istekleri dış sunucuya gittiği için SMS onay ekranı yüklenmez. Önce Wi-Fi oturumunu açın, ardından YiVPN'i bağlayın.

**Q: Üniversite eduroam ağında veya otel Wi-Fi'ında UDP engeli varsa hangi protokol seçilmeli?**

Eduroam ve birçok otel güvenlik duvarı UDP trafiğini kısıtlayabilir. YiVPN içindeki VLESS+REALITY protokolü standart TCP/443 (TLS 1.3) üzerinden çalıştığı için kısıtlı ağlarda dahi kesintisiz bağlanır; UDP açıkken Hysteria2 en düşük gecikmeyi sunar.

**Q: Tarayıcı VPN eklentisi yerine neden Katman-3 Global TUN kullanmalıyım?**

Tarayıcı eklentileri masaüstü e-posta istemcilerini, SSH/Git terminallerini ve mobil uygulamaları şifrelemez. Katman-3 Global TUN işletim sisteminin tüm ağ çıkışlarını kapsar ve Smart Split ile e-Devlet, Garanti BBVA, İşCep, Ziraat ve Trendyol'u yerel hatta bırakır.

**Q: YiVPN kurulum dosyasının güvenliğini nasıl doğrulayabilirim ve KVKK açısından hangi veriler toplanır?**

YiVPN v1.0.14 e-posta, ad-soyad veya telefon numarası toplamadan anonim YIVP-XXXX-XXXX-XXXX koduyla çalışır. Kurulum dosyalarını resmi indirme sayfası yanında GitHub Releases üzerinden SHA-256 özetiyle doğrulayabilirsiniz.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Kafe, üniversite (eduroam), havalimanı ve otel Wi-Fi ağlarında veri güvenliği: KVKK ve şifreleme rehberi](https://yivpn.net/tr/guides/halka-acik-wifi-guvenligi-rehberi/)
- **Türkçe Guides Hub**: [https://yivpn.net/tr/guides/](https://yivpn.net/tr/guides/) · [RSS Feed](https://yivpn.net/tr/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/tr/download/?ref=github-guides](https://yivpn.net/tr/download/?ref=github-guides)
- **Official Website (Türkçe)**: [https://yivpn.net/tr/](https://yivpn.net/tr/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
