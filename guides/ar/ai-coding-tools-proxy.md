# إعداد ChatGPT و Claude و Cursor للمطورين والشركات في الخليج بدون حظر IP مع خادم MCP محلي

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/ar/guides/ai-coding-tools-proxy/)**.

- **Language**: `ar` (العربية) · **Cluster**: `ai` · **Updated**: `2026-12-07`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3) · yivpn-agent-cli v2.2.1
- **Keywords**: إعداد Cursor في الخليج, تجاوز حظر IP Claude Code, خادم MCP محلي YiVPN, Smart Split أبشر UAE Pass, yivpn-agent-cli المطورين, sing-box 1.14.3

## Key Takeaways (TL;DR)

- أدوات البرمجة بالذكاء الاصطناعي (Cursor وClaude Code وOpenAI Codex) تتجاهل غالباً إعدادات بروكسي النظام التقليدي؛ لذا يلتقط وضع Global TUN في YiVPN v1.0.14 جميع الحزم عبر نواة sing-box 1.14.3 المدمجة 100% دون اتصال.
- الوضع B (سطح المكتب) يربط خادم MCP المحلي على 127.0.0.1:38419 مع رمز YIVPN_MCP_TOKEN لتشغيل preview_routing_rules وapply_routing_rules (مع policyVersion) وrollback_routing_rules بأمان.
- الوضع A يتيح عبر yivpn-agent-cli v2.2.1 بوابة محلية على 127.0.0.1:10808 مع autoRestoreWatchdog وتجربة مجانية $0 لمدة 90 دقيقة / 1 GiB، بينما يُبقي Smart Split خدمات UAE Pass وأبشر ونفاذ وSTC Pay وبنك الإمارات دبي الوطني ومصرف الراجحي على المسار المباشر.
- تتوفر 90 دقيقة نشطة مجاناً يومياً دون تسجيل (تتجدد 20:00 GST / 19:00 AST / 16:00 UTC)، ويدعم اشتراك YiPro ($2.99 شهرياً، $6.99 ربع سنوي، $21.99 سنوياً، مع خيار IP سكني مخصص من $4.29/شهر) 3 أجهزة متزامنة.

## Overview

يواجه المطورون والفرق التقنية في الإمارات والسعودية عبر شبكات **e&** و**du** و**STC** و**Mobily** و**Zain** تحدياً مزدوجاً عند تشغيل **ChatGPT** و**Claude Code** و**Cursor** و**OpenAI Codex**: تقطع جلسات `SSE` أو حظر الـ `IP` المشترك من جهة، وتوقف التطبيقات الحكومية والبنكية المحلية عند تشغيل أي VPN تقليدي من جهة أخرى. يحل **`YiVPN v1.0.14`** هذه المشكلة بنواة `sing-box 1.14.3` المدمجة 100% دون اتصال عبر وضع **`Global TUN` + خادم MCP المحلي (`127.0.0.1:38419`)** أو وضع الطرفية **`yivpn-agent-cli v2.2.1` (`127.0.0.1:10808`)**، مع إبقاء `UAE Pass` و`أبشر` و`نفاذ` و`STC Pay` والبنوك الخليجية على الاتصال المباشر.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. معمارية الوضعين A و B: الطرفية المستقلة أم Global TUN مع خادم MCP؟](https://yivpn.net/ar/guides/ai-coding-tools-proxy/#mode-a-vs-mode-b-architecture)
- [2. تشغيل الوضع B: Global TUN وربط خادم MCP المحلي في Cursor و Claude Code](https://yivpn.net/ar/guides/ai-coding-tools-proxy/#mode-b-desktop-mcp)
- [3. الوضع A للطرفية والخوادم عبر yivpn-agent-cli v2.2.1](https://yivpn.net/ar/guides/ai-coding-tools-proxy/#mode-a-agent-cli)
- [4. Smart Split في الخليج: استقرار الخدمات الحكومية والبنكية دون انقطاع](https://yivpn.net/ar/guides/ai-coding-tools-proxy/#gulf-smart-split-direct)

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
# تشغيل التجربة المجانية ($0 لـ 90 دقيقة / 1 GiB) على 127.0.0.1:10808
node yivpn-agent.mjs connect --auto-trial

# توجيه أدوات الذكاء الاصطناعي و Git و npm مع استثناء الشبكة المحلية والخليج
export HTTP_PROXY="http://127.0.0.1:10808"
export HTTPS_PROXY="http://127.0.0.1:10808"
export NO_PROXY="localhost,127.0.0.1,::1,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16,.ae,.sa"

claude --version
```

## Quick FAQ

**Q: لماذا يتعرض حساب Claude أو Cursor لتقييد IP على شبكات الشركات أو مزودي الخليج؟**

تنتج قيود IP غالباً عن تبدّل عناوين CGNAT المشتركة على شبكات e& وdu في الإمارات أو STC وMobily وZain في السعودية، أو عند مشاركة عقدة VPN عامة مزدحمة. استخدام نفق YiVPN المستقر مع خيار IP سكني مخصص ($4.29/شهر) يمنع تذبذب الموقع الجغرافي ويحافظ على استقرار جلسات التطوير.

**Q: ما الفرق بين الوضع A (yivpn-agent-cli) والوضع B (سطح المكتب + MCP المحلي)؟**

الوضع A يعمل في الطرفية والخوادم عبر yivpn-agent-cli v2.2.1 على منفذ 127.0.0.1:10808 دون تعديل واجهة الشبكة، مع ميزة autoRestoreWatchdog. أما الوضع B فيشغل Global TUN الكامل على سطح المكتب مع خادم MCP محلي على 127.0.0.1:38419 محمي برمز YIVPN_MCP_TOKEN للتحكم البرمجي في قواعد التوجيه.

**Q: هل يؤدي تفعيل Global TUN إلى تعطيل UAE Pass أو أبشر أو نفاذ أو التطبيقات البنكية؟**

لا. قواعد singbox-smart-split المدمجة تُبقي منصات UAE Pass وأبشر ونفاذ وSTC Pay وبنك الإمارات دبي الوطني ومصرف الراجحي على الاتصال المباشر (DIRECT) عبر خطك المحلي في الخليج، بينما تعبر واجهات ChatGPT وClaude وGitHub وnpm عبر النفق المشفر.

**Q: هل أحتاج إلى بطاقة بنكية أو بريد إلكتروني لتجربة الخدمة في فريق التطوير؟**

لا يلزم أي تسجيل أو بطاقة. تحصل فوراً على 90 دقيقة نشطة مجاناً يومياً (يتوقف العداد عند قطع الاتصال ويتجدد عند 20:00 GST بتوقيت الإمارات و19:00 AST بتوقيت السعودية / 16:00 UTC)، ويمكن ترقية YiPro بـ $2.99 شهرياً لتغطية 3 أجهزة متزامنة.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [إعداد ChatGPT و Claude و Cursor للمطورين والشركات في الخليج بدون حظر IP مع خادم MCP محلي](https://yivpn.net/ar/guides/ai-coding-tools-proxy/)
- **العربية Guides Hub**: [https://yivpn.net/ar/guides/](https://yivpn.net/ar/guides/) · [RSS Feed](https://yivpn.net/ar/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/ar/download/?ref=github-guides](https://yivpn.net/ar/download/?ref=github-guides)
- **Official Website (العربية)**: [https://yivpn.net/ar/](https://yivpn.net/ar/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
