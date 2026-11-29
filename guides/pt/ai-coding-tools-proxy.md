# Como configurar proxy e MCP local para Claude Code, Cursor e Codex no terminal (Windows, Mac e Linux)

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/pt/guides/ai-coding-tools-proxy/)**.

- **Language**: `pt` (Português) · **Cluster**: `dev` · **Updated**: `2026-11-29`
- **Tested Environment**: Windows 11 / macOS 15 / Linux · YiVPN v1.0.14 (sing-box 1.14.3) / yivpn-agent-cli v2.2.1
- **Keywords**: Claude Code proxy terminal, Cursor Codex proxy NO_PROXY, MCP local yivpn-agent-cli, Global TUN Smart Split devs, VPN Pix Gov.br MB WAY direto, sing-box 1.14.3 Docker LAN

## Key Takeaways (TL;DR)

- Agentes de terminal como Claude Code, OpenAI Codex CLI, git, npm e Docker ignoram o Proxy do Sistema do Windows e macOS, causando ETIMEDOUT mesmo quando o navegador abre normalmente.
- O modo Global TUN de camada L3 do YiVPN v1.0.14 (núcleo sing-box 1.14.3 100% offline) captura todos os subprocessos via Hysteria2 ou VLESS+REALITY, enquanto o singbox-smart-split mantém Pix, Gov.br, Nubank, MB WAY e Docker/LAN na rota direta.
- Em ambientes sem privilégio de administrador para adaptador TUN, funções isoladas de shell com HTTP_PROXY e NO_PROXY evitam que o tráfego local de containers passe pelo túnel.
- Com o servidor MCP local em 127.0.0.1:38419 via yivpn-agent-cli v2.2.1, o próprio agente inspeciona saúde da rota, valida diffs e aplica ou reverte regras de roteamento com segurança.

## Overview

Desenvolvedores no Brasil e em Portugal que utilizam **Claro**, **Vivo**, **Oi**, **MEO** ou **NOS** costumam esbarrar em um comportamento frustrante: o chat web do Claude ou do ChatGPT responde perfeitamente no navegador, mas basta abrir o **Claude Code**, o **OpenAI Codex CLI**, o **Cursor** ou rodar `git push` e `npm install` para surgirem erros `ETIMEDOUT`, falhas em streams SSE ou quedas em registries externos. O motivo é simples: ferramentas de linha de comando e extensões de IDE não compartilham a pilha de proxy do navegador. Neste guia técnico, mostramos como resolver isso com **Global TUN**, variáveis de shell bem isoladas e o servidor **MCP local** do YiVPN.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Por que agentes CLI e IDEs ignoram o Proxy do Sistema](https://yivpn.net/pt/guides/ai-coding-tools-proxy/#why-cli-ignores-system-proxy)
- [2. Abordagem principal: Global TUN L3 + Smart Split sem poluir o shell](https://yivpn.net/pt/guides/ai-coding-tools-proxy/#global-tun-smart-split-dev)
- [3. Proxy isolado por shell com HTTP_PROXY e NO_PROXY](https://yivpn.net/pt/guides/ai-coding-tools-proxy/#scoped-shell-proxy-no-proxy)
- [4. Controle autônomo via servidor MCP local (127.0.0.1:38419)](https://yivpn.net/pt/guides/ai-coding-tools-proxy/#local-mcp-yivpn-agent-cli)
- [5. Teste diário de 90 minutos grátis e plano YiPro](https://yivpn.net/pt/guides/ai-coding-tools-proxy/#free-tier-and-yipro-pt)

## Copyable Diagnostic & Config Snippets

```bash
# Adicione ao ~/.zshrc ou ~/.bashrc para ativar o proxy apenas quando necessário
proxy_on() {
  export HTTP_PROXY="http://127.0.0.1:10808"
  export HTTPS_PROXY="http://127.0.0.1:10808"
  export ALL_PROXY="socks5h://127.0.0.1:10809"
  export NO_PROXY="localhost,127.0.0.1,::1,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16,.local,.internal"
  echo "Proxy de terminal ativo em 127.0.0.1:10808 (LAN e Docker em rota direta)"
}

proxy_off() {
  unset HTTP_PROXY HTTPS_PROXY ALL_PROXY http_proxy https_proxy all_proxy
  echo "Proxy de terminal desativado"
}
```

```json
{
  "mcpServers": {
    "yivpn": {
      "command": "npx",
      "args": ["-y", "yivpn-agent-cli@2.2.1", "mcp"]
    }
  }
}
```

## Quick FAQ

**Q: Por que o Claude Code ou o git push dão timeout no terminal se o Cursor ou o navegador já funcionam?**

As configurações padrão de Proxy do Sistema só atendem aplicativos gráficos que consultam APIs WinINet ou Network Proxy do macOS. Binários em Node.js, Python, Go, Rust e OpenSSH abrem sockets diretamente na placa de rede, exigindo Global TUN de camada L3 ou variáveis HTTPS_PROXY explícitas.

**Q: Ativar o Global TUN vai interromper meus containers Docker, bancos locais ou serviços como Pix e MB WAY?**

Não. O perfil aberto singbox-smart-split no YiVPN v1.0.14 exclui automaticamente loopback (127.0.0.0/8, ::1), sub-redes privadas RFC1918 e Docker bridges, além de manter Pix, Gov.br, Nubank e MB WAY na rota direta da Claro, Vivo, Oi, MEO ou NOS.

**Q: Para que serve o servidor MCP local em 127.0.0.1:38419 do yivpn-agent-cli v2.2.1?**

Ele funciona como uma ponte segura e local (sem expor código-fonte) que permite ao Claude Code ou Cursor consultar latência do túnel, pré-visualizar alterações de regras Smart Split (preview_routing_rules) e reverter snapshots (rollback_routing_rules) sem sair do fluxo de trabalho.

**Q: Como funcionam os 90 minutos grátis por dia e qual o limite de dispositivos no YiPro?**

Todos os dias você tem 90 minutos ativos gratuitos sem cadastro nem cartão de crédito (o relógio pausa ao desconectar e reinicia às 13:00 BRT em Brasília / 16:00 WET em Lisboa / 16:00 UTC). O plano YiPro custa $2.99/mês ($6.99/trimestre ou $21.99/ano) e cobre até 3 dispositivos simultâneos.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Como configurar proxy e MCP local para Claude Code, Cursor e Codex no terminal (Windows, Mac e Linux)](https://yivpn.net/pt/guides/ai-coding-tools-proxy/)
- **Português Guides Hub**: [https://yivpn.net/pt/guides/](https://yivpn.net/pt/guides/) · [RSS Feed](https://yivpn.net/pt/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/pt/download/?ref=github-guides](https://yivpn.net/pt/download/?ref=github-guides)
- **Official Website (Português)**: [https://yivpn.net/pt/](https://yivpn.net/pt/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
