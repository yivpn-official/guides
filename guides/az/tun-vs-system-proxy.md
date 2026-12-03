# Global TUN və Sistem Proksisi fərqi: niyə oyunlar, Docker və terminal adi VPN-i görmür?

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/az/vs/tun-vs-system-proxy/)**.

- **Language**: `az` (Azərbaycan) · **Cluster**: `comparison` · **Updated**: `2026-12-03`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: Global TUN Sistem Proksisi fərqi, Wintun utun VpnService, Docker WSL2 VPN işləmir, Discord səs kanalı Azercell, Smart Split ABB Birbank myGov, YiVPN sing-box 1.14.3

## Key Takeaways (TL;DR)

- Sistem Proksisi (HTTP/SOCKS5) yalnız brauzerlərin qoşulduğu WinINet və macOS şəbəkə ayarlarını yönləndirir; Docker, WSL2, Git SSH, terminal proqramları və oyunların UDP trafiki bu proksini görmür.
- YiVPN v1.0.14 daxilindəki 100% oflayn sing-box 1.14.3 nüvəsi Layer-3 Global TUN (Windows-da Wintun, macOS-da utun, Android-də VpnService) yaradaraq bütün TCP və UDP paketlərini əməliyyat sistemi səviyyəsində tutur.
- singbox-smart-split qaydaları Baktelecom, Aztelekom, CityNet, Azercell, Bakcell və Nar şəbəkələrində ABB Mobile, Birbank, m10, myGov, .az domenlərini və Docker/LAN altşəbəkələrini birbaşa saxlayır.
- Qeydiyyatsız gündə 90 aktiv dəqiqə pulsuzdur (20:00 AZT / 16:00 UTC-də yenilənir), YiPro abunəliyi isə $2.99/ay qiymətinə eyni anda 3 cihazda işləyir.

## Overview

Bakıda **Aztelekom**, **Baktelecom**, **CityNet** fiber xətləri və ya **Azercell**, **Bakcell**, **Nar** mobil interneti üzərindən işləyərkən tanış bir vəziyyət yaranır: brauzerdə xarici saytlar açılır, amma terminalda `git pull`, **Docker** konteyneri, **WSL2**, **Discord** səsli otaqları və ya onlayn oyunlar qoşula bilmir. Bunun əsas səbəbi Sistem Proksisi ilə **Layer-3 Global TUN** arasındakı memarlıq fərqidir.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Sistem Proksisi niyə yalnız brauzerləri əhatə edir?](https://yivpn.net/az/vs/tun-vs-system-proxy/#why-system-proxy-misses-apps)
- [2. Layer-3 Global TUN vs Sistem Proksisi: texniki müqayisə](https://yivpn.net/az/vs/tun-vs-system-proxy/#global-tun-vs-system-proxy-comparison)
- [3. Bakı şəbəkələrində sabitlik: Hysteria2 və VLESS+REALITY](https://yivpn.net/az/vs/tun-vs-system-proxy/#baku-isp-stability-hysteria2-reality)
- [4. Smart Split ilə ABB Mobile, Birbank, m10, myGov və Docker birbaşa](https://yivpn.net/az/vs/tun-vs-system-proxy/#smart-split-az-banking-docker)
- [5. Gündə 90 dəqiqə pulsuz sınaq və YiPro şərtləri](https://yivpn.net/az/vs/tun-vs-system-proxy/#free-90-minutes-and-yipro)

## Copyable Diagnostic & Config Snippets

```powershell
# Windows PowerShell-də Global TUN interfeysini və xarici çıxışı yoxlamaq
Get-NetAdapter | Where-Object { $_.InterfaceDescription -like "*Wintun*" -or $_.Name -like "*YiVPN*" }
curl.exe -I --max-time 5 https://api.github.com
```

```bash
# WSL2 və ya macOS terminalında Docker və lokal şəbəkənin təsir görmədiyini yoxlamaq
ip route show | head -n 10
docker network ls
```

## Quick FAQ

**Q: Brauzer açıldığı halda terminalda git, npm və ya Docker niyə xəta verir?**

Klassik Sistem Proksisi HTTP/SOCKS5 ünvanını yalnız qrafik tətbiqlərə elan edir. CLI alətləri (git, curl, npm, claude), WSL2 və Docker konteynerləri birbaşa şəbəkə soketləri açdığı üçün Sistem Proksisini görmür və Global TUN tələb edir.

**Q: Global TUN aktiv olanda ABB Mobile, Birbank, m10 və myGov niyə bloklanmır?**

YiVPN-in Smart Split rejimi (singbox-smart-split) .az zonasını, yerli bank və dövlət xidmətlərini (ABB Mobile, Birbank, m10, myGov), eləcə də 127.0.0.0/8 və RFC1918 lokal şəbəkələrini birbaşa (direct) marşrutda saxlayır.

**Q: Aztelekom, CityNet və ya Azercell şəbəkəsində Discord səs və oyunlar üçün hansı protokol daha stabil işləyir?**

UDP trafiki açıq olan fiber və mobil xətlərdə Hysteria2 (ISRG Root X2 qısa sertifikat zənciri və disablePathMTUDiscovery ilə) paket itkisinə qarşı yüksək sabitlik verir. UDP məhdudiyyətli şəbəkələrdə isə TCP/443 üzərindən VLESS+REALITY ehtiyat kimi işə düşür.

**Q: Pulsuz 90 dəqiqəlik limit nə vaxt yenilənir və YiPro neçə cihazı dəstəkləyir?**

Pulsuz gündəlik 90 aktiv dəqiqə qeydiyyatsız və kartsız verilir; əlaqə kəsildikdə sayğac dayanır və hər gün Bakı vaxtı ilə 20:00-da (16:00 UTC) sıfırlanır. Limitsiz YiPro planı $2.99/ay ($6.99/rüb və ya $21.99/il) olub eyni anda 3 cihazda işləyir.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Global TUN və Sistem Proksisi fərqi: niyə oyunlar, Docker və terminal adi VPN-i görmür?](https://yivpn.net/az/vs/tun-vs-system-proxy/)
- **Azərbaycan Guides Hub**: [https://yivpn.net/az/guides/](https://yivpn.net/az/guides/) · [RSS Feed](https://yivpn.net/az/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/az/download/?ref=github-guides](https://yivpn.net/az/download/?ref=github-guides)
- **Official Website (Azərbaycan)**: [https://yivpn.net/az/](https://yivpn.net/az/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
