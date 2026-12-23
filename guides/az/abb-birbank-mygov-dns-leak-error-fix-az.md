# VPN aktiv ikən ABB Mobile, Birbank, m10 və myGov xəta kodlarının aradan qaldırılması

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/az/guides/abb-birbank-mygov-dns-leak-error-fix-az/)**.

- **Language**: `az` (Azərbaycan) · **Cluster**: `crossborder` · **Updated**: `2026-12-23`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3) · yivpn-agent-cli v2.2.1
- **Keywords**: ABB Mobile VPN xəta kodu, Birbank m10 DNS sızması, myGov ASAN Login VPN problemi, Aztelekom CityNet Azercell DNS, singbox-smart-split Azərbaycanda, WebRTC IPv6 sızma yoxlaması

## Key Takeaways (TL;DR)

- ABB Mobile, Birbank, m10 və myGov tətbiqlərindəki qoşulma və 3D Secure xətaları əksər hallarda xarici VPN IP-si ilə yanaşı DNS, IPv6 və ya WebRTC uyğunsuzluğundan yaranır.
- Aztelekom, CityNet və Azercell şəbəkələrində yerli bank domenlərinin birbaşa ISP DNS-i ilə açılması və brauzerdə ziddiyyətli DoH parametrlərinin söndürülməsi xətaları aradan qaldırır.
- YiVPN v1.0.14 oflayn sing-box 1.14.3 nüvəsi və singbox-smart-split ilə .az resurslarını birbaşa saxlayır, beynəlxalq trafiki isə Hysteria2 və ya VLESS+REALITY ilə ötürür.
- Desktop MCP (127.0.0.1:38419) marşrut dəyişikliklərini preview və rollback etməyə imkan verir, gündəlik pulsuz 90 aktiv dəqiqə isə Bakı vaxtı ilə 20:00-da (00:00 UTC+8) yenilənir.

## Overview

Azərbaycanda əsas marşrut qaydalarını qurandan sonra belə bəzən **ABB Mobile**, **Birbank**, **m10** və **myGov** tətbiqlərində gözlənilməz şəbəkə xətaları, 3D Secure gecikmələri və ya *sessiya vaxtı bitdi* bildirişləri görünə bilər. Bunun səbəbi yalnız IP ünvanı deyil — **Aztelekom**, **CityNet**, **Azercell** və **Bakcell** şəbəkələrində yarımçıq qalan DNS sorğuları, IPv6 sızmaları və brauzer daxili WebRTC/DoH ziddiyyətləridir.

Əgər siz hələ əsas yönləndirmə prinsipini tətbiq etməmisinizsə, əvvəlcə [ABB Mobile, Birbank və myGov üçün Smart Split bələdçisinə](/az/guides/abb-birbank-mygov-smart-split-vpn/) baxın. Bu təlimat isə konkret xəta kodlarının diaqnostikasına, DNS/WebRTC sızma yoxlamasına və `singbox-smart-split` sazlanmasına həsr olunub.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. ABB Mobile, Birbank, m10 və myGov tətbiqlərində əsas xəta ssenariləri](https://yivpn.net/az/guides/abb-birbank-mygov-dns-leak-error-fix-az/#banking-error-patterns)
- [2. Aztelekom, CityNet və Azercell şəbəkələrində DNS və WebRTC sızmasının yoxlanması](https://yivpn.net/az/guides/abb-birbank-mygov-dns-leak-error-fix-az/#dns-webrtc-leak-audit)
- [3. singbox-smart-split və Global TUN ilə yerli domenlərin təmiz ayrılması](https://yivpn.net/az/guides/abb-birbank-mygov-dns-leak-error-fix-az/#singbox-smart-split-setup)
- [4. Geliştiricilər və uzaqdan iş üçün MCP (127.0.0.1:38419) və CLI avtomatlaşdırması](https://yivpn.net/az/guides/abb-birbank-mygov-dns-leak-error-fix-az/#mcp-and-cli-verification)
- [5. Sürətli yoxlama siyahısı və tarif planları](https://yivpn.net/az/guides/abb-birbank-mygov-dns-leak-error-fix-az/#checklist-and-plans)

## Copyable Diagnostic & Config Snippets

```powershell
# Windows PowerShell: DNS cavabının və gecikmənin yoxlanması
Resolve-DnsName -Name "my.gov.az" | Select-Object Name, IPAddress, QueryType
Resolve-DnsName -Name "abb-bank.az" | Select-Object Name, IPAddress, QueryType

# YiVPN yivpn-agent-cli lokal şlüzünün (127.0.0.1:10808) aktivliyini yoxlamaq
Test-NetConnection -ComputerName 127.0.0.1 -Port 10808
```

## Quick FAQ

**Q: Smart Split aktiv olduğu halda Birbank və ABB Mobile yenə niyə təhlükəsizlik xətası verə bilər?**

Ən yayılmış səbəb DNS və ya IPv6 uyğunsuzluğudur: tətbiqin IP paketi yerli xəttə getsə də, DNS sorğusu xarici VPN resolverinə düşür və ya brauzerdəki Secure DNS (DoH) yerli domen üçün xarici CDN cavabı qaytarır.

**Q: Azercell və ya Bakcell mobil internetində myGov və ASAN Login niyə tez-tez sessiyanı qırır?**

Mobil operatorlar CGNAT və bəzən IPv6 ikili stekindən istifadə edir. Əgər VPN tuneli IPv6 paketlərini bloklamır və ya əksinə, yerli domenləri xarici şlüzə göndərirsə, ASAN Login sessiya tokeni IP dəyişikliyi kimi qəbul edilib ləğv olunur.

**Q: Axşam saatlarında Aztelekom və CityNet xətlərində hansı protokol daha az xəta yaradır?**

Paket itkisi və yüksək ping müşahidə olunan saatlarda Hysteria2 (ISRG Root X2 qısa zənciri, disablePathMTUDiscovery: true, mode: auto) daha sabitdir. UDP məhdudlaşdırılan iş və ya universitet Wi-Fi şəbəkələrində isə VLESS+REALITY (TCP/443 Vision) ehtiyat kanal kimi işləyir.

**Q: Pulsuz kvota və YiPro abunəsi neçə cihazı dəstəkləyir?**

Qeydiyyatsız və bank kartsız gündə 90 aktiv dəqiqə pulsuz verilir, qoşulma söndürüldükdə taymer dayanır və hər gün 20:00 Bakı vaxtı ilə (00:00 UTC+8) sıfırlanır. YiPro abunəsi $2.99/ay ($6.99/rüblük və ya $21.99/il) qiymətinə eyni anda 3 cihazda işləyir.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [VPN aktiv ikən ABB Mobile, Birbank, m10 və myGov xəta kodlarının aradan qaldırılması](https://yivpn.net/az/guides/abb-birbank-mygov-dns-leak-error-fix-az/)
- **Azərbaycan Guides Hub**: [https://yivpn.net/az/guides/](https://yivpn.net/az/guides/) · [RSS Feed](https://yivpn.net/az/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/az/download/?ref=github-guides](https://yivpn.net/az/download/?ref=github-guides)
- **Official Website (Azərbaycan)**: [https://yivpn.net/az/](https://yivpn.net/az/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
