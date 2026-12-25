# آماده‌سازی پکیج آفلاین sing-box 1.14.3 برای سفر و شرایط اضطراری: تایید SHA-256 گیت‌هاب، پورتال هتل و Smart Split

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/fa/guides/offline-singbox-travel-backup-github-verify-fa/)**.

- **Language**: `fa` (فارسی) · **Cluster**: `dev` · **Updated**: `2026-12-25`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3) · yivpn-agent-cli v2.2.1
- **Keywords**: پکیج آفلاین sing-box سفر, تایید SHA-256 GitHub Releases, بسته پشتیبان YiVPN v1.0.14, پورتال هتل و فرودگاه VPN, Smart Split شاپرک همراه‌بانک اسنپ, VLESS REALITY Hysteria2 همراه اول ایرانسل

## Key Takeaways (TL;DR)

- پیش از سفر، نصبی‌های ۱۰۰٪ آفلاین YiVPN v1.0.14 (دارای هسته داخلی sing-box 1.14.3) را روی فلش‌مموری ذخیره کرده و هش SHA-256 را با GitHub Releases مطابقت دهید.
- روی اینترنت همراه اول (MCI)، ایرانسل (Irancell)، مخابرات (TCI) یا وای‌فای هتل و فرودگاه، ابتدا لاگین Captive Portal را بدون VPN انجام دهید و سپس Global TUN را روشن کنید.
- در صورت محدودیت UDP، سوییچ از Hysteria2 (گواهی کوتاه ISRG Root X2 و mode: auto) به VLESS+REALITY روی TCP/443 Vision با BBR/fq ارتباط پایدار می‌سازد.
- قواعد singbox-smart-split درگاه شاپرک، همراه‌بانک، اسنپ و .ir را مستقیم (DIRECT) نگه می‌دارد؛ هر دستگاه 90 دقیقه رایگان روزانه (ریست 19:30 به وقت تهران) دارد و پلن YiPro از $2.99/ماه تا 3 دستگاه فعال می‌شود.

## Overview

