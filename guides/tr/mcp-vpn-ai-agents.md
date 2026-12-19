# MCP VPN nedir? Yapay zeka ajanlarının kendi ağ trafiğini otomatik ve güvenli yönetmesi

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/tr/guides/mcp-vpn-ai-agents/)**.

- **Language**: `tr` (Türkçe) · **Cluster**: `ai` · **Updated**: `2026-12-19`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3) · yivpn-agent-cli v2.2.1
- **Keywords**: MCP VPN nedir, yapay zeka ajanı ağ yönetimi, 127.0.0.1:38419 yerel MCP, yivpn-agent-cli v2.2.1, e-Devlet smart split VPN, preview_routing_rules rollback_routing_rules

## Key Takeaways (TL;DR)

- MCP VPN, yapay zeka kodlama ajanlarına işletim sistemi yönlendirme tablolarına root yetkisi vermeden 127.0.0.1:38419 üzerindeki yerel Model Context Protocol köprüsüyle kontrollü ağ yönetimi sağlar.
- Mod B masaüstü MCP sunucusu YIVPN_MCP_TOKEN doğrulaması ister; ajanlar değişikliği preview_routing_rules ile önizler, policyVersion kilidiyle apply_routing_rules çağırır ve hata anında rollback_routing_rules ile geri alır.
- Headless sunucu ve CI/CD iş akışları için Mod A (yivpn-agent-cli v2.2.1) 127.0.0.1:10808 üzerinde ed25519-v1 kimlik doğrulaması, autoRestoreWatchdog ve $0 (90 dk / 1 GiB) anlık deneme sunar.
- singbox-smart-split e-Devlet, Garanti, İşCep, Ziraat ve Trendyol trafiğini Superonline ve Türk Telekom hattında doğrudan bırakır; günlük 90 dk ücretsiz kota 19:00 TRT (16:00 UTC) sıfırlanır ve YiPro 3 eşzamanlı cihaz için $2.99/ay'dır.

## Overview

İstanbul ve Ankara'daki yazılım mühendisliği ve DevOps ekipleri **Cursor**, **Claude Code** ve **OpenAI Codex** gibi otonom ajanları günlük geliştirme akışına aldıkça yeni bir altyapı problemi ortaya çıktı: bir ajan yeni bir dış API alan adını tünele eklemek veya paket kaybı nedeniyle protokol değiştirmek istediğinde ya geliştiricinin manuel müdahalesini beklemek zorunda kalıyor ya da sistemin `TUN`/güvenlik duvarı ayarlarına tam yetki talep ediyor. **MCP VPN**, tam bu noktada **Model Context Protocol (MCP)** standartlarını yerel ağ yönlendirmesiyle birleştirerek yapay zeka ajanlarına yalnızca kapsamı belirlenmiş, geri alınabilir ağ kontrolü tanır.

