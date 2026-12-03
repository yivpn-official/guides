# Global TUN vs Proxy di sistema: perché terminale, Docker, WSL2 e giochi ignorano la VPN tradizionale

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/it/vs/tun-vs-system-proxy/)**.

- **Language**: `it` (Italiano) · **Cluster**: `comparison` · **Updated**: `2026-12-03`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: Global TUN vs proxy di sistema, VPN per WSL2 Docker terminale, Wintun utun VpnService sing-box, VPN gaming UDP TIM Fastweb WindTre, Smart Split SPID CIE PosteID PagoPA, YiVPN 90 minuti gratis senza account

## Key Takeaways (TL;DR)

- Il proxy di sistema HTTP/SOCKS5 intercetta solo le app compatibili con WinINET o le impostazioni di rete del browser, lasciando scoperti Docker, WSL2, git, curl e tutto il traffico UDP di giochi e chat vocali.
- Global TUN a Livello 3 (Wintun su Windows 11, utun su macOS 15, VpnService su Android 15) cattura ogni pacchetto IP e UDP prima dell'uscita su TIM, Fastweb, WindTre o Vodafone IT.
- YiVPN v1.0.14 integra il core offline sing-box 1.14.3 con Hysteria2 (QUIC con catena corta ISRG Root X2) e VLESS+REALITY (TCP/443), più Smart Split per mantenere SPID, CIE, PosteID, PagoPA, Intesa Sanpaolo e UniCredit in diretto.
- 90 minuti attivi gratis al giorno senza registrazione né carta (pausa alla disconnessione, reset alle 17:00 CET / 16:00 UTC) oppure YiPro a $2.99/mese su 3 dispositivi simultanei.

## Overview

Chi sviluppa software o gioca online su linee **TIM**, **Fastweb**, **WindTre** o **Vodafone IT** scopre presto un limite strutturale delle configurazioni basate su proxy di sistema o estensioni del browser: mentre Chrome ed Edge mostrano il nuovo indirizzo IP, i container **Docker**, l'ambiente **WSL2**, i comandi `git` e `curl`, e soprattutto il traffico **UDP** di Discord o dei giochi multiplayer continuano a passare in chiaro sulla scheda di rete fisica. La differenza nasce dal livello di rete: un **Proxy di sistema** opera a Livello 5/7 solo per le applicazioni che lo interrogano volontariamente, mentre il **Global TUN** di `YiVPN v1.0.14` (basato sul core offline `sing-box 1.14.3`) crea un'interfaccia virtuale di **Livello 3** (`Wintun` su Windows 11, `utun` su macOS 15, `VpnService` su Android 15), accompagnata da `90 minuti attivi gratis al giorno` senza registrazione (reset alle **17:00 CET** / `16:00 UTC`).

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Livello 3 (Global TUN) vs Livello 7 (Proxy di sistema): cosa cambia nei pacchetti](https://yivpn.net/it/vs/tun-vs-system-proxy/#livello-3-vs-proxy)
- [2. Perché terminale, Docker e WSL2 si comportano meglio sotto Global TUN](https://yivpn.net/it/vs/tun-vs-system-proxy/#terminale-docker-wsl2)
- [3. Protocolli Hysteria2 e VLESS+REALITY su reti TIM, Fastweb, WindTre e Vodafone IT](https://yivpn.net/it/vs/tun-vs-system-proxy/#protocolli-hysteria2-vless)
- [4. Smart Split italiano: SPID, CIE, PosteID, PagoPA, Intesa Sanpaolo e UniCredit in diretto](https://yivpn.net/it/vs/tun-vs-system-proxy/#smart-split-spid-banche)
- [5. Prova gratuita 90 minuti al giorno (reset 17:00 CET) e piano YiPro per 3 dispositivi](https://yivpn.net/it/vs/tun-vs-system-proxy/#prova-gratuita-yipro)

## Copyable Diagnostic & Config Snippets

```bash
# Confronto rapido: con Global TUN attivo, curl usa il tunnel senza variabili proxy
curl -s https://api.ipify.org && echo ""

# Verifica della risoluzione diretta per un portale italiano protetto da Smart Split
curl -I --max-time 5 https://www.pagopa.gov.it

# Solo per ambienti headless/CI senza TUN: avvio proxy locale opzionale (127.0.0.1:10808)
yivpn-agent-cli up --listen 127.0.0.1:10808 --watchdog autoRestoreWatchdog
```

## Quick FAQ

**Q: Perché Docker, WSL2 e giochi online continuano a usare il mio IP reale quando attivo un proxy di sistema?**

Le impostazioni proxy di Windows (WinINET) e macOS sono facoltative: il browser le legge, ma la rete virtuale NAT di WSL2, il demone Docker, molti binari CLI e quasi tutti i motori di gioco UDP inviano pacchetti direttamente alla scheda di rete fisica. Solo un'interfaccia TUN di Livello 3 (Wintun/utun) intercetta l'intero stack IP.

**Q: Con il Global TUN attivo riesco comunque ad accedere a SPID, CIE, PagoPA e alla mia banca italiana?**

Sì. Grazie alle regole singbox-smart-split integrate in YiVPN v1.0.14, SPID, Carta d'Identità Elettronica (CIE), PosteID, PagoPA, Intesa Sanpaolo, UniCredit e i portali .it restano in instradamento diretto sul tuo operatore TIM, Fastweb, WindTre o Vodafone IT, evitando blocchi di sicurezza.

**Q: Come gestisce YiVPN il traffico UDP per chat vocali e giochi senza cali di pacchetti?**

YiVPN utilizza Hysteria2 su QUIC/UDP con certificati brevi Let's Encrypt ISRG Root X2 e parametro disablePathMTUDiscovery: true per prevenire la frammentazione MTU su linee domestiche e mobili; dove l'UDP è filtrato, interviene VLESS+REALITY su TCP/443.

**Q: Come funzionano i 90 minuti gratuiti al giorno e quanti dispositivi copre YiPro?**

Non serve alcuna email né carta di credito: hai 90 minuti attivi al giorno che si mettono in pausa appena ti disconnetti e si ricaricano alle 17:00 CET (16:00 UTC). L'abbonamento opzionale YiPro ($2.99/mese, $6.99/trimestre o $21.99/anno) si attiva con un codice anonimo YIVP-XXXX-XXXX-XXXX e copre fino a 3 dispositivi insieme.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Global TUN vs Proxy di sistema: perché terminale, Docker, WSL2 e giochi ignorano la VPN tradizionale](https://yivpn.net/it/vs/tun-vs-system-proxy/)
- **Italiano Guides Hub**: [https://yivpn.net/it/guides/](https://yivpn.net/it/guides/) · [RSS Feed](https://yivpn.net/it/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/it/download/?ref=github-guides](https://yivpn.net/it/download/?ref=github-guides)
- **Official Website (Italiano)**: [https://yivpn.net/it/](https://yivpn.net/it/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
