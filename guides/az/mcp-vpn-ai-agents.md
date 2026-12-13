# MCP VPN nədir? Süni intellekt agentlərinin öz şəbəkə marşrutunu avtomatik idarə etməsi

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/az/guides/mcp-vpn-ai-agents/)**.

- **Language**: `az` (Azərbaycan) · **Cluster**: `ai` · **Updated**: `2026-12-13`
- **Tested Environment**: Windows 11 / macOS 15 / Linux · YiVPN v1.0.14 (sing-box 1.14.3) · yivpn-agent-cli v2.2.1
- **Keywords**: MCP VPN, yivpn-agent-cli, Claude Code MCP server, Cursor AI şəbəkə, YiVPN Desktop 127.0.0.1:38419, ABB Birbank Smart Split

## Key Takeaways (TL;DR)

- MCP VPN şəbəkə diaqnostikasını, qovşaq dəyişməsini və split-routing idarəsini Model Context Protocol alətləri kimi təqdim edir ki, Claude Code, Cursor və Codex iş axınını dayandırmadan əlaqə xətalarını həll etsin.
- Rejim A (yivpn-agent-cli v2.2.1) Docker, SSH VM və headless terminallarda 127.0.0.1:10808 üzərindən işləyir, ed25519-v1 açarı ilə $0-lıq 90 dəq / 1 GiB sınaq və autoRestoreWatchdog qoruması verir.
- Rejim B (YiVPN Desktop v1.0.14) lokal iş stansiyasında YIVPN_MCP_TOKEN ilə qorunan 127.0.0.1:38419 MCP körpüsü açır və preview_routing_rules, apply_routing_rules, rollback_routing_rules ilə ABB Mobile, Birbank, m10 və myGov trafikini birbaşa saxlayır.
- YiVPN Desktop qeydiyyatsız gündə 90 aktiv pulsuz dəqiqə verir (20:00 AZT Bakı / 16:00 UTC yenilənir), YiPro isə eyni anda 3 cihaz üçün $2.99/ay qiymətindən başlayır.

## Overview

Bakıda **Aztelekom**, **CityNet**, **Azercell** və ya **Bakcell** şəbəkələri üzərindən **Claude Code**, **Cursor** və **Codex** kimi agentlərlə kod yazarkən əsas maneə çox vaxt kod səhvi deyil, xarici paket depolarına və API endpoint-lərinə gedən marşrut problemləridir. **MCP VPN** anlayışı məhz bunun üçün yaranıb: süni intellekt agenti terminaldan çıxmadan öz şəbəkə əlaqəsini diaqnoz edir, marşrut qaydasını yoxlayır və səhv baş verdikdə avtomatik geri qaytarır.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. MCP VPN nədir və iki əsas iş rejimi necə qurulub?](https://yivpn.net/az/guides/mcp-vpn-ai-agents/#what-is-mcp-vpn)
- [2. Rejim A: Headless terminallar və SSH üçün yivpn-agent-cli v2.2.1](https://yivpn.net/az/guides/mcp-vpn-ai-agents/#mode-a-headless-cli)
- [3. Rejim B: YiVPN Desktop v1.0.14 MCP körpüsü və ABB, Birbank, m10, myGov qoruması](https://yivpn.net/az/guides/mcp-vpn-ai-agents/#mode-b-desktop-bridge)
- [4. Qoruyucu məhdudiyyətlər, gündəlik 90 dəqiqə və YiPro planları](https://yivpn.net/az/guides/mcp-vpn-ai-agents/#guardrails-and-plans)

## Copyable Diagnostic & Config Snippets

```bash
# Headless mühitdə sıfırdan $0 sınaq tuneli (90 dəq / 1 GiB, 127.0.0.1:10808)
curl -fsSL https://yivpn.net/vpn-api/yivpn-agent.mjs -o yivpn-agent.mjs
node yivpn-agent.mjs connect --auto-trial --port 10808

# Claude Code və ya Cursor üçün MCP stdio serveri kimi qoşulma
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

**Q: Adi VPN CLI ilə MCP VPN arasında əsas texniki fərq nədir?**

Adi CLI aləti şəbəkə kəsintisinin səbəbini insanın tapmasını gözləyir. MCP VPN isə süni intellekt agentinə diagnose_connection, list_servers, connect_vpn və preview_routing_rules kimi strukturlaşdırılmış JSON-RPC alətləri verir ki, agent xətanı yoxlayıb nəzarətli şəkildə bərpa edə bilsin.

**Q: Uzaqdan SSH sessiyasında yivpn-agent-cli işlətmək bağlantımı kəsməyəcək ki?**

Xeyr. Rejim A qlobal TUN interfeysi açmaq əvəzinə yalnız 127.0.0.1:10808 lokal proksi portunu dinləyir, mövcud SSH sessiyasını olduğu kimi saxlayır və conflict-safe OS proxy guard ilə autoRestoreWatchdog mexanizmi sayəsində proses dayandıqda sistem ayarlarını geri qaytarır.

**Q: Agent yanlış marşrut qaydası yazsa ABB Mobile, Birbank və myGov işləməyə davam edəcək?**

Bəli. YiVPN Desktop v1.0.14-də əvvəlcə preview_routing_rules ilə dry-run fərqi yoxlanılır, apply_routing_rules isə policyVersion kilidi və sağlamlıq testi ilə tətbiq olunur. Yoxlama uğursuz olarsa və ya agent rollback_routing_rules çağırarsa, əvvəlki stabil konfiqurasiya dərhal bərpa edilir.

**Q: Kredit kartı və ya e-poçt olmadan sınaq və gündəlik pulsuz rejim necə işləyir?**

Rejim A-da connect --auto-trial əmri ~/.yivpn-agent/key.json faylında lokal ed25519-v1 açar cütü yaradaraq $0-lıq 90 dəqiqəlik / 1 GiB sınaq aktivləşdirir. YiVPN Desktop-da isə hər gün 20:00 AZT Bakı (16:00 UTC) vaxtında sıfırlanan 90 aktiv pulsuz dəqiqə verilir; fasiləsiz iş üçün YiPro 3 cihazda $2.99/ay təşkil edir.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [MCP VPN nədir? Süni intellekt agentlərinin öz şəbəkə marşrutunu avtomatik idarə etməsi](https://yivpn.net/az/guides/mcp-vpn-ai-agents/)
- **Azərbaycan Guides Hub**: [https://yivpn.net/az/guides/](https://yivpn.net/az/guides/) · [RSS Feed](https://yivpn.net/az/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/az/download/?ref=github-guides](https://yivpn.net/az/download/?ref=github-guides)
- **Official Website (Azərbaycan)**: [https://yivpn.net/az/](https://yivpn.net/az/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
