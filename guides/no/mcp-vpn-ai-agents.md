# Hva er en MCP-VPN? Slik styrer AI-agenter sin egen nettverksruting automatisk

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/no/guides/mcp-vpn-ai-agents/)**.

- **Language**: `no` (Norsk) · **Cluster**: `ai` · **Updated**: `2026-12-11`
- **Tested Environment**: Windows 11 / macOS 15 / Linux · YiVPN v1.0.14 (sing-box 1.14.3) · yivpn-agent-cli v2.2.1
- **Keywords**: MCP VPN, Claude Code MCP server VPN, yivpn-agent-cli, Cursor AI agent nettverk, sing-box lokal MCP, automatisk split-tunnel rollback

## Key Takeaways (TL;DR)

- En MCP-VPN eksponerer nettverksdiagnostikk, nodebytte og delt ruting som typede Model Context Protocol-verktøy slik at Claude Code, Cursor og Codex løser blokkerte endepunkter uten manuelle avbrudd.
- Modus A (yivpn-agent-cli v2.2.1) kjører uten app i skysandkasser, Docker eller SSH-terminaler via Ed25519 (~/.yivpn-agent/key.json), binder 127.0.0.1:10808 SSH-trygt og gir $0 90-min / 1 GiB-prøve med autoRestoreWatchdog.
- Modus B (YiVPN Desktop v1.0.14) åpner en lokal MCP-bro på 127.0.0.1:38419 sikret med YIVPN_MCP_TOKEN, preview_routing_rules, policyVersion-låst apply_routing_rules og rollback_routing_rules.
- YiVPN Desktop inkluderer 90 aktive gratisminutter daglig uten registrering (nullstilles 17:00 CET) og YiPro fra $2.99/mnd ($6.99/kvartal, $21.99/år) på opptil 3 samtidige enheter.

## Overview

Autonome kodeagenter som **Claude Code**, **Cursor** og **OpenAI Codex** stopper ofte opp av årsaker som ikke handler om selve koden: regionbegrensede pakkeregistre, hastighetsbegrensede modell-API-er eller strenge bedriftsbrannmurer over norske nett fra **Telenor**, **Telia** eller **Altibox**. **En MCP-VPN** løser dette ved å gjøre tunnelstatus, diagnostikk og delt ruting om til typede **Model Context Protocol (MCP)**-verktøy som agenten kan styre trygt – uten kontekstbytte eller risikable root-endringer i nettverket.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Hva er en MCP-VPN og de to driftsmodusene](https://yivpn.net/no/guides/mcp-vpn-ai-agents/#hva-er-en-mcp-vpn)
- [2. Modus A: Appfri CLI for sky, Docker og SSH (yivpn-agent-cli v2.2.1)](https://yivpn.net/no/guides/mcp-vpn-ai-agents/#modus-a-agent-cli)
- [3. Modus B: YiVPN Desktop (127.0.0.1:38419), Smart Split og norsk hverdag](https://yivpn.net/no/guides/mcp-vpn-ai-agents/#modus-b-desktop-bro)
- [4. Sikkerhetsgrenser, daglig gratiskvote og priser](https://yivpn.net/no/guides/mcp-vpn-ai-agents/#sikkerhetsgrenser-og-priser)

## Copyable Diagnostic & Config Snippets

```bash
# Alternativ 1: Last ned appfri ESM-runtime og start $0-prøve (90 min / 1 GiB) på 127.0.0.1:10808
curl -fsSL https://yivpn.net/vpn-api/yivpn-agent.mjs -o yivpn-agent.mjs
node yivpn-agent.mjs connect --auto-trial --port 10808

# Alternativ 2: Registrer som MCP stdio-server i Claude Code eller Cursor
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

**Q: Hva er forskjellen på en vanlig VPN-klient og en MCP-VPN for AI-agenter?**

En tradisjonell VPN krever at en utvikler selv finner ut hvorfor curl eller et SDK-kall feilet, og manuelt endrer node eller rutingregler. En MCP-VPN gir AI-agenter 11 strukturerte verktøy i yivpn-agent-cli samt lokale regelverktøy i YiVPN Desktop v1.0.14 med innebygde sikkerhetsmekanismer og automatisk tilbakerulling.

**Q: Vil yivpn-agent-cli bryte den aktive SSH-forbindelsen min i Docker eller på en ekstern server?**

Nei. Modus A binder utelukkende til 127.0.0.1:10808 i stedet for å overta standardruten i Linux eller containeren, og bruker et konfliktsikkert OS-proxyvern med autoRestoreWatchdog som lar eksisterende SSH- og loopback-trafikk gå urørt.

**Q: Hvordan holder YiVPN Desktop norske tjenester som Vipps og BankID utenfor tunnelen?**

YiVPN Desktop v1.0.14 kombinerer singbox-smart-split – som sender Vipps, BankID, Altinn og Helsenorge direkte (DIRECT) – med YIVPN_MCP_TOKEN på 127.0.0.1:38419, optimistisk policyVersion-lås i apply_routing_rules og øyeblikkelig rollback_routing_rules.

**Q: Kan en autonom agent ta i bruk tunnelen uten e-postregistrering eller betalingskort?**

Ja. I Modus A oppretter connect --auto-trial et lokalt Ed25519-nøkkelpar (~/.yivpn-agent/key.json) og aktiverer en $0 prøveperiode på 90 minutter eller 1 GiB umiddelbart. På YiVPN Desktop får alle dessuten 90 aktive gratisminutter daglig uten registrering (nullstilles 17:00 CET), mens YiPro koster $2.99/mnd for 3 samtidige enheter.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Hva er en MCP-VPN? Slik styrer AI-agenter sin egen nettverksruting automatisk](https://yivpn.net/no/guides/mcp-vpn-ai-agents/)
- **Norsk Guides Hub**: [https://yivpn.net/no/guides/](https://yivpn.net/no/guides/) · [RSS Feed](https://yivpn.net/no/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/no/download/?ref=github-guides](https://yivpn.net/no/download/?ref=github-guides)
- **Official Website (Norsk)**: [https://yivpn.net/no/](https://yivpn.net/no/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
