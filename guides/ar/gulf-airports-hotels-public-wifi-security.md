# أمان شبكات الواي فاي العامة في مطارات دبي والدوحة والرياض والفنادق: دليل الحماية العملية

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/ar/guides/gulf-airports-hotels-public-wifi-security/)**.

- **Language**: `ar` (العربية) · **Cluster**: `crossborder` · **Updated**: `2026-12-11`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: أمان الواي فاي مطار دبي, حماية شبكات الفنادق الخليج, VPN مطار حمد الرياض, Smart Split UAE Pass أبشر, Hysteria2 VLESS REALITY, YiVPN الواي فاي العام

## Key Takeaways (TL;DR)

- في مطارات دبي (DXB) وحمد الدولي بالدوحة (DOH) والملك خالد بالرياض (RUH) والفنادق، أتمّ تسجيل الدخول عبر بوابة الدخول (Captive Portal) أولاً قبل تفعيل Global TUN في YiVPN v1.0.14.
- يوفر YiVPN حماية شاملة على مستوى النظام عبر نواة sing-box 1.14.3 المدمجة 100% دون اتصال، مع منع تسرب DNS وWebRTC على شبكات e& وdu وOoredoo وSTC وMobily.
- يتجاوز بروتوكول Hysteria2 (سلسلة شهادات ISRG Root X2 القصيرة + disablePathMTUDiscovery) تقطع حزم QUIC في المقاهي والمطارات، بينما يضمن VLESS+REALITY (TCP/443) الاستقرار عند تقييد UDP في الفنادق.
- تحافظ قواعد Smart Split على مسار UAE Pass وأبشر ونفاذ ومطراش2 وSTC Pay وبنك الإمارات دبي الوطني مباشراً، مع 90 دقيقة مجانية يومياً بدون تسجيل (تتجدد 20:00 الإمارات / 19:00 السعودية) أو YiPro بـ $2.99/شهر حتى 3 أجهزة متزامنة.

## Overview

يعتمد رجال الأعمال والمسافرون يومياً على شبكات الواي فاي العامة في **مطار دبي الدولي (DXB)** و**مطار حمد الدولي بالدوحة (DOH)** و**مطار الملك خالد الدولي بالرياض (RUH)**، إضافة إلى فنادق الخمس نجوم والمقاهي العاملة عبر مزودي **`e&` (اتصالات)** و**`du`** و**`Ooredoo`** و**`STC`** و**`Mobily`**. ورغم سرعة هذه الشبكات، تبقى الجلسات غير المشفرة عرضة لتتبع استعلامات `DNS` أو اعتراض حركة التطبيقات المحلية. يقدم **`YiVPN v1.0.14`** حماية عملية متكاملة عبر نواة `sing-box 1.14.3` المدمجة 100% دون اتصال مع **`Global TUN`** و**`Smart Split`**.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. الترتيب الصحيح للاتصال: بوابة الدخول (Captive Portal) قبل Global TUN](https://yivpn.net/ar/guides/gulf-airports-hotels-public-wifi-security/#captive-portal-login-order)
- [2. ثبات Hysteria2 مقابل تقييد UDP في الفنادق (VLESS+REALITY)](https://yivpn.net/ar/guides/gulf-airports-hotels-public-wifi-security/#hysteria2-vs-hotel-udp-throttling)
- [3. منع تسرب DNS و WebRTC وحماية جلسات العمل](https://yivpn.net/ar/guides/gulf-airports-hotels-public-wifi-security/#dns-webrtc-leak-protection)
- [4. Smart Split في الخليج: استمرار UAE Pass وأبشر ومطراش2 والبنوك](https://yivpn.net/ar/guides/gulf-airports-hotels-public-wifi-security/#smart-split-gulf-apps)

## Copyable Diagnostic & Config Snippets

```bash
# التحقق من مسار الاتصال وحالة الوكيل المحلي في YiVPN أثناء السفر
yivpn-agent-cli status --json
curl -I -x socks5h://127.0.0.1:10808 https://api.github.com
```

## Quick FAQ

**Q: لماذا يفشل الاتصال بالإنترنت عند تفعيل VPN قبل صفحة تسجيل الدخول في المطار أو الفندق؟**

شبكات المطارات مثل DXB وDOH وRUH والفنادق تستخدم بوابة دخول (Captive Portal) تحجب الترافيك الخارجي حتى توافق على الشروط أو تدخل رقم الغرفة. يجب إبقاء VPN متوقفاً لإتمام صفحة البوابة عبر IP المحلي، ثم تفعيل Global TUN فوراً بعد ظهور الاتصال.

**Q: ماذا أفعل إذا كانت شبكة الفندق الفاخر تقيّد منافذ UDP؟**

يعتمد YiVPN v1.0.14 على نواة sing-box 1.14.3 التي تجمع بين Hysteria2 (UDP/QUIC) وVLESS+REALITY عبر منفذ TCP/443 القياسي. إذا واجهت تقييداً لـ UDP في شبكة الفندق، يتحول الاتصال بسلاسة إلى VLESS+REALITY دون انقطاع جلسات العمل.

**Q: هل يمنع Smart Split تعطل UAE Pass وأبشر ونفاذ ومطراش2 في المطار؟**

نعم. تُبقي قواعد singbox-smart-split هذه المنصات الحكومية والمصرفية مثل STC Pay وبنك الإمارات دبي الوطني على الاتصال المباشر (DIRECT) عبر شبكة المطار أو الشريحة المحلية، فلا تتعطل رسائل التحقق أو الجلسات الأمنية.

**Q: كم جهازاً يدعم اشتراك YiPro وما تكلفة التجربة اليومية؟**

تحصل يومياً على 90 دقيقة مجانية بدون تسجيل أو بطاقة بنكية (تتجدد الساعة 20:00 بتوقيت الإمارات / 19:00 بتوقيت السعودية)، وتغطي باقة YiPro بسعر $2.99/شهر ($6.99/ربع سنوي، $21.99/سنوياً) حتى 3 أجهزة متزامنة.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [أمان شبكات الواي فاي العامة في مطارات دبي والدوحة والرياض والفنادق: دليل الحماية العملية](https://yivpn.net/ar/guides/gulf-airports-hotels-public-wifi-security/)
- **العربية Guides Hub**: [https://yivpn.net/ar/guides/](https://yivpn.net/ar/guides/) · [RSS Feed](https://yivpn.net/ar/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/ar/download/?ref=github-guides](https://yivpn.net/ar/download/?ref=github-guides)
- **Official Website (العربية)**: [https://yivpn.net/ar/](https://yivpn.net/ar/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
