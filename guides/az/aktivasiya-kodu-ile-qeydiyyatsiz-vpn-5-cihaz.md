# E-poçtsuz 16 simvollu aktivasiya kodu ilə giriş: $2.99/ay və eyni vaxtda 3 cihaz dəstəyi

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/az/guides/aktivasiya-kodu-ile-qeydiyyatsiz-vpn-5-cihaz/)**.

- **Language**: `az` (Azərbaycan) · **Cluster**: `crossborder` · **Updated**: `2026-12-11`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: e-poçtsuz VPN, aktivasiya kodu ilə VPN, pulsuz 90 dəqiqə VPN Bakı, YiVPN $2.99 3 cihaz, Smart Split ABB Birbank m10 myGov, Hysteria2 VLESS REALITY Aztelekom

## Key Takeaways (TL;DR)

- YiVPN v1.0.14 e-poçt, telefon nömrəsi və bank kartı tələb etmədən hər gün 90 aktiv dəqiqə pulsuz təqdim edir; taymer qoşulmanı ayırdıqda dayanır və Bakı vaxtı ilə saat 20:00-da (16:00 UTC) yenilənir.
- Limitsiz YiPro tarifi ($2.99/ay, $6.99/rüb və ya $21.99/il; opsional xüsusi rezident IP $4.29/ay-dan) anonim 16 simvollu YIVP-XXXX-XXXX-XXXX aktivasiya kodu ilə işləyir.
- Bir aktivasiya kodu eyni vaxtda 3 cihazı (Windows, macOS, Android) dəstəkləyir və 100% oflayn daxili sing-box 1.14.3 nüvəsi üzərində Hysteria2 və VLESS+REALITY (TCP/443) protokollarını işlədir.
- Daxili Smart Split (singbox-smart-split) Aztelekom, CityNet, Azercell, Bakcell və Nar şəbəkələrində ABB Mobile, Birbank, m10 və myGov xidmətlərini avtomatik olaraq birbaşa (DIRECT) saxlayır.

## Overview

Azərbaycanda fərdi istifadəçilər və uzaqdan işləyən mütəxəssislər üçün VPN seçərkən iki əsas tələb ön plana çıxır: şəxsi e-poçt və telefon nömrəsi paylaşmamaq, həmçinin **ABB Mobile**, **Birbank**, **m10** və **myGov** kimi gündəlik tətbiqlərin açılmasını pozmamaq. **YiVPN v1.0.14** bu iki məsələni anonim 16 simvollu **`YIVP-XXXX-XXXX-XXXX`** aktivasiya kodu, hər gün saat **20:00 Bakı vaxtı** yenilənən **90 aktiv dəqiqəlik pulsuz limit** və **eyni vaxtda 3 cihaz** dəstəkləyən **$2.99/ay** YiPro tarifi ilə həll edir.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. E-poçtsuz 16 simvollu YIVP-XXXX-XXXX-XXXX aktivasiya kodu necə işləyir?](https://yivpn.net/az/guides/aktivasiya-kodu-ile-qeydiyyatsiz-vpn-5-cihaz/#anonymous-activation-code)
- [2. Gündəlik 90 dəqiqə pulsuz limit və $2.99/ay YiPro tarifi](https://yivpn.net/az/guides/aktivasiya-kodu-ile-qeydiyyatsiz-vpn-5-cihaz/#free-tier-and-pricing)
- [3. Bakı provayderlərində ABB Mobile, Birbank, m10 və myGov üçün Smart Split](https://yivpn.net/az/guides/aktivasiya-kodu-ile-qeydiyyatsiz-vpn-5-cihaz/#smart-split-azerbaijan-apps)
- [4. Quraşdırma və terminaldan marşrut yoxlanışı](https://yivpn.net/az/guides/aktivasiya-kodu-ile-qeydiyyatsiz-vpn-5-cihaz/#setup-and-verification)

## Copyable Diagnostic & Config Snippets

```bash
# Beynəlxalq trafikin çıxış IP ünvanını yoxlamaq
curl -s https://api.ipify.org

# Yerli myGov portalına birbaşa cavab müddətini ölçmək
curl -o /dev/null -s -w "myGov -> HTTP %{http_code}, time %{time_total}s\n" https://my.gov.az
```

## Quick FAQ

**Q: E-poçt və ya kart daxil etmədən YiVPN-dən necə pulsuz istifadə etmək olar?**

YiVPN v1.0.14 tətbiqini quraşdırıb qoşulma düyməsini sıxmaq kifayətdir. Heç bir qeydiyyat, e-poçt və ya ödəniş kartı tələb olunmur; gündəlik 90 aktiv dəqiqə yalnız tunel aktiv olduqda hesablanır və hər gün saat 20:00 Bakı vaxtı (16:00 UTC) sıfırlanır.

**Q: 16 simvollu YIVP-XXXX-XXXX-XXXX aktivasiya kodunun adi hesabdan fərqi nədir?**

Bu kod şəxsi e-poçt ünvanına və ya parol paylaşımına ehtiyac olmadan istifadə olunur. İstər özünüz, istərsə də həmkarınız vasitəsilə əldə etdiyiniz 16 simvollu kodu tətbiqə daxil edərək dərhal YiPro rejimini aça bilərsiniz (istəyə bağlı Google OAuth və e-poçt/parol girişi də mövcuddur).

**Q: Bir YiPro abunəliyi eyni vaxtda neçə cihazda işləyir?**

Bir YiPro kodu ($2.99/ay, $6.99/rüb, $21.99/il) eyni vaxtda 3 cihazda aktiv qoşulmanı dəstəkləyir — məsələn, iş noutbuku, ev kompüteri və Android smartfon.

**Q: VPN aktiv olanda ABB Mobile, Birbank, m10 və myGov tətbiqləri niyə donmur?**

YiVPN daxilində açıq mənbəli singbox-smart-split qaydaları əvvəlcədən qurulub. Bu mexanizm yerli bankları, dövlət portallarını (.az zonası) və ev şəbəkəsini (RFC1918) birbaşa Aztelekom, CityNet, Azercell, Bakcell və ya Nar xətti ilə yönləndirir, yalnız beynəlxalq trafiki tuneldən keçirir.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [E-poçtsuz 16 simvollu aktivasiya kodu ilə giriş: $2.99/ay və eyni vaxtda 3 cihaz dəstəyi](https://yivpn.net/az/guides/aktivasiya-kodu-ile-qeydiyyatsiz-vpn-5-cihaz/)
- **Azərbaycan Guides Hub**: [https://yivpn.net/az/guides/](https://yivpn.net/az/guides/) · [RSS Feed](https://yivpn.net/az/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/az/download/?ref=github-guides](https://yivpn.net/az/download/?ref=github-guides)
- **Official Website (Azərbaycan)**: [https://yivpn.net/az/](https://yivpn.net/az/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
