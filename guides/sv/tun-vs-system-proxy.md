# Global TUN jämfört med systemproxy: varför Docker, WSL2 och CLI-verktyg ignorerar vanlig VPN

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/sv/vs/tun-vs-system-proxy/)**.

- **Language**: `sv` (Svenska) · **Cluster**: `comparison` · **Updated**: `2026-12-03`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: Global TUN vs systemproxy, VPN Docker WSL2, systemproxy curl git, Smart Split Mobilt BankID Swish, Discord UDP VPN, YiVPN Sverige

## Key Takeaways (TL;DR)

- En systemproxy arbetar enbart på applikationslagret (HTTP/SOCKS5), vilket gör att Docker Desktop, WSL2, curl, git och Discord UDP-röst ofta går direkt över din svenska ISP.
- Lager-3 Global TUN (Wintun på Windows, utun på macOS, VpnService på Android) i YiVPN v1.0.14 fångar upp all TCP- och UDP-trafik i OS-kärnan utan miljövariabler.
- Inbyggd Smart Split via singbox-smart-split skickar Mobilt BankID, Swish, Skatteverket, 1177 och .se-domäner direkt via Telia, Tele2, Telenor eller Bahnhof.
- Gratisnivån ger 90 aktiva min/dag utan konto (återställs 17:00 CET / 16:00 UTC), medan YiPro kostar $2.99/mån för upp till 3 samtidiga enheter.

## Overview

Många utvecklare och spelare hos **Telia**, **Tele2**, **Telenor** och **Bahnhof** stöter på samma förbryllande problem: webbläsaren visar att VPN-tunneln är aktiv, men så fort du drar ned en container i **Docker Desktop**, startar **WSL2**, kör `git fetch` eller hoppar in i ett röstsamtal på **Discord** läcker trafiken ut via din svenska hem-IP — eller får timeout. Orsaken sitter i skillnaden mellan **operativsystemets systemproxy** och **lager-3 Global TUN**. **YiVPN v1.0.14** kombinerar en offline-paketerad `sing-box 1.14.3`-kärna med Global TUN (`Wintun`, `utun`, `VpnService`) och regelmotorn `Smart Split`, så att terminaler, containrar och UDP-röst tunnlas automatiskt medan **Mobilt BankID**, **Swish**, **Skatteverket** och **1177** går direkt.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Systemproxy (lager 7) vs Global TUN (lager 3)](https://yivpn.net/sv/vs/tun-vs-system-proxy/#layer7-vs-layer3)
- [2. Varför Docker Desktop, WSL2, git och Discord kringgår systemproxyn](https://yivpn.net/sv/vs/tun-vs-system-proxy/#why-tools-bypass-proxy)
- [3. Smart Split: Global TUN utan att störa Mobilt BankID, Swish och 1177](https://yivpn.net/sv/vs/tun-vs-system-proxy/#smart-split-sweden)
- [4. Verifiera rutten i PowerShell, Docker och med yivpn-agent-cli](https://yivpn.net/sv/vs/tun-vs-system-proxy/#verify-routing-cli)
- [5. Hysteria2, VLESS+REALITY och YiVPNs prismodell](https://yivpn.net/sv/vs/tun-vs-system-proxy/#protocols-and-pricing)

## Copyable Diagnostic & Config Snippets

```bash
# 1. Kontrollera utgående IP direkt från CLI utan miljövariabler
curl -s https://api.ipify.org; echo

# 2. Testa att en Docker-container också routas genom Global TUN
docker run --rm curlimages/curl -s https://api.ipify.org; echo

# 3. Verifiera lokal agentproxy (127.0.0.1:10808) & MCP-status via yivpn-agent-cli v2.2.1
yivpn-agent-cli status --mcp 127.0.0.1:38419
```

## Quick FAQ

**Q: Varför visar webbläsaren ny IP-adress medan Docker, WSL2 och git fortsätter använda Telia eller Bahnhof?**

Webbläsare som Chrome och Edge läser Windows eller macOS systemproxy-inställningar, men Docker-containrar, WSL2 och CLI-verktyg öppnar egna TCP- och UDP-uttag direkt mot nätverkskortet. Med Global TUN fångas all trafik på IP-lagret innan den lämnar datorn.

**Q: Slutar Mobilt BankID, Swish, Skatteverket eller 1177 att fungera när Global TUN är aktiverat?**

Nej, inte i YiVPN v1.0.14. Den inbyggda sing-box 1.14.3-kärnan kör Smart Split som släpper fram Mobilt BankID, Swish, Skatteverket, 1177 och svenska .se-domäner direkt över din ordinarie lina hos Telia, Tele2, Telenor eller Bahnhof.

**Q: När ska jag välja Hysteria2 i stället för VLESS+REALITY över TCP/443?**

Hysteria2 bygger på QUIC/UDP med kort ISRG Root X2-certifikatkedja och disablePathMTUDiscovery, vilket ger låg latens för Discord och spel på mobila 5G-nät. VLESS+REALITY (TCP/443) passar bäst på kontor eller hotell som stryper UDP.

**Q: Hur fungerar YiVPNs gratisnivå och vad kostar YiPro i Sverige?**

Du får 90 aktiva gratisminuter per dag utan e-post eller betalkort; timern pausar när du kopplar från och nollställs dagligen kl. 17:00 CET (16:00 UTC). YiPro kostar $2.99/mån ($6.99/kvartal eller $21.99/år) och gäller för 3 samtidiga enheter.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Global TUN jämfört med systemproxy: varför Docker, WSL2 och CLI-verktyg ignorerar vanlig VPN](https://yivpn.net/sv/vs/tun-vs-system-proxy/)
- **Svenska Guides Hub**: [https://yivpn.net/sv/guides/](https://yivpn.net/sv/guides/) · [RSS Feed](https://yivpn.net/sv/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/sv/download/?ref=github-guides](https://yivpn.net/sv/download/?ref=github-guides)
- **Official Website (Svenska)**: [https://yivpn.net/sv/](https://yivpn.net/sv/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
