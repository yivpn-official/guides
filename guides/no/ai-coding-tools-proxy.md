# Sett opp proxy og lokal MCP for Claude Code, Cursor og Codex i terminalen (Windows, macOS og Linux)

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/no/guides/ai-coding-tools-proxy/)**.

- **Language**: `no` (Norsk) · **Cluster**: `dev` · **Updated**: `2026-11-29`
- **Tested Environment**: Windows 11 / macOS 15 / Ubuntu 24.04 · YiVPN v1.0.14 · yivpn-agent-cli v2.2.1
- **Keywords**: Claude Code proxy terminal, Cursor proxy oppsett, OpenAI Codex CLI proxy, lokal MCP yivpn-agent-cli, Global TUN Smart Split, NO_PROXY Docker git npm

## Key Takeaways (TL;DR)

- CLI-verktøy som Claude Code, Codex, git, npm og Docker ignorerer vanlig OS System Proxy fordi de åpner rå TCP/TLS-sockets direkte mot nettverkskortet.
- YiVPN v1.0.14 bruker Layer-3 Global TUN (Wintun på Windows, utun på macOS) via offline sing-box 1.14.3 for å fange all terminaltrafikk transparent uten miljøvariabler.
- Smart Split holder Vipps, BankID, Altinn, localhost og RFC1918 LAN/Docker-broer direkte over Telenor, Telia eller Altibox, mens AI-API-er går gjennom Hysteria2 eller VLESS+REALITY.
- Med yivpn-agent-cli v2.2.1 på 127.0.0.1:38419 kan kodingsagenter sjekke tunnelstatus og ruter lokalt via MCP; du får 90 min/dag gratis eller YiPro fra $2.99/mnd for 3 enheter.

## Overview

Utviklere på **Telenor**, **Telia** og **Altibox** opplever ofte det samme paradokset når de jobber på strenge bedriftsnett, flyplass-Wi-Fi eller ustabile 5G-linjer: nettleseren laster fint, men **Claude Code**, **Cursor**, **OpenAI Codex CLI**, `git`, `npm` og `docker pull` stopper opp med `ETIMEDOUT` eller avbrutte SSE-strømmer. Årsaken er arkitektonisk — terminalverktøy bruker sjelden operativsystemets vanlige systemproxy.

Her går vi gjennom hvordan du setter opp stabil ruting med **Layer-3 Global TUN**, avgrenset `HTTP_PROXY`/`NO_PROXY`-hygiene og lokal **MCP-styring** via `yivpn-agent-cli v2.2.1`.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Hvorfor terminalverktøy hopper over OS System Proxy](https://yivpn.net/no/guides/ai-coding-tools-proxy/#hvorfor-cli-ignorerer-proxy)
- [2. Anbefalt metode: Layer-3 Global TUN + Smart Split](https://yivpn.net/no/guides/ai-coding-tools-proxy/#global-tun-smart-split)
- [3. Avgrenset HTTP_PROXY og NO_PROXY på låste maskiner og Linux](https://yivpn.net/no/guides/ai-coding-tools-proxy/#scoped-http-proxy)
- [4. Koble Claude Code og Cursor til lokal MCP (127.0.0.1:38419)](https://yivpn.net/no/guides/ai-coding-tools-proxy/#lokal-mcp-oppsett)
- [5. Kom i gang med 90 min/dag gratis eller YiPro](https://yivpn.net/no/guides/ai-coding-tools-proxy/#gratis-og-yipro)

## Copyable Diagnostic & Config Snippets

```bash
# Legg i ~/.zshrc eller ~/.bashrc for ren, midlertidig CLI-proxy
yivpn_proxy_on() {
  export HTTP_PROXY="http://127.0.0.1:10808"
  export HTTPS_PROXY="http://127.0.0.1:10808"
  export ALL_PROXY="socks5h://127.0.0.1:10808"
  export NO_PROXY="localhost,127.0.0.1,::1,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16,.local,vipps.no,bankid.no,altinn.no"
}

yivpn_proxy_off() {
  unset HTTP_PROXY HTTPS_PROXY ALL_PROXY NO_PROXY
}
```

```json
{
  "mcpServers": {
    "yivpn-network": {
      "command": "yivpn-agent-cli",
      "args": ["mcp", "--listen", "127.0.0.1:38419"]
    }
  }
}
```

## Quick FAQ

**Q: Hvorfor virker nettleseren min, mens Claude Code, Codex eller git push får timeout i terminalen?**

Standard systemproxy i Windows og macOS leses kun av nettlesere og GUI-programmer som spør OS-ets proxy-API. Node.js-, Go-, Rust- og OpenSSH-prosesser i terminalen går utenom systemproxyen med mindre du bruker Layer-3 Global TUN eller setter HTTPS_PROXY eksplisitt.

**Q: Ødelegger Layer-3 Global TUN lokale Docker-containere, Postgres-porter eller jobb-LAN?**

Nei. Den innebygde sing-box 1.14.3-kjernen med Smart Split ekskluderer automatisk loopback (127.0.0.0/8, ::1) og RFC1918-subnett (10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16), i tillegg til norske tjenester som Vipps, BankID og Altinn.

**Q: Har den lokale MCP-serveren på 127.0.0.1:38419 tilgang til kildekoden min?**

Aldri. yivpn-agent-cli v2.2.1 lytter utelukkende på loopback-adressen 127.0.0.1:38419 og eksponerer kun nettverksstatus, nodevalg og forhåndsvisning/tilbakerulling av split-ruter.

**Q: Hva koster det å bruke YiVPN til utvikling og MCP?**

Du får 90 aktive minutter gratis hver dag uten konto eller bankkort (nullstilles kl. 17:00 CET / 16:00 UTC). For ubegrenset utvikling hele arbeidsdagen koster YiPro $2.99/mnd ($6.99/kvartal eller $21.99/år) for opptil 3 samtidige enheter.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Sett opp proxy og lokal MCP for Claude Code, Cursor og Codex i terminalen (Windows, macOS og Linux)](https://yivpn.net/no/guides/ai-coding-tools-proxy/)
- **Norsk Guides Hub**: [https://yivpn.net/no/guides/](https://yivpn.net/no/guides/) · [RSS Feed](https://yivpn.net/no/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/no/download/?ref=github-guides](https://yivpn.net/no/download/?ref=github-guides)
- **Official Website (Norsk)**: [https://yivpn.net/no/](https://yivpn.net/no/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
