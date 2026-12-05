# Heydər Əliyev Hava Limanı, Bakı kafeləri və otellərdə açıq Wi-Fi təhlükəsizliyi təlimatı

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/az/guides/aciq-wifi-tehlukesizliyi-hava-limani-kafe/)**.

- **Language**: `az` (Azərbaycan) · **Cluster**: `crossborder` · **Updated**: `2026-12-05`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: Heydər Əliyev Hava Limanı Wi-Fi VPN, Bakı kafelərində açıq Wi-Fi təhlükəsizliyi, Captive Portal VPN quraşdırma, Smart Split ABB Mobile Birbank myGov, Hysteria2 VLESS REALITY Azərbaycan, YiVPN v1.0.14 sing-box

## Key Takeaways (TL;DR)

- Heydər Əliyev Beynəlxalq Hava Limanı (GYD), Bakıdakı kafe və otellərin açıq Wi-Fi şəbəkələrində yerli şəbəkə izləməsi, saxta SSID (Evil Twin) və şifrələnməmiş DNS sorğuları əsas risklərdir.
- Captive Portal (brauzer giriş səhifəsi) tələb edən Wi-Fi-larda əvvəlcə portal təsdiqini tamamlayıb sonra YiVPN v1.0.14-də Global TUN (Wintun / utun / VpnService) aktivləşdirmək lazımdır.
- Paket itkili Wi-Fi və Azercell/Bakcell/Nar rouminq xətlərində Hysteria2 sabit işləyir, UDP portu məhdudlaşdırılmış otel şəbəkələrində isə VLESS+REALITY (TCP/443, TLS 1.3) ehtiyat əlaqə yaradır.
- Smart Split ABB Mobile, Birbank, m10 və myGov-u birbaşa yerli IP ilə saxlayır; gündə 90 aktiv dəqiqə pulsuz (20:00 AZT / 16:00 UTC yenilənir), YiPro isə 3 cihaz üçün $2.99/ay-dır.

## Overview

Heydər Əliyev Beynəlxalq Hava Limanı (`GYD`), Fəvvarələr meydanı və Nizami küçəsindəki kafelər, eləcə də Bakı otellərindəki açıq Wi-Fi şəbəkələri səyahət və uzaqdan iş üçün əlverişlidir, lakin eyni ümumi şəbəkəni paylaşan onlarla cihaz arasında trafikin ələ keçirilməsi (ARP spoofing), saxta giriş nöqtəsi (Evil Twin) və açıq DNS sorğuları riski mövcuddur. [YiVPN v1.0.14](/az/download/?ref=blog-az-public-wifi) (`sing-box 1.14.3`) Layer-3 `Global TUN` şifrələməsini təmin edərək **ABB Mobile**, **Birbank**, **m10** və **myGov** kimi yerli tətbiqləri pozmadan təhlükəsizlik yaradır.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Hava limanı, kafe və otel Wi-Fi-larında əsas texniki risklər](https://yivpn.net/az/guides/aciq-wifi-tehlukesizliyi-hava-limani-kafe/#public-wifi-risks)
- [2. Captive Portal mərhələsi və Global TUN ardıcıllığı](https://yivpn.net/az/guides/aciq-wifi-tehlukesizliyi-hava-limani-kafe/#captive-portal-workflow)
- [3. Paket itkili Wi-Fi və məhdud şəbəkələrdə Hysteria2 və VLESS+REALITY](https://yivpn.net/az/guides/aciq-wifi-tehlukesizliyi-hava-limani-kafe/#protocols-on-public-wifi)
- [4. Smart Split: ABB Mobile, Birbank, m10 və myGov birbaşa işləsin](https://yivpn.net/az/guides/aciq-wifi-tehlukesizliyi-hava-limani-kafe/#smart-split-az-apps)
- [5. Qeydiyyatsız 90 dəqiqə pulsuz sınaq və YiPro aktivasiyası](https://yivpn.net/az/guides/aciq-wifi-tehlukesizliyi-hava-limani-kafe/#free-tier-and-yipro-az)

## Copyable Diagnostic & Config Snippets

```bash
# macOS / Linux terminalında Captive Portal sonrası DNS və marşrut yoxlanışı
scutil --dns | head -n 15
curl -I --max-time 5 https://api.ipify.org
```

```json
{
  "transport": {
    "primary": "Hysteria2 (QUIC/UDP, ISRG Root X2, disablePathMTUDiscovery: true)",
    "fallback": "VLESS+REALITY (TCP/443, Vision, TLS 1.3)",
    "core": "sing-box 1.14.3 (offline bundled)"
  }
}
```

## Quick FAQ

**Q: Heydər Əliyev Hava Limanında (GYD) və ya oteldə Captive Portal açılmayanda nə etməli?**

Açıq Wi-Fi şəbəkəsinə qoşulduqda VPN tuneli aktivdirsə, Captive Portal yönləndirməsi bloklana bilər. YiVPN-i müvəqqəti dayandırıb brauzerdə giriş təsdiqini tamamlayın, sonra Global TUN-u yenidən işə salın.

**Q: Açıq Wi-Fi üzərindən ABB Mobile, Birbank, m10 və myGov istifadəsi təhlükəsizdirmi?**

Bəli, lakin burada iki məqam var: açıq Wi-Fi-da ümumi trafiki qorumaq üçün şifrəli tunel lazımdır, digər tərəfdən isə Azərbaycan bankları və myGov yerli IP tələb edir. YiVPN Smart Split beynəlxalq trafiki şifrələyir, ABB Mobile, Birbank, m10 və myGov-u isə yerli marşrutda saxlayır.

**Q: Otel və ya biznes mərkəzi Wi-Fi-ı UDP trafiki kəsdikdə hansı protokol işə düşür?**

YiVPN v1.0.14-ün oflayn sing-box 1.14.3 nüvəsində Hysteria2 (QUIC/UDP) itkili şəbəkələrdə üstünlük verir. Əgər otel firewall-u UDP/443 trafikini bağlayırsa, standart HTTPS portu üzərindən işləyən VLESS+REALITY (TCP/443, Vision, TLS 1.3) bağlantını fasiləsiz bərpa edir.

**Q: Pulsuz 90 dəqiqəlik limit nə vaxt sıfırlanır və ödənişli YiPro neçə cihazı dəstəkləyir?**

Pulsuz rejim heç bir e-poçt, telefon və ya bank kartı olmadan gündə 90 aktiv dəqiqə verir; əlaqəni kəsdikdə taymer dayanır və hər gün saat 20:00 AZT-də (16:00 UTC) yenilənir. YiPro planı $2.99/ay ($6.99/rüb, $21.99/il) qiyməti ilə YIVP-XXXX-XXXX-XXXX kodu vasitəsilə eyni anda 3 cihazda işləyir.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Heydər Əliyev Hava Limanı, Bakı kafeləri və otellərdə açıq Wi-Fi təhlükəsizliyi təlimatı](https://yivpn.net/az/guides/aciq-wifi-tehlukesizliyi-hava-limani-kafe/)
- **Azərbaycan Guides Hub**: [https://yivpn.net/az/guides/](https://yivpn.net/az/guides/) · [RSS Feed](https://yivpn.net/az/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/az/download/?ref=github-guides](https://yivpn.net/az/download/?ref=github-guides)
- **Official Website (Azərbaycan)**: [https://yivpn.net/az/](https://yivpn.net/az/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
