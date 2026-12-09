# Configurer un proxy pour Claude Code, Cursor et Codex (Terminal, IDE et serveur MCP local)

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/fr/guides/ai-coding-tools-proxy/)**.

- **Language**: `fr` (Français) · **Cluster**: `ai` · **Updated**: `2026-12-09`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3) · yivpn-agent-cli v2.2.1
- **Keywords**: proxy Claude Code Cursor Codex, yivpn-agent-cli 10808 Ed25519, serveur MCP local YiVPN 38419, Global TUN WSL2 Orange Free SFR Vidéotron, Smart Split Crédit Agricole BNP BoursoBank, VPN développeur sans inscription 90 minutes

## Key Takeaways (TL;DR)

- Les variables HTTP_PROXY et HTTPS_PROXY sont souvent ignorées par WSL2 en mode NAT, les builds Docker et les flux gRPC/SSE persistants de Claude Code, Cursor et OpenAI Codex.
- Le Mode A repose sur yivpn-agent-cli v2.2.1 (127.0.0.1:10808) avec authentification Ed25519 (~/.yivpn-agent/key.json), autoRestoreWatchdog sûr pour SSH et essai gratuit $0 (90 min / 1 GiB).
- Le Mode B combine le Global TUN de YiVPN v1.0.14 (cœur hors-ligne sing-box 1.14.3) et un serveur MCP local sur 127.0.0.1:38419 (YIVPN_MCP_TOKEN, preview_routing_rules, policyVersion, rollback_routing_rules).
- Le profil singbox-smart-split garde Crédit Agricole, BNP Paribas, BoursoBank, Ameli, Impots.gouv et vos domaines .fr/.ca en direct sur Orange, Free, SFR ou Vidéotron ; 90 min/jour gratuites (reset 17h00 CET / 11h00 EST) ou YiPro dès $2.99/mois pour 3 appareils.

## Overview

À Paris, Lyon, Toulouse ou Montréal, les développeurs qui enchaînent de longues sessions sur **Claude Code**, **Cursor** et **OpenAI Codex** rencontrent vite les mêmes blocages réseau : un proxy d'entreprise qui coupe les flux Server-Sent Events (SSE), un environnement **WSL2** qui contourne `WinINET`, ou un routage instable le soir sur **Orange**, **Free**, **SFR** et **Vidéotron**. `YiVPN v1.0.14` (doté du cœur 100 % hors-ligne `sing-box 1.14.3`) répond à ces scénarios avec deux modes complémentaires : le **Mode A** via `yivpn-agent-cli v2.2.1` sur `127.0.0.1:10808`, et le **Mode B** via `Global TUN` (`Wintun` / `utun`) pilotable par serveur **MCP local** sur `127.0.0.1:38419` — avec **90 minutes actives gratuites par jour** sans compte (reset à **17h00 CET** / **11h00 EST** / `16h00 UTC`).

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Mode A vs Mode B : choisir l'architecture adaptée à votre terminal et IDE](https://yivpn.net/fr/guides/ai-coding-tools-proxy/#mode-a-vs-mode-b)
- [2. Mode A : piloter yivpn-agent-cli v2.2.1 sur 127.0.0.1:10808](https://yivpn.net/fr/guides/ai-coding-tools-proxy/#mode-a-yivpn-agent-cli)
- [3. Mode B : Global TUN + serveur MCP local (127.0.0.1:38419)](https://yivpn.net/fr/guides/ai-coding-tools-proxy/#mode-b-global-tun-mcp)
- [4. Essai sans inscription et licence YiPro pour 3 appareils simultanés](https://yivpn.net/fr/guides/ai-coding-tools-proxy/#essai-et-yipro)

## Copyable Diagnostic & Config Snippets

```bash
# 1. Démarrer un essai gratuit $0 (90 minutes / 1 GiB) sur loopback 127.0.0.1:10808
yivpn-agent-cli connect --auto-trial --listen 127.0.0.1:10808 --watchdog autoRestoreWatchdog

# 2. Vérifier la signature Ed25519 (~/.yivpn-agent/key.json) et l'état du tunnel
yivpn-agent-cli status --verify-ed25519

# 3. Exporter les variables pour Claude Code et OpenAI Codex CLI
export HTTP_PROXY="http://127.0.0.1:10808"
export HTTPS_PROXY="http://127.0.0.1:10808"
export ALL_PROXY="socks5h://127.0.0.1:10808"
export NO_PROXY="localhost,127.0.0.1,192.168.1.0/24,.fr,.ca,.local"

claude --version && codex --version
```

```json
{
  "mcpServers": {
    "yivpn-local": {
      "url": "http://127.0.0.1:38419/mcp",
      "headers": {
        "Authorization": "Bearer ${YIVPN_MCP_TOKEN}"
      }
    }
  }
}
```

## Quick FAQ

**Q: Quand privilégier le Mode A (yivpn-agent-cli sur 127.0.0.1:10808) face au Mode B (Global TUN + MCP) ?**

Choisissez le Mode A sur un serveur Linux headless, un runner CI ou une session SSH distante où seuls Claude Code et Codex CLI doivent passer par un proxy local sans toucher à la table de routage globale. Sur un poste Windows 11 ou macOS 15 avec Cursor, WSL2 et Docker, le Mode B via Global TUN (Wintun/utun) capture tout le trafic IP sans configuration par outil.

**Q: Comment le serveur MCP local (127.0.0.1:38419) empêche-t-il un agent IA de couper mon réseau ?**

Chaque requête exige le jeton YIVPN_MCP_TOKEN sur loopback. Avant d'appliquer un changement avec apply_routing_rules, l'agent exécute preview_routing_rules pour inspecter le diff, vérifie la cohérence de policyVersion contre les modifications concurrentes, et peut annuler immédiatement via rollback_routing_rules.

**Q: Crédit Agricole, BNP Paribas, BoursoBank, Ameli et Impots.gouv restent-ils en direct sous Global TUN ?**

Oui. Le jeu de règles singbox-smart-split laisse les banques françaises (Crédit Agricole, BNP Paribas, BoursoBank), les portails publics (Ameli, Impots.gouv) et les domaines locaux .fr ou .ca passer directement par Orange, Free, SFR ou Vidéotron tout en chiffrant vos appels API et dépôts distants.

**Q: Comment fonctionne l'essai gratuit et combien d'appareils couvre l'abonnement YiPro ?**

L'offre gratuite donne 90 minutes actives par jour sans e-mail ni carte bancaire, avec pause automatique dès la déconnexion et remise à zéro quotidienne à 17h00 CET / 11h00 EST (16h00 UTC). En CLI, connect --auto-trial fournit aussi 90 minutes / 1 GiB à $0. YiPro ($2.99/mois, $6.99/trimestre ou $21.99/an, IP résidentielle dédiée optionnelle dès $4.29/mois) couvre 3 appareils simultanés via un code anonyme YIVP-XXXX-XXXX-XXXX.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Configurer un proxy pour Claude Code, Cursor et Codex (Terminal, IDE et serveur MCP local)](https://yivpn.net/fr/guides/ai-coding-tools-proxy/)
- **Français Guides Hub**: [https://yivpn.net/fr/guides/](https://yivpn.net/fr/guides/) · [RSS Feed](https://yivpn.net/fr/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/fr/download/?ref=github-guides](https://yivpn.net/fr/download/?ref=github-guides)
- **Official Website (Français)**: [https://yivpn.net/fr/](https://yivpn.net/fr/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
