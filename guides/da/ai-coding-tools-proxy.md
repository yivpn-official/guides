# Opsætning af proxy og lokal MCP til Claude Code, Cursor og Codex i terminalen (Udviklerguide)

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/da/guides/ai-coding-tools-proxy/)**.

- **Language**: `da` (Dansk) · **Cluster**: `dev` · **Updated**: `2026-11-29`
- **Tested Environment**: Windows 11 / macOS 15 / Ubuntu 24.04 · YiVPN v1.0.14 · yivpn-agent-cli v2.2.1
- **Keywords**: Claude Code proxy opsætning, Cursor terminal proxy, Codex CLI proxy Danmark, lokal MCP yivpn-agent-cli, Global TUN Smart Split MitID, NO_PROXY Docker git

## Key Takeaways (TL;DR)

- Terminalklienter som Claude Code, OpenAI Codex CLI, git, npm og Docker ignorerer typisk operativsystemets almindelige systemproxy og åbner direkte netværkssockets.
- YiVPN v1.0.14 indkapsler al terminaltrafik på IP-laget via Layer-3 Global TUN (Wintun på Windows, utun på macOS) med en 100 % offline sing-box 1.14.3-kerne.
- Med singbox-smart-split forbliver MitID, MobilePay, e-Boks, Borger.dk og lokale Docker-broer direkte over YouSee (TDC), Norlys eller Hiper uden ekstra latenstid.
- Den lokale MCP-tjeneste i yivpn-agent-cli v2.2.1 kører udelukkende på 127.0.0.1:38419; test gratis 90 min/dag eller opgrader til YiPro for $2.99/md. på 3 enheder.

## Overview

Danske softwareudviklere på **YouSee (TDC)**, **Norlys** og **Hiper** støder jævnligt på et klassisk netværksproblem på hotel-Wi-Fi, DSB-tog eller bag stramme virksomhedsfirewalls: hjemmesider åbner uden problemer i Chrome eller Safari, men **Claude Code**, **Cursor**, **OpenAI Codex CLI**, `git`, `npm` og `docker` smider `ETIMEDOUT` eller hakker midt i en streaming-respons. Forklaringen ligger i, hvordan kommandolinjeværktøjer håndterer netværksforbindelser sammenlignet med almindelige desktop-apps.

Denne vejledning gennemgår, hvordan du kombinerer **Layer-3 Global TUN**, målrettede `HTTP_PROXY`/`NO_PROXY`-regler og lokal **MCP-integration** via `yivpn-agent-cli v2.2.1`.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Hvorfor CLI-værktøjer overser operativsystemets systemproxy](https://yivpn.net/da/guides/ai-coding-tools-proxy/#hvorfor-cli-ignorerer-systemproxy)
- [2. Den friktionsfri vej: Layer-3 Global TUN og Smart Split](https://yivpn.net/da/guides/ai-coding-tools-proxy/#global-tun-smart-split)
- [3. Skånsom HTTP_PROXY og NO_PROXY i terminalen på delte maskiner](https://yivpn.net/da/guides/ai-coding-tools-proxy/#afgraenset-shell-proxy)
- [4. Lokal MCP-styring på 127.0.0.1:38419 med yivpn-agent-cli v2.2.1](https://yivpn.net/da/guides/ai-coding-tools-proxy/#lokal-mcp-integration)
- [5. Daglig gratis adgang på 90 minutter eller YiPro](https://yivpn.net/da/guides/ai-coding-tools-proxy/#gratis-og-yipro-da)

## Copyable Diagnostic & Config Snippets

```powershell
# PowerShell-funktioner til midlertidig proxy uden at ramme MitID, Docker eller LAN
function Enable-YiProxy {
  $env:HTTP_PROXY  = "http://127.0.0.1:10808"
  $env:HTTPS_PROXY = "http://127.0.0.1:10808"
  $env:NO_PROXY    = "localhost,127.0.0.1,::1,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16,.local,mitid.dk,mobilepay.dk,e-boks.dk,borger.dk"
}

function Disable-YiProxy {
  Remove-Item Env:HTTP_PROXY, Env:HTTPS_PROXY, Env:NO_PROXY -ErrorAction SilentlyContinue
}
```

```json
{
  "mcpServers": {
    "yivpn": {
      "command": "yivpn-agent-cli",
      "args": ["mcp", "--listen", "127.0.0.1:38419"]
    }
  }
}
```

## Quick FAQ

**Q: Hvorfor virker browseren fint, mens Claude Code eller git push timer ud i terminalen?**

Operativsystemets indbyggede systemproxy bruges kun af browsere og programmer, der aktivt spørger WinINet eller macOS Network Proxy. CLI-værktøjer bygget i Node.js, Go, Rust og OpenSSH sender pakker direkte til netkortet, medmindre Global TUN er slået til eller HTTPS_PROXY er sat.

**Q: Påvirker Global TUN mine lokale Docker-containere eller mit LAN-netværk?**

Nej. YiVPNs sing-box 1.14.3-kerne undtager automatisk loopback (127.0.0.0/8, ::1) samt RFC1918-adresser (10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16), ligesom Smart Split holder MitID, MobilePay, e-Boks og Borger.dk uden for tunnelen.

**Q: Kan den lokale MCP-server på 127.0.0.1:38419 læse min kildekode?**

Nej, aldrig. yivpn-agent-cli v2.2.1 binder kun til 127.0.0.1:38419 og har alene adgang til tunnelstatus, valg af serverlinje samt forhåndsvisning eller tilbagerulning af Smart Split-regler.

**Q: Hvad er inkluderet i YiVPN Gratis og YiPro for danske udviklere?**

Gratisniveauet giver 90 aktive minutter dagligt uden oprettelse eller betalingskort (nulstilles kl. 17:00 CET / 16:00 UTC). YiPro koster $2.99/md. ($6.99/kvartal eller $21.99/år) og dækker op til 3 samtidige enheder.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Opsætning af proxy og lokal MCP til Claude Code, Cursor og Codex i terminalen (Udviklerguide)](https://yivpn.net/da/guides/ai-coding-tools-proxy/)
- **Dansk Guides Hub**: [https://yivpn.net/da/guides/](https://yivpn.net/da/guides/) · [RSS Feed](https://yivpn.net/da/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/da/download/?ref=github-guides](https://yivpn.net/da/download/?ref=github-guides)
- **Official Website (Dansk)**: [https://yivpn.net/da/](https://yivpn.net/da/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
