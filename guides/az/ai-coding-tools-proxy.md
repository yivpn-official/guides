# Proqramçılar üçün Claude Code, Cursor və Codex terminal proksi və yerli MCP tənzimləməsi

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/az/guides/ai-coding-tools-proxy/)**.

- **Language**: `az` (Azərbaycan) · **Cluster**: `dev` · **Updated**: `2026-12-01`
- **Tested Environment**: Windows 11 (WSL2) / macOS 15 / Linux · YiVPN v1.0.14 · yivpn-agent-cli v2.2.1
- **Keywords**: Claude Code proksi Bakı, Cursor Codex terminal VPN, yivpn-agent-cli MCP, Global TUN WSL2 Docker, Smart Split ABB Birbank myGov, YiVPN v1.0.14

## Key Takeaways (TL;DR)

- Terminal alətləri (Claude Code, Codex, npm, pip, Docker və WSL2) əməliyyat sisteminin adi HTTP/SOCKS5 proksi ayarlarını tez-tez nəzərə almır; YiVPN v1.0.14 Layer-3 Global TUN (Wintun / utun) vasitəsilə bütün prosesləri avtomatik yönləndirir.
- Smart Split mühərriki (sing-box 1.14.3) ABB Mobile, Birbank, m10, myGov və bütün .az domenlərini birbaşa Aztelekom, CityNet, Baktelecom, Azercell, Bakcell və Nar kanalı ilə saxlayır.
- Headless mühitlər üçün yivpn-agent-cli v2.2.1 127.0.0.1:10808 yerli SOCKS/HTTP portunu açır, Desktop MCP serveri isə 127.0.0.1:38419 üzərindən preview_routing_rules və rollback_routing_rules alətlərini təqdim edir.
- Qeydiyyat və bank kartı olmadan gündəlik 90 aktiv dəqiqə pulsuzdur (20:00 AZT / 16:00 UTC-də yenilənir); limitsiz YiPro planı isə 3 cihaz üçün $2.99/ay-dan başlayır.

## Overview

Bakıda `Aztelekom`, `CityNet`, `Baktelecom` fiber xətləri və ya `Azercell`, `Bakcell`, `Nar` mobil şəbəkəsi üzərindən çalışan proqramçılar tez-tez eyni halla qarşılaşırlar: brauzerdə AI sənədləri açılır, lakin terminalda **`Claude Code`**, **`Codex`**, `Docker` və ya `WSL2` API sorğularında donur. Bunun əsas səbəbi əməliyyat sisteminin klassik proksi ayarlarının CLI prosesləri tərəfindən oxunmamasıdır. **`YiVPN v1.0.14`** (`sing-box 1.14.3`) bu problemi **Layer-3 `Global TUN`**, **`Smart Split`** və yerli **MCP / CLI** inteqrasiyası ilə həll edir.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. HTTP_PROXY / HTTPS_PROXY vs Layer-3 Global TUN: terminal alətləri niyə fərqlənir?](https://yivpn.net/az/guides/ai-coding-tools-proxy/#proxy-env-vs-global-tun)
- [2. Claude Code, Cursor və Codex üçün HTTP_PROXY və NO_PROXY şablonu](https://yivpn.net/az/guides/ai-coding-tools-proxy/#env-vars-and-no-proxy)
- [3. Yerli MCP serveri (127.0.0.1:38419) və yivpn-agent-cli v2.2.1 inteqrasiyası](https://yivpn.net/az/guides/ai-coding-tools-proxy/#local-mcp-and-agent-cli)
- [4. Smart Split ilə ABB Mobile, Birbank, m10, myGov və pulsuz 90 dəqiqəlik rejim](https://yivpn.net/az/guides/ai-coding-tools-proxy/#smart-split-and-free-quota)

## Copyable Diagnostic & Config Snippets

```bash
# Headless yivpn-agent-cli v2.2.1 (127.0.0.1:10808) ilə terminal sessiyası
export HTTP_PROXY="http://127.0.0.1:10808"
export HTTPS_PROXY="http://127.0.0.1:10808"
export ALL_PROXY="socks5h://127.0.0.1:10808"
export NO_PROXY="localhost,127.0.0.1,::1,.az,abb-bank.az,birbank.az,mygov.az"

# Claude Code və ya Codex bağlantısını yoxlamaq
curl -I https://api.anthropic.com
```

```json
{
  "mcpServers": {
    "yivpn-desktop": {
      "url": "http://127.0.0.1:38419/mcp",
      "tools": ["preview_routing_rules", "rollback_routing_rules"]
    }
  }
}
```

## Quick FAQ

**Q: Niyə Cursor brauzer kimi işlədiyi halda Claude Code və ya Codex terminalda qoşulmur?**

Cursor masaüstü tətbiqi əməliyyat sisteminin şəbəkə ayarlarını oxuyur, lakin CLI alətləri (Claude Code, Codex, curl, Docker, WSL2) HTTP_PROXY və HTTPS_PROXY mühit dəyişənlərini və ya birbaşa Layer-3 Global TUN interfeysini tələb edir.

**Q: Global TUN aktiv olanda Bakıdakı ABB Mobile, Birbank, m10 və myGov açılacaqmı?**

Bəli. YiVPN daxilindəki singbox-smart-split modulu ABB Mobile, Birbank, m10, myGov portallarını və .az zonasını birbaşa Aztelekom, CityNet, Baktelecom və ya mobil operator (Azercell, Bakcell, Nar) xəttində saxlayır.

**Q: yivpn-agent-cli v2.2.1 ilə Desktop MCP arasındakı fərq nədir?**

yivpn-agent-cli v2.2.1 headless serverlər və CI/terminal skriptləri üçün 127.0.0.1:10808 ünvanında yerli proksi qapısı açır. Desktop MCP isə YiVPN masaüstü tətbiqində 127.0.0.1:38419 portunda işləyir və AI agentlərə preview_routing_rules ilə marşrutu öncədən yoxlamaq, lazım gəldikdə rollback_routing_rules ilə geri qaytarmaq imkanı verir.

**Q: Pulsuz 90 dəqiqəlik limit kodlaşdırma sessiyası üçün kifayətdirmi və limitsiz tarif neçəyədir?**

Pulsuz rejim gündə 90 aktiv dəqiqə verir, bağlantını kəsdikdə taymer dayanır və hər gün 20:00 AZT (16:00 UTC) vaxtında sıfırlanır. Tam gün işləmək üçün 3 eyni vaxtlı cihazı dəstəkləyən YiPro planı $2.99/ay ($6.99/rüb, $21.99/il; əlavə fərdi rezident IP $4.29/ay) qiymətindədir və YIVP-XXXX-XXXX-XXXX kodu ilə aktivləşir.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Proqramçılar üçün Claude Code, Cursor və Codex terminal proksi və yerli MCP tənzimləməsi](https://yivpn.net/az/guides/ai-coding-tools-proxy/)
- **Azərbaycan Guides Hub**: [https://yivpn.net/az/guides/](https://yivpn.net/az/guides/) · [RSS Feed](https://yivpn.net/az/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/az/download/?ref=github-guides](https://yivpn.net/az/download/?ref=github-guides)
- **Official Website (Azərbaycan)**: [https://yivpn.net/az/](https://yivpn.net/az/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
