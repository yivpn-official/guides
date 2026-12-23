# YiVPN vs Windscribe en 2026 : 90 minutes gratuites par jour vs 10 Go/mois, $2.99 vs Build-a-Plan et Smart Split francophone

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/fr/vs/windscribe-vpn/)**.

- **Language**: `fr` (Français) · **Cluster**: `comparison` · **Updated**: `2026-12-23`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3) · yivpn-agent-cli v2.2.1
- **Keywords**: YiVPN vs Windscribe, alternative Windscribe France Canada, VPN gratuit sans inscription 90 minutes, Smart Split Impots.gouv Crédit Agricole Desjardins, Orange Free Vidéotron Hysteria2, yivpn-agent-cli MCP

## Key Takeaways (TL;DR)

- Windscribe offre 2 Go/mois sans e-mail (10 Go/mois avec adresse confirmée), alors que YiVPN v1.0.14 propose 90 minutes actives par jour sans aucun compte (réinitialisation à 17h00 CET / 11h00 EST / 00h00 UTC+8) et sans plafond de volume.
- Windscribe Pro coûte $9/mois (ou dès $3/mois avec Build-a-Plan pour deux pays et R.O.B.E.R.T.) ; YiPro démarre à $2.99/mois ($6.99/trimestre, $21.99/an, IP résidentielle dédiée optionnelle dès $4.29/mois) avec accès complet sur 3 appareils simultanés.
- Sur les réseaux Orange, Free, SFR ou Vidéotron soumis à la congestion du soir ou au filtrage UDP en hôtel, YiVPN associe Hysteria2 (chaîne courte ISRG Root X2, disablePathMTUDiscovery: true, mode: auto) et VLESS+REALITY (TCP/443 Vision + BBR/fq) dans sing-box 1.14.3.
- singbox-smart-split maintient Impots.gouv, Crédit Agricole, Desjardins, LuxTrust et TWINT en routage DIRECT par défaut, tandis que yivpn-agent-cli v2.2.1 (127.0.0.1:10808) et le serveur MCP local (127.0.0.1:38419) automatisent les règles.

## Overview

Pour les utilisateurs en France, au Québec, en Belgique, au Luxembourg ou en Suisse romande, **Windscribe** s'est imposé comme une référence du VPN freemium : **10 Go par mois** après confirmation d'adresse e-mail, un configurateur **Build-a-Plan** souple dès **$3/mois** ou une formule Pro à **$9/mois** avec le bloqueur **R.O.B.E.R.T.** et des connexions simultanées illimitées. Toutefois, dès que le quota de 10 Go fond après une sauvegarde cloud, que le routage du soir sature sur **Orange**, **Free**, **SFR** ou **Vidéotron**, ou que les contrôles de **Impots.gouv**, du **Crédit Agricole**, de **Desjardins**, de **LuxTrust** et de **TWINT** rejettent une IP étrangère, les limites pratiques apparaissent. **YiVPN v1.0.14** aborde ces usages différemment avec **90 minutes actives gratuites par jour sans inscription**, un abonnement à **`$2.99/mois`** pour **3 appareils simultanés**, le duo **`Hysteria2` + `VLESS+REALITY`** sur **`sing-box 1.14.3`** et un serveur **MCP local**.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Grille comparative : tarifs, quotas et protocoles](https://yivpn.net/fr/vs/windscribe-vpn/#comparatif-technique)
- [2. 90 minutes actives par jour sans compte vs plafond de 10 Go/mois](https://yivpn.net/fr/vs/windscribe-vpn/#gratuit-sans-compte-vs-10go)
- [3. Stabilité sur Orange, Free, SFR et Vidéotron : Hysteria2 et VLESS+REALITY](https://yivpn.net/fr/vs/windscribe-vpn/#peering-orange-free-sfr-videotron)
- [4. Smart Split natif pour Impots.gouv, Crédit Agricole, Desjardins, LuxTrust et TWINT](https://yivpn.net/fr/vs/windscribe-vpn/#smart-split-francophone)
- [5. Automatisation développeur : MCP local (127.0.0.1:38419) et yivpn-agent-cli v2.2.1](https://yivpn.net/fr/vs/windscribe-vpn/#mcp-local-et-cli)

## Copyable Diagnostic & Config Snippets

```bash
# Lancer le proxy headless yivpn-agent-cli v2.2.1 (essai $0 : 90 min / 1 GiB)
curl -fsSL https://yivpn.net/vpn-api/yivpn-agent.mjs -o yivpn-agent.mjs
node yivpn-agent.mjs connect --auto-trial --port 10808

# Prévisualiser une règle DIRECT via le MCP local (127.0.0.1:38419)
curl -s -X POST http://127.0.0.1:38419/mcp \
  -H "Authorization: Bearer $YIVPN_MCP_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"method":"tools/call","params":{"name":"preview_routing_rules","arguments":{"directDomains":["impots.gouv.fr","credit-agricole.fr"]} } }'
```

## Quick FAQ

**Q: Quelle est la différence entre les 90 minutes quotidiennes de YiVPN et les 10 Go mensuels de Windscribe ?**

Chez Windscribe, l'offre gratuite sans e-mail est limitée à 2 Go par mois et passe à 10 Go par mois après validation d'une adresse e-mail. YiVPN v1.0.14 ne demande ni e-mail ni carte bancaire : vous disposez de 90 minutes actives chaque jour, sans quota de gigaoctets, avec mise en pause dès la déconnexion et remise à zéro à 17h00 CET / 11h00 EST (00h00 UTC+8).

**Q: Comment se compare YiPro à $2.99/mois face à Windscribe Pro et Build-a-Plan ?**

Windscribe Pro coûte $9/mois pour un nombre illimité d'appareils, tandis que Build-a-Plan débute à $3/mois pour un choix restreint d'emplacements plus R.O.B.E.R.T. YiPro inclut tous les nœuds à $2.99/mois ($6.99/trimestre ou $21.99/an) pour 3 appareils simultanés, avec option d'IP résidentielle dédiée dès $4.29/mois.

**Q: Mes portails Impots.gouv, Crédit Agricole, Desjardins, LuxTrust et TWINT fonctionnent-ils sans coupure ?**

Oui. Windscribe exige de configurer manuellement le split tunneling par application ou par IP. YiVPN v1.0.14 intègre singbox-smart-split dans son moteur hors-ligne sing-box 1.14.3 afin de laisser automatiquement Impots.gouv, Crédit Agricole, Desjardins, LuxTrust, TWINT et votre box locale en accès DIRECT.

**Q: Pourquoi Hysteria2 et VLESS+REALITY résistent-ils mieux sur Orange, Free, SFR ou Vidéotron ?**

Lorsque le peering du soir ralentit WireGuard ou qu'un Wi-Fi public bloque les ports UDP, Hysteria2 compense la perte de paquets grâce à QUIC (chaîne courte ISRG Root X2, disablePathMTUDiscovery: true et mode: auto), et VLESS+REALITY bascule sur TCP/443 (Vision avec BBR et fq côté serveur).

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [YiVPN vs Windscribe en 2026 : 90 minutes gratuites par jour vs 10 Go/mois, $2.99 vs Build-a-Plan et Smart Split francophone](https://yivpn.net/fr/vs/windscribe-vpn/)
- **Français Guides Hub**: [https://yivpn.net/fr/guides/](https://yivpn.net/fr/guides/) · [RSS Feed](https://yivpn.net/fr/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/fr/download/?ref=github-guides](https://yivpn.net/fr/download/?ref=github-guides)
- **Official Website (Français)**: [https://yivpn.net/fr/](https://yivpn.net/fr/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
