# Ρύθμιση proxy και τοπικού MCP για Claude Code, Cursor και Codex στο τερματικό (Οδηγός Developers)

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/el/guides/ai-coding-tools-proxy/)**.

- **Language**: `el` (Ελληνικά) · **Cluster**: `dev` · **Updated**: `2026-12-01`
- **Tested Environment**: Windows 11 / macOS 15 / WSL2 Ubuntu · YiVPN v1.0.14 · yivpn-agent-cli v2.2.1
- **Keywords**: Claude Code proxy Ελλάδα, Cursor proxy ρυθμίσεις, OpenAI Codex CLI proxy, Global TUN Docker WSL2, YiVPN MCP server, Smart Split Gov.gr

## Key Takeaways (TL;DR)

- Τα CLI εργαλεία (Claude Code, Codex), το WSL2 και τα containers του Docker αγνοούν το system proxy του λειτουργικού· το Layer-3 Global TUN στο YiVPN v1.0.14 δρομολογεί όλη την κίνηση αυτόματα.
- Το Smart Split (sing-box 1.14.3) διατηρεί το Gov.gr, το Taxisnet, την Αριάδνη και το ελληνικό/κυπριακό e-banking απευθείας μέσω Cosmote, Nova, Cyta ή Cablenet.
- Σε εταιρικούς υπολογιστές χωρίς δικαιώματα διαχειριστή, το yivpn-agent-cli v2.2.1 παρέχει τοπικό HTTP/SOCKS5 endpoint στο 127.0.0.1:10808 με καθαρό NO_PROXY.
- Ο τοπικός Desktop MCP server στο 127.0.0.1:38419 επιτρέπει στους AI agents να ελέγχουν κανόνες με preview_routing_rules και rollback_routing_rules.

## Overview

