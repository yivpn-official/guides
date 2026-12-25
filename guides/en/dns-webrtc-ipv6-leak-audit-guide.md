# DNS, WebRTC, and IPv6 Leak Audit Guide for Split-Tunnel VPNs on Windows, macOS & Linux

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/en/guides/dns-webrtc-ipv6-leak-audit-guide/)**.

- **Language**: `en` (English) · **Cluster**: `dev` · **Updated**: `2026-12-25`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3) · yivpn-agent-cli v2.2.1
- **Keywords**: DNS leak audit VPN, WebRTC STUN mDNS leak fix, IPv6 leak split tunnel VPN, Layer-3 Global TUN vs browser extension, sing-box 1.14.3 DNS routing, yivpn-agent-cli smart split

## Key Takeaways (TL;DR)

- Browser proxy extensions only hook HTTP/HTTPS inside one browser, leaving raw UDP STUN/WebRTC sockets, OS DNS resolvers, and IPv6 routes exposed directly on your physical NIC.
- YiVPN v1.0.14 routes all OS traffic through a Layer-3 Global TUN adapter (Wintun on Windows, utun on macOS, VpnService on Android) backed by a 100% offline bundled sing-box 1.14.3 core.
- Smart Split keeps Chase, Bank of America, Barclays, HMRC, and DBS on DIRECT routing while enforcing remote encrypted DNS and IPv6 containment for tunneled international endpoints.
- Every device starts with 90 active free minutes/day (pauses on disconnect, resets at 16:00 UTC / 11:00 EST / 08:00 PST / 00:00 UTC+8), and YiPro covers 3 concurrent devices from $2.99/mo ($21.99/yr).

## Overview

Split-tunneling lets developers and remote engineers keep local banking responsive without exposing overseas traffic, yet poorly implemented proxy extensions routinely leak `DNS` queries, `WebRTC` `mDNS`/`STUN` candidates, and dual-stack `IPv6` packets outside the tunnel. Pairing **`YiVPN v1.0.14`** (`100%` offline bundled **`sing-box 1.14.3`**) with **`Layer-3 Global TUN`** (`Wintun` / `utun` / `VpnService`) eliminates OS-level socket bypasses while keeping **Chase**, **Bank of America**, **Barclays**, **HMRC**, and **DBS** cleanly on `DIRECT`. You can verify every rule locally in seconds using **90 active free minutes/day** (no email or card required, pausing on disconnect and resetting at `16:00 UTC / 11:00 EST / 08:00 PST / 00:00 UTC+8`), or deploy across **3 concurrent devices** on **YiPro** from **`$2.99/mo`** (`$6.99/quarter`, `$21.99/yr`), with **`yivpn-agent-cli v2.2.1`** and local MCP (`127.0.0.1:38419`) ready for automated route audits.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Why Browser Extensions and Legacy Proxies Leak DNS, WebRTC, and IPv6](https://yivpn.net/en/guides/dns-webrtc-ipv6-leak-audit-guide/#why-proxies-leak)
- [2. Auditing DNS, IPv6, and Route Table Leaks via CLI](https://yivpn.net/en/guides/dns-webrtc-ipv6-leak-audit-guide/#cli-leak-audit)
- [3. Verifying WebRTC mDNS/STUN Containment Without Breaking Calls](https://yivpn.net/en/guides/dns-webrtc-ipv6-leak-audit-guide/#webrtc-containment)
- [4. Keeping Chase, Barclays, HMRC, and DBS on DIRECT via Smart Split & MCP](https://yivpn.net/en/guides/dns-webrtc-ipv6-leak-audit-guide/#smart-split-banking-mcp)
- [5. Getting Started With Zero-Registration Testing & 3-Device Plans](https://yivpn.net/en/guides/dns-webrtc-ipv6-leak-audit-guide/#start-auditing-now)

## Copyable Diagnostic & Config Snippets

```bash
# 1. Verify raw Layer-3 TUN egress (bypasses shell proxy env vars)
curl --noproxy "*" -s https://1.1.1.1/cdn-cgi/trace | grep -E "ip=|loc=|warp="

# 2. Verify IPv6 cannot leak past the tunnel on dual-stack networks
curl --noproxy "*" -6 -s --max-time 4 https://ifconfig.co || echo "IPv6 safely contained"

# 3. Inspect OS DNS resolver bindings (macOS vs Windows)
# macOS:
scutil --dns | grep -A3 "resolver #1"
# Windows (PowerShell):
# nslookup whoami.akamai.net
# netsh interface ipv6 show route

# 4. Probe headless yivpn-agent-cli v2.2.1 (127.0.0.1:10808, ed25519-v1, autoRestoreWatchdog)
curl -fsSL -x socks5h://127.0.0.1:10808 https://1.1.1.1/cdn-cgi/trace | grep -E "ip=|loc="
```

```json
{
  "mcpServers": {
    "yivpn-local": {
      "url": "http://127.0.0.1:38419/mcp",
      "tools": [
        "preview_routing_rules",
        "apply_routing_rules",
        "rollback_routing_rules"
      ]
    }
  }
}
```

## Quick FAQ

**Q: Why do WebRTC STUN and IPv6 leaks still happen when a browser VPN extension is turned on?**

Browser extensions only intercept application-layer HTTP/HTTPS requests. Chromium and Firefox WebRTC engines open raw UDP sockets for STUN/ICE candidates, and dual-stack OS kernels prefer native IPv6 routes unless a Layer-3 TUN interface captures both IPv4 and IPv6 packets.

**Q: Does routing Chase, Bank of America, Barclays, HMRC, or DBS over DIRECT cause a DNS leak?**

No—when configured deliberately in sing-box 1.14.3 via singbox-smart-split, domestic banking and tax domains resolve through local ISP DNS and exit your physical NIC so fraud filters do not lock your account, while all non-direct domains use encrypted remote DNS inside the tunnel.

**Q: How do I test whether curl or CLI tools are bypassing my split-tunnel configuration?**

Run curl --noproxy '*' -s https://1.1.1.1/cdn-cgi/trace to bypass environment proxy variables and verify whether Layer-3 TUN captures raw CLI traffic, or probe yivpn-agent-cli v2.2.1 on 127.0.0.1:10808 alongside local MCP tools on 127.0.0.1:38419.

**Q: What does YiVPN cost after the daily 90-minute free tier?**

The 90 active minutes/day free tier requires no email, card, or registration and resets at 16:00 UTC (11:00 EST / 08:00 PST / 00:00 UTC+8). Upgrading to YiPro costs $2.99/mo, $6.99/quarter, or $21.99/yr for up to 3 concurrent devices, with optional dedicated residential IPs starting from $4.29/mo.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [DNS, WebRTC, and IPv6 Leak Audit Guide for Split-Tunnel VPNs on Windows, macOS & Linux](https://yivpn.net/en/guides/dns-webrtc-ipv6-leak-audit-guide/)
- **English Guides Hub**: [https://yivpn.net/en/guides/](https://yivpn.net/en/guides/) · [RSS Feed](https://yivpn.net/en/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/en/download/?ref=github-guides](https://yivpn.net/en/download/?ref=github-guides)
- **Official Website (English)**: [https://yivpn.net/en/](https://yivpn.net/en/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
