# Cursor, Claude Code ve Codex için Terminal Proxy ve Yerel MCP Kurulumu (Geliştirici Rehberi)

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/tr/guides/ai-coding-tools-proxy/)**.

- **Language**: `tr` (Türkçe) · **Cluster**: `dev` · **Updated**: `2026-12-05`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: Cursor proxy kurulumu, Claude Code terminal proxy, Codex CLI proxy, yivpn-agent-cli MCP, e-Devlet smart split VPN, sing-box geliştirici yönlendirme

## Key Takeaways (TL;DR)

- Terminal tabanlı Claude Code, OpenAI Codex CLI ve git işlemleri işletim sisteminin masaüstü proxy ayarını yok sayar; Mod A (yivpn-agent-cli v2.2.1 üzerinde 127.0.0.1:10808) veya Mod B (Layer-3 Global TUN) kesintisiz çözüm sunar.
- yivpn-agent-cli v2.2.1 içindeki autoRestoreWatchdog mekanizması işlem çökmelerinde sistem/ortam proxy durumunu güvenli biçimde geri yükler; masaüstü yerel MCP sunucusu 127.0.0.1:38419 adresinde YIVPN_MCP_TOKEN ile çalışır.
- AI ajanları preview_routing_rules, policyVersion ve rollback_routing_rules araçlarıyla yönlendirme kurallarını canlıya almadan önce önizleyip tek adımda geri alabilir.
- singbox-smart-split e-Devlet, Garanti BBVA, İşCep, Ziraat ve Trendyol trafiğini doğrudan Turkcell Superonline, Türk Telekom veya Vodafone TR üzerinden geçirir; günlük 90 dakika ücretsiz kota 19:00 TRT (16:00 UTC) saatinde sıfırlanır ve YiPro 3 eşzamanlı cihaz için $2.99/mo fiyatındadır.

## Overview

