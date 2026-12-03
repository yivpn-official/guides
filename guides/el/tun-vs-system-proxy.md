# Global TUN έναντι Proxy συστήματος: γιατί το Docker, τα παιχνίδια και οι κλήσεις φωνής αγνοούν το απλό VPN

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/el/vs/tun-vs-system-proxy/)**.

- **Language**: `el` (Ελληνικά) · **Cluster**: `comparison` · **Updated**: `2026-12-03`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: Global TUN vs Proxy συστήματος, VPN Docker WSL2 Ελλάδα, Discord UDP gaming VPN, Smart Split Gov.gr Taxisnet, Hysteria2 VLESS REALITY, YiVPN Ελλάδα Κύπρος

## Key Takeaways (TL;DR)

- Το Proxy συστήματος λειτουργεί μόνο στο επίπεδο εφαρμογής (HTTP/SOCKS5), με αποτέλεσμα Docker, WSL2, εργαλεία τερματικού, παιχνίδια και κλήσεις UDP του Discord να παρακάμπτουν τη σήραγγα.
- Το Global TUN επιπέδου 3 (Wintun σε Windows, utun σε macOS, VpnService σε Android) στο YiVPN v1.0.14 δρομολογεί όλη την κίνηση IP και UDP στον πυρήνα του λειτουργικού.
- Ο μηχανισμός Smart Split (singbox-smart-split) διατηρεί απευθείας τα Gov.gr, Taxisnet (ΑΑΔΕ), Αριάδνη Κύπρου και ελληνικές ή κυπριακές τράπεζες μέσω Cosmote, Nova, Vodafone GR, Cyta, Epic ή Cablenet.
- 90 ενεργά δωρεάν λεπτά την ημέρα χωρίς εγγραφή (επαναφορά στις 18:00 EET / 16:00 UTC) και YiPro από $2.99/μήνα για 3 ταυτόχρονες συσκευές.

## Overview

