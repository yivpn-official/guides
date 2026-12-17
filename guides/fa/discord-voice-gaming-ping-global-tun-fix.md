# کاهش پینگ و رفع مشکل وصل نشدن صدای Discord (RTC Connecting) روی اینترنت موبایل و فیبر با Global TUN

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/fa/guides/discord-voice-gaming-ping-global-tun-fix/)**.

- **Language**: `fa` (فارسی) · **Cluster**: `crossborder` · **Updated**: `2026-12-17`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3) · yivpn-agent-cli v2.2.1
- **Keywords**: رفع مشکل RTC Connecting دیسکورد, کاهش پینگ دیسکورد همراه اول ایرانسل, Global TUN برای صدای دیسکورد UDP, Hysteria2 disablePathMTUDiscovery گیمینگ, Smart Split شاپرک همراه بانک اسنپ, YiVPN v1.0.14 sing-box

## Key Takeaways (TL;DR)

- خطای RTC Connecting و No Route در Discord زمانی رخ می‌دهد که پروکسی مرورگر یا HTTP نتواند بسته‌های UDP/WebRTC کلاینت دسکتاپ دیسکورد را منتقل کند.
- حالت Global TUN در YiVPN v1.0.14 (با هسته ۱۰۰٪ آفلاین sing-box 1.14.3) کارت شبکه لایه ۳ ایجاد کرده و تمام ترافیک UDP صدای دیسکورد و بازی‌ها را بدون تنظیم اضافه دریافت می‌کند.
- پروتکل Hysteria2 با گواهی کوتاه ISRG Root X2 و گزینه disablePathMTUDiscovery: true در mode: auto نوسان پینگ را روی همراه اول (MCI)، ایرانسل و مخابرات کاهش می‌دهد و VLESS+REALITY روی TCP/443 جایگزین مطمئنی در خطوط دارای محدودیت UDP است.
- Smart Split هم‌زمان شاپرک، همراه بانک، اسنپ و سایت‌های .ir را DIRECT نگه می‌دارد؛ با 90 دقیقه سهمیه رایگان روزانه (ریست 19:30 IRST / 16:00 UTC) و پلن YiPro با $2.99/ماه برای 3 دستگاه هم‌زمان.

## Overview

