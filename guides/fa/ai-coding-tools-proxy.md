# تنظیم پروکسی ترمینال و سرور محلی MCP برای Cursor، Claude Code و Codex در ویندوز و لینوکس

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/fa/guides/ai-coding-tools-proxy/)**.

- **Language**: `fa` (فارسی) · **Cluster**: `dev` · **Updated**: `2026-12-01`
- **Tested Environment**: Windows 11 / macOS 15 / Ubuntu 24.04 · YiVPN v1.0.14 · yivpn-agent-cli v2.2.1
- **Keywords**: تنظیم پروکسی Claude Code, پروکسی ترمینال Cursor Codex, yivpn-agent-cli v2.2.1, سرور محلی MCP YiVPN, تفکیک هوشمند ترافیک .ir شاپرک, Global TUN WSL2 Docker

## Key Takeaways (TL;DR)

- ابزارهای خط فرمان مثل Claude Code، Codex CLI، Node.js و Git SSH تنظیمات پروکسی سیستم‌عامل را نادیده می‌گیرند؛ حالت Layer-3 Global TUN در YiVPN v1.0.14 کل ترافیک ترمینال و IDE را یک‌جا پوشش می‌دهد.
- موتور متن‌باز Smart Split در هسته آفلاین sing-box 1.14.3 دامنه‌های .ir، شاپرک، اسنپ، همراه بانک‌ها و رنج‌های داخلی همراه اول، ایرانسل و مخابرات را روی مسیر مستقیم نگه می‌دارد.
- در سرورهای لینوکس، WSL2 و کانتینرهای Docker بدون رابط گرافیکی، ابزار yivpn-agent-cli v2.2.1 روی پورت 127.0.0.1:10808 پروکسی محلی تمیز با محافظت NO_PROXY ارائه می‌دهد.
- سرور محلی Desktop MCP روی 127.0.0.1:38419 ابزارهای preview_routing_rules و rollback_routing_rules را بدون دسترسی به کد منبع در اختیار ایجنت قرار می‌دهد و سهمیه 90 دقیقه رایگان روزانه در 19:30 IRST ریست می‌شود.

## Overview

