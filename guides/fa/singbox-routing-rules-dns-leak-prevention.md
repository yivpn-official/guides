# آموزش قوانین مسیریابی در sing-box 1.14: جلوگیری از نشت DNS و تفکیک دامنه‌های داخلی و خارجی

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/fa/guides/singbox-routing-rules-dns-leak-prevention/)**.

- **Language**: `fa` (فارسی) · **Cluster**: `dev` · **Updated**: `2026-12-11`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: قوانین مسیریابی sing-box 1.14, جلوگیری از نشت DNS در sing-box, تفکیک دامنه ir شاپرک اسنپ, singbox-smart-split فارسی, تنظیم Hysteria2 VLESS REALITY, YiVPN هسته آفلاین sing-box

## Key Takeaways (TL;DR)

- در sing-box 1.14.3 دیگر نباید از ساختار قدیمی dns-out outbound یا پارامترهای منسوخ DNS استفاده کرد؛ رهگیری DNS و مسیریابی استاندارد با action: hijack-dns و آرایه مدرن dns.servers انجام می‌شود.
- برای جلوگیری از نشت DNS در اپراتورهای همراه اول (MCI)، ایرانسل (Irancell) و مخابرات (TCI)، تمام پرس‌وجوهای غیرایرانی باید به سرور DoH/DoT درون تانل و دامنه‌های .ir به سرور محلی تفکیک شوند.
- قوانین متن‌باز singbox-smart-split در YiVPN v1.0.14 به‌صورت پیش‌فرض شاپرک (Shaparak)، همراه بانک، اسنپ (Snapp) و دامنه‌های .ir را روی direct نگه می‌دارد و ترافیک توسعه و هوش مصنوعی را از Hysteria2 (disablePathMTUDiscovery: true) یا VLESS+REALITY (TCP/443) عبور می‌دهد.
- نسخه YiVPN v1.0.14 با هسته ۱۰۰٪ آفلاین sing-box 1.14.3 عرضه می‌شود، روزانه ۹۰ دقیقه رایگان بدون نیاز به ثبت‌نام (ریست خودکار ساعت 19:30 به وقت تهران) دارد و پلن YiPro با هزینه $2.99/ماه ($6.99/سه‌ماهه، $21.99/سالانه) تا 3 دستگاه هم‌زمان را پوشش می‌دهد.

## Overview

