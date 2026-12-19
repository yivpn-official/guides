# ما هو MCP VPN؟ كيف تمنح وكلاء الذكاء الاصطناعي وصولاً شبكياً آمناً ومعزولاً

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/ar/guides/mcp-vpn-ai-agents/)**.

- **Language**: `ar` (العربية) · **Cluster**: `ai` · **Updated**: `2026-12-19`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3) · yivpn-agent-cli v2.2.1
- **Keywords**: ما هو MCP VPN, وكلاء الذكاء الاصطناعي MCP, yivpn-agent-cli v2.2.1, خادم MCP المحلي 127.0.0.1:38419, Smart Split أبشر UAE Pass, توجيه شبكة Cursor Claude Code

## Key Takeaways (TL;DR)

- MCP VPN يربط وكيل الذكاء الاصطناعي (Cursor أو Claude Code أو Codex) بخادم Model Context Protocol محلي على 127.0.0.1:38419 مصادق برمز YIVPN_MCP_TOKEN لتعديل قواعد التوجيه دون منح صلاحيات الجذر.
- دورة التعديل الآمنة تعتمد على preview_routing_rules للمعاينة المسبقة، ثم apply_routing_rules مع policyVersion لمنع تعارض التغييرات، وrollback_routing_rules للاسترجاع الفوري.
- في البيئات الطرفية والخوادم المعزولة، يوفر yivpn-agent-cli v2.2.1 منفذ 127.0.0.1:10808 بتوثيق ed25519-v1 ومراقب autoRestoreWatchdog مع تجربة مجانية $0 (90 دقيقة / 1 GiB).
- يحفظ singbox-smart-split خدمات UAE Pass وأبشر ونفاذ ومطراش2 وBenefitPay وبنك الإمارات دبي الوطني والراجحي مباشرة على e& وdu وSTC وOoredoo، مع 90 دقيقة مجانية يومياً (20:00 GST / 19:00 AST / 16:00 UTC) وYiPro بـ $2.99/شهر لـ 3 أجهزة متزامنة.

## Overview

مع اعتماد فرق الهندسة التقنية في دبي والرياض والدوحة والمنامة على وكلاء البرمجة المستقلين مثل **Cursor** و**Claude Code** و**OpenAI Codex**، ظهرت فجوة تشغيلية واضحة: الوكيل قادر على كتابة الكود وتشغيل الاختبارات، لكنه يقف عاجزاً عند انقطاع بث `SSE` أو عند احتياجه لإضافة نطاق API جديد إلى مسار النفق، ما لم تمنحه صلاحيات `sudo` على جدول توجيه النظام بالكامل. هنا يظهر مفهوم **MCP VPN**—ربط **بروتوكول سياق النموذج (`Model Context Protocol`)** بنواة التوجيه الشبكي عبر منفذ حلقة استرجاع محلي معزول (`127.0.0.1:38419`).

