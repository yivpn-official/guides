# دسترسی پایدار برنامه‌نویسان به ChatGPT، Claude، Gemini، Docker Hub و GitHub بدون خطای تحریم IP

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/fa/guides/stable-chatgpt-claude-github-access-developers/)**.

- **Language**: `fa` (فارسی) · **Cluster**: `ai` · **Updated**: `2026-11-29`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: دسترسی ChatGPT Claude برنامه‌نویسان, رفع خطای 403 Gemini Docker Hub, تنظیم پروکسی GitHub CLI ترمینال, YiVPN v1.0.14 sing-box 1.14.3, yivpn-agent-cli 127.0.0.1 10808, Smart Split شاپرک همراه بانک

## Key Takeaways (TL;DR)

- پروکسی‌های اشتراکی شلوغ به دلیل ترافیک بالای ربات‌ها و نشت DNS، روی ChatGPT، Claude و Gemini خطای 403 یا حلقه کپچا ایجاد می‌کنند و جریان‌های SSE ابزارهای کدنویسی را قطع می‌کنند.
- رابط شبکه Layer-3 Global TUN (Wintun در ویندوز و utun در مک) همراه با هسته ۱۰۰٪ آفلاین sing-box 1.14.3، ترافیک ترمینال، Docker Hub و GitHub CLI را بدون نیاز به تنظیم دستی تک‌تک ابزارها تثبیت می‌کند.
- پروتکل‌های VLESS+REALITY (TCP/443) و Hysteria2 (با زنجیره کوتاه ISRG Root X2 و disablePathMTUDiscovery) روی همراه اول، ایرانسل و مخابرات اتصال پیوسته برقرار می‌کنند و Smart Split دامنه‌های .ir، شاپرک، همراه بانک و اسنپ را مستقیم نگه می‌دارد.
- هر روز ۹۰ دقیقه سهمیه فعال رایگان بدون ثبت‌نام و کارت بانکی (ریست ساعت 19:30 IRST / 16:00 UTC) و پلن YiPro از $2.99 در ماه برای ۳ دستگاه هم‌زمان در دسترس است.

## Overview

برنامه‌نویسان، پژوهشگران و مهندسان نرم‌افزار روی اینترنت **همراه اول (`MCI`)**، **ایرانسل (`Irancell`)** و **مخابرات (`TCI`)** برای پیشبرد پروژه‌های روزمره به دسترسی پایدار به **ChatGPT**، **Claude**، **Gemini**، **Docker Hub** و **GitHub** وابسته‌اند. با این حال، استفاده از پروکسی‌های اشتراکی ناپایدار یا افزونه‌های مرورگر معمولاً دو نتیجه دارد: خطاهای مکرر `403` و چرخه‌های تأیید هویت روی پلتفرم‌های هوش مصنوعی، یا تایم‌اوت شدن `docker pull` و `git push` در محیط ترمینال. معماری **`Layer-3 Global TUN`** و **`Smart Split`** در **YiVPN v1.0.14** این گسست را در سطح سیستم‌عامل برطرف می‌کند.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. چرا پروکسی‌های اشتراکی خطای 403 و قطعی استریم SSE ایجاد می‌کنند؟](https://yivpn.net/fa/guides/stable-chatgpt-claude-github-access-developers/#why-shared-proxies-fail)
- [2. پایدارسازی ترافیک با Global TUN و هسته آفلاین sing-box 1.14.3](https://yivpn.net/fa/guides/stable-chatgpt-claude-github-access-developers/#global-tun-and-protocols)
- [3. استفاده از yivpn-agent-cli و پورت 127.0.0.1:10808 در ترمینال](https://yivpn.net/fa/guides/stable-chatgpt-claude-github-access-developers/#yivpn-agent-cli-terminal)
- [4. دریافت نسخه رسمی، سهمیه ۹۰ دقیقه‌ای رایگان و پلن YiPro](https://yivpn.net/fa/guides/stable-chatgpt-claude-github-access-developers/#download-and-quota)

## Copyable Diagnostic & Config Snippets

```bash
# راه‌اندازی yivpn-agent-cli روی پورت محلی 10808 و اتصال خودکار آزمایشی
curl -fsSL https://yivpn.net/vpn-api/yivpn-agent.mjs -o yivpn-agent.mjs
node yivpn-agent.mjs connect --auto-trial --port 10808

# اتصال ابزارهای ترمینال (GitHub CLI، curl و SDKها) با حفظ مسیر مستقیم شبکه داخلی
export HTTP_PROXY="http://127.0.0.1:10808"
export HTTPS_PROXY="http://127.0.0.1:10808"
export NO_PROXY="localhost,127.0.0.1,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16,.ir"
gh auth status && docker pull alpine:latest
```

## Quick FAQ

**Q: چرا با وجود روشن بودن VPN، سرویس‌های ChatGPT، Claude یا Gemini همچنان خطای 403 یا تأیید هویت مکرر می‌دهند؟**

این پلتفرم‌ها امتیاز اعتبار IP و تطابق DNS را بررسی می‌کنند. وقتی صدها کاربر هم‌زمان از یک IP اشتراکی شلوغ درخواست بفرستند یا DNS از مسیر اپراتور داخلی نشت کند، فایروال مقصد نشست را مشکوک تشخیص می‌دهد و خطای 403 یا کپچا نشان می‌دهد.

**Q: چرا مرورگر به GitHub و Gemini وصل می‌شود اما docker pull یا gh cli در ترمینال تایم‌اوت می‌دهد؟**

تنظیم پروکسی سیستم‌عامل فقط به مرورگرها اطلاع داده می‌شود و ابزارهای خط فرمان مثل Docker، GitHub CLI، npm و پایتون به‌صورت مستقیم به شبکه وصل می‌شوند. حالت Layer-3 Global TUN تمام بسته‌های ترمینال را در لایه سوم مدیریت می‌کند.

**Q: آیا با فعال شدن Global TUN دسترسی به شاپرک، همراه بانک و اسنپ قطع می‌شود؟**

خیر. در YiVPN v1.0.14 موتور Smart Split به‌طور خودکار دامنه‌های .ir، درگاه شاپرک، اپلیکیشن‌های همراه بانک و اسنپ را از مسیر مستقیم اپراتور (همراه اول، ایرانسل یا مخابرات) عبور می‌دهد.

**Q: سهمیه رایگان روزانه چطور محاسبه می‌شود و اگر نیاز به کار مداوم با ابزارهای AI داشته باشم چه پلنی مناسب است؟**

سهمیه رایگان شامل ۹۰ دقیقه اتصال فعال در روز بدون نیاز به ایمیل یا ثبت‌نام است (با قطع اتصال تایمر متوقف می‌شود و ساعت 19:30 IRST / 16:00 UTC بازنشانی می‌گردد). پلن YiPro با قیمت $2.99 در ماه تا ۳ دستگاه هم‌زمان را پشتیبانی می‌کند و گزینه IP مسکونی اختصاصی ($4.29/ماه) نیز برای کارهای حساس موجود است.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [دسترسی پایدار برنامه‌نویسان به ChatGPT، Claude، Gemini، Docker Hub و GitHub بدون خطای تحریم IP](https://yivpn.net/fa/guides/stable-chatgpt-claude-github-access-developers/)
- **فارسی Guides Hub**: [https://yivpn.net/fa/guides/](https://yivpn.net/fa/guides/) · [RSS Feed](https://yivpn.net/fa/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/fa/download/?ref=github-guides](https://yivpn.net/fa/download/?ref=github-guides)
- **Official Website (فارسی)**: [https://yivpn.net/fa/](https://yivpn.net/fa/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
