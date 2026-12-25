# دليل أمان واي فاي الفنادق والمطارات في الخليج (DXB وDOH وRUH): بوابات الدخول وSmart Split وبروتوكولات الطوارئ

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/ar/guides/year-end-gulf-travel-hotel-wifi-vpn-guide/)**.

- **Language**: `ar` (العربية) · **Cluster**: `crossborder` · **Updated**: `2026-12-25`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3) · yivpn-agent-cli v2.2.1
- **Keywords**: واي فاي مطارات الخليج VPN, أمان واي فاي فنادق دبي والرياض والدوحة, Captive Portal VPN الخليج, UAE Pass أبشر نفاذ مطراش2 Smart Split, VLESS REALITY حظر UDP الفنادق, YiVPN v1.0.14 sing-box

## Key Takeaways (TL;DR)

- في مطارات DXB وDOH وRUH والفنادق، أتمّ مصادقة بوابة الدخول (Captive Portal) أولاً قبل تشغيل النفق المشفر لتجنب تعليق صفحة التحقق.
- يعتمد YiVPN v1.0.14 على نواة sing-box 1.14.3 المدمجة 100% دون اتصال، ما يمنع فشل التنزيل الأولي على شبكات التجوال أو نقاط الاتصال المقيدة.
- تبقي قواعد singbox-smart-split تطبيقات UAE Pass وأبشر ونفاذ ومطراش2 وBenefitPay وEmirates NBD وAl Rajhi على الاتصال المباشر (DIRECT) عبر e& وdu وSTC وOoredoo.
- تتوفر 90 دقيقة نشطة مجاناً يومياً تتجدد عند 20:00 بتوقيت الإمارات / 19:00 السعودية (00:00 UTC+8)، وتغطي باقة YiPro 3 أجهزة متزامنة من $2.99/شهر ($21.99/سنة).

## Overview

تشهد مطارات الخليج الرئيسية مثل **مطار دبي الدولي (`DXB`)** و**مطار حمد الدولي (`DOH`)** و**مطار الملك خالد بالرياض (`RUH`)** والفنادق التجارية ذروة ازدحام في نهاية العام، حيث يضطر المسافرون والمهندسون إلى استخدام شبكات `Wi-Fi` عامة ومشتركة لإدارة الاجتماعات والمعاملات الحساسة. يجمع هذا الدليل العملي خطوات تشغيل **`YiVPN v1.0.14`** (المزود بنواة **`sing-box 1.14.3`** المدمجة **`100%`** دون اتصال) من لحظة مصادقة بوابة الفندق حتى الحفاظ على استقرار **UAE Pass** و**أبشر** و**نفاذ** و**مطراش2** و**BenefitPay** و**Emirates NBD** و**Al Rajhi** عبر شبكات **`e&`** و**`du`** و**`STC`** و**`Ooredoo`**. يبدأ كل جهاز بحصة **90 دقيقة نشطة مجاناً يومياً** دون تسجيل أو بطاقة (تتوقف عند قطع الاتصال وتتجدد الساعة `20:00 بتوقيت الإمارات / 19:00 السعودية (00:00 UTC+8)`), مع إمكانية الترقية إلى باقة **`YiPro`** لتشغيل **3 أجهزة متزامنة** بسعر **`$2.99/شهر`** (`$6.99/ربع سنة` أو `$21.99/سنة`).

## Full Guide Outline (Deep Links to yivpn.net)