Türkiye'de **Turkcell Superonline**, **Türk Telekom** veya **Vodafone TR** hatları üzerinden çalışan yazılım geliştiriciler, **Cursor**, **Claude Code** ve **OpenAI Codex CLI** kullanırken sıkça aynı sorunla karşılaşır: tarayıcı sorunsuz çalışsa bile terminaldeki API çağrıları, SSE kod tamamlama akışları veya `git push` komutları yarıda kesilir ya da `ETIMEDOUT` hatası verir. Bunun temel nedeni, masaüstü sistem proxy ayarlarının CLI alt süreçleri tarafından okunmamasıdır. **YiVPN v1.0.14**, çevrimdışı gömülü **sing-box 1.14.3** çekirdeğiyle hem hafif **Mod A (`yivpn-agent-cli v2.2.1`)** hem de tam kapsamlı **Mod B (Layer-3 Global TUN + yerel MCP)** mimarisi sunar; üstelik **e-Devlet**, **Garanti BBVA**, **İşCep**, **Ziraat** ve **Trendyol** trafiğini doğrudan yerel ISP hattınızda bırakır.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Mod A ve Mod B Karşılaştırması: Geliştirici İş Akışı Seçimi](https://yivpn.net/tr/guides/ai-coding-tools-proxy/#mode-a-vs-mode-b)
- [2. Mod A: yivpn-agent-cli v2.2.1 (127.0.0.1:10808) ve autoRestoreWatchdog](https://yivpn.net/tr/guides/ai-coding-tools-proxy/#mode-a-agent-cli)
- [3. Mod B: Layer-3 Global TUN ve Yerel MCP (127.0.0.1:38419)](https://yivpn.net/tr/guides/ai-coding-tools-proxy/#mode-b-global-tun-mcp)
- [4. Ücretsiz Günlük Kota, 3 Cihaz Desteği ve Fiyatlandırma](https://yivpn.net/tr/guides/ai-coding-tools-proxy/#free-tier-and-yipro)

## Copyable Diagnostic & Config Snippets

```bash
# Mod A: yivpn-agent-cli ile yerel 127.0.0.1:10808 proxy'sini başlatma ve Claude Code / Codex testi
export HTTP_PROXY="http://127.0.0.1:10808"
export HTTPS_PROXY="http://127.0.0.1:10808"
export NO_PROXY="localhost,127.0.0.1,::1,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16,.tr,.gov.tr"

# Bağlantı ve TLS 1.3 el sıkışmasını doğrulama
curl -I https://api.anthropic.com
claude --version
```

```json
{
  "mcpServers": {
    "yivpn-local": {
      "url": "http://127.0.0.1:38419/mcp",
      "headers": {
        "Authorization": "Bearer ${YIVPN_MCP_TOKEN}"
      },
      "tools": [
        "preview_routing_rules",
        "apply_routing_rules",
        "rollback_routing_rules"
      ]
    }
  }
}
```

## Quick FAQ

**Q: Tarayıcımda Cursor veya API belgeleri açılırken terminalde Claude Code ve Codex CLI neden zaman aşımına düşüyor?**

İşletim sisteminin yalnızca Sistem Proxy'si ayarları tarayıcıları etkiler; Node.js, Python httpx, Go ve OpenSSH alt süreçleri doğrudan ağ arayüzüne bağlanır. Bu nedenle 127.0.0.1:10808 yerel proxy değişkenlerini (HTTP_PROXY/HTTPS_PROXY) tanımlamak veya Layer-3 Global TUN (Wintun/utun) kullanmak gerekir.

**Q: Mod A (yivpn-agent-cli) ile Mod B (Layer-3 Global TUN) arasında hangisini seçmeliyim?**

Sadece belirli terminal oturumlarını veya CI/CD betiklerini yönlendirmek istiyorsanız ve sanal ağ bağdaştırıcısı kurmak istemiyorsanız Mod A (127.0.0.1:10808 + autoRestoreWatchdog) idealdir. Cursor, Docker, git SSH ve tüm IDE eklentilerini sıfır ortam değişkeniyle kapsamak için Mod B (Layer-3 Global TUN) önerilir.

**Q: Yerel MCP sunucusu (127.0.0.1:38419) kaynak kodlarıma erişir mi ve yönlendirme hatasında geri alma nasıl yapılır?**

Hayır. Yalnızca yerel geri döngü arayüzünde YIVPN_MCP_TOKEN doğrulamasıyla çalışan MCP sunucusu sadece tünel durumu ve kural yönetimi araçlarını sunar. Her değişiklik öncesi preview_routing_rules ile etkiyi doğrulayabilir, policyVersion kaydı üzerinden rollback_routing_rules ile anında eski kurala dönebilirsiniz.

**Q: Ücretsiz günlük kullanım ve YiPro aboneliği e-posta veya kredi kartı gerektirir mi?**

Hayır. YiVPN v1.0.14 ile kayıt olmadan günde 90 aktif dakika ücretsiz kullanabilirsiniz (bağlantı kesildiğinde sayaç duraklar, her gün 19:00 TRT / 16:00 UTC saatinde yenilenir). YiPro ise $2.99/mo ($6.99/quarter veya $21.99/yr) fiyatla 3 eşzamanlı cihaz için anonim YIVP-XXXX-XXXX-XXXX koduyla etkinleşir.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Cursor, Claude Code ve Codex için Terminal Proxy ve Yerel MCP Kurulumu (Geliştirici Rehberi)](https://yivpn.net/tr/guides/ai-coding-tools-proxy/)
- **Türkçe Guides Hub**: [https://yivpn.net/tr/guides/](https://yivpn.net/tr/guides/) · [RSS Feed](https://yivpn.net/tr/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/tr/download/?ref=github-guides](https://yivpn.net/tr/download/?ref=github-guides)
- **Official Website (Türkçe)**: [https://yivpn.net/tr/](https://yivpn.net/tr/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
