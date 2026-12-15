# معرفی جامع MCP VPN در YiVPN: پل دسکتاپ، yivpn-agent-cli v2.2.1 و مسیریابی ایمن

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/fa/guides/mcp-vpn-ai-agents/)**.

- **Language**: `fa` (فارسی) · **Cluster**: `ai` · **Updated**: `2026-12-15`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: MCP VPN, yivpn-agent-cli, پروکسی ایجنت هوش مصنوعی, preview_routing_rules, ed25519-v1, sing-box Smart Split

## Key Takeaways (TL;DR)

- پل محلی MCP در YiVPN v1.0.14 روی 127.0.0.1:38419 با ابزارهای preview_routing_rules و rollback_routing_rules جلوی خراب شدن تنظیمات شبکه توسط ایجنت‌ها را می‌گیرد.
- ابزار yivpn-agent-cli v2.2.1 بدون نیاز به حساب کاربری یا ایمیل، با کلید ed25519-v1 یک پروکسی SOCKS5/HTTP روی 127.0.0.1:10808 با ۹۰ دقیقه / ۱ گیگابایت سهمیه رایگان می‌سازد.
- مکانیزم‌های externalConflict و autoRestoreWatchdog تداخل با سایر ابزارهای پروکسی را تشخیص داده و در صورت قطع غیرمنتظره، تنظیمات شبکه سیستم را خودکار بازیابی می‌کنند.
- فراخوانی Smart Split با هسته آفلاین sing-box 1.14.3 درگاه‌های شاپرک و دامنه‌های .ir را مستقیم نگه می‌دارد و پلن YiPro از $2.99 ماهانه برای ۳ دستگاه هم‌زمان فعال می‌شود.

## Overview

وقتی یک ایجنت کدنویسی یا مدل زبانی محلی (مانند Claude Code، Cursor یا اسکریپت‌های خودکار Python) برای دسترسی به مخازن بین‌المللی یا APIها به پروکسی نیاز دارد، تغییر دستی تنظیمات شبکه کل سیستم اغلب به قطع SSH، تداخل با پورت‌های محلی یا از کار افتادن سرویس‌های بانکی داخلی منجر می‌شود. قابلیت **MCP VPN** در **YiVPN v1.0.14** (مبتنی بر هسته آفلاین **`sing-box 1.14.3`**) این مشکل را با دو مسیر مکمل حل می‌کند: یک پل محلی **MCP** روی **`127.0.0.1:38419`** برای کنترل ایمن دسکتاپ با `preview_routing_rules` و `rollback_routing_rules`، و ابزار کلود بی‌نیاز از حساب **`yivpn-agent-cli v2.2.1`** با احراز **`ed25519-v1`** که یک پروکسی ایزوله روی **`127.0.0.1:10808`** با **۹۰ دقیقه / ۱ گیگابایت** سهمیه آزمایشی رایگان می‌سازد.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. دو معماری MCP VPN: پل دسکتاپ در برابر حالت کلود بی‌نیاز از حساب](https://yivpn.net/fa/guides/mcp-vpn-ai-agents/#two-architectures)
- [2. پل محلی MCP دسکتاپ: پیش‌نمایش و بازگردانی قوانین مسیریابی](https://yivpn.net/fa/guides/mcp-vpn-ai-agents/#desktop-mcp-bridge)
- [3. راه‌اندازی yivpn-agent-cli v2.2.1 و محافظت از پروکسی سیستم](https://yivpn.net/fa/guides/mcp-vpn-ai-agents/#agent-cli-cloud-mode)
- [4. نگه داشتن شاپرک و دامنه‌های .ir روی مسیر مستقیم با Smart Split](https://yivpn.net/fa/guides/mcp-vpn-ai-agents/#smart-split-ir-shaparak)
- [5. سهمیه رایگان روزانه و پلن‌های اشتراکی برای ۳ دستگاه هم‌زمان](https://yivpn.net/fa/guides/mcp-vpn-ai-agents/#quota-and-plans)

## Copyable Diagnostic & Config Snippets

```bash
# دریافت و اجرای مستقیم yivpn-agent-cli v2.2.1 بدون نیاز به حساب کاربری
curl -fsSL https://yivpn.net/vpn-api/yivpn-agent.mjs -o yivpn-agent.mjs
node yivpn-agent.mjs connect --listen 127.0.0.1:10808
export HTTPS_PROXY=http://127.0.0.1:10808
```

```json
{
  "mcpServers": {
    "yivpn-desktop": {
      "url": "http://127.0.0.1:38419/mcp",
      "allowedTools": ["preview_routing_rules", "rollback_routing_rules"]
    }
  }
}
```

## Quick FAQ

**Q: تفاوت پل محلی MCP (127.0.0.1:38419) با حالت کلود yivpn-agent-cli v2.2.1 چیست؟**

پل محلی 127.0.0.1:38419 روی کلاینت دسکتاپ YiVPN v1.0.14 اجرا می‌شود تا ابزارهایی مثل Claude Desktop یا Cursor بتوانند وضعیت اتصال و قوانین Smart Split را پیش‌نمایش یا بازگردانی کنند. حالت کلود yivpn-agent-cli v2.2.1 بدون نیاز به رابط گرافیکی، برای ترمینال، CI و سرورهای لینوکس با احراز ed25519-v1 پروکسی 127.0.0.1:10808 فراهم می‌کند.

**Q: ابزارهای preview_routing_rules و rollback_routing_rules چه کمکی به ایجنت کدنویسی می‌کنند؟**

preview_routing_rules قبل از اعمال تغییر در هسته sing-box 1.14.3 خروجی و مسیر دامنه را شبیه‌سازی می‌کند تا خطای مسیریابی رخ ندهد، و اگر قانونی باعث اختلال شد، rollback_routing_rules شبکه را فوراً به آخرین وضعیت سالم برمی‌گرداند.

**Q: سهمیه رایگان ایجنت CLI و نسخه معمولی چقدر است و چه زمانی ریست می‌شود؟**

نسخه کلاینت روزانه ۹۰ دقیقه استفاده فعال رایگان بدون ثبت‌نام دارد که با قطع اتصال متوقف می‌شود و ساعت 19:30 IRST (معادل 16:00 UTC) ریست می‌گردد. در حالت کلود yivpn-agent-cli v2.2.1 نیز آزمایش رایگان ۹۰ دقیقه یا ۱ گیگابایت ترافیک بدون کارت بانکی ارائه می‌شود.

**Q: آیا استفاده از MCP VPN باعث قطع دسترسی به درگاه‌های شاپرک یا سایت‌های .ir می‌شود؟**

خیر. با قوانین Smart Split مبتنی بر singbox-smart-split، تمام دامنه‌های .ir، شبکه شاپرک و سامانه‌های بانکی داخلی به‌صورت پیش‌فرض روی مسیر مستقیم (direct) باقی می‌مانند و تنها درخواست‌های بین‌المللی ایجنت از تونل عبور می‌کنند.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [معرفی جامع MCP VPN در YiVPN: پل دسکتاپ، yivpn-agent-cli v2.2.1 و مسیریابی ایمن](https://yivpn.net/fa/guides/mcp-vpn-ai-agents/)
- **فارسی Guides Hub**: [https://yivpn.net/fa/guides/](https://yivpn.net/fa/guides/) · [RSS Feed](https://yivpn.net/fa/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/fa/download/?ref=github-guides](https://yivpn.net/fa/download/?ref=github-guides)
- **Official Website (فارسی)**: [https://yivpn.net/fa/](https://yivpn.net/fa/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
