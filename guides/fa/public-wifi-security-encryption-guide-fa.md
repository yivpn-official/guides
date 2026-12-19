# امنیت وای‌فای عمومی در دانشگاه‌ها، کافه‌ها، فرودگاه‌ها و سفرهای خارجی: راهنمای رمزنگاری TLS 1.3

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/fa/guides/public-wifi-security-encryption-guide-fa/)**.

- **Language**: `fa` (فارسی) · **Cluster**: `crossborder` · **Updated**: `2026-12-19`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3) · yivpn-agent-cli v2.2.1
- **Keywords**: امنیت وای‌فای عمومی, رمزنگاری TLS 1.3 وای‌فای فرودگاه, پورتال احراز هویت Captive Portal VPN, YiVPN v1.0.14 هسته آفلاین sing-box, Hysteria2 VLESS+REALITY, Smart Split شاپرک همراه بانک

## Key Takeaways (TL;DR)

- در شبکه‌های وای‌فای عمومی دانشگاه‌ها، کافه‌ها، هتل‌ها و فرودگاه‌ها (IKA، DXB و IST)، پیش از فعال‌سازی تونل VPN باید ابتدا صفحه ورود Captive Portal را با اتصال مستقیم کامل کنید.
- نصب‌کننده YiVPN v1.0.14 هسته sing-box 1.14.3 را به‌صورت ۱۰۰٪ آفلاین درون خود دارد؛ بنابراین روی اینترنت همراه اول، ایرانسل و مخابرات هنگام راه‌اندازی اولیه دچار خطای دریافت هسته نمی‌شود.
- پروتکل Hysteria2 با زنجیره گواهی کوتاه ISRG Root X2 و disablePathMTUDiscovery: true در شبکه‌های دارای افت بسته سریع می‌ماند و VLESS+REALITY روی TCP/443 Vision جایگزین پایدار هنگام مسدود بودن UDP است.
- موتور Smart Split دسترسی شاپرک، همراه بانک، اسنپ و دامنه‌های .ir را مستقیم نگه می‌دارد؛ هر کاربر روزانه 90 دقیقه سهمیه رایگان (ریست 19:30 IRST / 16:00 UTC) و در پلن YiPro ($2.99/mo) تا 3 دستگاه هم‌زمان دارد.

## Overview

اتصال به وای‌فای عمومی در کتابخانه دانشگاه، کافه، هتل یا سالن ترانزیت فرودگاه‌هایی مانند **فرودگاه امام خمینی (`IKA`)**، **دبی (`DXB`)** و **استانبول (`IST`)** همیشه یک ریسک مهندسی مشخص دارد: در شبکه‌های اشتراکی بدون رمزنگاری سرتاسری، رهگیری بسته‌های `DNS`، دست‌کاری نشست‌های غیرایمن یا حملات `Evil Twin` با روترهای هم‌نام بسیار رایج است. حتی زمانی که وب‌سایت مقصد از `HTTPS` و `TLS 1.3` استفاده می‌کند، نام دامنه‌های درخواستی (`SNI` و کوئری‌های DNS سنتی) همچنان در سطح شبکه محلی قابل مشاهده هستند.

