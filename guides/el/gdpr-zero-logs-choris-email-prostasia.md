# GDPR και πολιτική μηδενικών καταγραφών (Zero-Logs) χωρίς email ή τηλέφωνο: πώς λειτουργεί ο κωδικός 16 χαρακτήρων

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/el/guides/gdpr-zero-logs-choris-email-prostasia/)**.

- **Language**: `el` (Ελληνικά) · **Cluster**: `crossborder` · **Updated**: `2026-12-15`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: GDPR VPN χωρίς email, Zero-Logs VPN Ελλάδα Κύπρος, κωδικός 16 χαρακτήρων VPN, sing-box 1.14.3 Smart Split, Gov.gr Taxisnet VPN, YiVPN ιδιωτικότητα

## Key Takeaways (TL;DR)

- Η ελαχιστοποίηση δεδομένων κατά τον GDPR ξεκινά από την απουσία λογαριασμού: ο ανώνυμος κωδικός 16 χαρακτήρων (YIVP-XXXX-XXXX-XXXX) καταργεί την ανάγκη για email ή αριθμό τηλεφώνου.
- Ένας κωδικός YiPro προστατεύει ταυτόχρονα έως 3 συσκευές σε Cosmote, Nova, Cyta και Cablenet, χωρίς αρχεία δραστηριότητας ή βάσεις κωδικών πρόσβασης.
- Το YiVPN v1.0.14 ενσωματώνει 100 % offline τον πυρήνα sing-box 1.14.3 και ανοιχτού κώδικα κανόνες Smart Split για Gov.gr, Taxisnet, Αριάδνη και ελληνικές/κυπριακές τράπεζες.
- Δοκιμάστε δωρεάν 90 ενεργά λεπτά ημερησίως χωρίς εγγραφή (μηδενισμός στις 18:00 EET / 16:00 UTC) ή αναβαθμίστε από $2.99/μήνα.

## Overview

