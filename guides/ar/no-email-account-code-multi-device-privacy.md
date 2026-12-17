# كود التفعيل بدون بريد إلكتروني أو رقم هاتف: كيف تحمي خصوصيتك على 3 أجهزة متزامنة في الخليج؟

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/ar/guides/no-email-account-code-multi-device-privacy/)**.

- **Language**: `ar` (العربية) · **Cluster**: `crossborder` · **Updated**: `2026-12-17`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3) · yivpn-agent-cli v2.2.1
- **Keywords**: VPN بدون بريد إلكتروني, كود تفعيل VPN مجهول, حماية الخصوصية على 3 أجهزة, VPN في الخليج e& du STC, استثناء UAE Pass أبشر نفاذ, YiVPN Smart Split

## Key Takeaways (TL;DR)

- الاعتماد على كود تفعيل مجهول مكوّن من 16 خانة (YIVP-XXXX-XXXX-XXXX) يزيل الحاجة لربط بريد إلكتروني أو رقم هاتف أو كلمة مرور، مما يقلص سطح انكشاف البيانات الشخصية على شبكات الخليج.
- تمنح باقة YiPro ($2.99 شهرياً، $6.99 فصلياً، $21.99 سنوياً، مع خيار IP سكني مخصص من $4.29/شهر) تشغيلاً متزامناً على 3 أجهزة (Windows / macOS / Android) من كود واحد دون تعقب هوية المستخدم.
- يحفظ محرك singbox-smart-split المدمج في نواة sing-box 1.14.3 اتصال خدمات UAE Pass وأبشر ونفاذ وMetrash2 وBenefitPay مباشرة عبر e& وdu وSTC وMobily وZain وOoredoo.
- يمكن البدء فوراً دون أي تسجيل عبر 90 دقيقة نشطة مجانية يومياً (تتوقف عند قطع الاتصال وتُعاد الساعة 20:00 GST / 19:00 AST / 18:00 EET / 16:00 UTC).

## Overview

تطلب معظم خدمات VPN التقليدية إنشاء حساب عبر **البريد الإلكتروني** أو **رقم الهاتف** قبل السماح بأي اتصال، ما يربط هوية المستخدم الرقمية بمزود النفق من الدقيقة الأولى. في المقابل، يعتمد **YiVPN v1.0.14** (المبني على نواة **`sing-box 1.14.3` المدمجة 100% دون اتصال**) على نموذج **تقليل البيانات (`Data Minimization`)**: تبدأ فوراً عبر **90 دقيقة نشطة مجانية يومياً بدون تسجيل**، وعند الترقية إلى **`YiPro`** تحصل على كود تفعيل مجهول من 16 خانة بصيغة `YIVP-XXXX-XXXX-XXXX` يغطي **3 أجهزة متزامنة** عبر شبكات **`e&`** و**`du`** و**`STC`** و**`Mobily`** و**`Zain`** و**`Ooredoo`** دون المساس بخدمات **`UAE Pass`** و**`أبشر`** و**`نفاذ`** و**`Metrash2`** و**`BenefitPay`**.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. لماذا يزيد البريد الإلكتروني ورقم الهاتف سطح المخاطر الرقمية؟](https://yivpn.net/ar/guides/no-email-account-code-multi-device-privacy/#why-no-email-matters)
- [2. مقارنة الخصوصية وتعدد الأجهزة في الخليج](https://yivpn.net/ar/guides/no-email-account-code-multi-device-privacy/#gulf-privacy-matrix)
- [3. إدارة 3 أجهزة متزامنة وإبقاء الخدمات الحكومية الخليجية مباشرة](https://yivpn.net/ar/guides/no-email-account-code-multi-device-privacy/#three-devices-smart-split)
- [4. خطوات التفعيل الآمن والتحقق عبر الطرفية](https://yivpn.net/ar/guides/no-email-account-code-multi-device-privacy/#activation-and-verification)

## Copyable Diagnostic & Config Snippets

```bash
# التحقق من حالة الوكيل المحلي وأداء المصادقة في yivpn-agent-cli v2.2.1
npx https://yivpn.net/vpn-api/yivpn-agent.mjs status --json
curl -I -x socks5h://127.0.0.1:10808 https://api.github.com
```

## Quick FAQ

**Q: لماذا يُعد كود التفعيل المجهول (YIVP-XXXX-XXXX-XXXX) أفضل من التسجيل بالبريد الإلكتروني أو رقم الهاتف؟**

ربط حساب VPN ببريد إلكتروني شخصي أو رقم هاتف يخلق رابطاً دائماً بين هويتك الحقيقية وسجلات الفوترة والأجهزة المتصلة. استخدام كود من 16 خانة بصيغة YIVP-XXXX-XXXX-XXXX يفصل الاشتراك عن أي بيانات تعريف شخصية ويكتفي بمصادقة الجلسة عبر الكود نفسه.

**Q: كم عدد الأجهزة التي يدعمها كود YiPro في الوقت نفسه؟**

يدعم كود YiPro الواحد ($2.99 شهرياً أو $6.99 لكل 3 أشهر أو $21.99 سنوياً) حتى 3 أجهزة متزامنة عبر أنظمة Windows وmacOS وAndroid، مع إمكانية إضافة عنوان IP سكني مخصص ابتداءً من $4.29 شهرياً عند الحاجة.

**Q: هل يتعطل تطبيق أبشر أو نفاذ أو UAE Pass أو Metrash2 أو BenefitPay عند تفعيل الحماية؟**

لا. يدمج YiVPN v1.0.14 نواة sing-box 1.14.3 بالكامل دون اتصال مع قواعد singbox-smart-split على مستوى النطاقات، فتخرج بوابات أبشر ونفاذ وUAE Pass وMetrash2 وBenefitPay والبنوك الخليجية مباشرة عبر عنوان IP المحلي للشبكة.

**Q: كيف تعمل الحصة المجانية اليومية ومتى تتجدد في دول الخليج ومصر؟**

يمنحك التطبيق 90 دقيقة استخدام نشط يومياً بدون تسجيل أو بريد إلكتروني أو بطاقة بنكية، ويتوقف العداد فور قطع الاتصال. وتتجدد الحصة كل يوم الساعة 20:00 بتوقيت الإمارات وعُمان (GST)، أي 19:00 بتوقيت السعودية وقطر والبحرين والكويت (AST)، و18:00 بتوقيت القاهرة (EET)، الموافق 16:00 UTC.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [كود التفعيل بدون بريد إلكتروني أو رقم هاتف: كيف تحمي خصوصيتك على 3 أجهزة متزامنة في الخليج؟](https://yivpn.net/ar/guides/no-email-account-code-multi-device-privacy/)
- **العربية Guides Hub**: [https://yivpn.net/ar/guides/](https://yivpn.net/ar/guides/) · [RSS Feed](https://yivpn.net/ar/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/ar/download/?ref=github-guides](https://yivpn.net/ar/download/?ref=github-guides)
- **Official Website (العربية)**: [https://yivpn.net/ar/](https://yivpn.net/ar/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