هنگام سفر کاری یا جابه‌جایی بین شبکه‌های **همراه اول (`MCI`)**، **ایرانسل (`Irancell`)**، **مخابرات (`TCI`)** و وای‌فای هتل‌ها و فرودگاه‌ها، داشتن یک پکیج نصبی مستقل که برای اولین اجرا به دانلود هسته خارجی وابسته نباشد حیاتی است. **`YiVPN v1.0.14`** با بسته‌بندی **۱۰۰٪ آفلاین هسته `sing-box 1.14.3`** برای ویندوز، مک و اندروید و عرضه با چک‌سام **`SHA-256`** در `GitHub Releases`، به شما امکان می‌دهد پیش از حرکت یک کیت پشتیبان قابل راستی‌آزمایی بسازید و روی **۳ دستگاه هم‌زمان** استفاده کنید. هر دستگاه بدون نیاز به ثبت‌نام یا کارت بانکی **۹۰ دقیقه سهمیه فعال روزانه** دارد (در زمان قطع اتصال متوقف می‌شود و ساعت **`19:30 به وقت تهران (00:00 UTC+8)`** ریست می‌گردد) و اشتراک **`YiPro`** از **`$2.99/ماه`** (`$6.99/سه‌ماهه` یا **`$21.99/سال`**) با ابزارهای **`yivpn-agent-cli v2.2.1`** و **`MCP` (`127.0.0.1:38419`)** دسترسی کامل مهندسی ارائه می‌دهد.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. ساخت کیت پشتیبان سفر ۱۰۰٪ آفلاین و تایید SHA-256 از GitHub](https://yivpn.net/fa/guides/offline-singbox-travel-backup-github-verify-fa/#offline-kit-sha256)
- [2. ترتیب اتصال در وای‌فای هتل، فرودگاه و هات‌اسپات MCI / Irancell / TCI](https://yivpn.net/fa/guides/offline-singbox-travel-backup-github-verify-fa/#captive-portal-order)
- [3. تغییر مسیر از Hysteria2 به VLESS+REALITY هنگام ترافیک سنگین یا محدودیت UDP](https://yivpn.net/fa/guides/offline-singbox-travel-backup-github-verify-fa/#udp-fallback-reality)
- [4. حفظ شاپرک، همراه‌بانک و اسنپ در مسیر DIRECT و مدیریت با MCP و CLI](https://yivpn.net/fa/guides/offline-singbox-travel-backup-github-verify-fa/#smart-split-mcp-cli)

## Copyable Diagnostic & Config Snippets

```powershell
# تایید تمام فایل‌های کیت سفر روی ویندوز پیش از انتقال به فلش‌مموری
Get-FileHash .\YIVPN_1.0.14_x64.msi, .\YIVPN_1.0.14_x64_portable.zip, .\YIVPN-Android-1.0.14-arm64-v8a.apk -Algorithm SHA256 | Format-Table -AutoSize
```

```bash
# بررسی سلامت کیت پشتیبان در مک/لینوکس و تست خروج از مسیر مستقیم در برابر پروکسی 10808
shasum -a 256 ~/Backup/YIVPN_1.0.14_universal.dmg
yivpn-agent-cli status --json
curl --noproxy "*" -s https://1.1.1.1/cdn-cgi/trace | grep -E "ip=|loc="
```

## Quick FAQ

**Q: چرا آماده کردن نسخه آفلاین sing-box 1.14.3 قبل از سفر ضروری است؟**

بسیاری از کلاینت‌های دیگر هنگام نصب تازه نیازمند دریافت هسته یا فایل‌های قواعد از سرورهای خارجی هستند و در وای‌فای فرودگاه یا شبکه‌های همراه اول، ایرانسل و مخابرات متوقف می‌شوند. YiVPN v1.0.14 تمام باینری‌های sing-box 1.14.3 و قوانین پایه را 100% آفلاین در نصبی خود دارد.

**Q: چگونه بدون دسترسی به اینترنت از سلامت فایل‌های پشتیبان روی فلش یا گوشی مطمئن شویم؟**

پیش از حرکت، فایل‌های مبدأ را از سایت رسمی یا GitHub Releases دریافت کرده و مقادیر SHA-256 را با دستور Get-FileHash یا shasum -a 256 بررسی و یادداشت کنید تا در مقصد حتی بدون اینترنت هم اصالت فایل قابل چک باشد.

**Q: چرا وای‌فای هتل صفحه ورود نمی‌آورد و چگونه با YiVPN مشکل را حل کنیم؟**

صفحات ورود هتل و فرودگاه (Captive Portal) روی HTTP محلی عمل می‌کنند و در صورت فعال بودن تونل VPN مسدود می‌شوند. کافی است هنگام اتصال به وای‌فای، اتصال YiVPN را موقتاً متوقف کنید، کد اتاق یا پیامک را ثبت کنید و بلافاصله Layer-3 Global TUN را فعال نمایید.

**Q: ظرفیت دستگاه‌ها و هزینه اشتراک YiPro چقدر است و آیا سهمیه رایگان ثبت‌نام می‌خواهد؟**

سهمیه رایگان 90 دقیقه فعال در روز بدون نیاز به ایمیل یا کارت بانکی فعال است (با قطع اتصال متوقف می‌شود و ساعت 19:30 به وقت تهران / 00:00 UTC+8 ریست می‌شود). پلن YiPro با هزینه $2.99/ماه ($6.99/سه‌ماهه یا $21.99/سال) تا 3 دستگاه هم‌زمان را پوشش می‌دهد و IP مسکونی اختصاصی از $4.29/ماه قابل افزودن است.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [آماده‌سازی پکیج آفلاین sing-box 1.14.3 برای سفر و شرایط اضطراری: تایید SHA-256 گیت‌هاب، پورتال هتل و Smart Split](https://yivpn.net/fa/guides/offline-singbox-travel-backup-github-verify-fa/)
- **فارسی Guides Hub**: [https://yivpn.net/fa/guides/](https://yivpn.net/fa/guides/) · [RSS Feed](https://yivpn.net/fa/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/fa/download/?ref=github-guides](https://yivpn.net/fa/download/?ref=github-guides)
- **Official Website (فارسی)**: [https://yivpn.net/fa/](https://yivpn.net/fa/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
