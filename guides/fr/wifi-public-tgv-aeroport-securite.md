# Wi-Fi public TGV INOUI, aéroports CDG/Orly et hôtels : sécuriser ses sessions professionnelles en 1 clic

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/fr/guides/wifi-public-tgv-aeroport-securite/)**.

- **Language**: `fr` (Français) · **Cluster**: `crossborder` · **Updated**: `2026-12-07`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: Wi-Fi TGV INOUI VPN sécurité, Wi-Fi aéroport CDG Orly VPN, portail captif hôtel VPN, Hysteria2 VLESS REALITY TGV, Smart Split Crédit Agricole Impots

## Key Takeaways (TL;DR)

- Sur le Wi-Fi _SNCF_WIFI_INOUI, à Paris-CDG/Orly et à l'hôtel, validez toujours le portail captif avant d'activer le tunnel afin d'éviter le blocage des requêtes d'authentification.
- À 300 km/h en TGV, Hysteria2 (chaîne courte ISRG Root X2, disablePathMTUDiscovery: true, mode: auto) absorbe les bascules d'antennes Orange, Free, SFR et Bouygues mieux qu'un tunnel TCP classique.
- Sur les réseaux d'hôtels qui filtrent l'UDP, YiVPN v1.0.14 bascule vers VLESS+REALITY sur TCP/443 (Vision, TLS 1.3) tout en conservant Crédit Agricole, BNP Paribas, BoursoBank, Ameli et Impots.gouv en DIRECT via singbox-smart-split.
- Testez gratuitement 90 minutes actives par jour sans compte ni carte (réinitialisation à 17:00 CET / 16:00 UTC), ou passez à YiPro à $2.99/mois pour 3 appareils simultanés avec code YIVP-XXXX-XXXX-XXXX.

## Overview

En déplacement professionnel à bord d'un **TGV INOUI** (`_SNCF_WIFI_INOUI`), dans les terminaux de **Paris-CDG** ou d'**Orly**, ou sur le Wi-Fi d'un hôtel, deux problèmes techniques surviennent immédiatement : le **portail captif** bloque le VPN au démarrage et les **bascules d'antennes à 300 km/h** (ou les pare-feux hôteliers stricts) font décrocher les tunnels classiques. **YiVPN v1.0.14** (intégrant `sing-box 1.14.3` 100 % hors ligne) sécurise ces sessions en 1 clic grâce à **Hysteria2** (chaîne courte `ISRG Root X2`, `disablePathMTUDiscovery: true`, `mode: auto`), un repli **VLESS+REALITY** sur `TCP/443` et [singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split) pour garder **Crédit Agricole**, **BNP Paribas**, **BoursoBank**, **Ameli** et **Impots.gouv** en `DIRECT`.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Risques sur _SNCF_WIFI_INOUI, à CDG/Orly et à l'hôtel — et l'ordre du portail captif](https://yivpn.net/fr/guides/wifi-public-tgv-aeroport-securite/#portail-captif-et-risques)
- [2. Pourquoi Hysteria2 tient à 300 km/h là où les tunnels TCP décrochent](https://yivpn.net/fr/guides/wifi-public-tgv-aeroport-securite/#hysteria2-tgv-handoffs)
- [3. Smart Split pour Crédit Agricole, BNP Paribas, BoursoBank, Ameli et Impots.gouv](https://yivpn.net/fr/guides/wifi-public-tgv-aeroport-securite/#smart-split-banques-france)
- [4. Essai gratuit 90 min/jour sans compte et YiPro pour 3 appareils](https://yivpn.net/fr/guides/wifi-public-tgv-aeroport-securite/#essai-gratuit-et-yipro)

## Copyable Diagnostic & Config Snippets

```bash
# Vérifier après validation du portail captif que le proxy local/TUN route bien l'IP de sortie
curl -s https://api.ipify.org
# Sur poste développeur avec yivpn-agent-cli v2.2.1 (Mode A 127.0.0.1:10808) :
yivpn-agent-cli status --json
curl -I -x socks5h://127.0.0.1:10808 https://www.impots.gouv.fr
```

## Quick FAQ

**Q: Pourquoi le portail _SNCF_WIFI_INOUI ou celui de mon hôtel ne s'affiche-t-il pas quand le VPN est déjà activé ?**

Un portail captif intercepte les premières requêtes HTTP et DNS locales pour autoriser votre adresse MAC. Si un tunnel Global TUN est déjà actif avec blocage de fuite, ces requêtes partent dans un tunnel encore bloqué par le routeur du train ou de l'hôtel. Validez d'abord le portail sans VPN, puis activez YiVPN en 1 clic.

**Q: Pourquoi Hysteria2 tient-il mieux à 300 km/h sur TGV INOUI qu'un VPN TCP classique ?**

Lors des changements rapides d'antennes Orange, Free, SFR ou Bouygues et des traversées de tunnels ferroviaires, la latence et la MTU varient brutalement. Hysteria2 repose sur QUIC avec une chaîne courte ISRG Root X2, disablePathMTUDiscovery: true et mode: auto, évitant les resets de session TCP et les trous noirs MTU.

**Q: Mes applications Crédit Agricole, BNP Paribas, BoursoBank, Ameli ou Impots.gouv fonctionnent-elles avec Smart Split ?**

Oui. YiVPN v1.0.14 embarque sing-box 1.14.3 hors ligne avec singbox-smart-split : les banques françaises et services publics (Crédit Agricole, BNP Paribas, BoursoBank, Ameli, Impots.gouv) restent en sortie DIRECT sur votre connexion, tandis que vos outils pro et messageries passent dans le tunnel chiffré.

**Q: Comment fonctionne le quota gratuit de 90 minutes par jour en déplacement ?**

Sans créer de compte ni renseigner d'e-mail, vous disposez de 90 minutes actives quotidiennes (le compteur se met en pause dès que vous coupez le VPN) réinitialisées chaque jour à 17:00 CET (16:00 UTC). Pour un usage continu, YiPro coûte $2.99/mois ($6.99/trimestre, $21.99/an) pour 3 appareils simultanés.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Wi-Fi public TGV INOUI, aéroports CDG/Orly et hôtels : sécuriser ses sessions professionnelles en 1 clic](https://yivpn.net/fr/guides/wifi-public-tgv-aeroport-securite/)
- **Français Guides Hub**: [https://yivpn.net/fr/guides/](https://yivpn.net/fr/guides/) · [RSS Feed](https://yivpn.net/fr/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/fr/download/?ref=github-guides](https://yivpn.net/fr/download/?ref=github-guides)
- **Official Website (Français)**: [https://yivpn.net/fr/](https://yivpn.net/fr/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
