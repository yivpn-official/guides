# What Is an MCP VPN? Let Claude Code and AI Agents Manage Their Own Network

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/en/guides/mcp-vpn-ai-agents/)**.

- **Language**: `en` (English) · **Cluster**: `ai` · **Updated**: `2026-11-29`
- **Tested Environment**: Windows 11 / macOS 15 / Linux · YiVPN v1.0.14 (sing-box 1.14.3) · yivpn-agent-cli v2.2.1
- **Keywords**: MCP VPN, Claude Code MCP server VPN, yivpn-agent-cli, Cursor AI agent networking, sing-box local MCP endpoint, autonomous split-tunnel rollback

## Key Takeaways (TL;DR)

- An MCP VPN exposes network diagnostics, node switching, and split-tunnel control as typed Model Context Protocol tools so Claude Code, Cursor, and Codex can fix blocked endpoints without leaving the workflow.
- Mode A (yivpn-agent-cli v2.2.1) runs zero-app in cloud sandboxes, Docker, or personal terminals via Ed25519 keys (~/.yivpn-agent/key.json), binding 127.0.0.1:10808 with SSH-safe guardrails and a $0 90-minute / 1 GiB auto-trial.
- Mode B (YiVPN Desktop v1.0.14) exposes a local workstation MCP bridge on 127.0.0.1:38419 guarded by YIVPN_MCP_TOKEN, adding preview_routing_rules, optimistic policyVersion locking in apply_routing_rules, and rollback_routing_rules.
- YiVPN Desktop includes 90 active free minutes daily (no signup, resets 11:00 EST / 16:00 UTC) and YiPro plans starting at $2.99/mo across 3 concurrent devices.

## Overview

Autonomous coding tools like **Claude Code**, **Cursor**, and **OpenAI Codex** frequently fail for reasons unrelated to code: geo-fenced package registries, IP-throttled LLM APIs, or corporate firewalls blocking outbound HTTPS streams. **An MCP VPN** solves this by turning VPN state, diagnostics, and split-tunnel routing into typed **Model Context Protocol (MCP)** tools that an AI agent can inspect and adjust safely—without human context-switching or risky root network edits.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Defining an MCP VPN and Its Two Operational Modes](https://yivpn.net/en/guides/mcp-vpn-ai-agents/#what-is-an-mcp-vpn)
- [2. Mode A: Zero-App Cloud, Sandbox & Terminal CLI (yivpn-agent-cli v2.2.1)](https://yivpn.net/en/guides/mcp-vpn-ai-agents/#mode-a-zero-app-cli)
- [3. Mode B: Desktop Workstation Bridge (127.0.0.1:38419) & Safe Rule Rollbacks](https://yivpn.net/en/guides/mcp-vpn-ai-agents/#mode-b-desktop-bridge)
- [4. Guardrails, Free Daily Quota & Multi-Device Plans](https://yivpn.net/en/guides/mcp-vpn-ai-agents/#guardrails-and-pricing)

## Copyable Diagnostic & Config Snippets

```bash
# Option 1: Direct zero-app ESM bootstrap with automatic $0 trial (90 min / 1 GiB)
curl -fsSL https://yivpn.net/vpn-api/yivpn-agent.mjs -o yivpn-agent.mjs
node yivpn-agent.mjs connect --auto-trial --port 10808

# Option 2: Register as an MCP stdio server in Claude Code or Cursor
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

**Q: What is the difference between a normal VPN CLI and an MCP VPN?**

A traditional VPN CLI expects a human to guess why curl or an SDK call timed out, then manually toggle nodes or rewrite routing configs. An MCP VPN gives AI coding agents structured tools—such as diagnose_connection, list_servers, connect_vpn, and preview_routing_rules—with built-in guardrails and automatic rollback so agents resolve connectivity blocks safely.

**Q: Will running yivpn-agent-cli inside a remote SSH session or Docker container lock me out?**

No. Mode A binds strictly to 127.0.0.1:10808 rather than hijacking default Linux or container interfaces, includes a conflict-safe OS proxy guard with autoRestoreWatchdog, and keeps existing SSH and loopback traffic untouched.

**Q: How does YiVPN Desktop protect my workstation when an agent edits split-tunnel rules?**

YiVPN Desktop v1.0.14 requires a bearer YIVPN_MCP_TOKEN on 127.0.0.1:38419 and enforces an optimistic policyVersion lock on apply_routing_rules. If a proposed rule breaks health probes or triggers a conflict, the engine automatically reverts to the last healthy snapshot or lets the agent invoke rollback_routing_rules.

**Q: Can an autonomous agent start using the tunnel with zero account setup or credit card?**

Yes. In Mode A, running connect --auto-trial (or calling claim_free_trial via MCP) generates a local Ed25519 keypair at ~/.yivpn-agent/key.json and activates a $0 90-minute / 1 GiB trial immediately. On YiVPN Desktop, every user also gets 90 active free minutes daily (resetting at 11:00 EST / 16:00 UTC), or YiPro at $2.99/mo for 3 concurrent devices.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [What Is an MCP VPN? Let Claude Code and AI Agents Manage Their Own Network](https://yivpn.net/en/guides/mcp-vpn-ai-agents/)
- **English Guides Hub**: [https://yivpn.net/en/guides/](https://yivpn.net/en/guides/) · [RSS Feed](https://yivpn.net/en/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/en/download/?ref=github-guides](https://yivpn.net/en/download/?ref=github-guides)
- **Official Website (English)**: [https://yivpn.net/en/](https://yivpn.net/en/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
