# Global TUN vs Proxy do Sistema: por que jogos, chamadas de voz e terminal ignoram sua VPN comum?

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/pt/vs/tun-vs-system-proxy/)**.

- **Language**: `pt` (Português) · **Cluster**: `comparison` · **Updated**: `2026-12-01`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: Global TUN vs Proxy do Sistema, VPN para jogos e Discord UDP, Wintun utun VpnService, Smart Split Pix Gov.br MB WAY, sing-box 1.14.3 Hysteria2, YiVPN v1.0.14

## Key Takeaways (TL;DR)

- O Proxy do Sistema (HTTP/SOCKS5) atende apenas navegadores que respeitam o sistema operacional, deixando jogos, voz WebRTC UDP do Discord, Docker, WSL2 e ferramentas de CLI no IP real.
- O Global TUN de Camada 3 no YiVPN v1.0.14 cria uma interface virtual (Wintun no Windows, utun no macOS, VpnService no Android) que encapsula 100% do tráfego TCP e UDP.
- O Smart Split integrado (sing-box 1.14.3) mantém Pix, Gov.br, Nubank e Itaú no Brasil e MB WAY e Portal das Finanças em Portugal em conexão direta nas redes Claro, Vivo, Oi Fibra, MEO, NOS e Vodafone PT.
- São 90 minutos ativos grátis por dia sem cadastro ou cartão (reinício às 13:00 BRT / 16:00 WET Lisboa / 16:00 UTC); o plano YiPro custa $2.99/mês para até 3 dispositivos simultâneos.

## Overview

Muitos usuários no Brasil (`Claro`, `Vivo`, `Oi Fibra`) e em Portugal (`MEO`, `NOS`, `Vodafone PT`) notam um comportamento frustrante ao ativar uma VPN comum: o navegador exibe o novo endereço IP, mas o **Discord** trava na chamada de voz, jogos online sofrem desconexão, e o **terminal**, o **Docker** ou o **WSL2** continuam saindo pela rede local. A causa não é falta de velocidade do servidor, mas a diferença arquitetural entre **Proxy do Sistema** e **`Global TUN`** de Camada 3 no **`YiVPN v1.0.14`** (`sing-box 1.14.3`).

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Proxy do Sistema vs Global TUN (Camada 3): onde o tráfego escapa](https://yivpn.net/pt/vs/tun-vs-system-proxy/#layer3-tun-vs-system-proxy)
- [2. Como testar na prática: verificação de CLI, Docker e UDP](https://yivpn.net/pt/vs/tun-vs-system-proxy/#verify-tun-traffic)
- [3. Smart Split para Pix, Gov.br, Nubank, Itaú, MB WAY e Portal das Finanças](https://yivpn.net/pt/vs/tun-vs-system-proxy/#smart-split-br-pt)
- [4. Cota gratuita de 90 minutos diários vs plano YiPro para 3 dispositivos](https://yivpn.net/pt/vs/tun-vs-system-proxy/#free-quota-and-yipro)

## Copyable Diagnostic & Config Snippets

```powershell
# Windows 11: conferir a interface virtual Wintun e a rota pelo terminal
Get-NetAdapter | Where-Object { $_.InterfaceDescription -like "*Wintun*" -or $_.Name -like "*YiVPN*" }
curl.exe -s https://ifconfig.me
```

```bash
# macOS 15 / WSL2: validar que processos CLI e containers seguem pelo túnel utun/TUN
ip route get 1.1.1.1 2>/dev/null || route -n get 1.1.1.1
docker run --rm curlimages/curl:latest -s https://ifconfig.me
```

## Quick FAQ

**Q: Por que o meu navegador muda de IP na VPN, mas o terminal, o Docker e o Discord continuam falhando?**

Porque clientes simples usam apenas o Proxy do Sistema (HTTP/SOCKS5). Navegadores leem essa configuração, mas clientes de jogos, chamadas WebRTC UDP do Discord, containers Docker, WSL2 e comandos de terminal abrem soquetes diretos e ignoram o proxy.

**Q: O Global TUN funciona com chamadas de voz UDP e jogos online em redes Claro, Vivo, Oi Fibra, MEO, NOS e Vodafone PT?**

Sim. Como o Global TUN atua na Camada 3 via Wintun, utun ou VpnService, pacotes UDP e TCP seguem pelo túnel sem perda silenciosa. Além disso, o protocolo Hysteria2 com cadeia curta ISRG Root X2 e disablePathMTUDiscovery reduz jitter em rotas internacionais.

**Q: Ativar o Global TUN vai bloquear Pix, Nubank, Itaú, Gov.br ou MB WAY e Portal das Finanças?**

Não. O YiVPN v1.0.14 usa o módulo singbox-smart-split para enviar bancos e serviços públicos (Pix, Gov.br, Nubank, Itaú, MB WAY e Portal das Finanças) diretamente pela sua operadora local, evitando bloqueios de antifraude.

**Q: Preciso cadastrar cartão para testar o Global TUN e qual é o limite de dispositivos no YiPro?**

Não precisa de cadastro, e-mail ou cartão. Você recebe 90 minutos ativos gratuitos todos os dias (o cronômetro pausa ao desconectar e reinicia às 13:00 BRT / 16:00 WET Lisboa / 16:00 UTC). Para uso ilimitado, o YiPro sai por $2.99/mês ($6.99/trimestre ou $21.99/ano; IP residencial dedicado opcional a $4.29/mês) para 3 dispositivos com o código anônimo YIVP-XXXX-XXXX-XXXX.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Global TUN vs Proxy do Sistema: por que jogos, chamadas de voz e terminal ignoram sua VPN comum?](https://yivpn.net/pt/vs/tun-vs-system-proxy/)
- **Português Guides Hub**: [https://yivpn.net/pt/guides/](https://yivpn.net/pt/guides/) · [RSS Feed](https://yivpn.net/pt/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/pt/download/?ref=github-guides](https://yivpn.net/pt/download/?ref=github-guides)
- **Official Website (Português)**: [https://yivpn.net/pt/](https://yivpn.net/pt/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
