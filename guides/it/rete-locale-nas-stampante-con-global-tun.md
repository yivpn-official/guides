# Smart Working e Global TUN: come non perdere NAS, stampante LAN e mDNS .local

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/it/guides/rete-locale-nas-stampante-con-global-tun/)**.

- **Language**: `it` (Italiano) · **Cluster**: `dev` · **Updated**: `2026-12-15`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: Global TUN rete locale, NAS Synology VPN TUN, stampante LAN mDNS .local, RFC1918 split tunneling, SPID CIE PagoPA VPN, YiVPN Smart Split

## Key Takeaways (TL;DR)

- Attivare una VPN in modalità Global TUN senza esclusioni RFC1918 spesso intercetta il traffico verso NAS Synology/QNAP, stampanti di rete, router TIM/Fastweb e domotica.
- YiVPN v1.0.14 integra in sing-box 1.14.3 regole locali per le sottoreti private (192.168.0.0/16, 10.0.0.0/8, 172.16.0.0/12) e il traffico mDNS .local.
- Lo Smart Split integrato esclude automaticamente SPID, CIE, PosteID, PagoPA, Intesa Sanpaolo e UniCredit evitando blocchi antifrode su reti TIM, Fastweb e WindTre.
- Puoi testare la configurazione con 90 minuti attivi gratis al giorno senza account (reset alle 17:00 CET / 16:00 UTC) oppure passare a YiPro per 3 dispositivi da $2.99/mese.

## Overview

Chi lavora in **Smart Working** in Italia spesso attiva la VPN in modalità **Global TUN** per proteggere l'intero sistema operativo, scoprendo però subito dopo che il **NAS Synology/QNAP**, la **stampante di rete** e i dispositivi **`.local` (mDNS)** smettono di rispondere. In **YiVPN v1.0.14**, il motore offline `sing-box 1.14.3` risolve questo conflitto alla radice mantenendo fuori dal tunnel le reti **RFC1918**, il traffico multicast locale e i servizi essenziali come **SPID**, **CIE** e **PagoPA**.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Perché Global TUN blocca NAS, stampanti e nomi .local](https://yivpn.net/it/guides/rete-locale-nas-stampante-con-global-tun/#perche-tun-blocca-lan)
- [2. Regole RFC1918 e mDNS dentro sing-box 1.14.3](https://yivpn.net/it/guides/rete-locale-nas-stampante-con-global-tun/#regole-rfc1918-mdns)
- [3. Comandi diagnostici reali per verificare NAS e stampante](https://yivpn.net/it/guides/rete-locale-nas-stampante-con-global-tun/#comandi-diagnostici-lan)
- [4. Smart Split per SPID, CIE, PosteID, PagoPA e banche italiane](https://yivpn.net/it/guides/rete-locale-nas-stampante-con-global-tun/#smart-split-italia)
- [5. Prova gratuita 90 minuti al giorno e piani YiPro](https://yivpn.net/it/guides/rete-locale-nas-stampante-con-global-tun/#prova-gratuita-piani)

## Copyable Diagnostic & Config Snippets

```json
{
  "route": {
    "rules": [
      {
        "ip_is_private": true,
        "outbound": "direct"
      },
      {
        "ip_cidr": [
          "192.168.0.0/16",
          "10.0.0.0/8",
          "172.16.0.0/12",
          "224.0.0.251/32"
        ],
        "outbound": "direct"
      },
      {
        "domain_suffix": [".local", ".lan", ".home.arpa"],
        "outbound": "direct"
      }
    ]
  }
}
```

```powershell
# Windows 11 (PowerShell): verifica la rotta verso il NAS e la risoluzione .local
Find-NetRoute -RemoteIPAddress 192.168.1.50 | Select-Object InterfaceAlias, NextHop
Test-NetConnection -ComputerName 192.168.1.50 -Port 5000
Resolve-DnsName synology.local -Type A

# macOS 15 / Linux (terminale): controlla l'interfaccia fisica e Bonjour/mDNS
# route -n get 192.168.1.50
# dns-sd -G v4 synology.local
```

## Quick FAQ

**Q: Perché il mio NAS Synology o la stampante Wi-Fi spariscono quando attivo Global TUN?**

Una VPN TUN tradizionale crea un'interfaccia virtuale che cattura l'intero instradamento di sistema e invia anche le richieste DNS .local ai server remoti, rendendo irraggiungibili gli IP locali della tua LAN.

**Q: Quali reti private devono restare sempre in bypass diretto con sing-box 1.14.3?**

Le tre classi RFC1918 (192.168.0.0/16, 10.0.0.0/8 e 172.16.0.0/12), la classe link-local (169.254.0.0/16) e i pacchetti multicast mDNS sulla porta UDP 5353 (224.0.0.251/32).

**Q: Come funziona lo Smart Split per SPID, PosteID, PagoPA e home banking italiano?**

sing-box 1.14.3 riconosce localmente i domini pubblici e bancari italiani (SPID, CIE, PosteID, PagoPA, Intesa Sanpaolo, UniCredit) e li mantiene sulla tua connessione TIM, Fastweb o WindTre senza passare dal tunnel.

**Q: Quanti dispositivi supporta YiVPN e quanto costa dopo i 90 minuti gratuiti?**

Ogni giorno hai 90 minuti attivi gratuiti senza registrazione né carta di credito (reset alle 17:00 CET / 16:00 UTC). Il piano illimitato YiPro copre fino a 3 dispositivi simultanei a $2.99/mese, $6.99/trimestre o $21.99/anno.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Smart Working e Global TUN: come non perdere NAS, stampante LAN e mDNS .local](https://yivpn.net/it/guides/rete-locale-nas-stampante-con-global-tun/)
- **Italiano Guides Hub**: [https://yivpn.net/it/guides/](https://yivpn.net/it/guides/) · [RSS Feed](https://yivpn.net/it/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/it/download/?ref=github-guides](https://yivpn.net/it/download/?ref=github-guides)
- **Official Website (Italiano)**: [https://yivpn.net/it/](https://yivpn.net/it/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
