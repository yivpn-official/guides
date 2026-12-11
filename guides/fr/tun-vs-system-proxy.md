# Global TUN vs Proxy système : pourquoi le terminal, Docker et les appels vocaux ignorent votre VPN

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/fr/vs/tun-vs-system-proxy/)**.

- **Language**: `fr` (Français) · **Cluster**: `dev` · **Updated**: `2026-12-11`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3) · yivpn-agent-cli v2.2.1
- **Keywords**: Global TUN vs proxy système, Docker WSL2 ignorent VPN, Wintun utun VpnService sing-box, Smart Split Crédit Agricole Impots.gouv, fuite DNS IPv6 Orange Free SFR, yivpn-agent-cli MCP

## Key Takeaways (TL;DR)

- Un proxy système HTTP/SOCKS5 fonctionne uniquement au niveau applicatif (couche 7) : Chrome ou Edge le suivent, mais curl, git, Docker, WSL2 et les flux UDP WebRTC de Discord l’ignorent et sortent en clair sur Orange, Free, SFR ou Bouygues.
- Le mode Global TUN de YiVPN v1.0.14 crée une interface réseau virtuelle de couche 3 (Wintun sous Windows, utun sous macOS, VpnService sous Android) pilotée par un cœur sing-box 1.14.3 100 % hors ligne, capturant TCP, UDP et les requêtes DNS/IPv6.
- Grâce à singbox-smart-split, le trafic bancaire et administratif français (Crédit Agricole, BNP Paribas, BoursoBank, Impots.gouv.fr, Ameli) reste en accès DIRECT sans faux positifs 3D Secure, tandis que les dépôts et API sortent via Hysteria2 ou VLESS+REALITY.
- Essai gratuit de 90 minutes actives par jour sans inscription (réinitialisation à 17h00 CET / 11h00 EST) ; YiPro à $2.99/mois ($6.99/trimestre, $21.99/an) pour 3 appareils simultanés, avec yivpn-agent-cli v2.2.1 (127.0.0.1:10808) et MCP (127.0.0.1:38419).

## Overview

Beaucoup de développeurs et de télétravailleurs constatent le même paradoxe : leur navigateur affiche bien une adresse IP distante, mais un `git push`, un `curl`, une image **Docker**, un shell **WSL2** ou un salon vocal **Discord** continue de passer en direct par leur **Livebox** ou **Freebox** — parfois avec des fuites DNS ou IPv6 visibles chez **Orange**, **Free**, **SFR** ou **Bouygues Telecom**. Cette différence vient du fossé technique entre un **proxy système (couche 7)** et un véritable tunnel **Global TUN (couche 3)**. Avec `YiVPN v1.0.14` (`sing-box 1.14.3` embarqué 100 % hors ligne), le mode **Global TUN** capture l’intégralité des flux applicatifs tout en gardant **Crédit Agricole**, **BNP Paribas**, **BoursoBank**, **Impots.gouv.fr** et **Ameli** en direct grâce à [singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split).

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Proxy système vs Global TUN : tableau comparatif d’architecture](https://yivpn.net/fr/vs/tun-vs-system-proxy/#comparatif-tun-proxy)
- [2. Pourquoi curl, git, Docker, WSL2 et Discord ignorent le proxy système](https://yivpn.net/fr/vs/tun-vs-system-proxy/#limites-proxy-systeme)
- [3. Comment Global TUN + singbox-smart-split protège sans bloquer les banques](https://yivpn.net/fr/vs/tun-vs-system-proxy/#global-tun-smart-split)
- [4. Mode A (yivpn-agent-cli v2.2.1) et Mode B (MCP 127.0.0.1:38419) pour les devs](https://yivpn.net/fr/vs/tun-vs-system-proxy/#cli-et-mcp-developpeurs)

## Copyable Diagnostic & Config Snippets

```bash
# Mode A : lancer un proxy local isolé sur 127.0.0.1:10808 (essai $0 : 90 min / 1 GiB)
curl -fsSL https://yivpn.net/vpn-api/yivpn-agent.mjs -o yivpn-agent.mjs
node yivpn-agent.mjs connect --auto-trial --port 10808

# Utilisation ciblée dans le terminal sans modifier le reste du système
HTTPS_PROXY=http://127.0.0.1:10808 curl -s https://www.cloudflare.com/cdn-cgi/trace | grep -E "ip=|loc="
```

## Quick FAQ

**Q: Pourquoi curl, git et Docker contournent-ils un proxy système Windows ou macOS ?**

Le proxy système ne modifie que des variables ou préférences applicatives (WinINet sur Windows, scutil sur macOS). Le noyau ne l’impose pas : Docker s’appuie sur un pont réseau virtuel, WSL2 utilise Hyper-V NAT et de nombreux outils CLI ouvrent des sockets TCP ou UDP directs sur l’interface physique.

**Q: Comment Global TUN empêche-t-il les fuites IPv6 et DNS chez Orange, Free, SFR ou Bouygues ?**

En mode Global TUN, l’interface virtuelle de couche 3 (Wintun, utun ou VpnService) intercepte l’ensemble des paquets IPv4/IPv6 ainsi que les requêtes DNS du système avant leur sortie vers la Livebox, la Freebox ou la Bbox, évitant la résolution parallèle sur les serveurs DNS du FAI.

**Q: Puis-je garder Global TUN actif tout en accédant à Crédit Agricole, BNP Paribas, BoursoBank, Impots.gouv.fr et Ameli ?**

Oui. YiVPN v1.0.14 combine Global TUN avec le moteur open source singbox-smart-split intégré dans sing-box 1.14.3. Les banques françaises, les portails publics (.gouv.fr, Ameli) et le réseau local restent automatiquement routés en DIRECT depuis votre ligne résidentielle.

**Q: Quand faut-il privilégier yivpn-agent-cli v2.2.1 (127.0.0.1:10808) ou le bridge MCP (127.0.0.1:38419) ?**

Dans un conteneur Docker, un runner CI ou une session SSH distante où créer une interface TUN risquerait de couper la connexion, yivpn-agent-cli v2.2.1 offre un proxy local sûr sur 127.0.0.1:10808. Sur poste de travail, le serveur MCP local (127.0.0.1:38419) permet à Cursor ou Claude Code de prévisualiser et d’appliquer des règles de routage avec rollback automatique.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Global TUN vs Proxy système : pourquoi le terminal, Docker et les appels vocaux ignorent votre VPN](https://yivpn.net/fr/vs/tun-vs-system-proxy/)
- **Français Guides Hub**: [https://yivpn.net/fr/guides/](https://yivpn.net/fr/guides/) · [RSS Feed](https://yivpn.net/fr/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/fr/download/?ref=github-guides](https://yivpn.net/fr/download/?ref=github-guides)
- **Official Website (Français)**: [https://yivpn.net/fr/](https://yivpn.net/fr/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
