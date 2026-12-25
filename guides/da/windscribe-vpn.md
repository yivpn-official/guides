# YiVPN vs Windscribe (2026): 90 min/dag uden e-mail, DSB-tog og Smart Split til MitID og MobilePay

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/da/vs/windscribe-vpn/)**.

- **Language**: `da` (Dansk) · **Cluster**: `comparison` · **Updated**: `2026-12-25`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3) · yivpn-agent-cli v2.2.1
- **Keywords**: YiVPN vs Windscribe, Windscribe Danmark, gratis VPN uden e-mail, MitID MobilePay VPN, Hysteria2 DSB tog, lokal MCP VPN

## Key Takeaways (TL;DR)

- Windscribe giver 2 GB/md. uden e-mail og 10 GB/md. med bekræftet e-mail, mens YiVPN giver 90 aktive minutter/dag helt uden konto eller kort (nulstilles 17:00 CET).
- YiPro koster $2.99/md. ($6.99/kvartal eller $21.99/år) til 3 samtidige enheder, over for Windscribe Pro til $9/md. eller Build-a-Plan fra $3/md.
- På skiftende mobilnet i DSB-tog og restriktive hotel-Wi-Fi skifter YiVPN v1.0.14 problemfrit mellem Hysteria2 (ISRG Root X2) og VLESS+REALITY på TCP/443 Vision.
- Indbygget singbox-smart-split sender MitID, MobilePay og e-Boks via DIRECT over YouSee, Norlys eller Hiper, mens lokal MCP på 127.0.0.1:38419 styrer reglerne.

## Overview

Windscribe er kendt i Danmark for sin fleksible **Build-a-Plan**-model og en gratis kvote på op til **10 GB/md.** mod e-mailbekræftelse. Men i dansk hverdag afhænger en god VPN ikke kun af gigabyte: forbindelsen skal holde i **DSB-tog**, komme igennem stramme hotel-Wi-Fi og lade **MitID**, **MobilePay** og **e-Boks** køre fejlfrit over **YouSee**, **Norlys** og **Hiper**.

Her gennemgår vi **YiVPN v1.0.14** (`sing-box 1.14.3`) over for **Windscribe** på gratisvilkår, priser til **3 samtidige enheder**, protokoller og udviklerautomatisering.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Overblik: YiVPN vs Windscribe i dansk hverdag](https://yivpn.net/da/vs/windscribe-vpn/#overblik-yivpn-vs-windscribe)
- [2. Gratisplan og pris: 90 min/dag uden e-mail vs 10 GB/md.](https://yivpn.net/da/vs/windscribe-vpn/#gratisplan-og-pris)
- [3. YouSee, Norlys, Hiper og stabilitet i DSB-tog](https://yivpn.net/da/vs/windscribe-vpn/#yousee-norlys-hiper-dsb)
- [4. MitID, MobilePay og e-Boks på DIRECT via Smart Split](https://yivpn.net/da/vs/windscribe-vpn/#smart-split-mitid-mobilepay)
- [5. Lokal MCP på 127.0.0.1:38419 og yivpn-agent-cli v2.2.1](https://yivpn.net/da/vs/windscribe-vpn/#lokal-mcp-og-agent-cli)

## Copyable Diagnostic & Config Snippets

```json
{
  "endpoint": "http://127.0.0.1:38419",
  "tool": "apply_routing_rules",
  "arguments": {
    "direct": ["mitid.dk", "mobilepay.dk", "e-boks.dk"],
    "proxy": ["api.anthropic.com", "github.com"]
  }
}
```

```bash
curl -fsSL https://yivpn.net/vpn-api/yivpn-agent.mjs -o yivpn-agent.mjs
node yivpn-agent.mjs start --listen 127.0.0.1:10808 --watchdog
```

## Quick FAQ

**Q: Hvad er forskellen på gratisplanen hos YiVPN og Windscribe?**

Windscribe Free giver 2 GB/md. uden e-mail og 10 GB/md., hvis du opretter en konto med bekræftet e-mailadresse. YiVPN kræver hverken e-mail, adgangskode eller betalingskort og giver 90 aktive minutter hver dag, som pauser ved afbrydelse og nulstilles kl. 17:00 CET (00:00 UTC+8).

**Q: Hvornår er YiPro til $2.99/md. billigere end Windscribe Pro og Build-a-Plan?**

Windscribe Build-a-Plan starter fra $3/md. for få udvalgte lokationer, mens fuld Windscribe Pro koster $9/md. med ubegrænsede enheder. Har du brug for alle regioner, dansk Smart Split og op til 3 samtidige enheder, er YiPro til $2.99/md. ($6.99/kvartal eller $21.99/år) markant billigere.

**Q: Virker MitID, MobilePay og e-Boks, når YiVPN er tændt?**

Ja. YiVPN v1.0.14 leveres med offline-bundtet sing-box 1.14.3 og singbox-smart-split, så MitID, MobilePay, e-Boks og danske netbanker sendes DIRECT via din danske internetudbyder som YouSee, Norlys eller Hiper.

**Q: Hvordan adskiller YiVPN's automatisering sig fra Windscribe CLI?**

YiVPN eksponerer en lokal MCP-server på 127.0.0.1:38419 med preview_routing_rules, apply_routing_rules og rollback_routing_rules samt headless yivpn-agent-cli v2.2.1 på 127.0.0.1:10808 med ed25519-v1, autoRestoreWatchdog og en $0 prøveperiode på 90 min / 1 GiB.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [YiVPN vs Windscribe (2026): 90 min/dag uden e-mail, DSB-tog og Smart Split til MitID og MobilePay](https://yivpn.net/da/vs/windscribe-vpn/)
- **Dansk Guides Hub**: [https://yivpn.net/da/guides/](https://yivpn.net/da/guides/) · [RSS Feed](https://yivpn.net/da/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/da/download/?ref=github-guides](https://yivpn.net/da/download/?ref=github-guides)
- **Official Website (Dansk)**: [https://yivpn.net/da/](https://yivpn.net/da/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