Η πραγματική πολιτική μηδενικών καταγραφών (**Zero-Logs**) σύμφωνα με τις αρχές ελαχιστοποίησης δεδομένων του **GDPR** ξεκινά πριν καν ανοίξει η κρυπτογραφημένη σήραγγα: χωρίς απαίτηση για email, αριθμό τηλεφώνου ή προσωπικό προφίλ. Με το **YiVPN v1.0.14**, ένας ανώνυμος κωδικός 16 χαρακτήρων (`YIVP-XXXX-XXXX-XXXX`) προστατεύει έως **3 συσκευές ταυτόχρονα** σε **Cosmote**, **Nova**, **Cyta** και **Cablenet**, με 100 % offline `sing-box 1.14.3` και **Smart Split** για **Gov.gr**, **Taxisnet**, **Αριάδνη** και τράπεζες. Η δωρεάν χρήση προσφέρει **90 ενεργά λεπτά ημερησίως** (μηδενισμός `18:00 EET` / `16:00 UTC`), ενώ το YiPro ξεκινά από `$2.99/μήνα`.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Αρχή ελαχιστοποίησης δεδομένων GDPR: γιατί το email είναι περιττός κίνδυνος](https://yivpn.net/el/guides/gdpr-zero-logs-choris-email-prostasia/#gdpr-elaxistopoiisi-dedomenon)
- [2. Πώς ο κωδικός 16 χαρακτήρων καλύπτει 3 συσκευές ταυτόχρονα χωρίς Zero-Logs συμβιβασμούς](https://yivpn.net/el/guides/gdpr-zero-logs-choris-email-prostasia/#kodikos-16-charaktiron)
- [3. Offline sing-box 1.14.3 + Smart Split για Gov.gr, Taxisnet, Αριάδνη και e-Banking](https://yivpn.net/el/guides/gdpr-zero-logs-choris-email-prostasia/#smart-split-ellada-kypros)
- [4. Επαλήθευση Smart Split και κρυπτογραφημένης εξόδου από το τερματικό](https://yivpn.net/el/guides/gdpr-zero-logs-choris-email-prostasia/#epalitheusi-stous-stathmous)
- [5. Ξεκινήστε με 90 δωρεάν λεπτά ημερησίως ή YiPro για 3 συσκευές](https://yivpn.net/el/guides/gdpr-zero-logs-choris-email-prostasia/#xekiniste-dorian-timi)

## Copyable Diagnostic & Config Snippets

```bash
# 1. Έλεγχος της δημόσιας IP εξόδου της κρυπτογραφημένης σήραγγας
curl -sS https://api.ipify.org && echo " <- Εξωτερική IP YiVPN"

# 2. Έλεγχος χρόνου απόκρισης TLS προς Gov.gr μέσω Smart Split
curl -o /dev/null -sS -w "Gov.gr HTTP:%{http_code} DNS:%{time_namelookup}s TTFB:%{time_starttransfer}s\n" https://www.gov.gr
```

```powershell
# Επαλήθευση εξωτερικής IP σήραγγας και άμεσης πρόσβασης TCP/443 σε Gov.gr
(Invoke-RestMethod -Uri "https://api.ipify.org?format=json").ip
Test-NetConnection -ComputerName www.gov.gr -Port 443 | Select-Object ComputerName, RemoteAddress, TcpTestSucceeded
```

## Quick FAQ

**Q: Γιατί ένας κωδικός 16 χαρακτήρων χωρίς email προστατεύει καλύτερα το απόρρητο κατά τον GDPR;**

Όταν μια υπηρεσία VPN δεν συλλέγει διεύθυνση email, τηλέφωνο ή προσωπικό προφίλ, μειώνει δραστικά τα προσωπικά δεδομένα που θα μπορούσαν να εκτεθούν σε διαρροή βάσης δεδομένων ή επιθέσεις phishing. Ο κωδικός YIVP-XXXX-XXXX-XXXX λειτουργεί αποκλειστικά ως ανώνυμο κλειδί πρόσβασης για έως 3 συσκευές ταυτόχρονα.

**Q: Πώς λειτουργεί το Smart Split με Gov.gr, Taxisnet, Αριάδνη και τις τράπεζες;**

Ο ενσωματωμένος πυρήνας sing-box 1.14.3 εφαρμόζει τους ανοιχτού κώδικα κανόνες singbox-smart-split, ώστε οι συνδέσεις προς Gov.gr, Taxisnet (ΑΑΔΕ), Αριάδνη, Bank of Cyprus, Alpha Bank, Eurobank, Πειραιώς και Εθνική Τράπεζα να περνούν απευθείας από τον πάροχό σας (Cosmote, Nova, Cyta ή Cablenet), ενώ η διεθνής κίνηση κρυπτογραφείται.

**Q: Τι πρωτόκολλα χρησιμοποιεί το YiVPN σε δίκτυα με αστάθεια ή περιορισμούς;**

Το YiVPN v1.0.14 υποστηρίζει Hysteria2 (QUIC/UDP με σύντομη αλυσίδα πιστοποιητικού ISRG Root X2 και disablePathMTUDiscovery: true για απώλειες πακέτων) και VLESS+REALITY (TCP/443 Vision με BBR/fq και 32 MiB buffers) όταν εταιρικά ή ξενοδοχειακά δίκτυα φιλτράρουν το UDP.

**Q: Πόσο κοστίζει και τι περιλαμβάνει η δωρεάν χρήση σε Ελλάδα και Κύπρο;**

Χωρίς εγγραφή ή κάρτα έχετε 90 ενεργά λεπτά δωρεάν κάθε μέρα (το χρονόμετρο παύει όταν αποσυνδέεστε και μηδενίζεται στις 18:00 EET / 16:00 UTC). Το πρόγραμμα YiPro καλύπτει έως 3 συσκευές ταυτόχρονα με $2.99/μήνα, $6.99/τρίμηνο ή $21.99/έτος, με προαιρετική στατική οικιακή IP από $4.29/μήνα.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [GDPR και πολιτική μηδενικών καταγραφών (Zero-Logs) χωρίς email ή τηλέφωνο: πώς λειτουργεί ο κωδικός 16 χαρακτήρων](https://yivpn.net/el/guides/gdpr-zero-logs-choris-email-prostasia/)
- **Ελληνικά Guides Hub**: [https://yivpn.net/el/guides/](https://yivpn.net/el/guides/) · [RSS Feed](https://yivpn.net/el/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/el/download/?ref=github-guides](https://yivpn.net/el/download/?ref=github-guides)
- **Official Website (Ελληνικά)**: [https://yivpn.net/el/](https://yivpn.net/el/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
