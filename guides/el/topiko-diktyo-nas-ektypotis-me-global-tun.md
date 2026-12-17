# Διατήρηση πρόσβασης σε τοπικό NAS, Smart TV και εκτυπωτή LAN ενώ είναι ενεργό το Global TUN VPN

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/el/guides/topiko-diktyo-nas-ektypotis-me-global-tun/)**.

- **Language**: `el` (Ελληνικά) · **Cluster**: `dev` · **Updated**: `2026-12-17`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3) · yivpn-agent-cli v2.2.1
- **Keywords**: Global TUN NAS πρόσβαση, VPN τοπικός εκτυπωτής LAN, RFC1918 mDNS .local παράκαμψη, singbox-smart-split Ελλάδα Κύπρος, Cosmote Cyta NAS VPN, YiVPN MCP 127.0.0.1:38419

## Key Takeaways (TL;DR)

- Ένα ακατέργαστο Global TUN χωρίς παράκαμψη RFC1918 (192.168.0.0/16, 10.0.0.0/8) και mDNS (.local) παγιδεύει την τοπική κίνηση προς Synology NAS, εκτυπωτή LAN και Chromecast.
- Το YiVPN v1.0.14 με ενσωματωμένο sing-box 1.14.3 και singbox-smart-split αφήνει τα ιδιωτικά υποδίκτυα LAN, το Gov.gr, το Taxisnet, την Αριάδνη και ελληνικές/κυπριακές τράπεζες σε κατάσταση DIRECT.
- Μέσω του τοπικού MCP server (127.0.0.1:38419 με YIVPN_MCP_TOKEN) μπορείτε να ελέγχετε κανόνες με preview_routing_rules, να εφαρμόζετε με apply_routing_rules (policyVersion) ή να ανακαλείτε με rollback_routing_rules.
- Δοκιμάστε δωρεάν 90 ενεργά λεπτά ημερησίως χωρίς εγγραφή (μηδενισμός στις 18:00 EET / 16:00 UTC) ή αναβαθμίστε σε YiPro ($2.99/μήνα, $6.99/τρίμηνο, $21.99/έτος) για 3 ταυτόχρονες συσκευές.

## Overview

