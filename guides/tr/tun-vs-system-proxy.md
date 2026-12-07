# Global TUN ve Sistem Proxy farkı: Oyunlar, Discord sesi ve terminal neden normal VPN'i görmez?

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/tr/vs/tun-vs-system-proxy/)**.

- **Language**: `tr` (Türkçe) · **Cluster**: `comparison` · **Updated**: `2026-12-07`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: Global TUN ve Sistem Proxy farkı, Discord RTC Connecting çözümü, Roblox VPN neden görmüyor, WSL2 Docker Git proxy, Smart Split e-Devlet bankacılık, sing-box 1.14.3

## Key Takeaways (TL;DR)

- Sistem Proxy Katman-7 düzeyinde yalnızca tarayıcıların gönüllü okuduğu bir HTTP/SOCKS5 yönlendirmesidir; Discord WebRTC UDP sesi, Roblox ve git/curl/Docker/WSL2 bu ayarı yok sayar.
- Katman-3 Global TUN (Windows 11'de Wintun, macOS 15'te utun, Android 15'te VpnService) YiVPN v1.0.14 içindeki %100 çevrimdışı sing-box 1.14.3 çekirdeğiyle tüm TCP, UDP ve QUIC paketlerini doğrudan işletim sistemi düzeyinde yakalar.
- Açık kaynaklı singbox-smart-split motoru e-Devlet, Garanti BBVA, İşCep, Ziraat, Trendyol ve .tr alan adlarını doğrudan (DIRECT) geçirirken Hysteria2 ve VLESS+REALITY Turkcell Superonline, Türk Telekom ve Vodafone TR hatlarında kararlılık sağlar.
- Günlük 90 aktif dakika ücretsiz kullanım (kayıt/kart yok, bağlantı kesilince sayaç durur, 19:00 TRT / 16:00 UTC sıfırlanır) ve 3 eşzamanlı cihaz destekleyen YiPro ($2.99/ay, $6.99/çeyrek, $21.99/yıl) sunulur.

## Overview

Birçok kullanıcı tarayıcı eklentisi veya klasik bir proxy aracı açtığında web sayfalarının yüklendiğini görür; ancak **Discord** sesli odasında `RTC Connecting` takılması, **Roblox** bağlantı hatası ya da **WSL2 / Docker / `git` / `curl`** komutlarında zaman aşımı yaşamaya devam eder. Bu farkın temel nedeni **Katman-7 Sistem Proxy** ile **Katman-3 Global TUN** mimarisidir: **`YiVPN v1.0.14`**, kurulum paketinin içinde **%100 çevrimdışı** gelen `sing-box 1.14.3` çekirdeğiyle (`Wintun` / `utun` / `VpnService`) tüm `TCP` ve `UDP` trafiğini yakalarken `singbox-smart-split` sayesinde `e-Devlet`, `Garanti BBVA`, `İşCep`, `Ziraat`, `Trendyol` ve `.tr` sitelerini doğrudan (`DIRECT`) hatta bırakır.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Katman-7 Sistem Proxy ve Katman-3 Global TUN Teknik Karşılaştırması](https://yivpn.net/tr/vs/tun-vs-system-proxy/#layer7-proxy-vs-layer3-tun)
- [2. Discord Sesi, Roblox, WSL2 ve Terminal Neden Sistem Proxy'yi Görmez?](https://yivpn.net/tr/vs/tun-vs-system-proxy/#why-games-discord-cli-ignore-proxy)
- [3. Superonline, Türk Telekom ve Vodafone TR İçin Protokol ve Smart Split Dengesi](https://yivpn.net/tr/vs/tun-vs-system-proxy/#turkey-isp-protocols-smart-split)
- [4. Kurulum, Günlük 90 Dakika Ücretsiz Kota ve 3 Cihaz Desteği](https://yivpn.net/tr/vs/tun-vs-system-proxy/#setup-free-quota-devices)

## Copyable Diagnostic & Config Snippets

```bash
# Sistem ağını değiştirmeden 127.0.0.1:10808 üzerinde izole proxy başlatma
npx yivpn-agent-cli@2.2.1 connect --auto-trial

# Yalnızca bu terminalde Git ve curl için proxy tanımla (.tr doğrudan kalsın)
export HTTP_PROXY="http://127.0.0.1:10808"
export HTTPS_PROXY="http://127.0.0.1:10808"
export NO_PROXY="localhost,127.0.0.1,::1,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16,.tr"
git ls-remote https://github.com/yivpn-official/singbox-smart-split.git
```

## Quick FAQ

**Q: Sistem Proxy açıkken tarayıcı çalışıyor ama Discord sesli sohbette neden RTC Connecting uyarısı alıyorum?**

Discord metin kanalları TCP/443 üzerinden çalışırken sesli sohbet ve ekran paylaşımı WebRTC UDP paketlerini kullanır. Standart HTTP Sistem Proxy'si UDP trafiğini taşımadığı için ses sunucusuyla rota kurulamaz; Katman-3 Global TUN bu UDP paketlerini eksiksiz tünele alır.

**Q: Global TUN açtığımda e-Devlet, Garanti BBVA, İşCep, Ziraat veya Trendyol hata verir mi?**

Hayır. YiVPN'de Global TUN katmanı singbox-smart-split kurallarıyla birlikte çalışır; e-Devlet, Garanti BBVA, İşCep, Ziraat, Trendyol ve tüm .tr alan adları doğrudan kendi Turkcell Superonline, Türk Telekom veya Vodafone TR IP'nizden (DIRECT) geçer.

**Q: Turkcell Superonline ve Türk Telekom'da Hysteria2 ile VLESS+REALITY arasında nasıl seçim yapmalıyım?**

Hysteria2 (ISRG Root X2 kısa sertifika zinciri, disablePathMTUDiscovery: true, mode: auto) oyun ve sesli sohbet için en düşük gecikmeyi verir. UDP kısıtlaması olan kurumsal Wi-Fi veya yoğun saatlerde VLESS+REALITY (TCP/443, Vision) standart HTTPS görünümüyle kesintisiz devam eder.

**Q: Yalnızca terminal veya Docker/WSL2 için hafif bir proxy moduna ihtiyacım varsa ne kullanabilirim?**

YiVPN, Global TUN'a ek olarak loopback 127.0.0.1:10808 üzerinde çalışan yivpn-agent-cli v2.2.1 aracını sunar; böylece sistem genelini değiştirmeden yalnızca terminal, git veya script oturumlarını yönlendirebilirsiniz.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Global TUN ve Sistem Proxy farkı: Oyunlar, Discord sesi ve terminal neden normal VPN'i görmez?](https://yivpn.net/tr/vs/tun-vs-system-proxy/)
- **Türkçe Guides Hub**: [https://yivpn.net/tr/guides/](https://yivpn.net/tr/guides/) · [RSS Feed](https://yivpn.net/tr/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/tr/download/?ref=github-guides](https://yivpn.net/tr/download/?ref=github-guides)
- **Official Website (Türkçe)**: [https://yivpn.net/tr/](https://yivpn.net/tr/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
