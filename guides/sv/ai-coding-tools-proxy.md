# Proxy och lokal MCP för Claude Code, Cursor och Codex: nätverksguide för svenska utvecklare

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/sv/guides/ai-coding-tools-proxy/)**.

- **Language**: `sv` (Svenska) · **Cluster**: `dev` · **Updated**: `2026-12-01`
- **Tested Environment**: Windows 11 / macOS 15 / Ubuntu WSL2 · YiVPN v1.0.14 · yivpn-agent-cli v2.2.1
- **Keywords**: Claude Code proxy Sverige, Cursor proxy inställningar, OpenAI Codex CLI proxy, Global TUN utvecklare, YiVPN MCP server, sing-box Smart Split

## Key Takeaways (TL;DR)

- CLI-agenter som Claude Code och Codex samt Docker och WSL2 ignorerar oftast operativsystemets systemproxy; lager-3 Global TUN i YiVPN v1.0.14 fångar all trafik transparent.
- Smart Split via sing-box 1.14.3 behåller Mobilt BankID, Swish, Skatteverket, .se-domäner och privata RFC1918-nätverk på direkt ISP-rutt via Telia, Tele2 eller Bahnhof.
- När du behöver isolerad terminalproxy på låsta arbetsdatorer ger yivpn-agent-cli v2.2.1 lokal HTTP/SOCKS5-brygga på 127.0.0.1:10808 med ren NO_PROXY-konfiguration.
- Desktop MCP på 127.0.0.1:38419 låter AI-agenter förhandsgranska och återställa delad tunneltrafik säkert med preview_routing_rules och rollback_routing_rules.

## Overview

Många svenska utvecklare på fiberuppkopplingar från Telia, Tele2 eller Bahnhof märker snabbt att webbläsaren når `api.anthropic.com` och `api.openai.com` utan problem, medan **Claude Code**, **Cursor**-bakgrundsindexering, **OpenAI Codex CLI**, **WSL2** och **Docker**-byggen fastnar i `ETIMEDOUT` eller avbrutna strömmar bakom strikta kontorsbrandväggar eller CGNAT-gateways. Orsaken är att terminalverktyg och containerlager inte använder webbläsarens applikationsproxy. Med **YiVPN v1.0.14** (`sing-box 1.14.3`), lager-3 **Global TUN** och **Smart Split** får alla utvecklarverktyg en stabil krypterad rutt samtidigt som **Mobilt BankID**, **Swish**, **Skatteverket** och svenska `.se`-tjänster går direkt.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Varför Claude Code, Cursor och Docker ignorerar OS-systemproxy](https://yivpn.net/sv/guides/ai-coding-tools-proxy/#why-cli-ignores-proxy)
- [2. Metod A: Lager-3 Global TUN och Smart Split för svenska tjänster](https://yivpn.net/sv/guides/ai-coding-tools-proxy/#global-tun-smart-split)
- [3. Metod B: HTTP_PROXY, NO_PROXY och yivpn-agent-cli v2.2.1](https://yivpn.net/sv/guides/ai-coding-tools-proxy/#shell-proxy-wsl2-docker)
- [4. Lokal Desktop MCP på 127.0.0.1:38419 för AI-agenter](https://yivpn.net/sv/guides/ai-coding-tools-proxy/#desktop-mcp-routing)
- [5. Kom igång med gratis kvot eller aktiveringskod](https://yivpn.net/sv/guides/ai-coding-tools-proxy/#getting-started-pricing)

## Copyable Diagnostic & Config Snippets

```bash
# Lägg till i ~/.zshrc eller ~/.bashrc (fungerar även i WSL2 med speglat nätverk)
ai_proxy_on() {
  export HTTP_PROXY="http://127.0.0.1:10808"
  export HTTPS_PROXY="http://127.0.0.1:10808"
  export ALL_PROXY="socks5h://127.0.0.1:10808"
  export NO_PROXY="localhost,127.0.0.1,::1,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16,.se,.local,.internal"
  echo "Terminalproxy aktiv via 127.0.0.1:10808 (.se och RFC1918 direkta)"
}

ai_proxy_off() {
  unset HTTP_PROXY HTTPS_PROXY ALL_PROXY NO_PROXY http_proxy https_proxy all_proxy no_proxy
  echo "Terminalproxy avstängd"
}
```

```json
{
  "mcpServers": {
    "yivpn": {
      "command": "npx",
      "args": ["-y", "yivpn-agent-cli@2.2.1", "mcp"],
      "env": {
        "YIVPN_MCP_ENDPOINT": "http://127.0.0.1:38419"
      }
    }
  }
}
```

## Quick FAQ

**Q: Varför fungerar Cursor i webbläsarläget medan Claude Code eller git push får timeout i terminalen?**

Operativsystemets systemproxy läses bara av GUI-appar som aktivt frågar WinINet eller macOS Network Proxy. CLI-binärer i Node.js, Go, Rust och OpenSSH öppnar direkta sockets om inte lager-3 Global TUN är aktivt eller HTTPS_PROXY är exporterat.

**Q: Slutar Mobilt BankID, Swish eller Skatteverket att fungera när Global TUN är aktiverat?**

Nej. Med Smart Split i YiVPN v1.0.14 dirigeras svenska samhällstjänster, Mobilt BankID, Swish och .se-domäner direkt via din svenska operatör (Telia, Tele2 eller Bahnhof) så att autentisering och signering sker utan fördröjning.

**Q: Hur fungerar prissättning och gratis kvot för utvecklare i Sverige?**

YiVPN erbjuder 90 aktiva gratisminuter per dygn utan registrering eller kort – timern pausas vid frånkoppling och återställs kl. 17:00 CET (16:00 UTC). Betalplaner kostar $2.99/mån, $6.99/kvartal eller $21.99/år för upp till 3 samtidiga enheter.

**Q: Läser YiVPN Desktop MCP mina källkodsfiler eller API-nycklar?**

Nej. Desktop MCP lyssnar enbart lokalt på 127.0.0.1:38419 och exponerar endast verktyg för nodval, tunnelstatus samt preview_routing_rules och rollback_routing_rules utan åtkomst till ditt filsystem.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Proxy och lokal MCP för Claude Code, Cursor och Codex: nätverksguide för svenska utvecklare](https://yivpn.net/sv/guides/ai-coding-tools-proxy/)
- **Svenska Guides Hub**: [https://yivpn.net/sv/guides/](https://yivpn.net/sv/guides/) · [RSS Feed](https://yivpn.net/sv/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/sv/download/?ref=github-guides](https://yivpn.net/sv/download/?ref=github-guides)
- **Official Website (Svenska)**: [https://yivpn.net/sv/](https://yivpn.net/sv/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