Όταν ενεργοποιείτε ένα **Global TUN VPN** σε **Windows 11**, **macOS 15** ή **Android 15**, η πιο συχνή παρενέργεια στο σπίτι ή το γραφείο σε **Cosmote**, **Nova**, **Vodafone GR**, **Cyta**, **Epic** ή **Cablenet** είναι να «χαθούν» ξαφνικά το **Synology NAS**, ο δικτυακός εκτυπωτής, η **Smart TV** ή το **Chromecast**. Με τον ενσωματωμένο πυρήνα `sing-box 1.14.3` του **YiVPN v1.0.14** και το `singbox-smart-split`, τα ιδιωτικά υποδίκτυα `RFC1918` και το `.local` mDNS μένουν `DIRECT` μαζί με **Gov.gr**, **Taxisnet**, **Αριάδνη** και **e-Banking**, χωρίς να κλείνετε τη σήραγγα.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Γιατί το Global TUN απομονώνει Synology NAS, εκτυπωτή και Chromecast](https://yivpn.net/el/guides/topiko-diktyo-nas-ektypotis-me-global-tun/#giati-apomononetai-to-lan)
- [2. Πίνακας δρομολόγησης LAN & υπηρεσιών με singbox-smart-split](https://yivpn.net/el/guides/topiko-diktyo-nas-ektypotis-me-global-tun/#pinakas-dromologisis-lan)
- [3. Επαλήθευση τοπικής δρομολόγησης και έλεγχος μέσω MCP (127.0.0.1:38419)](https://yivpn.net/el/guides/topiko-diktyo-nas-ektypotis-me-global-tun/#epalithefsi-lan-kai-mcp)
- [4. Γρήγορη ρύθμιση και δωρεάν δοκιμή στην Ελλάδα και την Κύπρο](https://yivpn.net/el/guides/topiko-diktyo-nas-ektypotis-me-global-tun/#grigori-rythmisi-dorean-dokimi)

## Copyable Diagnostic & Config Snippets

```bash
# 1. Επιβεβαίωση χαμηλής καθυστέρησης (< 2 ms) προς τοπικό router ή Synology NAS
ping -c 3 192.168.1.50

# 2. Επιβεβαίωση επίλυσης ονόματος mDNS (.local) στο τοπικό δίκτυο
dns-sd -G v4 nas.local   # macOS (ή avahi-resolve -n nas.local σε Linux)

# 3. Επιβεβαίωση ότι η διεθνής κίνηση εξέρχεται από τη σήραγγα YiVPN
curl -sS https://api.ipify.org
```

```json
{
  "tool": "preview_routing_rules",
  "arguments": {
    "directCidrs": ["192.168.0.0/16", "10.0.0.0/8", "10.42.0.0/16"],
    "directSuffixes": [".local", ".lan"]
  }
}
```

## Quick FAQ

**Q: Γιατί εξαφανίζεται το Synology NAS ή ο δικτυακός εκτυπωτής όταν ενεργοποιώ ένα Global TUN VPN;**

Ένας εικονικός προσαρμογέας TUN επιπέδου 3 αναλαμβάνει τη default διαδρομή (0.0.0.0/0) του συστήματος. Αν δεν εξαιρεθούν ρητά τα ιδιωτικά εύρη RFC1918 (192.168.0.0/16, 10.0.0.0/8, 172.16.0.0/12) και τα πακέτα mDNS/multicast (.local / 224.0.0.251), τα SMB shares, το AirPrint και το Chromecast αποτυγχάνουν.

**Q: Πώς προστατεύει το YiVPN τη διεθνή κίνηση χωρίς να κόβει το οικιακό LAN σε Cosmote, Nova, Vodafone GR ή Cyta;**

Το YiVPN v1.0.14 ενσωματώνει τοπικά τον πυρήνα sing-box 1.14.3 και χρησιμοποιεί τους κανόνες ανοιχτού κώδικα singbox-smart-split. Τα ιδιωτικά υποδίκτυα LAN καθώς και οι τοπικοί πόροι όπως Gov.gr, Taxisnet, Αριάδνη και e-Banking (Alpha Bank, Eurobank, Bank of Cyprus) παραμένουν DIRECT στον πάροχό σας, ενώ η εξωτερική κίνηση περνά από Hysteria2 ή VLESS+REALITY.

**Q: Μπορώ να επεξεργαστώ ή να δοκιμάσω εξατομικευμένους κανόνες LAN με ασφάλεια μέσω MCP;**

Ναι. Η desktop εφαρμογή εκθέτει τοπικά το MCP interface στη διεύθυνση 127.0.0.1:38419 με έλεγχο YIVPN_MCP_TOKEN. Μπορείτε να εκτελέσετε preview_routing_rules πριν από κάθε αλλαγή, να εφαρμόσετε με apply_routing_rules (με policyVersion) και να επανέλθετε άμεσα με rollback_routing_rules.

**Q: Ποιο είναι το κόστος του YiPro και πότε μηδενίζονται τα δωρεάν λεπτά σε Ελλάδα και Κύπρο;**

Όλοι οι χρήστες λαμβάνουν 90 ενεργά δωρεάν λεπτά την ημέρα χωρίς εγγραφή ή κάρτα, με παύση στην αποσύνδεση και ημερήσιο μηδενισμό στις 18:00 EET (16:00 UTC). Το YiPro κοστίζει $2.99/μήνα, $6.99/τρίμηνο ή $21.99/έτος για 3 ταυτόχρονες συσκευές, με προαιρετική αποκλειστική οικιακή IP από $4.29/μήνα.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Διατήρηση πρόσβασης σε τοπικό NAS, Smart TV και εκτυπωτή LAN ενώ είναι ενεργό το Global TUN VPN](https://yivpn.net/el/guides/topiko-diktyo-nas-ektypotis-me-global-tun/)
- **Ελληνικά Guides Hub**: [https://yivpn.net/el/guides/](https://yivpn.net/el/guides/) · [RSS Feed](https://yivpn.net/el/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/el/download/?ref=github-guides](https://yivpn.net/el/download/?ref=github-guides)
- **Official Website (Ελληνικά)**: [https://yivpn.net/el/](https://yivpn.net/el/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