بسیاری از برنامه‌نویسان هنگام کار با **Cursor**، **Claude Code** و **OpenAI Codex** با یک تناقض تکراری روبه‌رو می‌شوند: چت در مرورگر بدون مشکل باز می‌شود، اما به محض اجرای `claude` در PowerShell، همگام‌سازی کانتینر در `WSL2` یا اجرای `git push` با خطای `ETIMEDOUT` و قطع وسط استریم روبه‌رو می‌شوید. دلیل این مشکل، نادیده گرفتن پروکسی سیستم‌عامل توسط زیرپردازش‌های ترمینال است. با ترکیب **Global TUN**، **`Smart Split`**، **`yivpn-agent-cli v2.2.1`** و سرور محلی **Desktop MCP** می‌توانید محیط کدنویسی خود را بدون قطع کردن سرویس‌های `.ir` پایدار کنید.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. چرا Cursor، Claude Code و Codex تنظیمات پروکسی سیستم‌عامل را نادیده می‌گیرند؟](https://yivpn.net/fa/guides/ai-coding-tools-proxy/#why-cli-ignores-system-proxy)
- [2. راه‌اندازی بدون دردسر با Global TUN و تفکیک هوشمند Smart Split روی اینترنت ایران](https://yivpn.net/fa/guides/ai-coding-tools-proxy/#global-tun-smart-split-iran)
- [3. تنظیم پروکسی ترمینال در PowerShell، WSL2، لینوکس و Docker با yivpn-agent-cli v2.2.1](https://yivpn.net/fa/guides/ai-coding-tools-proxy/#yivpn-agent-cli-powershell-wsl2)
- [4. کنترل خودکار مسیرها با سرور محلی Desktop MCP روی پورت 38419](https://yivpn.net/fa/guides/ai-coding-tools-proxy/#desktop-mcp-38419)
- [5. سهمیه رایگان روزانه به وقت تهران و پشتیبانی هم‌زمان از 3 دستگاه](https://yivpn.net/fa/guides/ai-coding-tools-proxy/#iran-free-tier-and-plans)

## Copyable Diagnostic & Config Snippets

```bash
# ~/.bashrc یا ~/.zshrc — برای Docker، macOS یا WSL2 با yivpn-agent-cli v2.2.1
ai_proxy_on() {
  export HTTP_PROXY="http://127.0.0.1:10808"
  export HTTPS_PROXY="http://127.0.0.1:10808"
  export NO_PROXY="localhost,127.0.0.1,::1,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16,.ir"
}
```

```json
{
  "mcpServers": {
    "yivpn": {
      "url": "http://127.0.0.1:38419/mcp"
    }
  }
}
```

## Quick FAQ

**Q: چرا مرورگر با پروکسی سیستم باز می‌شود اما Claude Code یا git push در ترمینال تایم‌اوت می‌دهد؟**

پروکسی سیستم‌عامل (System Proxy) فقط به برنامه‌های گرافیکی اطلاع داده می‌شود که API ویندوز یا مک را می‌خوانند. پردازش‌های Node.js، پایتون، Rust و OpenSSH مستقیماً به سوکت شبکه وصل می‌شوند و بدون Global TUN یا متغیرهای HTTPS_PROXY از پروکسی عبور نمی‌کنند.

**Q: آیا فعال بودن Global TUN باعث اختلال در Docker، لوکال‌هاست یا درگاه شاپرک و همراه بانک می‌شود؟**

خیر. هسته آفلاین sing-box 1.14.3 به‌طور پیش‌فرض آدرس‌های 127.0.0.0/8 و شبکه‌های خصوصی RFC1918 را مستقیم نگه می‌دارد و موتور Smart Split نیز دامنه‌های .ir، شاپرک، اسنپ و بانک‌های داخلی را روی اینترنت همراه اول، ایرانسل یا مخابرات مستقیم می‌گذارد.

**Q: تفاوت پورت 127.0.0.1:10808 در yivpn-agent-cli با پورت 127.0.0.1:38419 در Desktop MCP چیست؟**

پورت 127.0.0.1:10808 نقطه ورود پروکسی محلی برای اجرای دستورات ترمینال، WSL2 یا اسکریپت‌های لینوکس در حالت headless است؛ اما پورت 127.0.0.1:38419 مربوط به رابط محلی Desktop MCP برای بررسی وضعیت و مدیریت ایمن قوانین مسیریابی با preview_routing_rules و rollback_routing_rules است.

**Q: سهمیه رایگان روزانه به وقت تهران چه زمانی ریست می‌شود و اشتراک چند دستگاه را پشتیبانی می‌کند؟**

بدون نیاز به ثبت‌نام، ایمیل یا کارت بانکی، هر روز 90 دقیقه زمان فعال رایگان دارید که هنگام قطع اتصال متوقف می‌شود و ساعت 19:30 IRST به وقت تهران (16:00 UTC) ریست می‌شود. پلن‌های YiPro با شروع از $2.99 تا 3 دستگاه هم‌زمان را پوشش می‌دهند.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [تنظیم پروکسی ترمینال و سرور محلی MCP برای Cursor، Claude Code و Codex در ویندوز و لینوکس](https://yivpn.net/fa/guides/ai-coding-tools-proxy/)
- **فارسی Guides Hub**: [https://yivpn.net/fa/guides/](https://yivpn.net/fa/guides/) · [RSS Feed](https://yivpn.net/fa/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/fa/download/?ref=github-guides](https://yivpn.net/fa/download/?ref=github-guides)
- **Official Website (فارسی)**: [https://yivpn.net/fa/](https://yivpn.net/fa/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
