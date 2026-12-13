# ورود با کد فعال‌سازی ۱۶ کاراکتری بدون نیاز به ایمیل: استفاده هم‌زمان روی ۳ دستگاه و اشتراک‌گذاری آسان

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/fa/guides/activation-code-login-5-devices-no-email/)**.

- **Language**: `fa` (فارسی) · **Cluster**: `crossborder` · **Updated**: `2026-12-13`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: کد فعال‌سازی ۱۶ کاراکتری YiVPN, خرید VPN بدون نیاز به ایمیل, اشتراک هم‌زمان ۳ دستگاه VPN, نحوه دریافت کد YIVP بدون کارت بانکی بین‌المللی, ۹۰ دقیقه رایگان روزانه بدون ثبت‌نام, Smart Split شاپرک همراه بانک ir

## Key Takeaways (TL;DR)

- در YiVPN v1.0.14 هیچ حساب کاربری، ایمیل یا شماره تلفنی برای شروع لازم نیست؛ حتی خرید پلن YiPro فقط یک کد ۱۶ کاراکتری ناشناس (YIVP-XXXX-XXXX-XXXX) تولید می‌کند.
- یک کد فعال‌سازی YiPro با تعرفه $2.99 ماهانه ($6.99 سه‌ماهه یا $21.99 سالانه) به‌طور هم‌زمان تا ۳ دستگاه (ویندوز، مک و اندروید) را پشتیبانی می‌کند.
- کاربران فاقد کارت بانکی بین‌المللی می‌توانند از دوستان یا بستگان خود بخواهند کد YIVP-XXXX-XXXX-XXXX را تهیه کرده و بدون اشتراک‌گذاری ایمیل یا رمز عبور، کد را برای آن‌ها ارسال کنند.
- نسخه رایگان روزانه ۹۰ دقیقه فعال (با ریست خودکار در ساعت 19:30 به وقت ایران / 16:00 UTC) به همراه هسته ۱۰۰٪ آفلاین sing-box 1.14.3 و Smart Split برای عبور مستقیم شاپرک، همراه بانک و اسنپ در دسترس است.

## Overview

بسیاری از سرویس‌های VPN برای ایجاد حساب یا تمدید اشتراک، ثبت ایمیل معتبر، تایید شماره تلفن یا نگهداری همیشگی کارت بانکی را اجباری می‌کنند. این الگو دو چالش فنی و عملیاتی برای کاربران ایجاد می‌کند: نخست به جا ماندن ردپای هویتی متصل به نشست‌های شبکه، و دوم دشواری خرید برای کاربرانی که کارت بانکی بین‌المللی در اختیار ندارند و مجبورند اکانت را با ایمیل و رمز شخصی دوست یا همکار خود مشترک شوند. **YiVPN v1.0.14** با حذف کامل سیستم ایمیل و جایگزینی آن با **کد فعال‌سازی ۱۶ کاراکتری (`YIVP-XXXX-XXXX-XXXX`)**، مدیریت **۳ دستگاه هم‌زمان** و اشتراک‌گذاری امن بین دوستان و خانواده را ساده کرده است.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. چرا معماری کد ۱۶ کاراکتری بدون ایمیل امن‌تر و کاربردی‌تر است؟](https://yivpn.net/fa/guides/activation-code-login-5-devices-no-email/#no-email-activation-architecture)
- [2. نحوه تهیه کد توسط دوستان و فعال‌سازی روی ۳ دستگاه هم‌زمان](https://yivpn.net/fa/guides/activation-code-login-5-devices-no-email/#three-device-activation-steps)
- [3. ۹۰ دقیقه رایگان روزانه و عملکرد روی همراه اول، ایرانسل و مخابرات](https://yivpn.net/fa/guides/activation-code-login-5-devices-no-email/#free-quota-and-isp-protocols)
- [4. فعال‌سازی هم‌زمان Smart Split برای شاپرک، همراه بانک و اسنپ](https://yivpn.net/fa/guides/activation-code-login-5-devices-no-email/#smart-split-iran-direct)

## Copyable Diagnostic & Config Snippets

```text
فرآیند بدون ایمیل YiVPN:
خریدار (دوست / خانواده) ──▶ صدور کد YIVP-XXXX-XXXX-XXXX ──▶ ارسال کد (بدون ایمیل/رمز)
                                                                      │
                        ┌─────────────────────┬───────────────────────┤
                        ▼                     ▼                       ▼
                 دستگاه ۱ (Windows)     دستگاه ۲ (macOS)       دستگاه ۳ (Android)
```

## Quick FAQ

**Q: اگر کارت بانکی بین‌المللی نداشته باشم، چگونه می‌توانم کد فعال‌سازی YiPro را تهیه کنم؟**

از آنجا که اشتراک YiPro به ایمیل یا هویت فرد خریدار متصل نمی‌شود، یکی از دوستان یا اعضای خانواده می‌تواند با پرداخت دلاری ($2.99 ماهانه، $6.99 سه‌ماهه یا $21.99 سالانه) کد ۱۶ کاراکتری YIVP-XXXX-XXXX-XXXX را دریافت کند و فقط همان کد را برای شما بفرستد.

**Q: آیا با یک کد فعال‌سازی روی ۳ دستگاه مختلف، امنیت یا حریم خصوصی به خطر می‌افتد؟**

خیر. یک کد فعال‌سازی فقط ظرفیت هم‌زمانی ۳ دستگاه را تایید می‌کند و هیچ تاریخچه مرورگر یا داده‌ای میان دستگاه‌ها همگام‌سازی نمی‌شود. برای جزئیات نگهداری حداقلی داده می‌توانید صفحه حریم خصوصی YiVPN را مطالعه کنید.

**Q: ۹۰ دقیقه رایگان روزانه چه زمانی ریست می‌شود و آیا هنگام قطع اتصال کم می‌شود؟**

زمان‌سنج فقط وقتی تونل متصل است کار می‌کند و با زدن دکمه قطع اتصال متوقف می‌شود. سهمیه ۹۰ دقیقه‌ای هر روز راس ساعت 19:30 به وقت ایران (IRST / 16:00 UTC) به صورت خودکار شارژ می‌شود.

**Q: آیا روی همراه اول، ایرانسل و مخابرات با روشن بودن YiVPN مشکلی برای شاپرک یا اسنپ پیش می‌آید؟**

خیر. قابلیت Smart Split در هسته آفلاین sing-box 1.14.3 به‌طور خودکار دامنه‌های .ir، درگاه‌های شاپرک (Shaparak)، همراه بانک‌ها و اسنپ (Snapp) را از مسیر مستقیم داخلی عبور می‌دهد.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [ورود با کد فعال‌سازی ۱۶ کاراکتری بدون نیاز به ایمیل: استفاده هم‌زمان روی ۳ دستگاه و اشتراک‌گذاری آسان](https://yivpn.net/fa/guides/activation-code-login-5-devices-no-email/)
- **فارسی Guides Hub**: [https://yivpn.net/fa/guides/](https://yivpn.net/fa/guides/) · [RSS Feed](https://yivpn.net/fa/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/fa/download/?ref=github-guides](https://yivpn.net/fa/download/?ref=github-guides)
- **Official Website (فارسی)**: [https://yivpn.net/fa/](https://yivpn.net/fa/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
