# Rallentamenti serali su FTTH e FWA in Italia: Hysteria2 vs WireGuard vs VLESS+REALITY con packet loss

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/it/guides/hysteria2-vs-wireguard-vs-reality/)**.

- **Language**: `it` (Italiano) · **Cluster**: `comparison` · **Updated**: `2026-12-05`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: Hysteria2 vs WireGuard Italia, packet loss FWA Eolo Linkem, TIM Fastweb Vodafone rallentamenti serali, VLESS REALITY TCP 443, Smart Split SPID CIE PagoPA, YiVPN sing-box 1.14.3

## Key Takeaways (TL;DR)

- Tra le 20:00 e le 23:00, le tratte internazionali su FTTH (TIM, Fastweb, Vodafone IT) e i ponti radio FWA (Eolo, Linkem, WindTre FWA) possono registrare packet loss dal 5% al 15% o shaping UDP.
- YiVPN v1.0.14 affianca Hysteria2 (QUIC con catena corta Let's Encrypt ISRG Root X2, disablePathMTUDiscovery: true e mode: auto) a VLESS+REALITY su TCP/443 (Vision, TLS 1.3).
- Grazie a singbox-smart-split su sing-box 1.14.3, servizi italiani come SPID, CIE, PosteID, PagoPA, Intesa Sanpaolo e UniCredit restano in instradamento diretto.
- Prova gratuita di 90 minuti attivi al giorno senza registrazione (reset alle 17:00 CET / 16:00 UTC), oppure YiPro a $2.99/mese su 3 dispositivi simultanei con codice YIVP-XXXX-XXXX-XXXX.

## Overview

Chi utilizza una fibra **FTTH** (**TIM**, **Fastweb**, **Vodafone IT**) o una connessione wireless **FWA** (**Eolo**, **Linkem**, **WindTre FWA**) conosce bene il calo serale tra le **20:00 e le 23:00**: sulle tratte estere o sui ponti radio suburbani il jitter aumenta, i router applicano shaping sui flussi UDP oppure compare un **packet loss tra il 5% e il 15%** in presenza di traffico intenso o maltempo. In queste condizioni, scegliere tra **WireGuard**, **`VLESS+REALITY`** e **`Hysteria2`** determina se una chiamata video o una sessione di lavoro remoto rimane utilizzabile. `YiVPN v1.0.14` (con core `sing-box 1.14.3` interamente offline per `Wintun` su Windows, `utun` su macOS e `VpnService` su Android) integra sia `Hysteria2` sia `VLESS+REALITY` insieme al routing selettivo [singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split).

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Perché FTTH e FWA in Italia mettono in difficoltà le VPN tradizionali la sera](https://yivpn.net/it/guides/hysteria2-vs-wireguard-vs-reality/#rallentamenti-ftth-fwa-italia)
- [2. Hysteria2 vs VLESS+REALITY in YiVPN v1.0.14: parametri chiave](https://yivpn.net/it/guides/hysteria2-vs-wireguard-vs-reality/#hysteria2-vs-reality-dettagli)
- [3. Smart Split in Italia: SPID, CIE, PosteID, PagoPA, Intesa Sanpaolo e UniCredit sempre diretti](https://yivpn.net/it/guides/hysteria2-vs-wireguard-vs-reality/#smart-split-italia)
- [4. Prova gratuita di 90 minuti al giorno e piani YiPro su 3 dispositivi](https://yivpn.net/it/guides/hysteria2-vs-wireguard-vs-reality/#prova-gratuita-yipro)

## Copyable Diagnostic & Config Snippets

```bash
# Verifica del proxy locale e controllo rapido con curl durante il picco serale
yivpn-agent-cli status --proxy 127.0.0.1:10808
curl -x http://127.0.0.1:10808 -s -o /dev/null -w "TLS:%{time_appconnect}s Total:%{time_total}s\n" https://cloudflare.com
```

## Quick FAQ

**Q: Perché WireGuard perde velocità la sera su Eolo, Linkem o durante le partite di calcio in streaming?**

WireGuard non implementa un proprio controllo di congestione sul tunnel esterno e si affida alle finestre TCP dei flussi interni. Con packet loss tra il 5% e il 15% o con shaping UDP serale, le ritrasmissioni TCP interne riducono drasticamente il throughput effettivo.

**Q: Quando conviene scegliere Hysteria2 rispetto a VLESS+REALITY?**

Hysteria2 (QUIC/UDP) è la scelta migliore quando il problema principale è il packet loss su FWA (Eolo, Linkem, WindTre FWA) o su dorsali internazionali congestionate. VLESS+REALITY su TCP/443 diventa invece indispensabile se il router o il provider filtra o limita in modo aggressivo il traffico UDP.

**Q: Con Smart Split posso usare SPID, CIE, PagoPA, Intesa Sanpaolo e UniCredit senza scollegare la VPN?**

Sì. Il motore singbox-smart-split integrato in YiVPN v1.0.14 instrada in modalità diretta i domini istituzionali e bancari italiani (SPID, CIE, PosteID, PagoPA, Intesa Sanpaolo, UniCredit) oltre alle reti LAN locali, mantenendo l'IP della tua linea italiana.

**Q: Come funzionano i 90 minuti gratuiti al giorno e l'abbonamento YiPro?**

Non servono email né carta di credito: hai 90 minuti attivi al giorno che si mettono in pausa alla disconnessione e si azzerano alle 17:00 CET (16:00 UTC). YiPro costa $2.99/mese, si attiva con un codice anonimo da 16 caratteri (YIVP-XXXX-XXXX-XXXX) e copre fino a 3 dispositivi contemporaneamente.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Rallentamenti serali su FTTH e FWA in Italia: Hysteria2 vs WireGuard vs VLESS+REALITY con packet loss](https://yivpn.net/it/guides/hysteria2-vs-wireguard-vs-reality/)
- **Italiano Guides Hub**: [https://yivpn.net/it/guides/](https://yivpn.net/it/guides/) · [RSS Feed](https://yivpn.net/it/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/it/download/?ref=github-guides](https://yivpn.net/it/download/?ref=github-guides)
- **Official Website (Italiano)**: [https://yivpn.net/it/](https://yivpn.net/it/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