- [1. ترتيب المصادقة الصحيح لبوابات الدخول (Captive Portal) في DXB و DOH و RUH](https://yivpn.net/ar/guides/year-end-gulf-travel-hotel-wifi-vpn-guide/#captive-portal-workflow)
- [2. إبقاء UAE Pass وأبشر والبنوك الخليجية على المسار المباشر (Smart Split)](https://yivpn.net/ar/guides/year-end-gulf-travel-hotel-wifi-vpn-guide/#gulf-smart-split-direct)
- [3. التبديل بين Hysteria2 و VLESS+REALITY عند حظر الفنادق لمنافذ UDP](https://yivpn.net/ar/guides/year-end-gulf-travel-hotel-wifi-vpn-guide/#hotel-udp-fallback)
- [4. الأتمتة عبر MCP و yivpn-agent-cli وإدارة 3 أجهزة متزامنة](https://yivpn.net/ar/guides/year-end-gulf-travel-hotel-wifi-vpn-guide/#cli-mcp-and-plans)

## Copyable Diagnostic & Config Snippets

```bash
# 1. التحقق من خروج الاتصال الدولي عبر نفق YiVPN المشفر
curl --noproxy "*" -s https://1.1.1.1/cdn-cgi/trace | grep -E "ip=|loc=|tls="

# 2. التحقق من بقاء حل النطاقات الحكومية والمصرفية محلياً عبر Smart Split
nslookup absher.sa
nslookup uaepass.ae
```

```bash
# فحص حالة الوكيل المحلي والاتصال عبر المنفذ 10808 أثناء السفر
yivpn-agent-cli status --json
curl -fsSL -x socks5h://127.0.0.1:10808 https://api.github.com/zen
```

## Quick FAQ

**Q: لماذا لا تظهر صفحة تسجيل الدخول في واي فاي مطار دبي أو الدوحة أو الفندق عند تشغيل VPN؟**

تعيد بوابات الدخول (Captive Portals) توجيه طلبات HTTP غير المشفرة إلى عنوان بوابة محلي قبل منحك صلاحية الإنترنت. عند تشغيل VPN مسبقاً، يحاول النفق إرسال هذه الحزم إلى الخارج فتفشل المصادقة. أوقف النفق مؤقتاً حتى تتصل بالبوابة، ثم فعّل YiVPN فوراً.

**Q: ماذا أفعل إذا حظر الفندق أو المطار بروتوكول UDP أو أبطأ الاتصال؟**

يدعم YiVPN v1.0.14 التبديل الفوري من Hysteria2 (المزود بشهادة ISRG Root X2 وdisablePathMTUDiscovery وmode: auto) إلى VLESS+REALITY على منفذ TCP/443 Vision المدعوم بـ BBR وfq ومخزن مؤقت 32 MiB لتجاوز تقييد UDP بسلاسة.

**Q: هل تتوقف تطبيقات UAE Pass أو أبشر أو مطراش2 أو BenefitPay أثناء السفر داخل الخليج؟**

لا، لأن singbox-smart-split يوجه نطاقات الخدمات الحكومية والمصرفية الخليجية مثل UAE Pass وأبشر ونفاذ ومطراش2 وBenefitPay وEmirates NBD وAl Rajhi مباشرة عبر شريحة e& أو du أو STC أو Ooredoo، ويمكن مراجعة أخطاء البنوك في دليلنا المخصص.

**Q: كم جهازاً تدعمه الباقة المدفوعة وهل يتطلب الوضع المجاني بطاقة ائتمان؟**

الوضع المجاني (90 دقيقة نشطة يومياً، يتوقف عند قطع الاتصال ويتجدد 20:00 بتوقيت الإمارات / 19:00 السعودية) لا يحتاج تسجيلاً أو بطاقة. وتغطي باقة YiPro ($2.99/شهر، $6.99/ربع سنة، $21.99/سنة) 3 أجهزة متزامنة مع IP سكني مخصص اختياري من $4.29/شهر.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [دليل أمان واي فاي الفنادق والمطارات في الخليج (DXB وDOH وRUH): بوابات الدخول وSmart Split وبروتوكولات الطوارئ](https://yivpn.net/ar/guides/year-end-gulf-travel-hotel-wifi-vpn-guide/)
- **العربية Guides Hub**: [https://yivpn.net/ar/guides/](https://yivpn.net/ar/guides/) · [RSS Feed](https://yivpn.net/ar/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/ar/download/?ref=github-guides](https://yivpn.net/ar/download/?ref=github-guides)
- **Official Website (العربية)**: [https://yivpn.net/ar/](https://yivpn.net/ar/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
