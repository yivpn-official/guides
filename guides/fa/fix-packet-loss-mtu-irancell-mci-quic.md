# رفع مشکل Packet Loss و خطای MTU در اینترنت همراه اول، ایرانسل و مخابرات با تنظیمات QUIC

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/fa/guides/fix-packet-loss-mtu-irancell-mci-quic/)**.

- **Language**: `fa` (فارسی) · **Cluster**: `dev` · **Updated**: `2026-12-05`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: رفع Packet Loss همراه اول, خطای MTU ایرانسل, تنظیمات QUIC مخابرات, Hysteria2 ISRG Root X2, VLESS REALITY TCP 443, YiVPN تفکیک ترافیک داخلی

## Key Takeaways (TL;DR)

- در شبکه‌های همراه اول (MCI)، ایرانسل (Irancell) و مخابرات (TCI)، حذف بسته‌های ICMP در دروازه‌های CGNAT و PPPoE باعث ایجاد سیاه‌چاله MTU (Path MTU Blackhole) و قطع شدن دست‌دهی اولیه QUIC می‌شود.
- هسته آفلاین sing-box 1.14.3 در YiVPN v1.0.14 با فعال‌سازی disablePathMTUDiscovery: true، زنجیره گواهی کوتاه Let's Encrypt ISRG Root X2 و mode: auto از تکه‌تکه شدن بسته‌های UDP و تایم‌اوت دست‌دهی جلوگیری می‌کند.
- در بازه‌هایی که محدودیت یا QoS روی ترافیک UDP اعمال شود، سیستم به‌صورت خودکار نشست را به VLESS+REALITY روی پورت TCP/443 (Vision و TLS 1.3) منتقل می‌کند.
- قوانین singbox-smart-split دامنه‌های .ir، شبکه شاپرک، اسنپ و بانک‌های داخلی را مستقیم نگه می‌دارد و پلن رایگان روزانه ۹۰ دقیقه فعال (ریست در ساعت 19:30 IRST / 16:00 UTC) و YiPro با قیمت $2.99/mo برای ۳ دستگاه هم‌زمان ارائه می‌شود.

## Overview

