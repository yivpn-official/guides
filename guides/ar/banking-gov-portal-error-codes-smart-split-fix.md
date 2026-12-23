# إصلاح أخطاء تطبيقات البنوك والخدمات الحكومية الخليجية عند تشغيل VPN: فحص تسرب DNS/WebRTC وضبط Smart Split

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/ar/guides/banking-gov-portal-error-codes-smart-split-fix/)**.

- **Language**: `ar` (العربية) · **Cluster**: `crossborder` · **Updated**: `2026-12-23`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3) · yivpn-agent-cli v2.2.1
- **Keywords**: إصلاح أخطاء أبشر UAE Pass VPN, خطأ تطبيقات البنوك الخليجية VPN, فحص تسرب DNS WebRTC الخليج, singbox-smart-split e& STC Ooredoo, مطراش2 BenefitPay بنك الإمارات دبي الوطني الراجحي, YiVPN v1.0.14 sing-box

## Key Takeaways (TL;DR)

- تعود معظم أخطاء جلسات UAE Pass وأبشر ونفاذ ومطراش2 وBenefitPay ومصرف الراجحي وبنك الإمارات دبي الوطني مع VPN إلى تعارض الموقع الجغرافي لعنوان IP أو تسرب DNS/WebRTC.
- يفصل محرك singbox-smart-split المدمج 100% دون اتصال داخل YiVPN v1.0.14 (نواة sing-box 1.14.3) النطاقات الحكومية والمصرفية الخليجية عبر الاتصال المباشر لشبكات e& وSTC وOoredoo.
- يمكنك فحص قواعد التوجيه أو التراجع عنها محلياً عبر منفذ MCP 127.0.0.1:38419 (preview_routing_rules وapply_routing_rules وrollback_routing_rules) أو أتمتة الفحص عبر yivpn-agent-cli v2.2.1.
- يوفر YiVPN 90 دقيقة نشطة مجاناً يومياً تتجدد عند 20:00 بتوقيت الإمارات / 19:00 السعودية (00:00 UTC+8) دون تسجيل، وتغطي باقات YiPro من $2.99/شهر حتى 3 أجهزة متزامنة.

## Overview

