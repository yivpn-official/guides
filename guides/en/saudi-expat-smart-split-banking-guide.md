# VPN Guide for Expats in Riyadh & Jeddah: Keeping Absher, Nafath & STC Pay Direct

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/en/guides/saudi-expat-smart-split-banking-guide/)**.

- **Language**: `en` (English) · **Cluster**: `crossborder` · **Updated**: `2026-12-05`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: Saudi Arabia expat VPN, Absher Nafath VPN split tunnel, STC Pay direct routing, Riyadh remote work VPN, singbox-smart-split Saudi, YiVPN Hysteria2 KSA

## Key Takeaways (TL;DR)

- Global VPN tunneling triggers OTP delays, WAF blocks, or session resets on Absher, Nafath, STC Pay, Al Rajhi, and SNB; Smart Split keeps Saudi portals on your native STC, Mobily, or Zain KSA IP.
- YiVPN v1.0.14 bundles sing-box 1.14.3 offline and pairs Hysteria2 QUIC (ISRG Root X2 short chain, disablePathMTUDiscovery) with VLESS+REALITY TCP/443 fallback for stable GitHub, AWS, and Zoom sessions.
- Engineers in Riyadh and Jeddah can test cross-border workflows with 90 active free minutes per day (no email or card required, timer pauses on disconnect, resetting daily at 19:00 AST / 16:00 UTC).
- YiPro starts at $2.99/mo ($6.99/quarter or $21.99/yr) for 3 concurrent devices using an anonymous YIVP-XXXX-XXXX-XXXX code, with optional dedicated residential static IPs from $4.29/mo.

## Overview

For software engineers, cloud architects, and consultants living in Riyadh or Jeddah, running a traditional all-traffic VPN creates an immediate daily friction loop: international tools like **GitHub**, **AWS Console**, **Zoom**, **Cursor**, and **Claude Code** need a stable low-jitter route to European or US regions, yet turning on a global tunnel instantly breaks **Absher**, **Nafath**, **STC Pay**, **Al Rajhi**, and **SNB (Saudi National Bank)**. **YiVPN v1.0.14** eliminates the constant connect/disconnect cycle by combining its offline **sing-box 1.14.3** core with domain- and GeoIP-aware **Smart Split** routing.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Why Full-Tunnel VPNs Conflict with Saudi Portals & Banking](https://yivpn.net/en/guides/saudi-expat-smart-split-banking-guide/#saudi-portal-routing-conflict)
- [2. How singbox-smart-split Separates Local KSA Traffic from Global Workloads](https://yivpn.net/en/guides/saudi-expat-smart-split-banking-guide/#smart-split-architecture)
- [3. Hysteria2 vs. VLESS+REALITY Across STC, Mobily, and Zain KSA](https://yivpn.net/en/guides/saudi-expat-smart-split-banking-guide/#protocols-stc-mobily-zain)
- [4. Quick Verification Checklist for Riyadh & Jeddah Setups](https://yivpn.net/en/guides/saudi-expat-smart-split-banking-guide/#verification-checklist)
- [5. Plans, Concurrent Devices & Privacy Architecture](https://yivpn.net/en/guides/saudi-expat-smart-split-banking-guide/#plans-and-privacy)

## Copyable Diagnostic & Config Snippets

```json
{
  "route": {
    "rules": [
      { "ip_is_private": true, "outbound": "direct" },
      { "domain_suffix": [".sa", ".gov.sa", "stcpay.com.sa", "alrajhibank.com.sa", "alahli.com"], "outbound": "direct" },
      { "geoip": ["sa"], "outbound": "direct" },
      { "domain_suffix": ["github.com", "amazonaws.com", "zoom.us", "cursor.sh", "anthropic.com"], "outbound": "proxy" }
    ],
    "final": "proxy"
  }
}
```

```powershell
# 1. Verify Saudi e-gov / banking routes remain on your local KSA ISP IP
curl.exe -s https://ipinfo.io/json

# 2. Confirm direct Saudi gateway reachability and tunnel routing to GitHub/AWS
Test-NetConnection -ComputerName iam.gov.sa -Port 443
curl.exe -I https://api.github.com
```

## Quick FAQ

**Q: Why do Absher, Nafath, and Saudi banking apps fail or lock sessions when a full-tunnel VPN is enabled?**

Saudi e-government platforms (Absher, Nafath) and banks (Al Rajhi, SNB, STC Pay) cross-check your source IP geolocation and ASN against your registered Saudi SIM and device profile. Routing those requests through an overseas VPN exit triggers risk controls or blocks two-factor push prompts.

**Q: Does Smart Split work reliably on STC fiber, Mobily 5G, and Zain KSA mobile hotspots?**

Yes. YiVPN's singbox-smart-split rules evaluate destination domains, Saudi GeoIP CIDRs, and local DNS before encapsulating packets, so .sa domains and local banking APIs exit directly through STC, Mobily, or Zain KSA regardless of whether you switch between home fiber and 5G.

**Q: Which protocol should I use in Riyadh or Jeddah for Zoom calls and Cursor or Claude Code streams?**

Leave protocol selection on mode: auto. YiVPN prioritizes Hysteria2 over QUIC/UDP with disablePathMTUDiscovery enabled to absorb cellular jitter, and automatically falls back to VLESS+REALITY (TCP/443 Vision, TLS 1.3) on corporate or hotel Wi-Fi networks that throttle UDP.

**Q: How does the 90-minute daily free tier work without an account or credit card?**

Install YiVPN v1.0.14 and connect immediately with zero signup. Only active connected minutes are counted—disconnecting pauses the timer—and your 90-minute allowance resets every day at 19:00 AST (16:00 UTC).

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [VPN Guide for Expats in Riyadh & Jeddah: Keeping Absher, Nafath & STC Pay Direct](https://yivpn.net/en/guides/saudi-expat-smart-split-banking-guide/)
- **English Guides Hub**: [https://yivpn.net/en/guides/](https://yivpn.net/en/guides/) · [RSS Feed](https://yivpn.net/en/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/en/download/?ref=github-guides](https://yivpn.net/en/download/?ref=github-guides)
- **Official Website (English)**: [https://yivpn.net/en/](https://yivpn.net/en/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
