# اتصال پروکسی روی سرور لینوکس و Docker با یک دستور بدون قطع شدن SSH (yivpn-agent-cli)

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/fa/guides/linux-docker-proxy-without-dropping-ssh/)**.

- **Language**: `fa` (فارسی) · **Cluster**: `dev` · **Updated**: `2026-12-07`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3) · yivpn-agent-cli v2.2.1
- **Keywords**: پروکسی سرور لینوکس بدون قطع SSH, تنظیم HTTP_PROXY برای Docker, yivpn-agent-cli لینوکس, اتصال 127.0.0.1:10808 سرور, دانلود از GitHub HuggingFace سرور, sing-box 1.14.3

## Key Takeaways (TL;DR)

- فعال‌سازی Global TUN تمام‌رابط روی VPS لینوکسی جدول مسیریابی پیش‌فرض را تغییر می‌دهد و مسیر برگشت بسته‌های SSH ورودی را فوراً قطع می‌کند.
- ابزار yivpn-agent-cli v2.2.1 بدون دست‌زدن به اینترفیس شبکه سرور، یک پروکسی HTTP/SOCKS5 را صرفاً روی حلقه لوکال 127.0.0.1:10808 با احراز هویت Ed25519 (~/.yivpn-agent/key.json) و autoRestoreWatchdog راه‌اندازی می‌کند.
- با تنظیم HTTP_PROXY و NO_PROXY برای .ir، localhost و 172.17.0.0/16 در سرویس Docker Engine، دریافت ایمیج‌ها و پکیج‌های pip، curl، GitHub و HuggingFace بدون اختلال در SSH انجام می‌شود.
- کلاینت دسکتاپ YiVPN v1.0.14 با هسته 100% آفلاین sing-box 1.14.3 و Smart Split (.ir، شاپرک و اسنپ مستقیم)، روزانه 90 دقیقه رایگان (ریست 19:30 IRST / 16:00 UTC) و اشتراک YiPro با $2.99/ماه تا 3 دستگاه را پوشش می‌دهد.

## Overview

