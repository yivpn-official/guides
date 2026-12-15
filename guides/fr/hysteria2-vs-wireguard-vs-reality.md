# Hysteria2 vs WireGuard vs VLESS+REALITY : quel protocole choisir sur réseau instable ?

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/fr/guides/hysteria2-vs-wireguard-vs-reality/)**.

- **Language**: `fr` (Français) · **Cluster**: `comparison` · **Updated**: `2026-12-15`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: Hysteria2 vs WireGuard, VLESS REALITY, protocole VPN réseau bridé, sing-box 1.14.3, VPN Orange Free Vidéotron, Smart Split banques françaises

## Key Takeaways (TL;DR)

- WireGuard reste la référence sur fibre stable (0 % de perte), mais son débit chute brutalement dès 5 à 15 % de perte de paquets ou lorsque l'UDP est bridé.
- Hysteria2 exploite QUIC/UDP avec une chaîne courte ISRG Root X2, disablePathMTUDiscovery: true et mode: auto pour maintenir le débit sur 5G instable ou Wi-Fi de TGV/hôtel.
- VLESS+REALITY (TCP/443 Vision avec BBR/fq et tampons de 32 MiB) passe à travers les pare-feux d'entreprise ou les réseaux publics qui bloquent intégralement l'UDP.
- YiVPN v1.0.14 embarque le noyau hors-ligne sing-box 1.14.3 avec 90 min gratuites/jour (reset 17h00 CET / 11h00 EST au Québec) et Smart Split pour les banques et Impots.gouv.

## Overview

Sur une connexion fibre domestique propre, **WireGuard** suffit amplement. En revanche, dès que le réseau subit du bridage UDP ou de la perte de paquets — en 5G dans le TGV, sur un Wi-Fi d'hôtel ou aux heures de pointe chez Orange, Free, SFR, Vidéotron ou Bell — **Hysteria2** et **VLESS+REALITY** surpassent nettement WireGuard. Dans **YiVPN v1.0.14**, ces deux protocoles s'appuient sur le noyau hors-ligne `sing-box 1.14.3` pour s'adapter automatiquement aux conditions réelles de la ligne.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Comportement sous 0 %, 5 % et 15 % de perte de paquets](https://yivpn.net/fr/guides/hysteria2-vs-wireguard-vs-reality/#comparatif-perte-paquets)
- [2. Hysteria2 : pourquoi la chaîne courte ISRG Root X2 change tout](https://yivpn.net/fr/guides/hysteria2-vs-wireguard-vs-reality/#hysteria2-chaine-courte)
- [3. VLESS+REALITY (TCP/443 Vision + BBR/fq) face au bridage UDP](https://yivpn.net/fr/guides/hysteria2-vs-wireguard-vs-reality/#vless-reality-tcp)
- [4. Noyau hors-ligne sing-box 1.14.3 et Smart Split bancaire](https://yivpn.net/fr/guides/hysteria2-vs-wireguard-vs-reality/#singbox-smart-split)
- [5. Accès gratuit 90 min/jour et tarification YiPro](https://yivpn.net/fr/guides/hysteria2-vs-wireguard-vs-reality/#acces-gratuit-tarifs)

## Copyable Diagnostic & Config Snippets

```json
{
  "type": "hysteria2",
  "tls": {
    "enabled": true,
    "certificate_chain": "ISRG Root X2",
    "alpn": ["h3"]
  },
  "quic": {
    "disablePathMTUDiscovery": true,
    "mode": "auto"
  }
}
```

```bash
# Vérifier sous Linux/macOS le routage actif et la latence vers une passerelle locale
ip route get 1.1.1.1 2>/dev/null || route -n get 1.1.1.1
ping -c 4 -W 2 1.1.1.1
```

## Quick FAQ

**Q: Pourquoi WireGuard ralentit-il autant dans le TGV ou sur Wi-Fi d'hôtel ?**

WireGuard n'effectue pas de contrôle de congestion agressif à l'intérieur du tunnel et repose sur de l'UDP standard sans mécanisme avancé contre la perte de paquets. Dès que le Wi-Fi d'hôtel ou la 4G/5G du TGV perd 5 % de paquets, les flux TCP encapsulés réduisent fortement leur fenêtre.

**Q: Quand faut-il privilégier VLESS+REALITY plutôt que Hysteria2 ?**

Choisissez VLESS+REALITY dès qu'un réseau public, universitaire ou d'entreprise filtre l'UDP/443 ou limite le QUIC. Comme il fonctionne sur TCP/443 Vision avec BBR/fq, il ressemble à une session HTTPS classique tout en conservant une latence basse.

**Q: Combien coûte YiVPN après les 90 minutes gratuites quotidiennes ?**

Les 90 minutes actives par jour sont gratuites sans carte bancaire ni inscription (réinitialisation à 17h00 CET, soit 11h00 EST au Québec / 16h00 UTC). L'abonnement illimité YiPro couvre 3 appareils simultanés à $2.99/mois, $6.99/trimestre ou $21.99/an.

**Q: Le Smart Split fonctionne-t-il avec les banques françaises, Desjardins et LuxTrust ?**

Oui. Le routage local de sing-box 1.14.3 exclut automatiquement Crédit Agricole, BNP Paribas, BoursoBank, Impots.gouv.fr, Desjardins et LuxTrust afin d'éviter les blocages liés aux changements d'IP.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Hysteria2 vs WireGuard vs VLESS+REALITY : quel protocole choisir sur réseau instable ?](https://yivpn.net/fr/guides/hysteria2-vs-wireguard-vs-reality/)
- **Français Guides Hub**: [https://yivpn.net/fr/guides/](https://yivpn.net/fr/guides/) · [RSS Feed](https://yivpn.net/fr/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/fr/download/?ref=github-guides](https://yivpn.net/fr/download/?ref=github-guides)
- **Official Website (Français)**: [https://yivpn.net/fr/](https://yivpn.net/fr/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
