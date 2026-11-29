# Cómo configurar proxy y MCP local para Claude Code, Cursor y Codex en terminal e IDE

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/es/guides/ai-coding-tools-proxy/)**.

- **Language**: `es` (Español) · **Cluster**: `dev` · **Updated**: `2026-11-29`
- **Tested Environment**: Windows 11 / macOS 15 / Linux · YiVPN v1.0.14 (sing-box 1.14.3) / yivpn-agent-cli v2.2.1
- **Keywords**: Claude Code proxy terminal, Cursor Codex proxy NO_PROXY, MCP local yivpn-agent-cli, Global TUN Smart Split, VPN sin cortar Bizum Cl@ve Nequi, sing-box 1.14.3 Docker LAN

## Key Takeaways (TL;DR)

- Los agentes de terminal como Claude Code, OpenAI Codex CLI, git, npm y Docker ignoran el Proxy del Sistema de Windows y macOS, provocando ETIMEDOUT aunque el navegador cargue sin problemas.
- El modo Global TUN de capa L3 en YiVPN v1.0.14 (núcleo sing-box 1.14.3 100% offline) captura todos los subprocesos mediante Hysteria2 o VLESS+REALITY, mientras singbox-smart-split deja Bizum, Cl@ve, Mercado Pago, Nequi y Docker/LAN en ruta directa.
- En equipos corporativos sin permisos para interfaces TUN, funciones de shell acotadas con HTTP_PROXY y NO_PROXY evitan desviar tráfico de contenedores o redes internas por el túnel.
- El servidor MCP local en 127.0.0.1:38419 de yivpn-agent-cli v2.2.1 permite que tu agente revise la salud de la red, previsualice cambios de reglas y revierta snapshots al instante.

## Overview

Para desarrolladores en España y Latinoamérica que trabajan sobre redes de **Movistar**, **Digi**, **Telmex**, **Izzi** o **Claro**, hay un fallo clásico al usar herramientas de IA: el chat web responde en el navegador, pero en cuanto ejecutas **Claude Code**, **OpenAI Codex CLI**, **Cursor** o `git push` desde la terminal aparecen errores `ETIMEDOUT`, cortes en el streaming SSE o bloqueos en paquetes externos. Esto sucede porque los subprocesos CLI no heredan el proxy gráfico del sistema. A continuación veremos cómo resolverlo con **Global TUN**, funciones de shell con `NO_PROXY` y el servidor **MCP local**.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Por qué los agentes CLI e IDE ignoran el Proxy del Sistema](https://yivpn.net/es/guides/ai-coding-tools-proxy/#why-cli-agents-ignore-proxy)
- [2. Método recomendado: Global TUN L3 + Smart Split sin romper banca ni Docker](https://yivpn.net/es/guides/ai-coding-tools-proxy/#global-tun-smart-split-es)
- [3. Funciones de shell acotadas con HTTP_PROXY y NO_PROXY](https://yivpn.net/es/guides/ai-coding-tools-proxy/#scoped-shell-proxy-es)
- [4. Control autónomo con MCP local en 127.0.0.1:38419 (yivpn-agent-cli v2.2.1)](https://yivpn.net/es/guides/ai-coding-tools-proxy/#local-mcp-yivpn-agent-cli-es)
- [5. Prueba gratuita de 90 minutos al día y plan YiPro](https://yivpn.net/es/guides/ai-coding-tools-proxy/#free-tier-and-yipro-es)

## Copyable Diagnostic & Config Snippets

```bash
# Añade estas funciones a ~/.zshrc o ~/.bashrc para activar el proxy bajo demanda
proxy_on() {
  export HTTP_PROXY="http://127.0.0.1:10808"
  export HTTPS_PROXY="http://127.0.0.1:10808"
  export ALL_PROXY="socks5h://127.0.0.1:10809"
  export NO_PROXY="localhost,127.0.0.1,::1,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16,.local,.internal"
  echo "Proxy CLI activo en 127.0.0.1:10808 (LAN y Docker directos)"
}

proxy_off() {
  unset HTTP_PROXY HTTPS_PROXY ALL_PROXY http_proxy https_proxy all_proxy
  echo "Proxy CLI desactivado"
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

**Q: ¿Por qué Claude Code o git push dan timeout en terminal si el navegador ya abre Anthropic o GitHub?**

El Proxy del Sistema operativo solo lo leen aplicaciones gráficas que consultan WinINet o las APIs de red de macOS. Los binarios de Node.js, Python, Go, Rust y OpenSSH abren sockets directos contra la interfaz de red, por lo que necesitan Global TUN de capa L3 o variables HTTPS_PROXY explícitas.

**Q: ¿Global TUN bloqueará mis contenedores Docker, servidores locales o apps como Bizum, Cl@ve, Mercado Pago y Nequi?**

No. Las reglas abiertas singbox-smart-split de YiVPN v1.0.14 excluyen automáticamente loopback (127.0.0.0/8, ::1), subredes RFC1918 y puentes de Docker, además de mantener Bizum, Cl@ve, Mercado Pago y Nequi sobre tu IP nativa de Movistar, Digi, Telmex, Izzi o Claro.

**Q: ¿Qué funciones expone el servidor MCP local en 127.0.0.1:38419 mediante yivpn-agent-cli v2.2.1?**

Está pensado exclusivamente para el plano de red y nunca accede a tu código fuente. Permite consultar estado y latencia del túnel, ejecutar preview_routing_rules antes de cambiar rutas y usar rollback_routing_rules para deshacer cualquier ajuste.

**Q: ¿A qué hora se reinician los 90 minutos gratis diarios y cuántos dispositivos admite YiPro?**

Recibes 90 minutos activos gratis cada día sin registro ni tarjeta; el contador se pausa al desconectar y se reinicia a las 17:00 CET (España), 11:00 EST (Colombia/Perú/US East) y 10:00 CST (México), equivalente a las 16:00 UTC. YiPro cuesta $2.99/mes ($6.99/trimestre o $21.99/año) para hasta 3 dispositivos simultáneos.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Cómo configurar proxy y MCP local para Claude Code, Cursor y Codex en terminal e IDE](https://yivpn.net/es/guides/ai-coding-tools-proxy/)
- **Español Guides Hub**: [https://yivpn.net/es/guides/](https://yivpn.net/es/guides/) · [RSS Feed](https://yivpn.net/es/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/es/download/?ref=github-guides](https://yivpn.net/es/download/?ref=github-guides)
- **Official Website (Español)**: [https://yivpn.net/es/](https://yivpn.net/es/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