يواجه المستخدمون والمهندسون في الخليج العربي مشكلة تقنية متكررة عند تصفح الإنترنت عبر الشبكات العامة أو العمل عن بُعد: ظهور رسائل خطأ مفاجئة في **UAE Pass** و**أبشر** و**نفاذ** و**مطراش2 (Metrash2)** و**BenefitPay** وتطبيقات **بنك الإمارات دبي الوطني (Emirates NBD)** و**مصرف الراجحي** بمجرد تفعيل الـ VPN. هذه الأخطاء ليست أعطالاً في التطبيقات نفسها، بل نتيجة **تضارب IP الخروج** أو **تسرب `DNS` و`WebRTC`** أو **عدم ضبط استثناءات التوجيه**. يشرح هذا الدليل خطوات التشخيص الدقيق وإصلاح المسارات عبر **`YiVPN v1.0.14`** ونواة **`sing-box 1.14.3`** المدمجة كلياً دون اتصال.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. تشخيص رموز وأسباب أخطاء البنوك والبوابات الخليجية مع VPN](https://yivpn.net/ar/guides/banking-gov-portal-error-codes-smart-split-fix/#gulf-error-codes-diagnosis)
- [2. فحص تسرب DNS و WebRTC على شبكات e& و STC و Ooredoo](https://yivpn.net/ar/guides/banking-gov-portal-error-codes-smart-split-fix/#dns-webrtc-leak-audit)
- [3. ضبط singbox-smart-split واختيار Hysteria2 أم VLESS+REALITY](https://yivpn.net/ar/guides/banking-gov-portal-error-codes-smart-split-fix/#smart-split-protocol-tuning)
- [4. خطوات التطبيق الفوري وتجربة 90 دقيقة مجاناً لـ 3 أجهزة](https://yivpn.net/ar/guides/banking-gov-portal-error-codes-smart-split-fix/#apply-fix-and-plans)

## Copyable Diagnostic & Config Snippets

```bash
# 1. التحقق من خروج التصفح الدولي عبر نفق YiVPN وتشفير TLS
curl -s https://1.1.1.1/cdn-cgi/trace | grep -E "ip=|loc=|warp="

# 2. التأكد من حل نطاق محلي مباشر دون المرور عبر نفق أجنبي
nslookup absher.sa

# 3. اختبار وكيل الأتمتة المحلي yivpn-agent-cli v2.2.1 على المنفذ 10808 (اختياري للمطورين)
curl.exe -fsSL https://yivpn.net/vpn-api/yivpn-agent.mjs -o yivpn-agent.mjs
node yivpn-agent.mjs status
```

## Quick FAQ

**Q: ما السبب وراء ظهور خطأ انتهاء الجلسة أو عدم توفر الخدمة في UAE Pass أو أبشر أو مطراش2 أثناء تشغيل VPN؟**

تطابق هذه المنصات عنوان IP الخاص بالاتصال مع شبكة الاتصالات المحلية (e& أو du أو STC أو Ooredoo أو Batelco) ومع بيانات المصادقة الحيوية. عند تمرير الطلب عبر خادم أجنبي أو حدوث اختلاف بين DNS المحلي وعنوان IP الخرج، ترفض خوادم الحماية الجلسة لحماية الحساب.

**Q: كيف أتأكد من عدم وجود تسرب DNS أو WebRTC على شبكة e& أو STC أو Ooredoo؟**

عند تفعيل Layer-3 Global TUN في YiVPN v1.0.14، يتم توجيه استعلامات DNS غير المحلية داخل النفق المشفر عبر sing-box 1.14.3. يمكنك التحقق عبر الطرفية من تطابق مسار التوجيه لـ .ae و.sa و.qa و.bh مع المزود المحلي، مقابل خروج المواقع الدولية عبر النفق فقط.

**Q: ما الفرق بين Hysteria2 وVLESS+REALITY عند معالجة انقطاع تطبيقات البنوك والشبكات المقيدة؟**

يعتمد Hysteria2 على QUIC مع سلسلة شهادات ISRG Root X2 القصيرة وخيار disablePathMTUDiscovery وmode: auto لتفادي تقطع الجلسات على شبكات 5G، بينما يعمل VLESS+REALITY عبر TCP/443 Vision مع BBR وfq عندما تحظر شبكات الفنادق أو الشركات منافذ UDP.

**Q: كم جهازاً تدعمه باقة YiPro وهل أحتاج إلى بريد إلكتروني أو بطاقة ائتمان للتجربة؟**

لا يلزم بريد إلكتروني أو بطاقة للتجربة؛ يحصل كل جهاز على 90 دقيقة نشطة مجاناً يومياً تتوقف عند فصل الاتصال وتتجدد الساعة 20:00 بتوقيت الإمارات / 19:00 السعودية (00:00 UTC+8). وتغطي باقة YiPro ($2.99/شهر أو $6.99/ربع سنة أو $21.99/سنة) 3 أجهزة متزامنة، مع توفر IP سكني مخصص اختياري من $4.29/شهر.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [إصلاح أخطاء تطبيقات البنوك والخدمات الحكومية الخليجية عند تشغيل VPN: فحص تسرب DNS/WebRTC وضبط Smart Split](https://yivpn.net/ar/guides/banking-gov-portal-error-codes-smart-split-fix/)
- **العربية Guides Hub**: [https://yivpn.net/ar/guides/](https://yivpn.net/ar/guides/) · [RSS Feed](https://yivpn.net/ar/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/ar/download/?ref=github-guides](https://yivpn.net/ar/download/?ref=github-guides)
- **Official Website (العربية)**: [https://yivpn.net/ar/](https://yivpn.net/ar/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
