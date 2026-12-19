# Qu'est-ce qu'un VPN MCP ? Permettre à vos agents IA de piloter leur propre routage réseau

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/fr/guides/mcp-vpn-ai-agents/)**.

- **Language**: `fr` (Français) · **Cluster**: `ai` · **Updated**: `2026-12-19`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3) · yivpn-agent-cli v2.2.1
- **Keywords**: VPN MCP agents IA, serveur MCP local 127.0.0.1:38419, yivpn-agent-cli v2.2.1 Ed25519, preview_routing_rules apply_routing_rules rollback, singbox-smart-split Orange Free Vidéotron, YiVPN sing-box 1.14.3

## Key Takeaways (TL;DR)

- Un VPN MCP remplace le tunnel tout-ou-rien par un plan de contrôle local (127.0.0.1:38419) authentifié via YIVPN_MCP_TOKEN pour vos agents IA.
- Avant toute modification réseau, l'agent valide le diff avec preview_routing_rules, verrouille l'état via policyVersion dans apply_routing_rules et dispose de rollback_routing_rules.
- Sur serveur SSH ou CI headless, le Mode A via yivpn-agent-cli v2.2.1 (127.0.0.1:10808, clé ed25519-v1, autoRestoreWatchdog) évite toute perte d'accès sur Orange, Free, SFR, Vidéotron ou POST.
- Le profil singbox-smart-split garde Crédit Agricole, BNP, BoursoBank, Impots.gouv, Desjardins, LuxTrust et TWINT en direct ; 90 min/jour gratuites (reset 17h00 CET / 11h00 EST) ou YiPro dès $2.99/mois sur 3 appareils.

## Overview

Un **VPN MCP (Model Context Protocol)** est un client réseau capable d'exposer un plan de contrôle local structuré pour que vos agents IA (Claude Code, Cursor, Codex ou scripts autonomes) puissent inspecter, simuler et ajuster des règles de routage sans jamais casser votre accès Internet ni vos sessions SSH. Avec `YiVPN v1.0.14` (cœur `sing-box 1.14.3` embarqué 100 % hors-ligne), vous disposez à la fois du **Mode B** via serveur MCP local sur `127.0.0.1:38419` et du **Mode A** headless via `yivpn-agent-cli v2.2.1` sur `127.0.0.1:10808` — testables dès aujourd'hui avec **90 minutes actives gratuites par jour** (reset à `17h00 CET` / `11h00 EST`, soit `16:00 UTC`).

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Pourquoi les agents IA saturent avec un VPN tout-ou-rien](https://yivpn.net/fr/guides/mcp-vpn-ai-agents/#limites-vpn-classique-ia)
- [2. Mode B : piloter 127.0.0.1:38419 avec preview, policyVersion et rollback](https://yivpn.net/fr/guides/mcp-vpn-ai-agents/#mode-b-mcp-local)
- [3. Mode A : yivpn-agent-cli v2.2.1 sur 127.0.0.1:10808 sans casser SSH](https://yivpn.net/fr/guides/mcp-vpn-ai-agents/#mode-a-headless-cli)
- [4. Résilience réseau, Smart Split francophone et offre développeur](https://yivpn.net/fr/guides/mcp-vpn-ai-agents/#resilience-smart-split-offre)

## Copyable Diagnostic & Config Snippets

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

```bash
# Récupérer et démarrer le client agent headless avec essai $0 (90 min / 1 GiB)
curl -fsSLO https://yivpn.net/vpn-api/yivpn-agent.mjs
node yivpn-agent.mjs connect --auto-trial --listen 127.0.0.1:10808 --watchdog autoRestoreWatchdog

# Vérifier l'authentification ed25519-v1 et les compteurs du tunnel
node yivpn-agent.mjs status

# Diriger uniquement l'agent IA vers le loopback sans affecter SSH
HTTPS_PROXY=http://127.0.0.1:10808 ALL_PROXY=socks5h://127.0.0.1:10808 claude
```

## Quick FAQ

**Q: En quoi un VPN compatible MCP diffère-t-il d'un client VPN classique pour les agents IA ?**

Un client classique impose un tunnel global opaque impossible à inspecter ou ajuster par programme. Avec un VPN MCP comme YiVPN v1.0.14, votre assistant de code lit l'état du routage, prévisualise un changement de règle via preview_routing_rules, l'applique avec contrôle de version et peut revenir en arrière instantanément.

**Q: Le serveur MCP local sur 127.0.0.1:38419 expose-t-il mon poste sur Internet ?**

Non. Le point de terminaison écoute uniquement sur l'interface locale loopback 127.0.0.1:38419 et exige le jeton secret YIVPN_MCP_TOKEN à chaque appel, de sorte qu'aucun hôte externe sur le réseau local ou Internet ne puisse modifier vos règles sing-box 1.14.3.

**Q: Comment empêcher un agent autonome de couper ma connexion SSH sur un serveur distant ?**

Sur un hôte distant ou un runner Linux sans interface graphique, utilisez le Mode A avec yivpn-agent-cli v2.2.1 sur 127.0.0.1:10808. Il expose un proxy local sans modifier la passerelle par défaut du serveur et embarque autoRestoreWatchdog pour restaurer l'état réseau proprement en cas d'arrêt imprévu.

**Q: Mes banques et portails fiscaux restent-ils directs lorsque l'agent pilote le tunnel ?**

Oui. Le jeu de règles singbox-smart-split maintient Crédit Agricole, BNP Paribas, BoursoBank, Impots.gouv, Desjardins, LuxTrust et TWINT hors du tunnel tout en offrant 90 minutes actives gratuites par jour (reset à 17h00 CET ou 11h00 EST, soit 16h00 UTC) et YiPro à $2.99/mois pour 3 appareils.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Qu'est-ce qu'un VPN MCP ? Permettre à vos agents IA de piloter leur propre routage réseau](https://yivpn.net/fr/guides/mcp-vpn-ai-agents/)
- **Français Guides Hub**: [https://yivpn.net/fr/guides/](https://yivpn.net/fr/guides/) · [RSS Feed](https://yivpn.net/fr/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/fr/download/?ref=github-guides](https://yivpn.net/fr/download/?ref=github-guides)
- **Official Website (Français)**: [https://yivpn.net/fr/](https://yivpn.net/fr/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