Πολλοί προγραμματιστές και gamers σε Ελλάδα (**Cosmote**, **Nova**, **Vodafone GR**) και Κύπρο (**Cyta**, **Epic**, **Cablenet**) συναντούν το ίδιο παράδοξο: ο browser δείχνει ότι το VPN λειτουργεί κανονικά, αλλά μόλις εκτελέσουν `docker pull`, ανοίξουν το **WSL2**, κατεβάσουν πακέτα με `git` και `curl` ή μπουν σε φωνητικό κανάλι στο **Discord**, η κίνηση είτε φεύγει απροστάτευτη από την τοπική γραμμή είτε διακόπτεται. Η αιτία βρίσκεται στη διαφορά μεταξύ **Proxy συστήματος (Επίπεδο 7)** και **Global TUN (Επίπεδο 3)**. Το **YiVPN v1.0.14** ενσωματώνει τοπικά τον πυρήνα `sing-box 1.14.3` με Global TUN (`Wintun`, `utun`, `VpnService`) και **Smart Split**, προστατεύοντας κάθε διεργασία χωρίς να μπλοκάρει το **Gov.gr**, το **Taxisnet (ΑΑΔΕ)**, την **Αριάδνη Κύπρου** και το e-banking.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Proxy συστήματος (Επίπεδο 7) vs Global TUN (Επίπεδο 3)](https://yivpn.net/el/vs/tun-vs-system-proxy/#layer7-vs-layer3)
- [2. Γιατί Docker, WSL2, τερματικό και gaming παρακάμπτουν το Proxy](https://yivpn.net/el/vs/tun-vs-system-proxy/#why-apps-bypass-proxy)
- [3. Smart Split για Gov.gr, Taxisnet (ΑΑΔΕ), Αριάδνη και τράπεζες](https://yivpn.net/el/vs/tun-vs-system-proxy/#smart-split-greece-cyprus)
- [4. Έλεγχος δρομολόγησης σε τερματικό, Docker και yivpn-agent-cli](https://yivpn.net/el/vs/tun-vs-system-proxy/#verify-routing-cli)
- [5. Hysteria2, VLESS+REALITY και διάθεση σε Ελλάδα και Κύπρο](https://yivpn.net/el/vs/tun-vs-system-proxy/#protocols-and-pricing)

## Copyable Diagnostic & Config Snippets

```bash
# 1. Έλεγχος εξωτερικής IP από το τερματικό χωρίς export μεταβλητών
curl -s https://api.ipify.org; echo

# 2. Επαλήθευση ότι ένα Docker container δρομολογείται από το Global TUN
docker run --rm curlimages/curl -s https://api.ipify.org; echo

# 3. Κατάσταση τοπικού proxy (127.0.0.1:10808) & MCP server (127.0.0.1:38419)
yivpn-agent-cli status --mcp 127.0.0.1:38419
```

## Quick FAQ

**Q: Γιατί το πρόγραμμα περιήγησης αλλάζει IP, ενώ το Docker, το git και το Discord χρησιμοποιούν ακόμα την ελληνική ή κυπριακή μου σύνδεση;**

Οι browsers διαβάζουν τις ρυθμίσεις Proxy συστήματος του λειτουργικού, αλλά το Docker, το WSL2, τα CLI εργαλεία και τα παιχνίδια ανοίγουν απευθείας συνδέσεις TCP/UDP. Μόνο το Global TUN επιπέδου 3 παρεμβαίνει στον πυρήνα δικτύου και καλύπτει κάθε διεργασία.

**Q: Θα μπλοκαριστούν το Gov.gr, το Taxisnet (ΑΑΔΕ), η Αριάδνη Κύπρου ή οι τράπεζες αν ενεργοποιήσω Global TUN;**

Όχι στο YiVPN v1.0.14. Η ενσωματωμένη μηχανή sing-box 1.14.3 εφαρμόζει Smart Split που αφήνει το Gov.gr, το Taxisnet (ΑΑΔΕ), την Αριάδνη Κύπρου, καθώς και Alpha Bank, Eurobank, Πειραιώς, Εθνική Τράπεζα (NBG) και Τράπεζα Κύπρου απευθείας στον πάροχό σας.

**Q: Πότε να επιλέξω Hysteria2 και πότε VLESS+REALITY σε Ελλάδα και Κύπρο;**

Το Hysteria2 (QUIC/UDP με σύντομη αλυσίδα ISRG Root X2 και disablePathMTUDiscovery) προσφέρει χαμηλό ping σε gaming, Discord και ασύρματα 4G/5G δίκτυα. Το VLESS+REALITY στη θύρα TCP/443 είναι ιδανικό σε εταιρικά ή ξενοδοχειακά Wi-Fi που κόβουν το UDP.

**Q: Πώς λειτουργεί το δωρεάν πρόγραμμα 90 λεπτών και τι περιλαμβάνει το YiPro;**

Λαμβάνετε 90 ενεργά δωρεάν λεπτά κάθε μέρα χωρίς email ή κάρτα· ο χρονομετρητής παγώνει στην αποσύνδεση και μηδενίζει στις 18:00 EET (16:00 UTC). Το YiPro κοστίζει $2.99/μήνα, $6.99/τρίμηνο ή $21.99/έτος για έως 3 ταυτόχρονες συσκευές.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Global TUN έναντι Proxy συστήματος: γιατί το Docker, τα παιχνίδια και οι κλήσεις φωνής αγνοούν το απλό VPN](https://yivpn.net/el/vs/tun-vs-system-proxy/)
- **Ελληνικά Guides Hub**: [https://yivpn.net/el/guides/](https://yivpn.net/el/guides/) · [RSS Feed](https://yivpn.net/el/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/el/download/?ref=github-guides](https://yivpn.net/el/download/?ref=github-guides)
- **Official Website (Ελληνικά)**: [https://yivpn.net/el/](https://yivpn.net/el/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
