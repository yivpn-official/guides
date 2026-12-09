# الفرق بين وضع Global TUN ووكيل النظام: لماذا لا تعمل تطبيقات الصوت وسطر الأوامر مع الـ VPN العادي؟

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/ar/vs/tun-vs-system-proxy/)**.

- **Language**: `ar` (العربية) · **Cluster**: `comparison` · **Updated**: `2026-12-09`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3) · yivpn-agent-cli v2.2.1
- **Keywords**: الفرق بين Global TUN ووكيل النظام, مشكلة Discord WebRTC VPN, تشغيل Docker وWSL2 مع VPN, أدوات سطر الأوامر CLI بروكسي, Smart Split UAE Pass أبشر نفاذ, yivpn-agent-cli v2.2.1

## Key Takeaways (TL;DR)

- وكيل النظام (HTTP/SOCKS5) يعمل على مستوى التطبيقات فقط؛ المتصفحات تلتزم به بينما تتجاهله تطبيقات الصوت WebRTC وDocker وWSL2 ومعظم أدوات سطر الأوامر.
- ينشئ وضع Global TUN في الطبقة الثالثة واجهة شبكة افتراضية (Wintun على ويندوز وutun على ماك وVpnService على أندرويد) لالتقاط TCP وUDP وDNS تلقائياً.
- يدمج YiVPN v1.0.14 نواة sing-box 1.14.3 أونلاين/أوفلاين بالكامل مع singbox-smart-split لإبقاء UAE Pass وأبشر ونفاذ وSTC Pay وEmirates NBD والراجحي على المسار المباشر.
- للمهام البرمجية المعزولة بدون TUN، يوفر yivpn-agent-cli v2.2.1 بروكسي محلياً على 127.0.0.1:10808 مع توقيع Ed25519، مع 90 دقيقة مجانية يومياً أو $2.99 شهرياً لـ 3 أجهزة متزامنة.

## Overview

يواجه المستخدمون والمطورون في منطقة الخليج مشكلة شائعة عند تشغيل بروكسي تقليدي: **المتصفح يعمل بسلاسة، لكن مكالمات الصوت في `Discord`، أو اجتماعات العمل السحابية، أو حاويات `Docker` و`WSL2`، أو أوامر `git` و`ssh` تتجمد أو تفشل**. يرجع هذا السلوك مباشرة إلى الفرق المعماري بين **وكيل النظام (`HTTP/SOCKS5 System Proxy`)** و**وضع `Layer-3 Global TUN`** المدمج في **`YiVPN v1.0.14`** عبر نواة `sing-box 1.14.3` العاملة **100% دون اتصال** عند التثبيت.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. مقارنة تقنية مباشرة: Global TUN مقابل وكيل النظام](https://yivpn.net/ar/vs/tun-vs-system-proxy/#tun-vs-system-proxy-matrix)
- [2. لماذا تتجاهل تطبيقات الصوت وDocker وWSL2 وكيل النظام؟](https://yivpn.net/ar/vs/tun-vs-system-proxy/#why-apps-bypass-system-proxy)
- [3. كيف يلتقط Global TUN حركة TCP وUDP وDNS مع Smart Split؟](https://yivpn.net/ar/vs/tun-vs-system-proxy/#global-tun-and-smart-split)
- [4. العزل البرمجي عبر yivpn-agent-cli v2.2.1 على 127.0.0.1:10808](https://yivpn.net/ar/vs/tun-vs-system-proxy/#isolated-cli-with-agent)
- [5. الحصة المجانية اليومية وخطة YiPro لـ 3 أجهزة متزامنة](https://yivpn.net/ar/vs/tun-vs-system-proxy/#free-quota-and-yipro)

## Copyable Diagnostic & Config Snippets

```bash
# تشغيل نفق معزول للطرفية مع مؤقت حماية autoRestoreWatchdog ومصادقة Ed25519 (~/.yivpn-agent/key.json)
npx -y @yivpn/agent-cli connect --auto-trial

# تمرير أمر محدد فقط عبر وكيل 127.0.0.1:10808 دون تفعيل Global TUN على النظام
HTTPS_PROXY=http://127.0.0.1:10808 ALL_PROXY=socks5h://127.0.0.1:10808 curl -I https://api.github.com
```

## Quick FAQ

**Q: لماذا يفتح المتصفح المواقع عبر VPN بينما تتوقف مكالمات Discord أو Docker أو Git في الطرفية؟**

لأن معظم برامج VPN الخفيفة أو وكيلات النظام تضبط بروكسي HTTP/SOCKS5 على إعدادات WinINet أو macOS فقط. المتصفح يقرأ هذا الإعداد، بينما تفتح محركات الصوت (WebRTC/UDP) وحاويات Docker وWSL2 وأدوات CLI مثل ssh وgit مقابس اتصال مباشرة تتجاهل وكيل النظام.

**Q: هل يبطئ وضع Global TUN الخدمات المحلية مثل أبشر أو UAE Pass أو التطبيقات البنكية؟**

لا، عند تفعيل Smart Split (singbox-smart-split) المدمج في نواة sing-box 1.14.3. يفحص YiVPN اسم النطاق وعنوان IP محلياً قبل خروج الحزم، فيمرّر UAE Pass وأبشر ونفاذ وSTC Pay وEmirates NBD ومصرف الراجحي مباشرة عبر اتصالك المحلي من e& أو du أو STC أو Ooredoo.

**Q: متى أستخدم yivpn-agent-cli على المنفذ 127.0.0.1:10808 بدلاً من تفعيل Global TUN؟**

استخدم yivpn-agent-cli v2.2.1 عند تشغيل سكربتات أتمتة أو وكلاء ذكاء اصطناعي أو أوامر curl وnpm معزولة على جهاز لا تريد تغيير جدول التوجيه فيه، أو عند ربطه بأداة MCP محلية، بينما يظل Global TUN هو الخيار الافتراضي للاستخدام اليومي الكامل.

**Q: ما توقيت تجديد الدقائق الـ 90 المجانية، وكم جهازاً يدعم اشتراك YiPro؟**

تُمنح 90 دقيقة اتصال نشط مجاناً يومياً بدون تسجيل أو بطاقة (يتوقف العداد عند الانفصال) وتتجدد الساعة 16:00 UTC أي 20:00 GST في الإمارات و19:00 AST في السعودية وقطر. باقة YiPro بسعر $2.99 شهرياً ($6.99/ربع سنوي أو $21.99/سنوياً) تدعم 3 أجهزة متزامنة برمز مجهول YIVP-XXXX-XXXX-XXXX.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [الفرق بين وضع Global TUN ووكيل النظام: لماذا لا تعمل تطبيقات الصوت وسطر الأوامر مع الـ VPN العادي؟](https://yivpn.net/ar/vs/tun-vs-system-proxy/)
- **العربية Guides Hub**: [https://yivpn.net/ar/guides/](https://yivpn.net/ar/guides/) · [RSS Feed](https://yivpn.net/ar/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/ar/download/?ref=github-guides](https://yivpn.net/ar/download/?ref=github-guides)
- **Official Website (العربية)**: [https://yivpn.net/ar/](https://yivpn.net/ar/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
