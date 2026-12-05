# Connexion 4G et fibre instable au Liban : pourquoi QUIC / Hysteria2 tient mieux que les VPN classiques

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/fr/guides/liban-connexion-instable-quic-hysteria2/)**.

- **Language**: `fr` (Français) · **Cluster**: `crossborder` · **Updated**: `2026-12-05`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: VPN Liban connexion instable, Ogero Alfa Touch perte de paquets, Hysteria2 QUIC Liban télétravail, WireGuard coupure électricité Liban, VLESS REALITY TCP 443 Beyrouth, YiVPN Smart Split .lb

## Key Takeaways (TL;DR)

- Au Liban, les bascules électriques et la saturation sur Ogero, Alfa et Touch provoquent de brusques pertes de paquets qui font décrocher WireGuard et OpenVPN.
- YiVPN v1.0.14 exploite Hysteria2 (QUIC/UDP) avec la chaîne courte Let's Encrypt ISRG Root X2, disablePathMTUDiscovery: true et mode: auto pour maintenir le débit sans blocage de fenêtre.
- En cas de bridage UDP strict sur un point d'accès d'hôtel ou de bureau à Beyrouth, VLESS+REALITY (TCP/443, Vision, TLS 1.3) prend le relais.
- Test gratuit de 90 minutes actives par jour sans inscription (réinitialisation à 18h00 EET / 16h00 UTC), ou YiPro à $2.99/mois pour 3 appareils simultanés via un code YIVP-XXXX-XXXX-XXXX.

## Overview

Pour les développeurs, graphistes et consultants en télétravail à Beyrouth, Jounieh ou Tripoli, la qualité d'une liaison **Ogero** (DSL/FTTC/FTTH) ou d'un partage **4G Alfa / Touch** fluctue au rythme des coupures d'électricité, des basculements entre réseau public et générateur, et des transitions de relais cellulaires. Sur ces liens à forte gigue et perte de paquets, les VPN traditionnels comme **OpenVPN** ou **WireGuard** finissent souvent par couper un appel client ou bloquer un `git push`. `YiVPN v1.0.14` (noyau `sing-box 1.14.3` embarqué 100 % hors ligne) s'appuie sur `Hysteria2` optimisé pour les réseaux dégradés, complété par `VLESS+REALITY` sur `TCP/443` et le routage sélectif [singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split).

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Ogero, Alfa et Touch : pourquoi les VPN classiques décrochent lors des bascules](https://yivpn.net/fr/guides/liban-connexion-instable-quic-hysteria2/#instabilite-reseau-liban)
- [2. Sous le capot de Hysteria2 : ISRG Root X2, disablePathMTUDiscovery et mode: auto](https://yivpn.net/fr/guides/liban-connexion-instable-quic-hysteria2/#architecture-hysteria2-quic)
- [3. Smart Split pour le Liban : garder .lb, banques locales et LAN en direct](https://yivpn.net/fr/guides/liban-connexion-instable-quic-hysteria2/#smart-split-liban)
- [4. Essai gratuit 90 minutes/jour et YiPro sur 3 appareils sans carte locale](https://yivpn.net/fr/guides/liban-connexion-instable-quic-hysteria2/#tarifs-acces-liban)

## Copyable Diagnostic & Config Snippets

```bash
# Vérifier l'état du tunnel et du proxy local HTTP/SOCKS sur poste de travail
yivpn-agent-cli status --proxy 127.0.0.1:10808

# Contrôler la version de politique Smart Split et tester la connectivité sortante
curl -x http://127.0.0.1:10808 -I https://api.github.com
```

## Quick FAQ

**Q: Pourquoi WireGuard ou OpenVPN se fige-t-il lors d'un basculement sur Alfa, Touch ou Ogero ?**

Sur Ogero DSL/fibre comme en 4G Alfa ou Touch, les micro-coupures liées aux relais d'alimentation ou à la congestion internationale entraînent une perte de paquets rafale. OpenVPN TCP subit l'effondrement de sa fenêtre de congestion, tandis qu'un tunnel WireGuard sans adaptation de débit perd la synchronisation de session.

**Q: Quel est l'intérêt de la chaîne ISRG Root X2 et de disablePathMTUDiscovery dans Hysteria2 ?**

La chaîne courte Let's Encrypt ISRG Root X2 réduit la taille des paquets initiaux afin de rester sous le budget d'amplification 3x de la RFC 9000 lors des pertes initiales. L'option disablePathMTUDiscovery: true évite les trous noirs MTU fréquents sur les routeurs PPPoE et les passerelles cellulaires au Liban.

**Q: Puis-je garder les sites .lb et les portails bancaires libanais hors du tunnel ?**

Oui. Grâce au moteur singbox-smart-split intégré dans sing-box 1.14.3, le trafic vers les domaines locaux .lb, les réseaux LAN privés et les services bancaires libanais reste en routage direct afin d'éviter les alertes de sécurité.

**Q: Comment fonctionne la limite gratuite et le passage sur 3 appareils avec YiPro ?**

Vous disposez de 90 minutes actives par jour sans e-mail ni carte bancaire (le compteur se met en pause à la déconnexion et repart à zéro chaque jour à 18h00 EET / 16h00 UTC). L'abonnement YiPro ($2.99/mois) s'active par code anonyme YIVP-XXXX-XXXX-XXXX sur 3 appareils en parallèle.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Connexion 4G et fibre instable au Liban : pourquoi QUIC / Hysteria2 tient mieux que les VPN classiques](https://yivpn.net/fr/guides/liban-connexion-instable-quic-hysteria2/)
- **Français Guides Hub**: [https://yivpn.net/fr/guides/](https://yivpn.net/fr/guides/) · [RSS Feed](https://yivpn.net/fr/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/fr/download/?ref=github-guides](https://yivpn.net/fr/download/?ref=github-guides)
- **Official Website (Français)**: [https://yivpn.net/fr/](https://yivpn.net/fr/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
