# Hysteria2 vs WireGuard vs VLESS+REALITY: vilket protokoll fungerar bäst på svajigt 5G och i sommarstugan?

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/sv/guides/hysteria2-vs-wireguard-vs-reality/)**.

- **Language**: `sv` (Svenska) · **Cluster**: `comparison` · **Updated**: `2026-12-05`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: Hysteria2 vs WireGuard, VLESS REALITY Sverige, VPN sommarstuga 5G 4G, paketförlust Telia Tele2 Telenor Tre, Smart Split Mobilt BankID, YiVPN protokolljämförelse

## Key Takeaways (TL;DR)

- På ren fiber med 0 % paketförlust levererar WireGuard extremt låg overhead, men vid 5–15 % paketförlust i skärgården eller skogen tappar klassiska tunnlar snabbt stabiliteten.
- Hysteria2 i YiVPN v1.0.14 (sing-box 1.14.3) använder QUIC/UDP med ISRG Root X2-kortkedja, disablePathMTUDiscovery: true och mode: auto för att hålla genomströmningen uppe på svajigt 4G/5G.
- När gästnät, hotell eller strikta routrar stryper UDP tar VLESS+REALITY över på TCP/443 med Vision och TLS 1.3-handskakning utan märkbara avbrott.
- Domänstyrd Smart Split håller Mobilt BankID, Swish och Skatteverket direkt på din svenska mobilrouter hos Telia, Tele2, Telenor eller Tre — med 90 min/dag gratis eller YiPro för $2.99/mån på 3 enheter.

## Overview

Hemma på stabil stadsfiber märker få svenskar någon större skillnad mellan moderna VPN-protokoll. Men så fort du slår upp datorn i **sommarstugan i skärgården** eller ute i skogen på mobilt bredband via **Telia**, **Tele2**, **Telenor** eller **Tre** förändras spelplanen helt: väderskiftningar, långa avstånd till masten och helgtrafik ger plötsligt **5–15 % paketförlust** och svajig latens.

I det läget avgör transportlagret om videomötet, SSH-sessionen och kodassistenten rullar på eller fryser. Nedan jämför vi **Hysteria2**, **WireGuard** och **VLESS+REALITY** i praktiken på svenska mobilnät, samt hur **YiVPN v1.0.14** kombinerar protokollen med lokal **Smart Split**.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Varför sommarstugans 4G/5G knäcker vanliga tunnlar](https://yivpn.net/sv/guides/hysteria2-vs-wireguard-vs-reality/#varfor-sommarstugan-svajar)
- [2. Teknisk jämförelse vid 0 %, 5 % och 15 % paketförlust](https://yivpn.net/sv/guides/hysteria2-vs-wireguard-vs-reality/#jamforelse-paketforlust)
- [3. Hysteria2 vs VLESS+REALITY i YiVPN v1.0.14](https://yivpn.net/sv/guides/hysteria2-vs-wireguard-vs-reality/#hysteria2-och-reality-detaljer)
- [4. Smart Split för BankID, Swish och Skatteverket på svensk mobilrouter](https://yivpn.net/sv/guides/hysteria2-vs-wireguard-vs-reality/#smart-split-svenska-tjanster)
- [5. Pris, gratisnivå och att komma igång utan konto](https://yivpn.net/sv/guides/hysteria2-vs-wireguard-vs-reality/#pris-och-gratisniva)

## Copyable Diagnostic & Config Snippets

```json
{
  "type": "hysteria2",
  "tag": "yivpn-hy2-edge",
  "tls": {
    "enabled": true,
    "certificate_chain": "ISRG Root X2 (short chain)"
  },
  "quic": {
    "disablePathMTUDiscovery": true,
    "mode": "auto"
  },
  "fallback": {
    "protocol": "vless-reality",
    "port": 443,
    "flow": "xtls-rprx-vision"
  }
}
```

```bash
# Kontrollera lokalt hur Smart Split klassar svenska tjänster via yivpn-agent-cli v2.2.1
yivpn-agent-cli status --json
yivpn-agent-cli routes check bankid.com
yivpn-agent-cli routes check swish.nu
```

## Quick FAQ

**Q: Varför blir WireGuard långsamt på svagt 4G/5G i sommarstugan?**

WireGuard skapar en UDP-tunnel med konservativ hantering av den inre TCP-trafiken. När mottagningen i skärgården eller skogen pendlar och paketförlusten stiger till 5–15 % tolkar inre TCP-sessioner tappade paket som överbelastning och stryper fönstret drastiskt, medan varierande MTU kan orsaka fragmentering.

**Q: Vad gör ISRG Root X2 och disablePathMTUDiscovery: true i Hysteria2?**

Let's Encrypt ISRG Root X2 ger en kompakt kort certifikatkedja så att QUIC-handskakningen ryms inom RFC 9000:s begränsning utan extra rundresor. Tillsammans med disablePathMTUDiscovery: true och mode: auto undviks söndertrasade UDP-paket över mobila CGNAT-länkar hos Telia, Tele2, Telenor och Tre.

**Q: När ska jag välja VLESS+REALITY framför Hysteria2?**

Använd VLESS+REALITY över TCP/443 med Vision och TLS 1.3 när du sitter bakom en brandvägg som stryper eller blockerar UDP-portar, till exempel på arbetsplatsnät, gäst-Wi-Fi eller delade campingroutrar. På fritt svenskt 4G/5G med hög paketförlust vinner Hysteria2 i hastighet.

**Q: Fungerar Mobilt BankID och Swish när Hysteria2 eller VLESS+REALITY är aktivt?**

Ja. YiVPN v1.0.14 kör singbox-smart-split direkt i sing-box 1.14.3-kärnan. Trafik till Mobilt BankID, Swish, Skatteverket och svenska .se-domäner skickas direkt via din svenska mobiloperatör medan övrig trafik krypteras i Layer-3 TUN-gränssnittet.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Hysteria2 vs WireGuard vs VLESS+REALITY: vilket protokoll fungerar bäst på svajigt 5G och i sommarstugan?](https://yivpn.net/sv/guides/hysteria2-vs-wireguard-vs-reality/)
- **Svenska Guides Hub**: [https://yivpn.net/sv/guides/](https://yivpn.net/sv/guides/) · [RSS Feed](https://yivpn.net/sv/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/sv/download/?ref=github-guides](https://yivpn.net/sv/download/?ref=github-guides)
- **Official Website (Svenska)**: [https://yivpn.net/sv/](https://yivpn.net/sv/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