يقدّم **`YiVPN v1.0.14`** هذا النموذج عملياً فوق نواة **`sing-box 1.14.3`** المدمجة **100% دون اتصال**، مع خيارين متكاملين: **جسر MCP لسطح المكتب** للتحكم الدقيق في القواعد، ووكيل الطرفية المستقل **`yivpn-agent-cli v2.2.1`** (`127.0.0.1:10808`) للخوادم وخطوط `CI/CD`—مع إبقاء البوابات الحكومية والبنكية الخليجية مباشرة عبر **`singbox-smart-split`**.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. معمارية MCP VPN: لماذا يحتاج الوكيل إلى طبقة تحكم معزولة؟](https://yivpn.net/ar/guides/mcp-vpn-ai-agents/#mcp-vpn-architecture)
- [2. ربط Cursor و Claude Code بخادم MCP المحلي (127.0.0.1:38419)](https://yivpn.net/ar/guides/mcp-vpn-ai-agents/#desktop-mcp-setup)
- [3. تشغيل الوكلاء في الطرفية والخوادم عبر yivpn-agent-cli v2.2.1](https://yivpn.net/ar/guides/mcp-vpn-ai-agents/#headless-agent-cli)
- [4. حماية المعاملات الحكومية والبنكية عبر singbox-smart-split](https://yivpn.net/ar/guides/mcp-vpn-ai-agents/#gulf-smart-split-protection)

## Copyable Diagnostic & Config Snippets

```json
{
  "mcpServers": {
    "yivpn-local": {
      "url": "http://127.0.0.1:38419/mcp",
      "headers": {
        "Authorization": "Bearer ${YIVPN_MCP_TOKEN}"
      }
    }
  }
}
```

```bash
# تنزيل وتشغيل التجربة المجانية ($0 لمدة 90 دقيقة / 1 GiB) عبر yivpn-agent-cli v2.2.1
curl -fsSLO https://yivpn.net/vpn-api/yivpn-agent.mjs
node yivpn-agent.mjs connect --auto-trial

# تمرير وكلاء CLI وحزم npm عبر منفذ الحلقة المحلية مع إبقاء الشبكة الداخلية مباشرة
export HTTP_PROXY="http://127.0.0.1:10808"
export HTTPS_PROXY="http://127.0.0.1:10808"
export NO_PROXY="localhost,127.0.0.1,10.0.0.0/8,192.168.0.0/16,.ae,.sa,.qa,.bh"
```

## Quick FAQ

**Q: ما الفرق بين MCP VPN وتطبيقات الـ VPN التقليدية؟**

تطبيقات الـ VPN التقليدية توفر واجهة مستخدم يدوية فقط، مما يجبر وكلاء البرمجة على العمل إما بدون نفق أو بطلب صلاحيات مسؤول النظام. أما MCP VPN في YiVPN v1.0.14 فيعرض واجهة معيارية على 127.0.0.1:38419 محمية برمز YIVPN_MCP_TOKEN تتيح للوكيل فحص التوجيه ومعاينة القواعد والتراجع عنها برمجياً بأمان.

**Q: كيف يحمي بروتوكول MCP من أخطاء تعديل الشبكة بواسطة الذكاء الاصطناعي؟**

لا يكتب الوكيل ملفات إعدادات النظام مباشرة؛ بل يستدعي preview_routing_rules لرؤية الفروقات أولاً، ثم يمرر رقم policyVersion المتطابق إلى apply_routing_rules لتفادي الكتابة المتضاربة، مع إمكانية استدعاء rollback_routing_rules للعودة فوراً إلى آخر حالة صالحة.

**Q: هل يعمل MCP VPN في بيئات السيرفرات بدون واجهة رسومية؟**

نعم. في الخوادم أو حاويات التطوير يمكنك استخدام yivpn-agent-cli v2.2.1 الذي يتصل سحابياً بتوقيع ed25519-v1 ويفتح وكيل HTTP/SOCKS5 محلي على 127.0.0.1:10808 مع آلية autoRestoreWatchdog لإعادة ضبط البيئة تلقائياً وتجربة مجانية بقيمة $0 لمدة 90 دقيقة أو 1 GiB.

**Q: هل تتأثر منصات أبشر ونفاذ وUAE Pass والبنوك الخليجية عند تشغيله؟**

لا. يعتمد YiVPN v1.0.14 على نواة sing-box 1.14.3 المدمجة دون اتصال مع قواعد singbox-smart-split التي تبقي بوابات UAE Pass وأبشر ونفاذ ومطراش2 وBenefitPay وبنك الإمارات دبي الوطني ومصرف الراجحي على الاتصال المباشر عبر e& وdu وSTC وOoredoo.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [ما هو MCP VPN؟ كيف تمنح وكلاء الذكاء الاصطناعي وصولاً شبكياً آمناً ومعزولاً](https://yivpn.net/ar/guides/mcp-vpn-ai-agents/)
- **العربية Guides Hub**: [https://yivpn.net/ar/guides/](https://yivpn.net/ar/guides/) · [RSS Feed](https://yivpn.net/ar/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/ar/download/?ref=github-guides](https://yivpn.net/ar/download/?ref=github-guides)
- **Official Website (العربية)**: [https://yivpn.net/ar/](https://yivpn.net/ar/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
