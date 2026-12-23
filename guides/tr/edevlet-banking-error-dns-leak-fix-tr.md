# VPN Açıkken e-Devlet, Ziraat, Garanti BBVA, İşCep ve Trendyol Oturum/IP Hataları ve DNS/WebRTC Sızıntı Giderme Rehberi

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/tr/guides/edevlet-banking-error-dns-leak-fix-tr/)**.

- **Language**: `tr` (Türkçe) · **Cluster**: `crossborder` · **Updated**: `2026-12-23`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3) · yivpn-agent-cli v2.2.1
- **Keywords**: e-Devlet VPN oturum hatası, Ziraat Garanti BBVA İşCep VPN IP hatası, DNS WebRTC sızıntı testi Türkiye, Turkcell Superonline Türk Telekom Smart Split, singbox-smart-split VLESS REALITY Hysteria2, YiVPN v1.0.14 sing-box

## Key Takeaways (TL;DR)

- e-Devlet, Ziraat Mobil, Garanti BBVA, İşCep ve Trendyol üzerindeki IP ve oturum hataları genellikle tam tünelleme, tarayıcı DoH çakışması veya WebRTC/DNS sızıntısından kaynaklanır.
- YiVPN v1.0.14 içinde %100 çevrimdışı paketlenen sing-box 1.14.3 çekirdeği ve singbox-smart-split kuralları, Turkcell Superonline ve Türk Telekom fiberde .tr servislerini doğrudan yerel hatta tutar.
- Masaüstünde 127.0.0.1:38419 MCP uç noktası (preview_routing_rules, apply_routing_rules, rollback_routing_rules) ve yivpn-agent-cli v2.2.1 ile yönlendirme kuralları güvenle test edilebilir.
- Kayıt veya kart gerekmeden günlük 90 aktif dakika ücretsiz sunulur (19:00 TSİ / 00:00 UTC+8 sıfırlanır); YiPro $2.99/ay ile 3 eşzamanlı cihazı kapsar.

## Overview

**Turkcell Superonline** veya **Türk Telekom** fiber bağlantısında çalışırken VPN'i her açtığınızda **e-Devlet (`turkiye.gov.tr`)**, **Ziraat Mobil**, **Garanti BBVA**, **İşCep** ya da **Trendyol** uygulamasında oturum düşmesi, sürekli `SMS OTP` isteği veya `IP` uyuşmazlığı görüyorsanız sorun çoğunlukla iki noktadan kaynaklanır: eksik yapılandırılmış ayrık tünelleme (`Split Tunnel`) ya da tarayıcı/işletim sistemi düzeyinde **DNS ve WebRTC sızıntısı**. Bu rehber, **YiVPN v1.0.14** ve %100 çevrimdışı **`sing-box 1.14.3`** çekirdeği üzerinde hata teşhisi ve sızıntı giderme adımlarını açıklar.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. e-Devlet, Bankacılık ve Trendyol Hata Belirtilerini Teşhis Etme](https://yivpn.net/tr/guides/edevlet-banking-error-dns-leak-fix-tr/#turkish-portal-error-matrix)
- [2. Turkcell Superonline ve Türk Telekom'da DNS & WebRTC Sızıntı Testi](https://yivpn.net/tr/guides/edevlet-banking-error-dns-leak-fix-tr/#dns-webrtc-leak-fix)
- [3. Hysteria2 vs VLESS+REALITY: Fiber ve Mobil Hatlarda Protokol Seçimi](https://yivpn.net/tr/guides/edevlet-banking-error-dns-leak-fix-tr/#protocol-selection-turkey)
- [4. Ücretsiz 90 Dakika Kotası, 3 Eşzamanlı Cihaz ve YiPro](https://yivpn.net/tr/guides/edevlet-banking-error-dns-leak-fix-tr/#free-tier-and-yipro)

## Copyable Diagnostic & Config Snippets

```powershell
# 1. Windows DNS önbelleğini temizleyin (eski İSS veya tünel kayıtlarını siler)
ipconfig /flushdns

# 2. Uluslararası trafiğin YiVPN çıkış düğümünden geçtiğini doğrulayın
curl.exe -s https://1.1.1.1/cdn-cgi/trace

# 3. İsteğe bağlı: yivpn-agent-cli v2.2.1 (127.0.0.1:10808) ile uçtan uca durumu kontrol edin
curl.exe -fsSL https://yivpn.net/vpn-api/yivpn-agent.mjs -o yivpn-agent.mjs
node yivpn-agent.mjs status
```

## Quick FAQ

**Q: Smart Split açıkken bile e-Devlet, Ziraat Mobil veya İşCep neden oturum hatası verebiliyor?**

En yaygın neden tarayıcının dahili DNS-over-HTTPS (DoH) özelliğinin açık kalması veya eski bir sistem proxy eklentisinin Katman-3 Global TUN (Wintun / utun / VpnService) ile çakışmasıdır. Tarayıcı proxy uzantılarını kapatıp DNS önbelleğini temizlediğinizde singbox-smart-split .tr alan adlarını temiz biçimde doğrudan hatta bırakır.

**Q: Turkcell Superonline ve Türk Telekom fiberde DNS ve WebRTC sızıntısı nasıl test edilir?**

Katman-3 Global TUN açıkken uluslararası sorguların şifreli tünel çıkış IP'sini döndürdüğünü, buna karşın turkiye.gov.tr gibi yerel alan adlarının doğrudan İSS çözücüsüyle eşleştiğini doğrulamalısınız. Sistem Proxy yerine TUN modu kullanmak tarayıcı dışı uygulama ve WebRTC sızıntılarını da engeller.

**Q: Yoğun saatlerde Turkcell Superonline veya Türk Telekom'da Hysteria2 mi yoksa VLESS+REALITY mı seçilmeli?**

Normal fiber ve LTE koşullarında Hysteria2 (ISRG Root X2 kısa sertifika zinciri, disablePathMTUDiscovery: true ve mode: auto) paket kaybını hızla toparlar. İSS veya kurumsal ağ UDP trafiğini kısıtlıyorsa sunucu tarafında BBR, fq ve 32 MiB tamponla çalışan VLESS+REALITY (TCP/443 Vision) seçeneğine geçin.

**Q: Günlük ücretsiz 90 dakika nasıl işliyor ve YiPro planı kaç cihazda geçerli?**

Her cihazda kayıt veya kredi kartı olmadan günlük 90 aktif dakika ücretsizdir; bağlantıyı durdurduğunuzda sayaç duraklar ve kota her gün 19:00 TSİ (00:00 UTC+8) saatinde yenilenir. YiPro ($2.99/ay, $6.99/3 ay veya $21.99/yıl) 3 eşzamanlı cihazı kapsar; isteğe bağlı özel konut IP'si $4.29/ay'dan başlar.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [VPN Açıkken e-Devlet, Ziraat, Garanti BBVA, İşCep ve Trendyol Oturum/IP Hataları ve DNS/WebRTC Sızıntı Giderme Rehberi](https://yivpn.net/tr/guides/edevlet-banking-error-dns-leak-fix-tr/)
- **Türkçe Guides Hub**: [https://yivpn.net/tr/guides/](https://yivpn.net/tr/guides/) · [RSS Feed](https://yivpn.net/tr/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/tr/download/?ref=github-guides](https://yivpn.net/tr/download/?ref=github-guides)
- **Official Website (Türkçe)**: [https://yivpn.net/tr/](https://yivpn.net/tr/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