**YiVPN v1.0.14**, tamamen çevrimdışı paketlenen **`sing-box 1.14.3`** çekirdeği üzerinde hem **Mod B yerel masaüstü MCP sunucusunu (`127.0.0.1:38419`)** hem de headless ortamlar için **Mod A `yivpn-agent-cli v2.2.1` (`127.0.0.1:10808`)** aracını sunar; üstelik **Turkcell Superonline** ve **Türk Telekom** hatlarında **e-Devlet**, **Garanti**, **İşCep**, **Ziraat** ve **Trendyol** trafiğini doğrudan yerel bağlantıda bırakır.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. MCP VPN Mimarisi: Mod B (Yerel Masaüstü MCP) ve Mod A (yivpn-agent-cli)](https://yivpn.net/tr/guides/mcp-vpn-ai-agents/#mcp-vpn-architecture)
- [2. Mod B: YIVPN_MCP_TOKEN, policyVersion ve Güvenli Kural Yaşam Döngüsü](https://yivpn.net/tr/guides/mcp-vpn-ai-agents/#mode-b-desktop-mcp)
- [3. Mod A: Headless yivpn-agent-cli v2.2.1 (127.0.0.1:10808) ile Otomasyon](https://yivpn.net/tr/guides/mcp-vpn-ai-agents/#mode-a-headless-cli)
- [4. Superonline / Türk Telekom'da singbox-smart-split, Hysteria2 ve Cihaz Limitleri](https://yivpn.net/tr/guides/mcp-vpn-ai-agents/#tr-smart-split-and-pricing)

## Copyable Diagnostic & Config Snippets

```json
{
  "mcpServers": {
    "yivpn-local": {
      "url": "http://127.0.0.1:38419/mcp",
      "headers": {
        "Authorization": "Bearer ${YIVPN_MCP_TOKEN}"
      }
    }
  }
}
```

```bash
# Headless yivpn-agent-cli v2.2.1 ile $0 (90 dk / 1 GiB) denemeyi başlatma
curl -fsSLO https://yivpn.net/vpn-api/yivpn-agent.mjs
node yivpn-agent.mjs connect --auto-trial

# Yalnızca ajan ve paket yöneticisi trafiğini 127.0.0.1:10808 üzerinden geçirme
export HTTP_PROXY="http://127.0.0.1:10808"
export HTTPS_PROXY="http://127.0.0.1:10808"
export NO_PROXY="localhost,127.0.0.1,10.0.0.0/8,192.168.0.0/16,.tr,.gov.tr"
```

## Quick FAQ

**Q: MCP VPN ile klasik bir VPN istemcisi arasındaki temel fark nedir?**

Klasik VPN istemcileri yalnızca insan tıklamasına yönelik arayüzler sunar; bu nedenle otonom yapay zeka ajanları ya ağ kurallarını güncelleyemez ya da tehlikeli biçimde yönetici kabuğu yetkisi ister. YiVPN v1.0.14 içindeki MCP VPN mimarisi, ajanlara yalnızca 127.0.0.1:38419 üzerinden YIVPN_MCP_TOKEN korumalı önizleme, sürüm kontrollü uygulama ve tek adımlı geri alma araçları verir.

**Q: Bir yapay zeka ajanı yanlış yönlendirme kuralı yazarsa internet bağlantım kesilir mi?**

Hayır. Güvenli yaşam döngüsü önce preview_routing_rules ile kural farkını simüle etmeyi zorunlu kılar. Uygulama sırasında apply_routing_rules yalnızca geçerli policyVersion eşleştiğinde çalışır ve sorun görülürse rollback_routing_rules anında son kararlı duruma döner.

**Q: Mod A (yivpn-agent-cli v2.2.1) Docker, Linux sunucu veya SSH oturumlarında nasıl çalışır?**

Masaüstü arayüzü olmayan ortamlarda yivpn-agent-cli v2.2.1, ed25519-v1 kriptografik doğrulama ile yalnızca 127.0.0.1:10808 geri döngü adresinde yerel bir proxy açar. İşlem beklenmedik şekilde sonlanırsa autoRestoreWatchdog ortamı temizler; ayrıca $0 maliyetle 90 dakika / 1 GiB deneme başlatabilirsiniz.

**Q: MCP üzerinden tünel aktifken e-Devlet ve Türk bankacılık uygulamaları çalışmaya devam eder mi?**

Evet. Çevrimdışı gömülü sing-box 1.14.3 çekirdeğindeki singbox-smart-split kuralları e-Devlet, Garanti BBVA, İşCep, Ziraat ve Trendyol trafiğini Superonline veya Türk Telekom üzerinden doğrudan geçirirken uluslararası API çağrılarını Hysteria2 veya VLESS+REALITY tüneline yönlendirir.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [MCP VPN nedir? Yapay zeka ajanlarının kendi ağ trafiğini otomatik ve güvenli yönetmesi](https://yivpn.net/tr/guides/mcp-vpn-ai-agents/)
- **Türkçe Guides Hub**: [https://yivpn.net/tr/guides/](https://yivpn.net/tr/guides/) · [RSS Feed](https://yivpn.net/tr/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/tr/download/?ref=github-guides](https://yivpn.net/tr/download/?ref=github-guides)
- **Official Website (Türkçe)**: [https://yivpn.net/tr/](https://yivpn.net/tr/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
