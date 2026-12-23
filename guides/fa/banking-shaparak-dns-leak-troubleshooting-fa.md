# عیب‌یابی خطای درگاه شاپرک، همراه‌بانک، اسنپ و سامانه‌های .ir + تست نشت DNS و WebRTC

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/fa/guides/banking-shaparak-dns-leak-troubleshooting-fa/)**.

- **Language**: `fa` (فارسی) · **Cluster**: `crossborder` · **Updated**: `2026-12-23`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3) · yivpn-agent-cli v2.2.1
- **Keywords**: عیب یابی خطای شاپرک VPN, خطای همراه بانک اسنپ VPN, تست نشت DNS WebRTC ایران, همراه اول ایرانسل مخابرات Smart Split, sing-box 1.14.3 مسیر مستقیم ir, YiVPN v1.0.14 Hysteria2 REALITY

## Key Takeaways (TL;DR)

- خطاهای رایج درگاه شاپرک، همراه‌بانک، اسنپ و پورتال‌های .ir هنگام روشن بودن VPN از تطابق نداشتن IP خروجی، کش DNS آلوده یا نشت WebRTC ناشی می‌شوند.
- YiVPN v1.0.14 با هسته 100% آفلاین sing-box 1.14.3 و قوانین singbox-smart-split، ترافیک .ir را مستقیماً از شبکه همراه اول (MCI)، ایرانسل و مخابرات عبور می‌دهد و سایر درخواست‌ها را در لایه سوم Global TUN رمزنگاری می‌کند.
- با ابزارهای محلی MCP روی 127.0.0.1:38419 (preview_routing_rules، apply_routing_rules، rollback_routing_rules) و yivpn-agent-cli v2.2.1 می‌توانید قواعد مسیریابی را پیش از اعمال بررسی و در خط دوم عیب‌یابی کنید.
- سهمیه رایگان روزانه 90 دقیقه فعال بدون نیاز به ایمیل یا کارت بانکی در ساعت 19:30 به وقت تهران (00:00 UTC+8) ریست می‌شود و اشتراک YiPro از $2.99 در ماه تا 3 دستگاه هم‌زمان را پوشش می‌دهد.

## Overview