یکی از رایج‌ترین مشکلات کاربران روی اینترنت **همراه اول (`MCI`)**، **ایرانسل (`Irancell`)** و **مخابرات (`TCI`)** این است که چت متنی **Discord** به‌درستی باز می‌شود، اما به محض ورود به کانال صوتی (Voice Channel)، وضعیت روی **`RTC Connecting`** یا **`No Route`** قفل می‌شود و پینگ بازی‌های آنلاین بالا می‌رود. دلیل اصلی این اتفاق، ناتوانی پروکسی‌های مرورگر و **`HTTP/SOCKS`** در هدایت بسته‌های **`UDP`** کلاینت دسکتاپ است. راهکار مهندسی در **`YiVPN v1.0.14`** ترکیب کارت شبکه لایه سوم **`Global TUN`** (با هسته ۱۰۰٪ آفلاین **`sing-box 1.14.3`**) با **`Hysteria2`** یا **`VLESS+REALITY`** است، در حالی که **`Smart Split`** دسترسی به **شاپرک**، **همراه بانک**، **اسنپ** و دامنه‌های **`.ir`** را کاملاً **`DIRECT`** نگه می‌دارد.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. چرا پروکسی مرورگر و HTTP صدای دیسکورد را روی RTC Connecting قفل می‌کنند؟](https://yivpn.net/fa/guides/discord-voice-gaming-ping-global-tun-fix/#why-http-proxies-fail-webrtc)
- [2. تنظیم Global TUN و انتخاب بین Hysteria2 و VLESS+REALITY](https://yivpn.net/fa/guides/discord-voice-gaming-ping-global-tun-fix/#global-tun-hysteria2-vs-reality)
- [3. حفظ دسترسی DIRECT به شاپرک، همراه بانک و اسنپ با Smart Split](https://yivpn.net/fa/guides/discord-voice-gaming-ping-global-tun-fix/#smart-split-iran-direct)
- [4. سهمیه ۹۰ دقیقه‌ای رایگان (19:30 IRST) و پشتیبانی ۳ دستگاه در YiPro](https://yivpn.net/fa/guides/discord-voice-gaming-ping-global-tun-fix/#free-quota-and-yipro)

## Copyable Diagnostic & Config Snippets

```bash
# بررسی وضعیت رابط تونل، پینگ و سلامت مسیر لوکال در yivpn-agent-cli v2.2.1
npx https://yivpn.net/vpn-api/yivpn-agent.mjs status --json
curl -I -x socks5h://127.0.0.1:10808 https://discord.com
```

## Quick FAQ

**Q: چرا با وجود باز شدن متن چت دیسکورد، بخش Voice روی RTC Connecting یا No Route گیر می‌کند؟**

لیست کانال‌ها و چت متنی دیسکورد از TCP/HTTPS عبور می‌کند، اما انتقال صدای بلادرنگ (WebRTC Voice) به بسته‌های UDP متکی است. پروکسی‌های مرورگر و HTTP فقط TCP را جابه‌جا می‌کنند؛ در نتیجه صدای دیسکورد بدون کارت شبکه لایه ۳ (Global TUN) روی RTC Connecting متوقف می‌شود.

**Q: روی اینترنت همراه اول (MCI)، ایرانسل و مخابرات (TCI) بین Hysteria2 و VLESS+REALITY کدام را انتخاب کنیم؟**

برای کمترین پینگ و بازیابی سریع بسته‌های گمشده در خطوط موبایل و فیبر، ابتدا Hysteria2 (QUIC/UDP با زنجیره کوتاه ISRG Root X2 و disablePathMTUDiscovery: true در mode: auto) را امتحان کنید. اگر اپراتور در ساعات شلوغ ترافیک UDP را محدود کند، VLESS+REALITY روی پورت TCP/443 Vision اتصال صوتی را پایدار نگه می‌دارد.

**Q: آیا برای اتصال مستقیم شاپرک، همراه بانک و اسنپ باید هنگام بازی و دیسکورد VPN را خاموش کنم؟**

خیر. موتور متن‌باز singbox-smart-split درون YiVPN v1.0.14 به‌صورت خودکار ترافیک دامنه‌های .ir، شاپرک، همراه بانک‌ها و اسنپ را به‌صورت DIRECT از خط داخلی عبور می‌دهد و فقط ترافیک دیسکورد، گیم و سایت‌های بین‌المللی را وارد تونل می‌کند.

**Q: سهمیه رایگان روزانه و شرایط اشتراک YiPro چطور است؟**

بدون نیاز به ثبت‌نام یا ایمیل، روزانه 90 دقیقه سهمیه فعال رایگان دارید که با قطع اتصال متوقف می‌شود و ساعت 19:30 به وقت ایران (16:00 UTC) ریست می‌گردد. اشتراک YiPro با هزینه $2.99/ماه ($6.99/فصل یا $21.99/سال) روی 3 دستگاه هم‌زمان کار می‌کند و IP مسکونی اختصاصی از $4.29/ماه در دسترس است.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [کاهش پینگ و رفع مشکل وصل نشدن صدای Discord (RTC Connecting) روی اینترنت موبایل و فیبر با Global TUN](https://yivpn.net/fa/guides/discord-voice-gaming-ping-global-tun-fix/)
- **فارسی Guides Hub**: [https://yivpn.net/fa/guides/](https://yivpn.net/fa/guides/) · [RSS Feed](https://yivpn.net/fa/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/fa/download/?ref=github-guides](https://yivpn.net/fa/download/?ref=github-guides)
- **Official Website (فارسی)**: [https://yivpn.net/fa/](https://yivpn.net/fa/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
