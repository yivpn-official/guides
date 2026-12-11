# Hvad er en MCP-VPN? Lad dine AI-agenter styre deres egen netværksrouting sikkert

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/da/guides/mcp-vpn-ai-agents/)**.

- **Language**: `da` (Dansk) · **Cluster**: `ai` · **Updated**: `2026-12-11`
- **Tested Environment**: Windows 11 / macOS 15 / Linux · YiVPN v1.0.14 (sing-box 1.14.3) · yivpn-agent-cli v2.2.1
- **Keywords**: MCP VPN, Claude Code MCP server VPN, yivpn-agent-cli, Cursor AI agent netværk, sing-box lokal MCP, automatisk split-tunnel rollback

## Key Takeaways (TL;DR)

- En MCP-VPN udstiller netværksdiagnostik, nodeskift og split-tunneling som typede Model Context Protocol-værktøjer, så Claude Code, Cursor og Codex selv kan løse blokerede endpoints uden kontekstskift.
- Tilstand A (yivpn-agent-cli v2.2.1) kører uden app i cloud-sandkasser, Docker og SSH-terminaler via Ed25519 (~/.yivpn-agent/key.json), binder 127.0.0.1:10808 SSH-sikkert og giver $0 90-min / 1 GiB-prøve med autoRestoreWatchdog.
- Tilstand B (YiVPN Desktop v1.0.14) åbner en lokal MCP-bro på 127.0.0.1:38419 beskyttet af YIVPN_MCP_TOKEN med preview_routing_rules, policyVersion-låst apply_routing_rules og rollback_routing_rules.
- YiVPN Desktop omfatter 90 aktive gratisminutter dagligt uden oprettelse (nulstilles 17:00 CET) og YiPro fra $2.99/md. ($6.99/kvartal, $21.99/år) på op til 3 samtidige enheder.

## Overview

Autonome kodeagenter som **Claude Code**, **Cursor** og **OpenAI Codex** går ofte i stå af grunde, der ikke skyldes koden selv: geoblokerede pakkeregistre, IP-begrænsede model-API'er eller stramme virksomhedsfirewalls på danske forbindelser hos **YouSee**, **Norlys** eller **Hiper**. **En MCP-VPN** løser dette ved at gøre tunnelstatus, netværksdiagnostik og split-routing til typede **Model Context Protocol (MCP)**-værktøjer, som agenten kan kalde sikkert uden manuelle afbrydelser eller risikable root-ændringer i netværksstakken.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Hvad en MCP-VPN er og dens to driftstilstande](https://yivpn.net/da/guides/mcp-vpn-ai-agents/#hvad-er-en-mcp-vpn)
- [2. Tilstand A: Appfri CLI til cloud-sandkasser og SSH (yivpn-agent-cli v2.2.1)](https://yivpn.net/da/guides/mcp-vpn-ai-agents/#tilstand-a-agent-cli)
- [3. Tilstand B: YiVPN Desktop (127.0.0.1:38419), Smart Split og dansk hverdag](https://yivpn.net/da/guides/mcp-vpn-ai-agents/#tilstand-b-desktop-bro)
- [4. Sikkerhedsbarrierer, daglig gratiskvote og priser](https://yivpn.net/da/guides/mcp-vpn-ai-agents/#sikkerhedsbarrierer-og-priser)

## Copyable Diagnostic & Config Snippets

```bash
# Mulighed 1: Hent appfri ESM-runtime og start $0-prøve (90 min / 1 GiB) på 127.0.0.1:10808
curl -fsSL https://yivpn.net/vpn-api/yivpn-agent.mjs -o yivpn-agent.mjs
node yivpn-agent.mjs connect --auto-trial --port 10808

# Mulighed 2: Registrer som MCP stdio-server i Claude Code eller Cursor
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

**Q: Hvad er forskellen på en almindelig VPN-klient og en MCP-VPN til AI-agenter?**

En klassisk VPN kræver, at en udvikler selv gætter, hvorfor curl eller et API-kald timede ud, og manuelt skifter server eller redigerer regler. En MCP-VPN giver AI-agenter 11 strukturerede værktøjer i yivpn-agent-cli samt lokale regelværktøjer i YiVPN Desktop v1.0.14 med indbyggede sikkerhedsbarrierer og automatisk rollback.

**Q: Kan yivpn-agent-cli afbryde min aktive SSH-forbindelse i Docker eller på en fjernserver?**

Nej. Tilstand A binder udelukkende til 127.0.0.1:10808 i stedet for at overtage Linux- eller containerens standardrute, og anvender en konfliktsikker OS-proxybeskyttelse med autoRestoreWatchdog, som lader eksisterende SSH- og loopback-trafik være uberørt.

**Q: Hvordan sikrer YiVPN Desktop, at MitID, MobilePay, e-Boks og Borger.dk forbliver direkte?**

YiVPN Desktop v1.0.14 kombinerer singbox-smart-split – der automatisk sender MitID, MobilePay, e-Boks og Borger.dk direkte (DIRECT) – med YIVPN_MCP_TOKEN på 127.0.0.1:38419, optimistisk policyVersion-lås i apply_routing_rules og øjeblikkelig rollback_routing_rules.

**Q: Kan en autonom agent bruge tunnelen uden e-mailoprettelse eller betalingskort?**

Ja. I Tilstand A genererer connect --auto-trial et lokalt Ed25519-nøglepar (~/.yivpn-agent/key.json) og aktiverer en $0 prøveperiode på 90 minutter eller 1 GiB med det samme. På YiVPN Desktop får alle desuden 90 aktive gratisminutter dagligt uden oprettelse (nulstilles 17:00 CET), mens YiPro koster $2.99/md. for 3 samtidige enheder.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Hvad er en MCP-VPN? Lad dine AI-agenter styre deres egen netværksrouting sikkert](https://yivpn.net/da/guides/mcp-vpn-ai-agents/)
- **Dansk Guides Hub**: [https://yivpn.net/da/guides/](https://yivpn.net/da/guides/) · [RSS Feed](https://yivpn.net/da/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/da/download/?ref=github-guides](https://yivpn.net/da/download/?ref=github-guides)
- **Official Website (Dansk)**: [https://yivpn.net/da/](https://yivpn.net/da/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