بسیاری از کاربران حتی پس از شنیدن نام تفکیک ترافیک، همچنان هنگام پرداخت آنلاین در **درگاه شاپرک (`shaparak.ir`)**، باز کردن **همراه‌بانک**، ثبت درخواست در **اسنپ (`Snapp`)** یا ورود به سامانه‌های اداری `.ir` با خطاهای دسترسی، چرخه بی‌پایان بارگذاری یا پیام عدم تطابق موقعیت مواجه می‌شوند. در بیشتر مواقع، مشکل نه از خود سرویس بانکی است و نه از قطع بودن اینترنت؛ بلکه از **نشت `DNS`**، **تعارض `WebRTC`** یا **باقی ماندن نشست‌های کش‌شده** روی خطوط **همراه اول (`MCI`)**، **ایرانسل (`Irancell`)** و **مخابرات (`TCI`)** ناشی می‌شود. در این راهنمای فنی، روش عیب‌یابی مرحله‌به‌مرحله با هسته آفلاین **`sing-box 1.14.3`** در **`YiVPN v1.0.14`** را مرور می‌کنیم.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. جدول عیب‌یابی خطاهای شاپرک، همراه‌بانک و سامانه‌های .ir](https://yivpn.net/fa/guides/banking-shaparak-dns-leak-troubleshooting-fa/#shaparak-error-diagnostics)
- [2. تست نشت DNS و WebRTC روی همراه اول، ایرانسل و مخابرات](https://yivpn.net/fa/guides/banking-shaparak-dns-leak-troubleshooting-fa/#dns-webrtc-leak-test)
- [3. تنظیم دقیق هسته آفلاین sing-box 1.14.3 و انتخاب پروتکل](https://yivpn.net/fa/guides/banking-shaparak-dns-leak-troubleshooting-fa/#singbox-protocol-tuning)
- [4. سهمیه 90 دقیقه‌ای، همگام‌سازی 3 دستگاه و پلن YiPro](https://yivpn.net/fa/guides/banking-shaparak-dns-leak-troubleshooting-fa/#free-quota-and-yipro)

## Copyable Diagnostic & Config Snippets

```powershell
# 1. پاک‌سازی کش DNS ویندوز پیش از تست جدید
ipconfig /flushdns

# 2. بررسی مسیر خروجی بین‌المللی از طریق تونل رمزنگاری‌شده
curl.exe -s https://1.1.1.1/cdn-cgi/trace

# 3. اجرای تست اتصال با ابزار خط فرمان yivpn-agent-cli v2.2.1 روی 127.0.0.1:10808
curl.exe -fsSL https://yivpn.net/vpn-api/yivpn-agent.mjs -o yivpn-agent.mjs
node yivpn-agent.mjs status
```

## Quick FAQ

**Q: چرا با وجود فعال بودن Smart Split باز هم درگاه شاپرک یا همراه‌بانک خطای تایم‌اوت می‌دهد؟**

معمولاً دو علت فنی دارد: یا مرورگر از DoH داخلی خود استفاده می‌کند و درخواست DNS شاپرک را بیرون از مسیریابی محلی حل می‌کند، یا افزونه‌های قدیمی پروکسی در مرورگر با حالت Layer-3 Global TUN در هسته sing-box 1.14.3 تداخل دارند. غیرفعال کردن پروکسی مرورگر و بررسی مسیر Direct با preview_routing_rules مشکل را برطرف می‌کند.

**Q: تست نشت DNS و WebRTC روی همراه اول، ایرانسل و مخابرات چگونه انجام می‌شود؟**

ابتدا باید مطمئن شوید دامنه‌های بین‌المللی و کوئری‌های DNS خارج از فهرست .ir فقط از درون تونل Global TUN عبور می‌کنند و WebRTC آدرس محلی یا آدرس واقعی اپراتور را به سایت‌های خارجی لو نمی‌دهد. در YiVPN v1.0.14، تمام ترافیک غیربومی از رابط Wintun یا utun یا VpnService عبور داده می‌شود.

**Q: در شبکه‌های همراه اول (MCI)، ایرانسل و مخابرات، Hysteria2 بهتر است یا VLESS+REALITY؟**

زمانی که ترافیک UDP پایدار است، Hysteria2 با زنجیره کوتاه ISRG Root X2 و گزینه‌های disablePathMTUDiscovery و mode: auto سرعت بالایی می‌دهد؛ اما در زمان اختلال یا محدودیت UDP اپراتورها، تغییر آنی به VLESS+REALITY روی TCP/443 Vision با BBR و fq و بافر 32 MiB پایداری تونل را حفظ می‌کند.

**Q: سهمیه 90 دقیقه‌ای چه زمانی ریست می‌شود و پلن YiPro برای چند دستگاه است؟**

هر دستگاه روزانه 90 دقیقه زمان فعال رایگان دریافت می‌کند که هنگام قطع اتصال متوقف شده و رأس ساعت 19:30 به وقت تهران (00:00 UTC+8) بازنشانی می‌شود. با تهیه YiPro ($2.99 در ماه، $6.99 سه‌ماهه یا $21.99 سالانه) می‌توانید هم‌زمان روی 3 دستگاه از آن استفاده کنید و در صورت نیاز IP مسکونی اختصاصی را از $4.29 در ماه اضافه کنید.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [عیب‌یابی خطای درگاه شاپرک، همراه‌بانک، اسنپ و سامانه‌های .ir + تست نشت DNS و WebRTC](https://yivpn.net/fa/guides/banking-shaparak-dns-leak-troubleshooting-fa/)
- **فارسی Guides Hub**: [https://yivpn.net/fa/guides/](https://yivpn.net/fa/guides/) · [RSS Feed](https://yivpn.net/fa/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/fa/download/?ref=github-guides](https://yivpn.net/fa/download/?ref=github-guides)
- **Official Website (فارسی)**: [https://yivpn.net/fa/](https://yivpn.net/fa/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