بسیاری از توسعه‌دهندگان و مهندسان شبکه هنگام اتصال با اینترنت **همراه اول (MCI)**، **ایرانسل (Irancell)** یا **مخابرات (TCI)** با پدیده‌ای آشنا روبه‌رو می‌شوند: پینگ پایه پایین است، اما اتصال در مرحله دست‌دهی TLS متوقف می‌شود، استریم پاسخ در ابزارهایی مثل Cursor و Claude Code قطع می‌گردد، یا در میانه آپلود و `git push` میزان **Packet Loss** به‌طور ناگهانی افزایش می‌یابد. ریشه این اختلال در دو عامل مهندسی شبکه نهفته است: **سیاه‌چاله‌های Path MTU** و **محدودیت نرخ (Throttling) روی جریان‌های UDP/QUIC**. در **YiVPN v1.0.14**، هسته کاملاً آفلاین **sing-box 1.14.3** به‌صورت پیش‌فرض با تنظیمات ضدافت بسته برای این ساختار شبکه پیکربندی شده است.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. کالبدشکافی خطای MTU و افت بسته روی MCI، Irancell و TCI](https://yivpn.net/fa/guides/fix-packet-loss-mtu-irancell-mci-quic/#mtu-blackhole-diagnostics)
- [2. تنظیمات QUIC و زنجیره کوتاه ISRG Root X2 در sing-box 1.14.3](https://yivpn.net/fa/guides/fix-packet-loss-mtu-irancell-mci-quic/#quic-isrg-root-x2)
- [3. تفکیک هوشمند ترافیک داخلی با singbox-smart-split](https://yivpn.net/fa/guides/fix-packet-loss-mtu-irancell-mci-quic/#smart-split-iran-direct)
- [4. آزمایش رایگان روزانه و پلن YiPro با ۳ دستگاه هم‌زمان](https://yivpn.net/fa/guides/fix-packet-loss-mtu-irancell-mci-quic/#plans-and-free-quota)

## Copyable Diagnostic & Config Snippets

```json
{
  "type": "hysteria2",
  "server_port": 443,
  "tls": {
    "enabled": true,
    "alpn": ["h3"],
    "certificate_chain": "ISRG Root X2 (/1 short chain)"
  },
  "quic": {
    "disablePathMTUDiscovery": true,
    "mode": "auto"
  }
}
```

```powershell
# بررسی آستانه MTU بدون تکه‌تکه شدن بسته (مثال اندازه پکت 1372 + 28 بایت هدر = 1400)
ping 1.1.1.1 -f -l 1372 -n 4

# تست سلامت اتصال خروجی از طریق پروکسی محلی yivpn-agent-cli
curl.exe -x http://127.0.0.1:10808 -I https://api.github.com
```

## Quick FAQ

**Q: چرا با وجود سرعت دانلود مناسب در تست‌ها، هنگام کار با Git، Docker یا تماس تصویری با Packet Loss و توقف لحظه‌ای روبه‌رو می‌شویم؟**

بسیاری از بسته‌های بزرگ‌تر از آستانه MTU لینک (مثلاً ۱۴۰۰ تا ۱۴۸۰ بایت روی تانل‌های PPPoE مخابرات یا CGNAT اپراتورها) بدون بازگشت خطای ICMP Fragmentation Needed دراپ می‌شوند. این وضعیت در پروتکل‌های مبتنی بر UDP مانند QUIC باعث توقف دست‌دهی یا افت شدید توان عملیاتی می‌شود.

**Q: نقش زنجیره کوتاه ISRG Root X2 و گزینه disablePathMTUDiscovery: true در Hysteria2 چیست؟**

زنجیره گواهی کوتاه ISRG Root X2 حجم بسته ClientHello/Initial را کاهش می‌دهد تا حتی در مسیرهای دارای افت بسته، دست‌دهی اولیه در چارچوب محدودیت ۳ برابری RFC 9000 تکمیل شود. همچنین disablePathMTUDiscovery: true از ارسال بسته‌های کاوش MTU بزرگ که توسط اپراتورها فیلتر می‌شوند جلوگیری می‌کند.

**Q: اگر روی اینترنت همراه اول یا ایرانسل پورت‌های UDP محدود شوند چه اتفاقی می‌افتد؟**

تنظیم mode: auto در YiVPN v1.0.14 وضعیت مسیر QUIC را پایش می‌کند و در صورت مشاهده افت شدید یا مسدودسازی UDP، ترافیک را بدون نیاز به تنظیم دستی کاربر به تونل VLESS+REALITY روی TCP/443 با رمزنگاری TLS 1.3 و Vision منتقل می‌کند.

**Q: آیا شاپرک، اسنپ و اپلیکیشن‌های بانکی هنگام اتصال به YiVPN دچار خطای IP می‌شوند؟**

خیر. موتور مسیریابی هوشمند singbox-smart-split تمامی دامنه‌های .ir، درگاه‌های شاپرک (shaparak.ir)، اسنپ و سامانه‌های بانکی داخلی را مستقیماً از مسیر اینترنت بومی عبور می‌دهد.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [رفع مشکل Packet Loss و خطای MTU در اینترنت همراه اول، ایرانسل و مخابرات با تنظیمات QUIC](https://yivpn.net/fa/guides/fix-packet-loss-mtu-irancell-mci-quic/)
- **فارسی Guides Hub**: [https://yivpn.net/fa/guides/](https://yivpn.net/fa/guides/) · [RSS Feed](https://yivpn.net/fa/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/fa/download/?ref=github-guides](https://yivpn.net/fa/download/?ref=github-guides)
- **Official Website (فارسی)**: [https://yivpn.net/fa/](https://yivpn.net/fa/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