Οι developers σε Αθήνα, Θεσσαλονίκη και Λεμεσό που εργάζονται σε δίκτυα **Cosmote**, **Nova**, **Cyta** ή **Cablenet** συναντούν συχνά ένα εκνευριστικό φαινόμενο: ο browser ανοίγει κανονικά, αλλά το **Claude Code**, οι agents του **Cursor**, το **OpenAI Codex CLI**, το **WSL2** και τα builds του **Docker** παγώνουν με `ETIMEDOUT` ή διακεκομμένα SSE streams πίσω από εταιρικά firewalls ή CGNAT gateways. Ο λόγος είναι ότι το τερματικό και τα containers δεν ακολουθούν το system proxy του λειτουργικού. Με το **YiVPN v1.0.14** (`sing-box 1.14.3`), το **Global TUN** επιπέδου 3 και το **Smart Split**, κάθε εργαλείο ανάπτυξης αποκτά σταθερή κρυπτογραφημένη διαδρομή ενώ το **Gov.gr**, το **Taxisnet**, η **Αριάδνη** και το **e-banking** παραμένουν απευθείας.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Γιατί το τερματικό, το Docker και το WSL2 αγνοούν το System Proxy](https://yivpn.net/el/guides/ai-coding-tools-proxy/#why-cli-ignores-proxy)
- [2. Μέθοδος Α: Layer-3 Global TUN & Smart Split για Gov.gr και e-banking](https://yivpn.net/el/guides/ai-coding-tools-proxy/#global-tun-smart-split)
- [3. Μέθοδος Β: HTTP_PROXY, NO_PROXY & yivpn-agent-cli v2.2.1](https://yivpn.net/el/guides/ai-coding-tools-proxy/#cli-proxy-wsl2-docker)
- [4. Τοπικός Desktop MCP server στο 127.0.0.1:38419 για AI agents](https://yivpn.net/el/guides/ai-coding-tools-proxy/#desktop-mcp-server)
- [5. Δωρεάν δοκιμή και διαφανής τιμολόγηση](https://yivpn.net/el/guides/ai-coding-tools-proxy/#pricing-getting-started)

## Copyable Diagnostic & Config Snippets

```bash
# Προσθήκη στο ~/.zshrc ή ~/.bashrc (ιδανικό και για WSL2 με mirrored networking)
dev_proxy_on() {
  export HTTP_PROXY="http://127.0.0.1:10808"
  export HTTPS_PROXY="http://127.0.0.1:10808"
  export ALL_PROXY="socks5h://127.0.0.1:10808"
  export NO_PROXY="localhost,127.0.0.1,::1,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16,.gr,.cy,.local,.internal"
  echo "CLI proxy ενεργό στο 127.0.0.1:10808 (.gr/.cy και LAN εκτός tunnel)"
}

dev_proxy_off() {
  unset HTTP_PROXY HTTPS_PROXY ALL_PROXY NO_PROXY http_proxy https_proxy all_proxy no_proxy
  echo "CLI proxy απενεργοποιημένο"
}
```

```json
{
  "mcpServers": {
    "yivpn": {
      "command": "npx",
      "args": ["-y", "yivpn-agent-cli@2.2.1", "mcp"],
      "env": {
        "YIVPN_MCP_ENDPOINT": "http://127.0.0.1:38419"
      }
    }
  }
}
```

## Quick FAQ

**Q: Γιατί το Cursor λειτουργεί στο παράθυρο συνομιλίας, ενώ το Claude Code ή το git push βγάζουν timeout στο τερματικό;**

Οι ρυθμίσεις System Proxy των Windows και macOS διαβάζονται κυρίως από browsers και Electron apps. Τα Node.js, Python, Rust και OpenSSH εκτελέσιμα ανοίγουν απευθείας sockets αν δεν υπάρχει ενεργό Layer-3 Global TUN ή ρητές μεταβλητές HTTPS_PROXY.

**Q: Θα μπλοκάρει το Gov.gr, το Taxisnet, η Αριάδνη ή το e-banking (Alpha Bank, Eurobank, Bank of Cyprus) με ενεργό VPN;**

Όχι, εφόσον χρησιμοποιείτε το Smart Split του YiVPN v1.0.14. Η μηχανή singbox-smart-split αναγνωρίζει τις ελληνικές και κυπριακές δημόσιες πύλες, τις τράπεζες και τα τοπικά domains (.gr, .cy) και τα δρομολογεί απευθείας από τον πάροχό σας (Cosmote, Nova, Cyta, Cablenet).

**Q: Πώς λειτουργεί η δωρεάν χρήση και ποιες είναι οι τιμές σε Ελλάδα και Κύπρο;**

Λαμβάνετε 90 ενεργά δωρεάν λεπτά κάθε μέρα χωρίς εγγραφή, email ή κάρτα – ο χρονομετρητής παγώνει στην αποσύνδεση και μηδενίζεται στις 18:00 EET (16:00 UTC) σε Αθήνα και Λευκωσία. Τα πακέτα κοστίζουν $2.99/μήνα, $6.99/τρίμηνο ή $21.99/έτος για έως 3 ταυτόχρονες συσκευές.

**Q: Έχει πρόσβαση ο YiVPN Desktop MCP server στον πηγαίο κώδικα ή στα κλειδιά API μου;**

Ποτέ. Ο τοπικός MCP server ακούει αυστηρά στο 127.0.0.1:38419 και εκθέτει μόνο εντολές κατάστασης δικτύου, επιλογής κόμβου, preview_routing_rules και rollback_routing_rules, χωρίς καμία πρόσβαση στα αρχεία του project σας.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Ρύθμιση proxy και τοπικού MCP για Claude Code, Cursor και Codex στο τερματικό (Οδηγός Developers)](https://yivpn.net/el/guides/ai-coding-tools-proxy/)
- **Ελληνικά Guides Hub**: [https://yivpn.net/el/guides/](https://yivpn.net/el/guides/) · [RSS Feed](https://yivpn.net/el/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/el/download/?ref=github-guides](https://yivpn.net/el/download/?ref=github-guides)
- **Official Website (Ελληνικά)**: [https://yivpn.net/el/](https://yivpn.net/el/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
