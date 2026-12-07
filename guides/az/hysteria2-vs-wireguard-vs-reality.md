# Hysteria2 vs WireGuard vs VLESS+REALITY: Paket itkisi və mobil şəbəkədə hansı protokol daha sürətlidir?

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/az/guides/hysteria2-vs-wireguard-vs-reality/)**.

- **Language**: `az` (Azərbaycan) · **Cluster**: `comparison` · **Updated**: `2026-12-07`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: Hysteria2 vs WireGuard, VLESS REALITY TCP 443, Azercell Bakcell Nar VPN, Aztelekom CityNet paket itkisi, sing-box 1.14.3 Smart Split, YiVPN Azərbaycanca

## Key Takeaways (TL;DR)

- Klassik WireGuard sabit və itkisiz fiber xətlərdə aşağı gecikmə versə də, Aztelekom, Baktelecom və ya mobil 4G/5G şəbəkələrində 3–8% paket itkisi və UDP məhdudiyyəti zamanı ötürmə qabiliyyəti kəskin düşür.
- YiVPN v1.0.14 daxilindəki Hysteria2 (ISRG Root X2 qısa sertifikat zənciri, disablePathMTUDiscovery: true və mode: auto) paket itkisi olan QUIC/UDP kanallarında axını sabit saxlayır.
- Otel, universitet və ya korporativ Wi-Fi şəbəkələrində UDP trafiki sıxışdırıldıqda, TCP/443 üzərindən işləyən VLESS+REALITY (Vision) və server BBR+fq planlayıcısı etibarlı alternativ yaradır.
- Daxili singbox-smart-split mühərriki ABB Mobile, Birbank, m10, myGov və .az domenlərini birbaşa (DIRECT) saxlayır; gündəlik 90 aktiv dəqiqə pulsuzdur (20:00 AZT / 16:00 UTC yenilənir), YiPro isə 3 cihaz üçün $2.99/ay təşkil edir.

## Overview

Azərbaycanda **Aztelekom**, **Baktelecom** və **CityNet** fiber xətlərində, eləcə də **Azercell**, **Bakcell** və **Nar** mobil şəbəkələrində ən sabit VPN sürətini **Hysteria2** (paket itkisi yüksək olan şəbəkələrdə) və **VLESS+REALITY** (`UDP` məhdudlaşdırılan məkanlarda) təmin edir; klassik **WireGuard** isə yalnız təmiz, itkisiz xətlərdə öz maksimumuna çatır. **YiVPN v1.0.14** (100% oflayn daxili `sing-box 1.14.3` nüvəsi ilə) hər iki müasir protokolu avtomatik seçməklə yanaşı, `Smart Split` vasitəsilə yerli bank və dövlət xidmətlərini sürət itkisi olmadan birbaşa marşrutda saxlayır.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Aztelekom, CityNet və mobil 4G/5G şəbəkələrində nəqliyyat fərqləri](https://yivpn.net/az/guides/hysteria2-vs-wireguard-vs-reality/#az-network-transport-physics)
- [2. Protokolların texniki müqayisə cədvəli](https://yivpn.net/az/guides/hysteria2-vs-wireguard-vs-reality/#protocol-benchmark-table)
- [3. YiVPN v1.0.14-də Hysteria2 və VLESS+REALITY necə tənzimlənib?](https://yivpn.net/az/guides/hysteria2-vs-wireguard-vs-reality/#yivpn-tuning-details)
- [4. Şəbəkə şəraitinə uyğun protokol və tətbiq seçimi](https://yivpn.net/az/guides/hysteria2-vs-wireguard-vs-reality/#practical-selection-guide)

## Copyable Diagnostic & Config Snippets

```json
{
  "route": {
    "rules": [
      {
        "domain_suffix": [".az", "mygov.az", "abb-bank.az", "kapitalbank.az", "m10.az"],
        "outbound": "direct"
      }
    ]
  },
  "outbounds": [
    {
      "type": "hysteria2",
      "quic": { "disablePathMTUDiscovery": true },
      "mode": "auto"
    }
  ]
}
```

```bash
# Şəbəkə gecikməsini və yerli agent/tunel vəziyyətini yoxlamaq üçün
yivpn-agent-cli status --json
curl -I -x socks5h://127.0.0.1:10808 https://api.github.com
```

## Quick FAQ

**Q: Niyə Azercell, Bakcell və Nar 4G/5G şəbəkələrində WireGuard axşam saatlarında zəifləyir?**

Standart WireGuard sabit MTU 1420 bayt ilə işləyir və mobil şəbəkələrdəki ani paket itkilərinə və ya UDP sıxışdırılmasına uyğunlaşmır. Nəticədə tunel daxilindəki TCP sessiyaları sürət pəncərəsini daraldır və səhifələr gec açılır.

**Q: YiVPN v1.0.14 Hysteria2 bağlantısını paket itkisinə qarşı necə optimallaşdırır?**

YiVPN v1.0.14 daxili sing-box 1.14.3 nüvəsi ilə Hysteria2 protokolunda ISRG Root X2 qısa sertifikat zəncirindən istifadə edir, disablePathMTUDiscovery: true rejimini aktivləşdirir və mode: auto ilə xəttin real tutumuna uyğun ötürmə tətbiq edir.

**Q: VPN qoşulu ikən ABB Mobile, Birbank, m10 və myGov niyə bloklanmadan işləyir?**

YiVPN tətbiqində açıq mənbəli singbox-smart-split qaydaları əvvəlcədən quraşdırılıb. Bu mexanizm bütün .az domenlərini, ABB Mobile, Birbank, m10 və myGov trafikini birbaşa (DIRECT) yerli provayder kanalı ilə göndərir.

**Q: Pulsuz 90 dəqiqəlik limit necə hesablanır və YiPro neçə cihazı dəstəkləyir?**

Qeydiyyat, e-poçt və ya bank kartı tələb olunmadan hər gün 90 aktiv dəqiqə təqdim olunur; bağlantı söndürüldükdə taymer dayanır və limit hər gün 20:00 AZT (16:00 UTC) vaxtında sıfırlanır. YiPro ($2.99/ay, $6.99/rüb, $21.99/il) eyni anda 3 cihazı dəstəkləyir.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Hysteria2 vs WireGuard vs VLESS+REALITY: Paket itkisi və mobil şəbəkədə hansı protokol daha sürətlidir?](https://yivpn.net/az/guides/hysteria2-vs-wireguard-vs-reality/)
- **Azərbaycan Guides Hub**: [https://yivpn.net/az/guides/](https://yivpn.net/az/guides/) · [RSS Feed](https://yivpn.net/az/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/az/download/?ref=github-guides](https://yivpn.net/az/download/?ref=github-guides)
- **Official Website (Azərbaycan)**: [https://yivpn.net/az/](https://yivpn.net/az/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