برای حفاظت کامل از ترافیک کاری، نشست‌های بانکی و ابزارهای توسعه بدون اختلال در سرویس‌های روزمره ایران، **`YiVPN v1.0.14`** کل ترافیک خارجی را داخل تونل رمزگذاری‌شده لایه سوم روی هسته آفلاین **`sing-box 1.14.3`** قرار می‌دهد و هم‌زمان با **`Smart Split`** دسترسی مستقیم به سامانه‌های داخلی را حفظ می‌کند.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. ترتیب صحیح اتصال به Captive Portal در فرودگاه‌ها و هتل‌ها](https://yivpn.net/fa/guides/public-wifi-security-encryption-guide-fa/#captive-portal-sequence)
- [2. چرا هسته آفلاین sing-box 1.14.3 از قفل شدن روی MCI و Irancell جلوگیری می‌کند؟](https://yivpn.net/fa/guides/public-wifi-security-encryption-guide-fa/#offline-core-and-isps)
- [3. دوگانه رمزنگاری Hysteria2 و VLESS+REALITY در شبکه‌های پرفقدان](https://yivpn.net/fa/guides/public-wifi-security-encryption-guide-fa/#protocols-tls13-resilience)
- [4. فعال‌سازی Smart Split برای شاپرک، همراه بانک و اسنپ در سفر](https://yivpn.net/fa/guides/public-wifi-security-encryption-guide-fa/#smart-split-and-pricing)

## Copyable Diagnostic & Config Snippets

```powershell
# بررسی یکپارچگی فایل نصبی آفلاین پیش از نصب در ویندوز 11
Get-FileHash .\YIVPN_1.0.14_x64.msi -Algorithm SHA256
# مقدار مورد انتظار:
# 412b78aa4affea582e04dc0ce0cb88bff765e0496e5be47e7479edfce9bbbdd2
```

## Quick FAQ

**Q: چرا در وای‌فای فرودگاه یا هتل هنگام روشن بودن VPN صفحه ورود باز نمی‌شود؟**

شبکه‌های عمومی از Captive Portal استفاده می‌کنند که آدرس صفحه لاگین را از طریق DNS داخلی ارجاع می‌دهد. تا زمانی که تونل VPN و DNS رمزگذاری‌شده روشن باشد، درخواست به صفحه احراز هویت محلی نمی‌رسد. کافی است ابتدا YiVPN را متوقف کنید، ورود به پورتال وای‌فای را انجام دهید و سپس تونل را فعال کنید.

**Q: مزیت هسته ۱۰۰٪ آفلاین sing-box 1.14.3 در YiVPN v1.0.14 چیست؟**

بسیاری از کلاینت‌ها پس از نصب، برای دانلود هسته یا فایل‌های مسیریابی به گیت‌هاب متصل می‌شوند و در صورت کندی یا محدودیت شبکه روی همراه اول، ایرانسل یا مخابرات در همان مرحله اول قفل می‌کنند. YiVPN v1.0.14 تمام باینری sing-box 1.14.3 و قوانین را به‌صورت آفلاین همراه بسته نصبی ارائه می‌دهد.

**Q: در کافه‌ها یا هتل‌هایی که پورت‌های UDP را می‌بندند کدام پروتکل کار می‌کند؟**

اگر فایروال وای‌فای عمومی ترافیک QUIC/UDP مربوط به Hysteria2 را مسدود یا محدود کند، اتصال به VLESS+REALITY روی پورت استاندارد TCP/443 Vision منتقل می‌شود که شبیه ترافیک عادی HTTPS و TLS 1.3 رفتار می‌کند و توسط فایروال هتل‌ها مسدود نمی‌شود.

**Q: سهمیه رایگان و پلن YiPro در سفرهای خارجی چگونه محاسبه می‌شود؟**

بدون نیاز به ایمیل یا کارت بانکی، روزانه 90 دقیقه ترافیک فعال رایگان دارید که هنگام قطع اتصال متوقف می‌شود و ساعت 19:30 به وقت تهران (IRST / 16:00 UTC) بازنشانی می‌گردد. پلن YiPro با کد 16 کاراکتری با قیمت $2.99 در ماه ($6.99 سه‌ماهه یا $21.99 سالانه) روی 3 دستگاه هم‌زمان فعال می‌شود.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [امنیت وای‌فای عمومی در دانشگاه‌ها، کافه‌ها، فرودگاه‌ها و سفرهای خارجی: راهنمای رمزنگاری TLS 1.3](https://yivpn.net/fa/guides/public-wifi-security-encryption-guide-fa/)
- **فارسی Guides Hub**: [https://yivpn.net/fa/guides/](https://yivpn.net/fa/guides/) · [RSS Feed](https://yivpn.net/fa/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/fa/download/?ref=github-guides](https://yivpn.net/fa/download/?ref=github-guides)
- **Official Website (فارسی)**: [https://yivpn.net/fa/](https://yivpn.net/fa/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
