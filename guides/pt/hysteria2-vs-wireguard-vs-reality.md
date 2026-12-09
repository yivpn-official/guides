# Hysteria2 vs WireGuard vs VLESS+REALITY: qual protocolo funciona melhor em 4G/5G instável e Wi-Fi de hotel?

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/pt/guides/hysteria2-vs-wireguard-vs-reality/)**.

- **Language**: `pt` (Português) · **Cluster**: `comparison` · **Updated**: `2026-12-09`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: Hysteria2 vs WireGuard, VLESS REALITY TCP 443, VPN para 4G 5G perda de pacotes, VPN Wi-Fi de hotel Portugal Brasil, singbox-smart-split Pix MB WAY, YiVPN sing-box 1.14.3

## Key Takeaways (TL;DR)

- O WireGuard padrão mantém baixa latência em fibra estável, mas cai rapidamente acima de 5% de perda de pacotes no 4G/5G e falha em redes Wi-Fi de hotéis que bloqueiam UDP.
- O Hysteria2 sobre QUIC/UDP com cadeia curta ISRG Root X2, disablePathMTUDiscovery: true e mode: auto sustenta throughput elevado mesmo com 5% a 15% de perda em rotas Claro, Vivo, Oi Fibra e MEO/NOS/Vodafone PT.
- Quando o firewall do hotel ou aeroporto bloqueia UDP, o fallback automático para VLESS+REALITY em TCP/443 com fluxo Vision e controle BBR + fq mantém a sessão ativa.
- No YiVPN v1.0.14 (núcleo offline sing-box 1.14.3), o singbox-smart-split mantém Pix, Gov.br, Nubank, Itaú, MB WAY e Portal das Finanças em rota direta sem desligar o Global TUN.

## Overview

Quem usa VPN no Brasil (rotas da **Claro**, **Vivo** e **Oi Fibra** rumo a Miami/EUA em horários de pico) ou em Portugal (trânsito móvel 5G da **MEO**, **NOS** e **Vodafone PT** e redes Wi-Fi de hotéis europeus) percebe rápido que o mesmo protocolo não vence todos os cenários. Com base nos testes no **YiVPN v1.0.14** (núcleo **100% offline `sing-box 1.14.3`**), o **Hysteria2** lidera em redes celulares com perda de pacotes, o **VLESS+REALITY** resolve bloqueios de Wi-Fi restritivo na porta `TCP/443`, enquanto o **WireGuard** padrão sofre queda abrupta acima de 5% de perda.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Comparativo de desempenho sob 0%, 5% e 15% de perda de pacotes](https://yivpn.net/pt/guides/hysteria2-vs-wireguard-vs-reality/#protocol-benchmark-loss)
- [2. Por que o Hysteria2 supera o WireGuard no 4G/5G com perda de pacotes](https://yivpn.net/pt/guides/hysteria2-vs-wireguard-vs-reality/#hysteria2-quic-recovery)
- [3. Quando o VLESS+REALITY (TCP/443 Vision) vence em Wi-Fi de hotel](https://yivpn.net/pt/guides/hysteria2-vs-wireguard-vs-reality/#vless-reality-hotel-wifi)
- [4. Global TUN + singbox-smart-split para Pix, Gov.br e MB WAY](https://yivpn.net/pt/guides/hysteria2-vs-wireguard-vs-reality/#smart-split-br-pt)

## Copyable Diagnostic & Config Snippets

```json
{
  "route": {
    "rules": [
      {
        "domain_suffix": [
          ".gov.br", ".nubank.com.br", ".itau.com.br",
          ".mbway.pt", ".portaldasfinancas.gov.pt", ".br", ".pt"
        ],
        "outbound": "direct"
      }
    ]
  }
}
```

## Quick FAQ

**Q: Por que o WireGuard trava tanto no 4G/5G em movimento ou em rotas internacionais congestionadas?**

O WireGuard foi projetado para links com baixa perda de pacotes e não possui controle de congestionamento agressivo nem camuflagem de transporte. Quando há perda de 5% a 15% em handovers 4G/5G da Claro, Vivo ou Vodafone PT, ou congestionamento submarino entre Brasil e Miami, os aplicativos internos reduzem a janela TCP drasticamente, derrubando a velocidade útil.

**Q: Qual é a função de ISRG Root X2 e disablePathMTUDiscovery: true no Hysteria2?**

A cadeia curta Let's Encrypt ISRG Root X2 mantém o pacote inicial do handshake QUIC dentro do limite de amplificação 3x da RFC 9000, evitando bloqueios na abertura da conexão. Já disablePathMTUDiscovery: true impede falhas silenciosas de MTU em redes móveis com encapsulamento CGNAT ou PPPoE.

**Q: O que fazer se o Wi-Fi do hotel bloquear totalmente o protocolo UDP do Hysteria2 e do WireGuard?**

Nesse cenário, o cliente alterna para VLESS+REALITY na porta TCP/443 com controle de fluxo Vision (xtls-rprx-vision) e BBR + fq no servidor. Como utiliza a mesma porta TCP/443 do tráfego HTTPS padrão, atravessa portais corporativos e redes hoteleiras restritivas sem perder estabilidade.

**Q: Quanto custa o YiVPN, qual o limite gratuito e o Smart Split funciona com Pix e MB WAY?**

Sem cadastro ou cartão, você recebe 90 minutos ativos por dia (o contador pausa ao desconectar e reinicia às 13:00 BRT / 16:00 WET / 16:00 UTC). A assinatura YiPro custa $2.99/mês, $6.99/trimestre ou $21.99/ano (IP residencial dedicado opcional a partir de $4.29/mês) para até 3 dispositivos simultâneos, mantendo Pix, Gov.br, Nubank, Itaú, MB WAY e Portal das Finanças diretos via singbox-smart-split.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Hysteria2 vs WireGuard vs VLESS+REALITY: qual protocolo funciona melhor em 4G/5G instável e Wi-Fi de hotel?](https://yivpn.net/pt/guides/hysteria2-vs-wireguard-vs-reality/)
- **Português Guides Hub**: [https://yivpn.net/pt/guides/](https://yivpn.net/pt/guides/) · [RSS Feed](https://yivpn.net/pt/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/pt/download/?ref=github-guides](https://yivpn.net/pt/download/?ref=github-guides)
- **Official Website (Português)**: [https://yivpn.net/pt/](https://yivpn.net/pt/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
