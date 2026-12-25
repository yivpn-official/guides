# İl sonu və qış səyahətlərində otel və hava limanı Wi-Fi təhlükəsizliyi: Captive Portal, Hysteria2 və banklar

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/az/guides/year-end-travel-wifi-banking-security-az/)**.

- **Language**: `az` (Azərbaycan) · **Cluster**: `crossborder` · **Updated**: `2026-12-25`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3) · yivpn-agent-cli v2.2.1
- **Keywords**: otel Wi-Fi VPN təhlükəsizliyi, hava limanı Captive Portal VPN, ABB Mobile Birbank m10 səyahət, Aztelekom CityNet Azercell Bakcell VPN, Hysteria2 VLESS REALITY səyahət, YiVPN SHA-256 oflayn hazırlıq

## Key Takeaways (TL;DR)

- Hava limanı və otel Wi-Fi şəbəkələrində əvvəlcə VPN-i söndürüb Captive Portal girişini tamamlayın, sonra isə şifrəli tuneli aktivləşdirin.
- YiVPN v1.0.14 oflayn sing-box 1.14.3 nüvəsi ilə otellərdəki UDP bloklamalarına qarşı Hysteria2 (ISRG Root X2) ilə VLESS+REALITY (TCP/443 Vision, BBR + fq) arasında keçid edir.
- singbox-smart-split siyahısı Aztelekom, CityNet, Azercell və Bakcell xətlərində, eləcə də səyahətdə ABB Mobile, Birbank, m10 və myGov trafikini birbaşa (DIRECT) saxlamağa kömək edir.
- Qeydiyyatsız gündəlik pulsuz 90 aktiv dəqiqə 20:00 Bakı vaxtı (00:00 UTC+8) yenilənir; YiPro isə $2.99/ay ($6.99/rüblük, $21.99/il) qiymətinə 3 cihazda işləyir.

## Overview

İl sonu və qış tətillərində hava limanlarında, kafelərdə və otellərdə açıq Wi-Fi şəbəkələrinə qoşulmaq ən yüksək şəbəkə riski yaradan ssenarilərdən biridir. Şifrələnməmiş ictimai şəbəkələrdə sessiya tokenlərinin tutulması ilə yanaşı, səyahətçilər tez-tez iki texniki problemlə qarşılaşırlar: **Captive Portal** səhifəsinin açılmaması və otel marşrutlaşdırıcılarının UDP trafikini bloklaması.

**YiVPN v1.0.14** oflayn **`sing-box 1.14.3`** nüvəsi, **`Hysteria2`** / **`VLESS+REALITY`** avtomatik keçidi, **ABB Mobile, Birbank, m10 və myGov** üçün `singbox-smart-split` dəstəyi və qeydiyyatsız gündəlik **90 aktiv dəqiqə** (söndürdükdə dayanır, **20:00 Bakı vaxtı / `00:00 UTC+8`** yenilənir) ilə səfərdə həm noutbuku, həm də smartfonu — ümumilikdə **3 cihazı** — eyni anda qoruyur.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Hava limanı və otellərdə Captive Portal ardıcıllığı](https://yivpn.net/az/guides/year-end-travel-wifi-banking-security-az/#captive-portal-sequence)
- [2. Aztelekom, CityNet, Azercell, Bakcell və otel UDP bloklamalarında protokol seçimi](https://yivpn.net/az/guides/year-end-travel-wifi-banking-security-az/#isp-and-hotel-udp-fallback)
- [3. Səyahətdə ABB Mobile, Birbank, m10 və myGov üçün singbox-smart-split](https://yivpn.net/az/guides/year-end-travel-wifi-banking-security-az/#banking-and-smart-split)
- [4. Səfər öncəsi oflayn hazırlıq: SHA-256 yoxlaması, yerli MCP və yivpn-agent-cli](https://yivpn.net/az/guides/year-end-travel-wifi-banking-security-az/#offline-prep-sha256-and-cli)

## Copyable Diagnostic & Config Snippets

```powershell
# Windows PowerShell-də oflayn YiVPN v1.0.14 quraşdırıcısının SHA-256 yoxlaması
Get-FileHash .\YIVPN_1.0.14_x64.msi -Algorithm SHA256

# Səyahət zamanı headless Linux və ya WSL2 mühitində yivpn-agent-cli v2.2.1 yoxlaması
node yivpn-agent.mjs --version
```

## Quick FAQ

**Q: Otel və ya hava limanı Wi-Fi-a qoşulanda VPN niyə giriş səhifəsini (Captive Portal) açmır?**

Açıq Wi-Fi portalları istifadəçini yerli HTTP/DNS yönləndirməsi ilə qeydiyyat səhifəsinə aparır. VPN tuneli aktiv olduqda sorğular kənar DNS-ə gedir və portal açılmır. Düzgün ardıcıllıq belədir: əvvəlcə YiVPN-i pauza edin, Captive Portal girişini tamamlayın və internet açıldıqdan dərhal sonra tuneli işə salın.

**Q: Otellər UDP portlarını bağlayıbsa, YiVPN bağlantını necə bərpa edir?**

YiVPN v1.0.14 içindəki oflayn sing-box 1.14.3 nüvəsi itkili şəbəkələrdə Hysteria2 (ISRG Root X2 qısa zənciri, disablePathMTUDiscovery: true, mode: auto) istifadə edir. Otel və ya korporativ firewall UDP trafikini tam kəsərsə, TCP/443 Vision üzərindən işləyən VLESS+REALITY kanalına (server tərəfində BBR + fq və 32 MiB bufer) keçid edir.

**Q: Səyahətdə ABB Mobile, Birbank, m10 və myGov tətbiqlərində bloklanma olmamaq üçün nə etməliyəm?**

Tam tunel rejimində banklar qəfil xarici IP-ni şübhəli əməliyyat kimi qeydə ala bilər. YiVPN-in singbox-smart-split mexanizmi Azərbaycana məxsus bank və dövlət domenlərini DIRECT marşrutunda saxlayır, beynəlxalq ödəniş və ya əlavə təhlükəsizlik ssenarilərində isə $4.29/ay-dan başlayan ayrılmış rezident IP seçimi kömək edir.

**Q: Səfərə çıxmazdan əvvəl quraşdırıcıları oflayn yoxlamaq mümkündürmü və pulsuz limit necə hesablanır?**

Bəli, YiVPN v1.0.14 daxilində sing-box 1.14.3 tam oflayn qablaşdırılıb və GitHub Releases üzərindən SHA-256 hash-i əvvəlcədən yoxlamaq olar. Pulsuz 90 aktiv dəqiqə qeydiyyatsız və kartsız verilir, bağlantı kəsildikdə taymer dayanır və 20:00 Bakı vaxtı (00:00 UTC+8) sıfırlanır.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [İl sonu və qış səyahətlərində otel və hava limanı Wi-Fi təhlükəsizliyi: Captive Portal, Hysteria2 və banklar](https://yivpn.net/az/guides/year-end-travel-wifi-banking-security-az/)
- **Azərbaycan Guides Hub**: [https://yivpn.net/az/guides/](https://yivpn.net/az/guides/) · [RSS Feed](https://yivpn.net/az/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/az/download/?ref=github-guides](https://yivpn.net/az/download/?ref=github-guides)
- **Official Website (Azərbaycan)**: [https://yivpn.net/az/](https://yivpn.net/az/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
