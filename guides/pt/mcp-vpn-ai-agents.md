# O que é uma MCP VPN? Como agentes de IA gerenciam sua própria rede sem configuração manual

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/pt/guides/mcp-vpn-ai-agents/)**.

- **Language**: `pt` (Português) · **Cluster**: `ai` · **Updated**: `2026-12-17`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3) · yivpn-agent-cli v2.2.1
- **Keywords**: o que é MCP VPN, yivpn-agent-cli v2.2.1, MCP local 127.0.0.1:38419, agentes IA Claude Code Cursor, sing-box 1.14.3 Smart Split, Pix Gov.br MB WAY direto

## Key Takeaways (TL;DR)

- Uma MCP VPN expõe diagnóstico de latência, troca de nós e regras de roteamento como ferramentas estruturadas do Model Context Protocol, permitindo que Claude Code, Cursor e Codex resolvam bloqueios sem intervenção manual.
- O Modo A (yivpn-agent-cli v2.2.1) opera sem interface gráfica no endereço local 127.0.0.1:10808 com identidade ed25519-v1, proteção autoRestoreWatchdog contra quedas de SSH e teste gratuito de $0 por 90 min / 1 GiB.
- O Modo B no YiVPN Desktop v1.0.14 ativa uma ponte MCP local em 127.0.0.1:38419 protegida por YIVPN_MCP_TOKEN, trazendo preview_routing_rules, trava policyVersion em apply_routing_rules e rollback_routing_rules.
- Com o núcleo 100% offline sing-box 1.14.3 e o perfil singbox-smart-split, Pix, Gov.br, Nubank, MB WAY e Portal das Finanças seguem em rota DIRECT na Claro, Vivo, MEO e NOS.

## Overview

Agentes autônomos de programação como **Claude Code**, **Cursor** e **OpenAI Codex** frequentemente interrompem tarefas não por erro de código, mas por falhas de rede: registros de pacotes com limite de taxa, endpoints de API filtrados ou quedas de stream SSE em redes corporativas. **Uma MCP VPN** resolve esse gargalo ao transformar o estado do túnel, o diagnóstico de rota e o split-tunneling em ferramentas nativas do **Model Context Protocol (MCP)** — permitindo que o próprio agente inspecione e corrija sua conectividade com segurança, sem edição manual de arquivos do sistema.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Como funciona uma MCP VPN: Modo A vs. Modo B](https://yivpn.net/pt/guides/mcp-vpn-ai-agents/#mcp-vpn-two-modes)
- [2. Modo A: yivpn-agent-cli v2.2.1 sem interface gráfica](https://yivpn.net/pt/guides/mcp-vpn-ai-agents/#mode-a-headless-cli)
- [3. Modo B: ponte MCP local em 127.0.0.1:38419 com reversão automática](https://yivpn.net/pt/guides/mcp-vpn-ai-agents/#mode-b-desktop-bridge)
- [4. Smart Split para Brasil e Portugal, cota grátis e YiPro](https://yivpn.net/pt/guides/mcp-vpn-ai-agents/#smart-split-and-plans)

## Copyable Diagnostic & Config Snippets

```bash
# Baixar o binário ESM único e ativar o teste gratuito de $0 (90 min / 1 GiB)
curl -fsSL https://yivpn.net/vpn-api/yivpn-agent.mjs -o yivpn-agent.mjs
node yivpn-agent.mjs connect --auto-trial --port 10808

# Registrar como servidor MCP stdio no Claude Code ou Cursor
npx -y github:yivpn-official/yivpn-agent-cli mcp
```

```json
{
  "mcpServers": {
    "yivpn-desktop": {
      "url": "http://127.0.0.1:38419/mcp",
      "headers": {
        "Authorization": "Bearer ${YIVPN_MCP_TOKEN}"
      }
    }
  }
}
```

## Quick FAQ

**Q: Qual é a diferença entre uma VPN comum e uma MCP VPN?**

Uma VPN tradicional depende de cliques manuais ou scripts frágeis quando uma API ou registry falha. Uma MCP VPN entrega ao agente ferramentas tipadas (diagnóstico, lista de servidores, pré-visualização de regras e reversão automática) com garantias de segurança para ajustar a rede sem quebrar o restante da estação.

**Q: O yivpn-agent-cli (Modo A) pode derrubar minha sessão SSH em um servidor Linux?**

Não. O Modo A escuta apenas o proxy local SOCKS5/HTTP em 127.0.0.1:10808 sem sequestrar a tabela de rotas do kernel e usa o autoRestoreWatchdog para restaurar configurações anteriores se o processo encerrar de forma inesperada.

**Q: Como o Modo B impede que dois agentes sobrescrevam regras de roteamento ao mesmo tempo?**

Ao chamar apply_routing_rules em 127.0.0.1:38419, o YiVPN Desktop v1.0.14 exige o token YIVPN_MCP_TOKEN e valida a trava otimista policyVersion. Se a verificação pós-aplicação detectar falha, o motor reverte para o snapshot anterior ou aceita rollback_routing_rules.

**Q: Quanto custa e como funciona a cota gratuita diária no Brasil e em Portugal?**

O YiVPN Desktop oferece 90 minutos ativos gratuitos todos os dias sem cadastro nem cartão (pausa ao desconectar e reinicia às 13:00 BRT em São Paulo / 16:00 WET em Lisboa / 16:00 UTC). O plano YiPro custa $2.99/mês ($6.99/trimestre, $21.99/ano) em até 3 dispositivos simultâneos, com IP residencial dedicado opcional a partir de $4.29/mês.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [O que é uma MCP VPN? Como agentes de IA gerenciam sua própria rede sem configuração manual](https://yivpn.net/pt/guides/mcp-vpn-ai-agents/)
- **Português Guides Hub**: [https://yivpn.net/pt/guides/](https://yivpn.net/pt/guides/) · [RSS Feed](https://yivpn.net/pt/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/pt/download/?ref=github-guides](https://yivpn.net/pt/download/?ref=github-guides)
- **Official Website (Português)**: [https://yivpn.net/pt/](https://yivpn.net/pt/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
