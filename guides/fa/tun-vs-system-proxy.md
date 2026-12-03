# تفاوت حالت Global TUN با پروکسی سیستم: چرا بازی‌ها، دیسکورد، Docker و ترمینال از VPN عادی عبور نمی‌کنند؟

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/fa/vs/tun-vs-system-proxy/)**.

- **Language**: `fa` (فارسی) · **Cluster**: `comparison` · **Updated**: `2026-12-03`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: تفاوت Global TUN و System Proxy, چرا ترمینال از VPN رد نمیشود, تنظیم پروکسی Docker و Git, پروتکل UDP دیسکورد بازی, هسته آفلاین sing-box 1.14.3, Smart Split شاپرک اسنپ

## Key Takeaways (TL;DR)

- پروکسی سیستم (HTTP/SOCKS5) در لایه ۷ کار می‌کند و اختیاری است؛ مرورگرها از آن پیروی می‌کنند اما ابزارهای ترمینال (git، curl، npm، docker) و ترافیک UDP بازی‌ها و تماس صوتی دیسکورد آن را دور می‌زنند.
- حالت Global TUN یک کارت شبکه مجازی در لایه ۳ (Wintun در ویندوز، utun در مک و VpnService در اندروید) ایجاد می‌کند و تمامی بسته‌های TCP، UDP و QUIC کل سیستم‌عامل را بدون نیاز به تنظیم متغیر محیطی پوشش می‌دهد.
- در YiVPN v1.0.14 هسته sing-box 1.14.3 به‌صورت 100% آفلاین داخل بسته نصبی گنجانده شده تا در اولین اجرا نیازی به دانلود باینری یا قواعد .srs از خارج نباشد و Smart Split دامنه‌های .ir، شاپرک، همراه بانک‌ها، اسنپ و دیجی‌کالا را مستقیم نگه دارد.
- روزانه 90 دقیقه سهمیه فعال رایگان بدون ثبت‌نام (ریست در ساعت 19:30 به وقت ایران / 16:00 UTC) با قابلیت توقف تایمر هنگام قطع اتصال ارائه می‌شود و اشتراک YiPro با $2.99 در ماه تا 3 دستگاه هم‌زمان را پشتیبانی می‌کند.

## Overview