در معماری شبکه‌های امروزی روی اپراتورهای **همراه اول (MCI)**، **ایرانسل (Irancell)** و **مخابرات (TCI)**، نوشتن قوانین مسیریابی نادرست در `sing-box` دو مشکل رایج ایجاد می‌کند: نشت درخواست‌های `DNS` به سمت سرورهای اپراتور، یا عبور اجباری درگاه‌های بانکی **شاپرک (Shaparak)**، **همراه بانک** و **اسنپ (Snapp)** از تانل خارجی و خطای دسترسی. در **`sing-box 1.14.3`**، ساختار `dns` و `route` نسبت به نسخه‌های قدیمی بازطراحی شده است و **`YiVPN v1.0.14`** دقیقاً همین هسته به‌روز و قوانین [`singbox-smart-split`](https://github.com/yivpn-official/singbox-smart-split) را به‌صورت **۱۰۰٪ آفلاین** درون کلاینت قرار داده است.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. ساختار مدرن dns و route در sing-box 1.14.3 (حذف الگوی منسوخ قدیمی)](https://yivpn.net/fa/guides/singbox-routing-rules-dns-leak-prevention/#singbox-114-modern-schema)
- [2. الگوی JSON برای جلوگیری از نشت DNS و تفکیک شاپرک و .ir](https://yivpn.net/fa/guides/singbox-routing-rules-dns-leak-prevention/#dns-leak-prevention-json)
- [3. انتخاب پروتکل در همراه اول، ایرانسل و مخابرات: Hysteria2 یا VLESS+REALITY](https://yivpn.net/fa/guides/singbox-routing-rules-dns-leak-prevention/#protocol-selection-ir-isps)
- [4. اجرای آماده بدون تنظیم دستی در YiVPN v1.0.14](https://yivpn.net/fa/guides/singbox-routing-rules-dns-leak-prevention/#yivpn-offline-singbox-bundle)

## Copyable Diagnostic & Config Snippets

```json
{
  "dns": {
    "servers": [
      { "tag": "dns-proxy", "type": "https", "server": "1.1.1.1", "detour": "proxy" },
      { "tag": "dns-local", "type": "local" }
    ],
    "rules": [
      { "domain_suffix": [".ir", "shaparak.ir", "snapp.ir"], "server": "dns-local" }
    ],
    "final": "dns-proxy",
    "strategy": "prefer_ipv4"
  },
  "route": {
    "rules": [
      { "action": "sniff" },
      { "protocol": "dns", "action": "hijack-dns" },
      { "ip_is_private": true, "outbound": "direct" },
      { "domain_suffix": [".ir", "shaparak.ir", "snapp.ir"], "outbound": "direct" }
    ],
    "final": "proxy",
    "auto_detect_interface": true
  }
}
```

```bash
# بررسی اتصال پروکسی محلی yivpn-agent-cli (127.0.0.1:10808) و تست تفکیک مسیر
yivpn-agent-cli status --json
curl -I -x socks5h://127.0.0.1:10808 https://api.github.com
```

## Quick FAQ

**Q: چرا در نسخه‌های جدید sing-box 1.14 قوانین قدیمی DNS خطا می‌دهند یا باعث نشت DNS می‌شوند؟**

در sing-box 1.12 به بعد و به‌ویژه 1.14.3، الگوی قدیمی outbound با نوع dns و فیلدهای منسوخ address در dns.servers کنار گذاشته شده است. باید از اکشن مدرن hijack-dns در route.rules و نوع‌های استاندارد مثل https یا local در dns.servers استفاده کنید تا کوئری‌ها به اشتباه روی ISP محلی نیفتند.

**Q: چگونه مطمئن شوم شاپرک، همراه بانک و اسنپ با IP ایران باز می‌شوند و هم‌زمان نشت DNS رخ نمی‌دهد؟**

با ترکیب rule_setهای تفکیک‌شده در singbox-smart-split، دامنه‌های .ir، شاپرک، بانک‌ها و اسنپ هم در بخش dns.rules به سرور محلی سپرده می‌شوند و هم در route.rules به خروجی direct می‌روند، در حالی که rule نهایی (final) بقیه ترافیک و DNS را از تانل رمزگذاری‌شده عبور می‌دهد.

**Q: در شبکه همراه اول یا ایرانسل بهتر است از Hysteria2 استفاده کنم یا VLESS+REALITY؟**

برای کاهش لگ و مدیریت افت بسته در شبکه موبایل، Hysteria2 با زنجیره گواهی کوتاه ISRG Root X2 و گزینه disablePathMTUDiscovery: true عملکرد بسیار سریعی دارد؛ اما اگر شبکه‌ای ترافیک UDP را محدود کرده باشد، VLESS+REALITY روی TCP/443 بهترین جایگزین پایدار است.

**Q: آیا برای استفاده از این قوانین در YiVPN باید فایل JSON دستی بنویسم؟**

خیر. YiVPN v1.0.14 هسته sing-box 1.14.3 و قوانین singbox-smart-split را به‌صورت ۱۰۰٪ آفلاین در خود دارد و با ۹۰ دقیقه رایگان روزانه (ریست ساعت 19:30 تهران) بلافاصله قابل استفاده است؛ در صورت نیاز پیشرفته هم می‌توان از yivpn-agent-cli v2.2.1 یا MCP استفاده کرد.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [آموزش قوانین مسیریابی در sing-box 1.14: جلوگیری از نشت DNS و تفکیک دامنه‌های داخلی و خارجی](https://yivpn.net/fa/guides/singbox-routing-rules-dns-leak-prevention/)
- **فارسی Guides Hub**: [https://yivpn.net/fa/guides/](https://yivpn.net/fa/guides/) · [RSS Feed](https://yivpn.net/fa/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/fa/download/?ref=github-guides](https://yivpn.net/fa/download/?ref=github-guides)
- **Official Website (فارسی)**: [https://yivpn.net/fa/](https://yivpn.net/fa/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
