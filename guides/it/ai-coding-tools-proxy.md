# Configurare proxy e server MCP locale per Claude Code, Cursor e Codex nel terminale (Guida Sviluppatori)

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/it/guides/ai-coding-tools-proxy/)**.

- **Language**: `it` (Italiano) · **Cluster**: `dev` · **Updated**: `2026-12-01`
- **Tested Environment**: Windows 11 / macOS 15 / WSL2 · YiVPN v1.0.14 (sing-box 1.14.3) / yivpn-agent-cli v2.2.1
- **Keywords**: proxy Claude Code Cursor Codex, server MCP locale 127.0.0.1:38419, yivpn-agent-cli v2.2.1, Global TUN WSL2 Docker PowerShell, Smart Split SPID CIE Intesa Sanpaolo, sing-box 1.14.3 TIM Fastweb

## Key Takeaways (TL;DR)

- Le impostazioni di Proxy di Sistema di Windows o macOS non intercettano i processi CLI di Claude Code, Codex, Node.js, Git SSH o container Docker; Layer-3 Global TUN risolve il problema alla radice.
- Con Smart Split (sing-box 1.14.3) su linee TIM, Fastweb, Vodafone IT e WindTre restano diretti SPID, CIE, PagoPA, Intesa Sanpaolo, UniCredit, LAN e NAS locali.
- Per ambienti headless, WSL2 e CI locali, yivpn-agent-cli v2.2.1 espone il proxy su 127.0.0.1:10808 e il server MCP Desktop su 127.0.0.1:38419 con preview_routing_rules e rollback_routing_rules.
- 90 minuti attivi gratis ogni giorno senza email né carta (reset alle 17:00 CET di Roma / 16:00 UTC) oppure YiPro a $2.99/mese per 3 dispositivi con codice anonimo a 16 caratteri.

## Overview

Chi sviluppa in Italia con **Claude Code**, **Cursor** e **Codex** tra Windows PowerShell, zsh/bash su macOS/Linux, **WSL2** e **Docker** conosce bene l'errore improvviso `ETIMEDOUT` o lo streaming SSE che si blocca a metà patch nonostante il browser funzioni. Il motivo è strutturale: il proxy di sistema del sistema operativo non copre i processi CLI, i runtime Node.js/Python e `git` su SSH. Combinando `YiVPN v1.0.14` (Layer-3 **Global TUN** su core `sing-box 1.14.3` con **Smart Split**) e il server **MCP locale** `yivpn-agent-cli v2.2.1`, gli agenti di sviluppo ottengono connettività stabile mantenendo diretti `SPID`, `CIE`, `PagoPA`, home banking e rete LAN locale.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Perché il Proxy di Sistema fallisce con Claude Code, Codex, Git SSH e Docker](https://yivpn.net/it/guides/ai-coding-tools-proxy/#perche-proxy-sistema-fallisce)
- [2. Layer-3 Global TUN + Smart Split su TIM, Fastweb, Vodafone IT e WindTre](https://yivpn.net/it/guides/ai-coding-tools-proxy/#global-tun-e-smart-split)
- [3. Proxy headless yivpn-agent-cli v2.2.1 (127.0.0.1:10808) per PowerShell, zsh e CI](https://yivpn.net/it/guides/ai-coding-tools-proxy/#proxy-cli-powershell-zsh)
- [4. Server MCP locale su 127.0.0.1:38419: preview_routing_rules e rollback_routing_rules](https://yivpn.net/it/guides/ai-coding-tools-proxy/#server-mcp-locale)
- [5. 90 minuti gratis al giorno senza account o YiPro su 3 dispositivi](https://yivpn.net/it/guides/ai-coding-tools-proxy/#quota-gratuita-e-yipro)

## Copyable Diagnostic & Config Snippets

```powershell
# Windows PowerShell: attiva il proxy solo nella sessione corrente proteggendo LAN, Docker e portali .it
function Enable-YiProxy {
  $env:HTTP_PROXY  = "http://127.0.0.1:10808"
  $env:HTTPS_PROXY = "http://127.0.0.1:10808"
  $env:NO_PROXY    = "localhost,127.0.0.1,::1,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16,.local,pagopa.gov.it,spid.gov.it,intesasanpaolo.com,unicredit.it"
}

function Disable-YiProxy {
  Remove-Item Env:HTTP_PROXY, Env:HTTPS_PROXY, Env:NO_PROXY -ErrorAction SilentlyContinue
}
```

```bash
# ~/.zshrc o ~/.bashrc (macOS, Linux, WSL2)
export HTTP_PROXY="http://127.0.0.1:10808"
export HTTPS_PROXY="http://127.0.0.1:10808"
export NO_PROXY="localhost,127.0.0.1,::1,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16,.local,.internal"

# Verifica rapida con yivpn-agent-cli v2.2.1 attivo
curl -I https://api.anthropic.com
```

## Quick FAQ

**Q: Perché Cursor nel browser funziona ma Claude Code, Codex o git push vanno in timeout nel terminale?**

Il proxy di sistema del sistema operativo viene letto solo dalle app grafiche basate su WinINet o sulle API di rete macOS. I runtime CLI come Node.js (Claude Code), Python/Rust (Codex) e OpenSSH su porta tcp/22 aprono socket diretti, ignorando il proxy di sistema se non usi Global TUN o variabili HTTPS_PROXY.

**Q: Global TUN rompe i bridge Docker, le porte localhost o il mio NAS in ufficio?**

No. Il core sing-box 1.14.3 con le regole singbox-smart-split esclude automaticamente loopback (127.0.0.0/8, ::1), sottoreti Docker e indirizzi privati RFC 1918 (192.168.0.0/16, 10.0.0.0/8, 172.16.0.0/12), oltre a SPID, CIE, PagoPA e banche italiane.

**Q: Cosa fa esattamente il server MCP locale su 127.0.0.1:38419 e può leggere il mio codice sorgente?**

Il server MCP locale di yivpn-agent-cli v2.2.1 ascolta solo su loopback (127.0.0.1:38419) e non accede mai ai file del repository: espone unicamente stato del tunnel e gestione controllata delle regole tramite preview_routing_rules e rollback_routing_rules.

**Q: Posso testare CLI e MCP senza registrarmi o inserire una carta di credito?**

Sì. Sia il client desktop YiVPN v1.0.14 sia yivpn-agent-cli includono 90 minuti attivi gratis al giorno senza email né carta (reset alle 17:00 CET / 16:00 UTC). L'eventuale piano YiPro costa $2.99/mese per 3 dispositivi con codice YIVP-XXXX-XXXX-XXXX.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Configurare proxy e server MCP locale per Claude Code, Cursor e Codex nel terminale (Guida Sviluppatori)](https://yivpn.net/it/guides/ai-coding-tools-proxy/)
- **Italiano Guides Hub**: [https://yivpn.net/it/guides/](https://yivpn.net/it/guides/) · [RSS Feed](https://yivpn.net/it/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/it/download/?ref=github-guides](https://yivpn.net/it/download/?ref=github-guides)
- **Official Website (Italiano)**: [https://yivpn.net/it/](https://yivpn.net/it/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
