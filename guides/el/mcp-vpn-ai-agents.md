# Τι είναι το MCP VPN; Πώς οι AI Agents διαχειρίζονται αυτόματα τη δική τους δικτυακή δρομολόγηση

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/el/guides/mcp-vpn-ai-agents/)**.

- **Language**: `el` (Ελληνικά) · **Cluster**: `ai` · **Updated**: `2026-12-13`
- **Tested Environment**: Windows 11 / macOS 15 / Linux · YiVPN v1.0.14 (sing-box 1.14.3) · yivpn-agent-cli v2.2.1
- **Keywords**: MCP VPN, Claude Code MCP VPN, yivpn-agent-cli, Cursor AI agent δρομολόγηση, sing-box τοπικό MCP, Smart Split Gov.gr Taxisnet

## Key Takeaways (TL;DR)

- Ένα MCP VPN μετατρέπει τη διαγνωστική δικτύου, την εναλλαγή κόμβων και το split-tunneling σε δομημένα εργαλεία Model Context Protocol για Claude Code, Cursor και Codex.
- Το Mode A (yivpn-agent-cli v2.2.1) τρέχει χωρίς γραφικό περιβάλλον στο 127.0.0.1:10808 με κλειδιά ed25519-v1, δοκιμή $0 (90 λεπτά / 1 GiB) και autoRestoreWatchdog χωρίς να κόβει το SSH.
- Το Mode B (YiVPN Desktop v1.0.14) εκθέτει τοπική γέφυρα MCP στο 127.0.0.1:38419 με YIVPN_MCP_TOKEN, preview_routing_rules, apply_routing_rules με policyVersion και rollback_routing_rules.
- Περιλαμβάνει 90 ενεργά δωρεάν λεπτά/ημέρα χωρίς εγγραφή (μηδενισμός στις 18:00 EET / 16:00 UTC) και YiPro από $2.99/μήνα για έως 3 ταυτόχρονες συσκευές.

## Overview

Προγραμματιστές σε Αθήνα, Θεσσαλονίκη και Λεμεσό που δουλεύουν καθημερινά με **Claude Code**, **Cursor** και **OpenAI Codex** πάνω σε γραμμές **Cosmote**, **Nova**, **Cyta** ή **Cablenet** συναντούν συχνά μπλοκαρίσματα που δεν αφορούν τον κώδικα: πακέτα που κάνουν timeout, APIs με περιορισμό περιοχής ή αυστηρά εταιρικά firewalls. Ένα **MCP VPN** λύνει το πρόβλημα εκθέτοντας τη διαχείριση της σήραγγας και των κανόνων δρομολόγησης ως ασφαλή εργαλεία **Model Context Protocol (MCP)**, ώστε ο Agent να διαγιγνώσκει και να προσαρμόζει τη διαδρομή δικτύου χωρίς ανθρώπινη παρέμβαση.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Τι είναι το MCP VPN και οι δύο λειτουργίες του](https://yivpn.net/el/guides/mcp-vpn-ai-agents/#ti-einai-to-mcp-vpn)
- [2. Mode A: Headless yivpn-agent-cli v2.2.1 σε SSH και Docker](https://yivpn.net/el/guides/mcp-vpn-ai-agents/#mode-a-agent-cli)
- [3. Mode B: YiVPN Desktop (127.0.0.1:38419) και ελληνικό Smart Split](https://yivpn.net/el/guides/mcp-vpn-ai-agents/#mode-b-desktop-smart-split)
- [4. Προστατευτικά όρια, δωρεάν ημερήσιο όριο και τιμολόγηση](https://yivpn.net/el/guides/mcp-vpn-ai-agents/#oria-kai-times)

## Copyable Diagnostic & Config Snippets

```bash
# Λήψη και εκκίνηση αυτόματης δοκιμής $0 (90 λεπτά / 1 GiB) στο 127.0.0.1:10808
curl -fsSL https://yivpn.net/vpn-api/yivpn-agent.mjs -o yivpn-agent.mjs
node yivpn-agent.mjs connect --auto-trial --port 10808

# Ή προσθήκη ως MCP stdio server σε Claude Code / Cursor
npx -y github:yivpn-official/yivpn-agent-cli mcp
```

```json
{
  "mcpServers": {
    "yivpn-desktop": {
      "url": "http://127.0.0.1:38419/mcp",
      "headers": {
        "Authorization": "Bearer ${YIVPN_MCP_TOKEN}"
      }
    }
  }
}
```

## Quick FAQ

**Q: Τι διαφορά έχει ένα MCP VPN από μια απλή εφαρμογή VPN;**

Ένα κλασικό VPN απαιτεί χειροκίνητο κλικ για αλλαγή κόμβου ή επεξεργασία αρχείων όταν αποτυγχάνει ένα API. Ένα MCP VPN δίνει στον AI Agent 11 δομημένα εργαλεία στο yivpn-agent-cli καθώς και εργαλεία κανόνων στο YiVPN Desktop v1.0.14 με αυτόματη επαναφορά.

**Q: Μπορεί το yivpn-agent-cli να ρίξει τη σύνδεση SSH στον server ή στο Docker;**

Όχι. Στο Mode A δεσμεύει μόνο το τοπικό 127.0.0.1:10808 αντί να αντικαθιστά το default route του Linux ή του container, ενώ το autoRestoreWatchdog επαναφέρει καθαρά το σύστημα αν διακοπεί η διεργασία.

**Q: Πώς προστατεύονται το Gov.gr, το Taxisnet, η Αριάδνη και η Bank of Cyprus;**

Το YiVPN Desktop v1.0.14 συνδυάζει το Smart Split (που διατηρεί Gov.gr, Taxisnet, Αριάδνη και Bank of Cyprus σε DIRECT σύνδεση μέσω Cosmote, Nova, Cyta ή Cablenet) με προστασία YIVPN_MCP_TOKEN και κλείδωμα policyVersion.

**Q: Χρειάζεται πιστωτική κάρτα ή email για να ξεκινήσει ένας AI Agent;**

Όχι. Το Mode A δημιουργεί τοπικό ζεύγος κλειδιών ed25519-v1 και ενεργοποιεί δοκιμή $0 για 90 λεπτά ή 1 GiB, ενώ το YiVPN Desktop δίνει 90 ενεργά δωρεάν λεπτά κάθε μέρα χωρίς λογαριασμό (μηδενισμός 18:00 EET / 16:00 UTC).

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Τι είναι το MCP VPN; Πώς οι AI Agents διαχειρίζονται αυτόματα τη δική τους δικτυακή δρομολόγηση](https://yivpn.net/el/guides/mcp-vpn-ai-agents/)
- **Ελληνικά Guides Hub**: [https://yivpn.net/el/guides/](https://yivpn.net/el/guides/) · [RSS Feed](https://yivpn.net/el/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/el/download/?ref=github-guides](https://yivpn.net/el/download/?ref=github-guides)
- **Official Website (Ελληνικά)**: [https://yivpn.net/el/](https://yivpn.net/el/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
