# Wi-Fi público seguro em aeroportos (Guarulhos, Congonhas, Lisboa), hotéis e cafés: guia contra roubo de sessão

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/pt/guides/wifi-publico-seguro-aeroportos-hoteis-cafes/)**.

- **Language**: `pt` (Português) · **Cluster**: `crossborder` · **Updated**: `2026-12-03`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: Wi-Fi público seguro aeroporto, Guarulhos Congonhas Lisboa Wi-Fi, portal cativo ordem VPN, Evil Twin roubo de sessão, Smart Split Pix Gov.br MB WAY, Hysteria2 VLESS REALITY hotel

## Key Takeaways (TL;DR)

- Em redes de aeroportos (GRU, CGH, LIS) e hotéis, conecte-se ao Wi-Fi e conclua o portal cativo antes de ligar o túnel Layer-3 Global TUN para não travar a verificação de entrada.
- Redes abertas favorecem pontos de acesso Evil Twin e envenenamento de DNS; o Global TUN (Wintun/utun/VpnService) no núcleo offline sing-box 1.14.3 do YiVPN v1.0.14 cifra todo o tráfego de aplicativos e terminais.
- Se o firewall do hotel ou cafeteria bloquear UDP, a troca de Hysteria2 para VLESS+REALITY em TCP/443 mantém reuniões e SSH operacionais sem quedas.
- O Smart Split mantém Pix, Gov.br, Nubank, Itaú, MB WAY e Portal das Finanças em rota direta, com 90 minutos ativos grátis por dia (reset às 13:00 BRT / 16:00 WET) e YiPro por $2.99/mês em até 3 dispositivos.

## Overview

Viajar a trabalho entre **Guarulhos (GRU)**, **Congonhas (CGH)**, **Lisboa Humberto Delgado (LIS)**, hotéis executivos e cafés traz sempre o mesmo dilema de rede: depender apenas de dados móveis de **Claro**, **Vivo**, **Oi**, **MEO** ou **NOS** nem sempre resolve em salas de embarque fechadas, enquanto o Wi-Fi gratuito expõe tokens de sessão, consultas DNS e chamadas corporativas a redes não confiáveis. Veja o fluxo técnico correto para se proteger sem travar portais cativos nem aplicativos bancários.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Riscos reais em aeroportos e cafés: Evil Twin e roubo de sessão](https://yivpn.net/pt/guides/wifi-publico-seguro-aeroportos-hoteis-cafes/#public-wifi-risks-evil-twin)
- [2. Ordem obrigatória: Portal Cativo antes de ativar o túnel](https://yivpn.net/pt/guides/wifi-publico-seguro-aeroportos-hoteis-cafes/#captive-portal-authentication-order)
- [3. Hysteria2 vs VLESS+REALITY em redes que bloqueiam UDP](https://yivpn.net/pt/guides/wifi-publico-seguro-aeroportos-hoteis-cafes/#hysteria2-vs-reality-in-hotels)
- [4. Smart Split: Pix, Gov.br, bancos e MB WAY sem falsos bloqueios](https://yivpn.net/pt/guides/wifi-publico-seguro-aeroportos-hoteis-cafes/#smart-split-brazil-portugal-banking)
- [5. 90 minutos grátis por dia em trânsito e planos para 3 aparelhos](https://yivpn.net/pt/guides/wifi-publico-seguro-aeroportos-hoteis-cafes/#free-tier-and-travel-devices)

## Copyable Diagnostic & Config Snippets

```bash
# Verificação rápida após autenticar o portal cativo e ligar o túnel (macOS / Linux)
curl -I --max-time 5 https://api.github.com
# Conferir que o DNS não está vazando para o gateway local do hotel
scutil --dns 2>/dev/null | grep "nameserver\[" | head -n 4
```

```powershell
# Windows PowerShell: confirmar que a interface Wintun está ativa após o portal cativo
Get-NetIPInterface -InterfaceAlias "*YiVPN*" -AddressFamily IPv4
```

## Quick FAQ

**Q: Por que a tela de login do Wi-Fi do aeroporto ou hotel não abre quando a VPN já está ligada?**

O portal cativo intercepta a primeira requisição HTTP/DNS local antes de liberar a internet externa. Se o Global TUN já estiver ativo, o sistema tenta alcançar o servidor remoto da VPN pelo túnel ainda bloqueado. Sempre autentique o portal cativo primeiro e só então ligue o YiVPN.

**Q: Qual a diferença entre Hysteria2 e VLESS+REALITY em redes de hotéis e cafés?**

O Hysteria2 opera sobre UDP/QUIC com cadeia curta ISRG Root X2 e disablePathMTUDiscovery, ideal para redes congestionadas com perda de pacotes. Porém, muitos hotéis e aeroportos bloqueiam portas UDP; nesse caso, o VLESS+REALITY sobre TCP/443 simula tráfego TLS padrão e estabelece conexão imediata.

**Q: Posso fazer um Pix ou confirmar pagamento no MB WAY conectado ao Wi-Fi público com o YiVPN ativo?**

Sim. O perfil aberto singbox-smart-split deixa Pix, Gov.br, Nubank, Itaú, MB WAY e Portal das Finanças em rota direta (direct), mantendo o IP da rede local ou operadora (Claro, Vivo, Oi, MEO, NOS) para evitar bloqueios antifraude, enquanto o restante do tráfego segue cifrado.

**Q: A que horas renovam os 90 minutos gratuitos e quantos aparelhos o YiPro suporta em viagem?**

Os 90 minutos ativos diários são gratuitos sem cadastro nem cartão, pausam ao desconectar e renovam às 16:00 UTC (13:00 BRT no Brasil / 16:00 WET em Portugal). O plano YiPro custa $2.99/mês ($6.99/trimestre ou $21.99/ano) e cobre até 3 dispositivos simultâneos.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Wi-Fi público seguro em aeroportos (Guarulhos, Congonhas, Lisboa), hotéis e cafés: guia contra roubo de sessão](https://yivpn.net/pt/guides/wifi-publico-seguro-aeroportos-hoteis-cafes/)
- **Português Guides Hub**: [https://yivpn.net/pt/guides/](https://yivpn.net/pt/guides/) · [RSS Feed](https://yivpn.net/pt/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/pt/download/?ref=github-guides](https://yivpn.net/pt/download/?ref=github-guides)
- **Official Website (Português)**: [https://yivpn.net/pt/](https://yivpn.net/pt/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