هنگامی که یک مهندس DevOps یا توسعه‌دهنده بک‌اند روی سرور ابری لینوکس (VPS) قصد دریافت پکیج از **GitHub**، **HuggingFace** یا مخازن `pip` و `Docker Hub` را دارد، راه‌اندازی یک VPN معمولی تمام‌رابط (`Full-Interface TUN`) تقریباً همیشه باعث قطع فوری اتصال **`SSH`** می‌شود. دلیل فنی آن تغییر مسیر پیش‌فرض هسته لینوکس و اختلال در مسیر برگشت بسته‌های `TCP/22` است. ابزار **`yivpn-agent-cli v2.2.1`** این مشکل را با باز کردن یک پروکسی محلی روی **`127.0.0.1:10808`**، احراز هویت رمزنگاری‌شده **`Ed25519`** و سهمیه آزمایشی **`$0` (`connect --auto-trial`)** بدون دست‌زدن به جدول مسیریابی سرور حل می‌کند.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. چرا Full-Interface TUN روی VPS لینوکسی اتصال SSH را قطع می‌کند؟](https://yivpn.net/fa/guides/linux-docker-proxy-without-dropping-ssh/#why-tun-breaks-vps-ssh)
- [2. اتصال با یک دستور روی لینوکس با yivpn-agent-cli v2.2.1](https://yivpn.net/fa/guides/linux-docker-proxy-without-dropping-ssh/#one-command-yivpn-agent-cli)
- [3. تنظیم پروکسی Docker Engine و NO_PROXY برای .ir و شبکه داخلی](https://yivpn.net/fa/guides/linux-docker-proxy-without-dropping-ssh/#docker-engine-proxy-config)
- [4. کلاینت دسکتاپ YiVPN v1.0.14 و مدیریت سهمیه در تیم‌های مهندسی](https://yivpn.net/fa/guides/linux-docker-proxy-without-dropping-ssh/#desktop-client-and-quota)

## Copyable Diagnostic & Config Snippets

```bash
# دریافت کلاینت رسمی و اتصال با سهمیه رایگان $0 روی 127.0.0.1:10808
curl -fsSL https://yivpn.net/vpn-api/yivpn-agent.mjs -o yivpn-agent.mjs
node yivpn-agent.mjs connect --auto-trial

# تست دریافت از GitHub و HuggingFace بدون تغییر نشست SSH
export HTTP_PROXY="http://127.0.0.1:10808"
export HTTPS_PROXY="http://127.0.0.1:10808"
export NO_PROXY="localhost,127.0.0.1,::1,172.17.0.0/16,10.0.0.0/8,192.168.0.0/16,.ir"

curl -I https://huggingface.co
pip install --upgrade transformers
```

```bash
sudo mkdir -p /etc/systemd/system/docker.service.d
cat <<'EOF' | sudo tee /etc/systemd/system/docker.service.d/http-proxy.conf
[Service]
Environment="HTTP_PROXY=http://127.0.0.1:10808"
Environment="HTTPS_PROXY=http://127.0.0.1:10808"
Environment="NO_PROXY=localhost,127.0.0.1,::1,172.17.0.0/16,10.0.0.0/8,192.168.0.0/16,.ir"
EOF

sudo systemctl daemon-reload
sudo systemctl restart docker
```

## Quick FAQ

**Q: چرا با روشن کردن VPN تمام‌رابط (Full TUN) روی سرور ابری لینوکس، اتصال SSH بلافاصله قفل می‌شود؟**

در حالت Full TUN یک مسیر پیش‌فرض 0.0.0.0/0 به کارت شبکه مجازی اضافه می‌شود. در نتیجه بسته‌های SSH که روی IP عمومی eth0 وارد سرور شده‌اند، پاسخ خود را به اشتباه از داخل تونل برمی‌گردانند (مسیریابی نامتقارن) و نشست ترمینال قطع می‌شود.

**Q: ابزار yivpn-agent-cli v2.2.1 چطور بدون تغییر روتر لینوکس اتصال پروکسی برقرار می‌کند؟**

این ابزار بدون ایجاد کارت شبکه مجازی و بدون تغییر جدول ip route، یک درگاه HTTP/SOCKS5 محلی روی 127.0.0.1:10808 باز می‌کند. احراز هویت به‌صورت محلی با جفت‌کلید Ed25519 در مسیر ~/.yivpn-agent/key.json انجام می‌شود و سرویس autoRestoreWatchdog پایداری آن را حفظ می‌کند.

**Q: آیا برای تست روی سرور لینوکس حتماً باید اشتراک خریداری کنم؟**

خیر. دستور connect --auto-trial در yivpn-agent-cli v2.2.1 بلافاصله سهمیه آزمایشی $0 شامل 90 دقیقه یا 1 GiB ترافیک فعال می‌کند. همچنین در نسخه دسکتاپ روزانه 90 دقیقه رایگان بدون ثبت‌نام (ریست 19:30 به وقت ایران / 16:00 UTC) در دسترس است.

**Q: چه آدرس‌هایی باید در NO_PROXY سرویس Docker Engine قرار بگیرند؟**

برای جلوگیری از چرخش ترافیک داخلی کانتینرها و مخازن داخلی، حتماً مقادیر localhost، 127.0.0.1، ::1، 172.17.0.0/16، 10.0.0.0/8، 192.168.0.0/16 و پسوند .ir را در متغیر NO_PROXY تعریف کنید.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [اتصال پروکسی روی سرور لینوکس و Docker با یک دستور بدون قطع شدن SSH (yivpn-agent-cli)](https://yivpn.net/fa/guides/linux-docker-proxy-without-dropping-ssh/)
- **فارسی Guides Hub**: [https://yivpn.net/fa/guides/](https://yivpn.net/fa/guides/) · [RSS Feed](https://yivpn.net/fa/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/fa/download/?ref=github-guides](https://yivpn.net/fa/download/?ref=github-guides)
- **Official Website (فارسی)**: [https://yivpn.net/fa/](https://yivpn.net/fa/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
