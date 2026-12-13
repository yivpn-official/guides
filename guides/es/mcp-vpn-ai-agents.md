# ¿Qué es una MCP VPN? Permite que tus agentes de IA gestionen su propia red de forma segura

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/es/guides/mcp-vpn-ai-agents/)**.

- **Language**: `es` (Español) · **Cluster**: `ai` · **Updated**: `2026-12-13`
- **Tested Environment**: Windows 11 / macOS 15 / Linux · YiVPN v1.0.14 (sing-box 1.14.3) · yivpn-agent-cli v2.2.1
- **Keywords**: MCP VPN, yivpn-agent-cli, Claude Code MCP, Cursor agente IA red, YiVPN Desktop 127.0.0.1:38419, Smart Split Bizum Mercado Pago

## Key Takeaways (TL;DR)

- Una MCP VPN expone diagnósticos de red, cambio de nodos y división de tráfico como herramientas tipadas del Model Context Protocol para que Claude Code, Cursor y Codex resuelvan bloqueos sin intervención manual.
- El Modo A (yivpn-agent-cli v2.2.1) opera en entornos headless, Docker o SSH sobre 127.0.0.1:10808 con clave ed25519-v1, prueba gratuita de $0 (90 min / 1 GiB) y autoRestoreWatchdog.
- El Modo B (YiVPN Desktop v1.0.14) abre el puente MCP local en 127.0.0.1:38419 con YIVPN_MCP_TOKEN, preview_routing_rules, apply_routing_rules y rollback_routing_rules para no afectar Bizum, Cl@ve, BBVA, Mercado Pago ni Nequi.
- YiVPN Desktop incluye 90 minutos activos gratis al día sin registro (reinicio a las 17:00 CET Madrid / 11:00 EST Bogotá / 10:00 CST CDMX / 16:00 UTC) y YiPro por $2.99/mes en 3 dispositivos simultáneos.

## Overview

Cuando desarrollas con **Claude Code**, **Cursor** o **Codex** desde redes de **Movistar**, **Digi**, **Telmex**, **Claro** o **AT&T**, muchos fallos en flujos autónomos no tienen nada que ver con tu código: registros npm bloqueados por región, APIs con límite por IP o cortafuegos corporativos. **Una MCP VPN** permite que el propio agente diagnostique el bloqueo y ajuste su salida de red mediante **Model Context Protocol (MCP)** de forma verificable y reversible.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Arquitectura de una MCP VPN: Modo A (headless) y Modo B (escritorio)](https://yivpn.net/es/guides/mcp-vpn-ai-agents/#what-is-mcp-vpn)
- [2. Modo A: yivpn-agent-cli v2.2.1 para SSH, Docker y sandboxes](https://yivpn.net/es/guides/mcp-vpn-ai-agents/#mode-a-headless-cli)
- [3. Modo B: Puente local 127.0.0.1:38419 y protección de Bizum, Cl@ve, BBVA, Mercado Pago y Nequi](https://yivpn.net/es/guides/mcp-vpn-ai-agents/#mode-b-desktop-bridge)
- [4. Guardrails, cuota gratuita diaria y planes para 3 dispositivos](https://yivpn.net/es/guides/mcp-vpn-ai-agents/#guardrails-and-pricing)

## Copyable Diagnostic & Config Snippets

```bash
# Arranque directo sin app con prueba automática de $0 (90 min / 1 GiB)
curl -fsSL https://yivpn.net/vpn-api/yivpn-agent.mjs -o yivpn-agent.mjs
node yivpn-agent.mjs connect --auto-trial --port 10808

# Registro como servidor MCP stdio para Claude Code o Cursor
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

**Q: ¿En qué se diferencia una CLI VPN tradicional de una MCP VPN?**

Una CLI tradicional obliga al desarrollador a diagnosticar manualmente por qué falla un endpoint o un registro de paquetes. Una MCP VPN entrega al agente de IA herramientas JSON-RPC como diagnose_connection, list_servers, connect_vpn y preview_routing_rules con límites de seguridad y reversión automática.

**Q: ¿Ejecutar yivpn-agent-cli dentro de una sesión SSH o contenedor Docker puede cortar mi conexión?**

No. El Modo A enlaza exclusivamente un proxy local en 127.0.0.1:10808 en lugar de secuestrar la interfaz TUN predeterminada del servidor, mantiene intacto el tráfico SSH y usa autoRestoreWatchdog para restaurar la configuración previa ante cualquier cierre inesperado.

**Q: ¿Cómo evita YiVPN Desktop que un agente rompa Bizum, Cl@ve, BBVA, Mercado Pago o Nequi?**

YiVPN Desktop v1.0.14 protege el puente 127.0.0.1:38419 con YIVPN_MCP_TOKEN y exige ejecutar preview_routing_rules antes de apply_routing_rules con bloqueo optimista policyVersion. Si la verificación posterior falla o llamas a rollback_routing_rules, el cliente vuelve al instante a la instantánea sana anterior.

**Q: ¿Puede un agente arrancar sin tarjeta ni correo y cómo funciona la cuota diaria?**

Sí. En el Modo A, connect --auto-trial genera un par de claves ed25519-v1 en ~/.yivpn-agent/key.json y activa una prueba de $0 (90 min / 1 GiB). En YiVPN Desktop dispones de 90 minutos activos diarios gratis (reinicio 17:00 CET / 11:00 EST / 10:00 CST / 16:00 UTC) o YiPro por $2.99/mes para 3 dispositivos.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [¿Qué es una MCP VPN? Permite que tus agentes de IA gestionen su propia red de forma segura](https://yivpn.net/es/guides/mcp-vpn-ai-agents/)
- **Español Guides Hub**: [https://yivpn.net/es/guides/](https://yivpn.net/es/guides/) · [RSS Feed](https://yivpn.net/es/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/es/download/?ref=github-guides](https://yivpn.net/es/download/?ref=github-guides)
- **Official Website (Español)**: [https://yivpn.net/es/](https://yivpn.net/es/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