بسیاری از کاربران پس از اتصال یک پروکسی یا کلاینت ساده متوجه یک تناقض آزاردهنده می‌شوند: مرورگر وب به‌خوبی بارگذاری می‌شود، اما دستورات **`git`**، **`curl`**، **`npm`** و **`docker`** در ترمینال با خطای اتصال مواجه می‌شوند و تماس صوتی **دیسکورد (`Discord`)** یا بازی‌های آنلاین همچنان قطع باقی می‌مانند. ریشه این مشکل به تفاوت معماری بین **پروکسی سیستم (`OS System Proxy`)** و **تونل لایه سوم (`Layer-3 Global TUN`)** بازمی‌گردد. نسخه **`YiVPN v1.0.14`** با بسته‌بندی **۱۰۰٪ آفلاین هسته `sing-box 1.14.3`**، هر دو حالت را همراه با تفکیک هوشمند `Smart Split` در دسترس قرار می‌دهد تا در اولین اجرا نیز بدون نیاز به دریافت فایل خارجی کار کند.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. جدول مقایسه فنی: Global TUN در برابر System Proxy](https://yivpn.net/fa/vs/tun-vs-system-proxy/#comparison-matrix)
- [2. چرا ترمینال، Docker و بازی‌ها از System Proxy عبور نمی‌کنند؟](https://yivpn.net/fa/vs/tun-vs-system-proxy/#why-apps-bypass-system-proxy)
- [3. Global TUN + Smart Split: بدون اختلال در شاپرک، اسنپ و دیجی‌کالا](https://yivpn.net/fa/vs/tun-vs-system-proxy/#tun-with-smart-split)
- [4. زمان‌بندی سهمیه رایگان و پشتیبانی ۳ دستگاه در YiPro](https://yivpn.net/fa/vs/tun-vs-system-proxy/#quota-and-devices)

## Copyable Diagnostic & Config Snippets

```bash
# آزمایش سریع عبور ابزارهای CLI در حالت Global TUN (بدون نیاز به export متغیر پروکسی)
curl -I https://registry.npmjs.org
git ls-remote https://github.com/yivpn-official/singbox-smart-split.git HEAD

# در صورت نیاز به سوکت لوکال برای اسکریپت‌های خاص، yivpn-agent-cli v2.2.1 روی پورت 10808 در دسترس است
curl -s -x socks5h://127.0.0.1:10808 https://api.ipify.org
```

## Quick FAQ

**Q: اگر حالت پروکسی سیستم روشن باشد، چرا دستور git clone یا docker pull همچنان تایم‌اوت می‌خورد؟**

پروکسی سیستم تنها یک نشانی پیشنهادی در تنظیمات شبکه سیستم‌عامل ثبت می‌کند. ابزارهای خط فرمان مثل git، curl، npm و سرویس‌پس‌زمینه Docker Engine به‌صورت پیش‌فرض به متغیرهای محیطی یا سوکت‌های مستقیم سیستم متکی هستند و تنظیمات پروکسی رابط کاربری را نادیده می‌گیرند.

**Q: چرا صدای دیسکورد (WebRTC) یا بازی‌های آنلاین با وجود فعال بودن پروکسی مرورگر وصل نمی‌شوند؟**

تماس صوتی دیسکورد و موتورهای بازی برای کاهش تأخیر از پروتکل UDP استفاده می‌کنند، در حالی که پروکسی‌های استاندارد HTTP هیچ پشتیبانی بومی از ارسال بسته‌های UDP ندارند. کارت شبکه لایه ۳ در حالت Global TUN تمام بسته‌های UDP و QUIC را بدون افت یا نیاز به تنظیم جداگانه منتقل می‌کند.

**Q: آیا روشن کردن Global TUN باعث کندی یا خطا در شاپرک، همراه بانک، اسنپ و دیجی‌کالا می‌شود؟**

خیر. در YiVPN v1.0.14 حالت Global TUN با موتور متن‌باز singbox-smart-split ترکیب شده است؛ بنابراین ترافیک به صورت محلی بازرسی شده و دامنه‌های .ir، درگاه شاپرک، همراه بانک‌ها، اسنپ و دیجی‌کالا مستقیماً از خط اپراتور داخلی عبور می‌کنند.

**Q: سهمیه رایگان 90 دقیقه‌ای و اشتراک YiPro چه تفاوتی در پشتیبانی دستگاه‌ها دارند؟**

بدون ثبت‌نام و بدون ایمیل، هر دستگاه روزانه 90 دقیقه اتصال فعال رایگان دارد که با قطع اتصال متوقف شده و ساعت 19:30 IRST (16:00 UTC) ریست می‌شود. با تهیه کد فعال‌سازی 16 کاراکتری YiPro ($2.99 ماهانه، $6.99 سه‌ماهه یا $21.99 سالانه) می‌توانید تا 3 دستگاه هم‌زمان را بدون محدودیت زمانی متصل کنید.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [تفاوت حالت Global TUN با پروکسی سیستم: چرا بازی‌ها، دیسکورد، Docker و ترمینال از VPN عادی عبور نمی‌کنند؟](https://yivpn.net/fa/vs/tun-vs-system-proxy/)
- **فارسی Guides Hub**: [https://yivpn.net/fa/guides/](https://yivpn.net/fa/guides/) · [RSS Feed](https://yivpn.net/fa/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/fa/download/?ref=github-guides](https://yivpn.net/fa/download/?ref=github-guides)
- **Official Website (فارسی)**: [https://yivpn.net/fa/](https://yivpn.net/fa/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
