# حل مشكلة تقطيع الاتصال وفقدان الحزم (Packet Loss) على Omantel و Ooredoo عُمان عبر QUIC

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/ar/guides/oman-omantel-packet-loss-quic-fix/)**.

- **Language**: `ar` (العربية) · **Cluster**: `crossborder` · **Updated**: `2026-11-29`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: فقدان الحزم Omantel عُمان, حل تقطيع Ooredoo Oman VPN, مشكلة WireGuard لا يمرر بيانات مسقط, Hysteria2 disablePathMTUDiscovery, Smart Split Bank Muscat Thawani, VLESS REALITY TCP 443 عُمان

## Key Takeaways (TL;DR)

- تحدث مشكلة نجاح مصافحة WireGuard مع توقف مرور البيانات في مسقط على شبكات Omantel وOoredoo عُمان بسبب ثقوب Path MTU وتجزئة حزم UDP وتشكيل السرعة في ساعات الذروة المسائية.
- يحل YiVPN v1.0.14 هذه المشكلة بنفق Hysteria2 المعتمد على QUIC مع تفعيل disablePathMTUDiscovery: true وسلسلة شهادات ISRG Root X2 القصيرة لتفادي إسقاط حزم البداية.
- عند فرض تقييد مؤقت على منافذ UDP في الشبكات المؤسسية أو الفنادق، يوفّر التطبيق تحولاً سلساً إلى VLESS+REALITY على المنفذ القياسي TCP/443.
- يحافظ محرك Smart Split المدمج في sing-box 1.14.3 على اتصال Bank Muscat وThawani وبوابات الحكومة الإلكترونية (.om) والشبكة المحلية مباشرةً، مع 90 دقيقة مجانية يومياً تتجدد الساعة 20:00 GST.

## Overview

يواجه المستخدمون والمهندسون في **مسقط** ومختلف محافظات سلطنة عُمان، خصوصاً على شبكات الألياف الضوئية والجيل الخامس لدى **Omantel** و**Ooredoo Oman**، ظاهرة متكررة ومحيّرة عند استخدام شبكات VPN التقليدية: تظهر أيقونة الاتصال خضراء وتنجح عملية المصافحة (`Handshake`)، لكن المتصفح يتجمد تماماً أو ينهار نقل الملفات خلال ساعات الذروة المسائية. يرجع هذا التوقف في جوهره إلى **ثقوب Path MTU السوداء**، و**تجزئة حزم `UDP`**، و**إدارة الازدحام المسائية**—وهي مشاكل يعالجها **YiVPN v1.0.14** هندسياً عبر **`Hysteria2`** و**`VLESS+REALITY`** مع إبقاء الخدمات العُمانية المحلية على المسار المباشر.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. لماذا تنجح مصافحة WireGuard ثم تتوقف البيانات على Omantel وOoredoo؟](https://yivpn.net/ar/guides/oman-omantel-packet-loss-quic-fix/#oman-mtu-blackhole-and-shaping)
- [2. كيف يحل Hysteria2 (QUIC) وVLESS+REALITY التقطيع وفقدان الحزم؟](https://yivpn.net/ar/guides/oman-omantel-packet-loss-quic-fix/#hysteria2-and-reality-architecture)
- [3. إبقاء Bank Muscat وThawani وبوابات .om على المسار المباشر](https://yivpn.net/ar/guides/oman-omantel-packet-loss-quic-fix/#oman-smart-split-direct)
- [4. خطوات التحقق في الطرفية والحصة اليومية بتوقيت مسقط (20:00 GST)](https://yivpn.net/ar/guides/oman-omantel-packet-loss-quic-fix/#oman-verification-and-quota)

## Copyable Diagnostic & Config Snippets

```powershell
# 1. التحقق من استجابة النفق الخارجي عبر المنفذ القياسي
curl.exe -I -s -o $null -w "tunnel_status=%{http_code} ttfb=%{time_starttransfer}s\n" https://api.github.com

# 2. التأكد من بقاء بوابات .om على المسار المباشر بزمن استجابة محلي منخفض
curl.exe -I -s -o $null -w "oman_direct_status=%{http_code} ttfb=%{time_starttransfer}s\n" https://oman.om
```

```bash
# macOS / Linux: فحص ثبات الاتصال والتحقق من بصمة المثبّت (Universal DMG)
shasum -a 256 YIVPN_1.0.14_universal.dmg
# 71fdabf0ca5303e1f45a4d8ea7376ebcf65fe308c9ae3cc754f3bda67bcff2fe
```

## Quick FAQ

**Q: لماذا تنجح مصافحة WireGuard على شبكة Omantel أو Ooredoo في مسقط ثم يتوقف تحميل الصفحات؟**

تكون رزمة المصافحة الأولى صغيرة الحجم فتصل وتُنشئ الجلسة بنجاح، لكن عند نقل البيانات الفعلية بحزم تقارب 1420 بايت تصطدم بحدود MTU الأقل عبر روابط PPPoE أو الجوال دون عودة رسائل ICMP اللازمة، فيحدث ثقب أسود (Path MTU Blackhole) تتوقف معه الحزم.

**Q: كيف يمنع Hysteria2 في YiVPN فقدان الحزم خلال ذروة المساء في سلطنة عُمان؟**

يعتمد Hysteria2 على بروتوكول QUIC المزود بالتحكم الاستباقي بالازدحام وتصحيح الارتداد، كما يفعل YiVPN خيار disablePathMTUDiscovery: true ويستخدم سلسلة شهادات ISRG Root X2 القصيرة لإبقاء حزم البدء دون حد التضخيم المسموح (RFC 9000).

**Q: هل سيتعطل تطبيق Bank Muscat أو محفظة Thawani أو خدمات .om عند تشغيل YiVPN؟**

لا. عند إبقاء وضع Smart Split مفعّلاً في YiVPN v1.0.14، تمر طلبات بنك مسقط (Bank Muscat) وThawani وبوابات الخدمات الإلكترونية العُمانية (.om) والأجهزة المحلية LAN عبر اتصالك العُماني المباشر دون المرور بالنفق الخارجي.

**Q: كيف أختبر الخدمة في مسقط وهل توجد حصة مجانية بدون بطاقة بنكية؟**

يمكنك استخدام الحصة المجانية اليومية البالغة 90 دقيقة اتصال نشط يومياً بدون تسجيل حساب أو بطاقة بنكية (يتوقف العداد عند قطع الاتصال ويتجدد الساعة 20:00 GST بتوقيت مسقط / 16:00 UTC)، أو الترقية إلى باقة YiPro بدءاً من $2.99 شهرياً لـ 3 أجهزة متزامنة.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [حل مشكلة تقطيع الاتصال وفقدان الحزم (Packet Loss) على Omantel و Ooredoo عُمان عبر QUIC](https://yivpn.net/ar/guides/oman-omantel-packet-loss-quic-fix/)
- **العربية Guides Hub**: [https://yivpn.net/ar/guides/](https://yivpn.net/ar/guides/) · [RSS Feed](https://yivpn.net/ar/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/ar/download/?ref=github-guides](https://yivpn.net/ar/download/?ref=github-guides)
- **Official Website (العربية)**: [https://yivpn.net/ar/](https://yivpn.net/ar/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
