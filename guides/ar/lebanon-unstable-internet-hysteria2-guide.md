# أفضل بروتوكول VPN للإنترنت غير المستقر والـ 4G المتذبذب في لبنان (Ogero و Alfa و Touch)

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/ar/guides/lebanon-unstable-internet-hysteria2-guide/)**.

- **Language**: `ar` (العربية) · **Cluster**: `crossborder` · **Updated**: `2026-12-05`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: VPN لبنان, Ogero packet loss, Alfa Touch 4G VPN, Hysteria2 QUIC لبنان, VLESS REALITY TCP 443, YiVPN التوجيه الذكي

## Key Takeaways (TL;DR)

- تبديل التغذية الكهربائية وأبراج 4G على شبكات Ogero و Alfa و Touch يسبب فقدان حزم مرتفعاً وتأرجحاً (Jitter) يؤدي إلى تجمّد اتصالات VPN المعتمدة على TCP.
- يعتمد YiVPN v1.0.14 على نواة sing-box 1.14.3 المدمجة دون اتصال مع Hysteria2 (سلسلة شهادات ISRG Root X2 القصيرة و disablePathMTUDiscovery: true و mode: auto) لتعافي الجلسات السريع.
- عند تقييد منفذ UDP على بعض الراوترات أو شبكات المكاتب، ينتقل العميل تلقائياً إلى VLESS+REALITY عبر TCP/443 (Vision و TLS 1.3).
- يتيح التوجيه الذكي (Smart Split) إبقاء نطاقات .lb والمحافظ والبنوك اللبنانية على الاتصال المباشر، مع 90 دقيقة مجانية يومياً تُعاد تصفيرها عند 18:00 EET (16:00 UTC) وخطة YiPro بسعر $2.99/mo لثلاثة أجهزة متزامنة.

## Overview

يعاني العاملون عن بُعد والمطورون في لبنان من تحدٍّ شبكي يومي لا يقتصر على بطء السرعة، بل يتركز في **تذبذب الاستقرار وفقدان الحزم (Packet Loss)** أثناء انتقال أبراج **Alfa** و **Touch 4G** أو تذبذب خطوط **Ogero** DSL والألياف الضوئية عند تبديل اشتراكات الكهرباء والمولدات. في هذه البيئة، تنهار أنفاق VPN التقليدية القائمة على TCP بسبب ظاهرة اختناق الطابور (Head-of-Line Blocking). يعالج **YiVPN v1.0.14** هذه المشكلة عبر حزمة **sing-box 1.14.3** المدمجة بالكامل دون اتصال، بالجمع بين **Hysteria2** المقاوم لفقدان الحزم والانتقال التلقائي إلى **VLESS+REALITY** على منفذ `TCP/443`.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. تشخيص انقطاع الشبكة على Ogero و Alfa و Touch](https://yivpn.net/ar/guides/lebanon-unstable-internet-hysteria2-guide/#lebanon-network-diagnostics)
- [2. كيف يحافظ Hysteria2 على استقرار الاتصال عبر QUIC](https://yivpn.net/ar/guides/lebanon-unstable-internet-hysteria2-guide/#hysteria2-quic-recovery)
- [3. التوجيه الذكي Smart Split للبنوك والمحافظ اللبنانية](https://yivpn.net/ar/guides/lebanon-unstable-internet-hysteria2-guide/#smart-split-lebanon-local)
- [4. الباقة المجانية اليومية وخطط YiPro للأفراد والفرق](https://yivpn.net/ar/guides/lebanon-unstable-internet-hysteria2-guide/#plans-free-and-yipro)

## Copyable Diagnostic & Config Snippets

```json
{
  "type": "hysteria2",
  "server_port": 443,
  "tls": {
    "enabled": true,
    "alpn": ["h3"],
    "certificate_chain": "ISRG Root X2 (short chain)"
  },
  "quic": {
    "disablePathMTUDiscovery": true,
    "mode": "auto"
  }
}
```

```bash
# التحقق من استقرار الحزم وفحص زمن الوصول عبر الوكيل المحلي 127.0.0.1:10808
curl -x http://127.0.0.1:10808 -I --connect-timeout 5 https://api.github.com

# اختبار بقاء البوابات اللبنانية على المسار المباشر دون مرور بالنفق
curl -I --noproxy "*" https://www.ogero.gov.lb
```

## Quick FAQ

**Q: لماذا ينقطع اتصال VPN التقليدي عند التبديل بين راوتر Ogero وبيانات 4G من Alfa أو Touch؟**

تعتمد العديد من بروتوكولات VPN القديمة على جلسات TCP مفردة تتأثر بتباطؤ إعادة الإرسال (Head-of-Line Blocking) وتغير عنوان IP المحلي عند تبديل الأبراج أو عودة الكهرباء. في المقابل، يستخدم Hysteria2 بروتوكول QUIC المصمم لاستيعاب فقدان الحزم واستئناف الجلسات بسرعة.

**Q: ما فائدة تفعيل disablePathMTUDiscovery: true وسلسلة ISRG Root X2 القصيرة في لبنان؟**

في بعض بوابات DSL والـ 4G يتم حجب رسائل ICMP الخاصة باكتشاف حجم الحزمة (Path MTU)، ما يسبب ثقوباً صامتة في التوجيه. تعطيل Path MTU Discovery وتقليص حجم شهادة المصافحة عبر سلسلة ISRG Root X2 القصيرة يضمنان مرور رزم البداية بسلاسة ضمن حدود التضخيم.

**Q: هل يؤثر تشغيل YiVPN على تطبيقات الدفع والبنوك اللبنانية مثل Whish Money أو OMT Pay؟**

لا، بفضل قواعد singbox-smart-split المدمجة، تخرج نطاقات .lb والمحافظ الإلكترونية والبنوك المحلية مباشرة عبر مزود الخدمة اللبناني دون المرور بالنفق المشفر.

**Q: كيف تعمل الباقة المجانية اليومية ومدفوعات YiPro بدون تسجيل حساب؟**

يمنحك YiVPN 90 دقيقة نشطة يومياً بدون بريد إلكتروني أو بطاقة مصرفية (يتوقف العداد عند قطع الاتصال ويعاد ضبطه يومياً الساعة 18:00 EET / 16:00 UTC). أما خطة YiPro فتبدأ من $2.99/mo ($6.99/quarter أو $21.99/yr) عبر كود تفعيل مجهول الهوية YIVP-XXXX-XXXX-XXXX لـ 3 أجهزة متزامنة.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [أفضل بروتوكول VPN للإنترنت غير المستقر والـ 4G المتذبذب في لبنان (Ogero و Alfa و Touch)](https://yivpn.net/ar/guides/lebanon-unstable-internet-hysteria2-guide/)
- **العربية Guides Hub**: [https://yivpn.net/ar/guides/](https://yivpn.net/ar/guides/) · [RSS Feed](https://yivpn.net/ar/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/ar/download/?ref=github-guides](https://yivpn.net/ar/download/?ref=github-guides)
- **Official Website (العربية)**: [https://yivpn.net/ar/](https://yivpn.net/ar/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
