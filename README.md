# SoftoChain Remote MCP & Agent Skills

[![Install in VS Code](https://img.shields.io/badge/VS_Code-Install_SoftoChain_MCP-0098FF?style=flat-square&logo=visualstudiocode&logoColor=white)](vscode:mcp/install?%7B%22name%22%3A%22softochain%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fsoftochain.com%2Fspa%2Fmcp%22%7D)

Official public `Apache-2.0` **Remote MCP Server plugin** (`https://softochain.com/spa/mcp`) and **5 Agent Skills** (`skills.sh` / `agentskills.io` open standard) for SoftoChain Cloud VPS, shared hosting, SC Panel SSO, domains, billing, and reseller operations.

---

## Install Agent Skills (`skills.sh` Open Standard)

Install all 5 SoftoChain Agent Skills across Claude Code, Cursor, Antigravity, Codex, Windsurf, Copilot, and Cline:

```bash
# Inspect included skills
npx skills add softochain/softochain-mcp --list

# Install all 5 skills
npx skills add softochain/softochain-mcp
```

### Included Agent Skills (5)

| Skill | Path | Coverage |
| --- | --- | --- |
| `softochain` | `skills/softochain/SKILL.md` | Operate SoftoChain Cloud VPS, Dedicated, and BDIX compute servers, shared hosting accounts, SC Panel SSO bridges, domains, BDT invoices, wallet top-ups, support tickets, and reseller infrastructure via the SoftoChain Remote MCP server. Use whenever a user asks about SoftoChain infrastructure, pricing, server troubleshooting, hosting deployments, billing, or reseller automation. |
| `softochain-cloud-vps` | `skills/softochain-cloud-vps/SKILL.md` | Browse SoftoChain Cloud VPS, Dedicated, and BDIX compute plans, check OS templates, quote and provision new servers safely in BDT, inspect server health, control power, configure reverse DNS, or run guarded OS reinstalls and cancellations. Use when the user asks to buy, inspect, reboot, troubleshoot, configure rDNS on, reinstall, or cancel a SoftoChain compute server. |
| `softochain-hosting-scpanel` | `skills/softochain-hosting-scpanel/SKILL.md` | Order and inspect SoftoChain shared hosting accounts, generate 5-minute single-use SC Panel SSO login links with deep-link return paths, and connect to per-account scpanel_mcp_endpoint servers for multi-stack or GitHub deployments. Use when the user asks to manage shared hosting, open SC Panel, get an AI Access token, or deploy an app or repository onto SoftoChain hosting. |
| `softochain-domains-billing` | `skills/softochain-domains-billing/SKILL.md` | Search domain availability and BDT pricing, list owned domains, review SoftoChain wallet balance and monthly spend, inspect paid or unpaid invoices, generate browser-only wallet top-up links, and create or reply to support tickets. Use when the user asks about domain availability, renewals, invoices, wallet balance, top-up links, or SoftoChain support tickets. |
| `softochain-reseller-api` | `skills/softochain-reseller-api/SKILL.md` | Automate SoftoChain white-label reselling using reseller-only MCP tools and the /spa/reseller/v1/* REST API. Covers reseller tier checks, wholesale catalog pricing, idempotent server and shared hosting provisioning, sub-account suspend/unsuspend/terminate, SC Panel SSO, audit logs, and scoped API key creation. Use when building reseller integrations or managing reseller infrastructure. |

---

## Endpoints & Discovery

| Purpose | URL |
| --- | --- |
| **Primary Remote MCP (28 Tools)** | `https://softochain.com/spa/mcp` |
| **Directory MCP Profile (25 Tools, OpenAI §5.1)** | `https://softochain.com/spa/mcp-directory` |
| **Agent Skills Discovery Index (RFC 8615 / agentskills.io)** | `https://softochain.com/.well-known/agent-skills/index.json` |
| **RFC 9728 Protected Resource Metadata** | `https://softochain.com/.well-known/oauth-protected-resource` |
| **RFC 8414 Authorization Server Metadata** | `https://softochain.com/.well-known/oauth-authorization-server` |
| **OIDC Discovery Alias** | `https://softochain.com/.well-known/openid-configuration` |
| **AI Access Portal & Spend Limits** | https://softochain.com/client/ai-access |

---

## Quick Connect by Platform (Remote MCP)

### Google Antigravity
```bash
agy plugin install https://github.com/softochain/softochain-mcp
```
*(Installs both the SoftoChain Remote MCP connector and all 5 bundled Agent Skills.)*

### Claude (Web, Desktop, Mobile, Cowork, Claude Code)
Add `https://softochain.com/spa/mcp` under **Settings -> Connectors -> Add custom connector**, or install this repository as a paired Claude plugin (`.claude-plugin/plugin.json` + `.mcp.json` + 5 `skills/*/SKILL.md`).

### Cursor
Copy this repository into `~/.cursor/plugins/local/softochain`, add `mcp.json` (`"type": "http"`, `"url": "https://softochain.com/spa/mcp"`), or install skills via `npx skills add softochain/softochain-mcp`.

### VS Code / GitHub Copilot
Click the **Install in VS Code** badge above, or add to `.vscode/mcp.json`:
```json
{
  "servers": {
    "softochain": {
      "type": "http",
      "url": "https://softochain.com/spa/mcp"
    }
  }
}
```

### Cline
```bash
cline mcp install softochain --transport http https://softochain.com/spa/mcp
```

### AWS Kiro
This repo bundles `POWER.md` + `mcp.json` for Kiro Powers (`https://softochain.com/spa/mcp`).

### Windsurf & JetBrains AI Assistant
Configure Remote Streamable HTTP URL `https://softochain.com/spa/mcp` in Windsurf `mcp_config.json` (`"serverUrl": "https://softochain.com/spa/mcp"`) or JetBrains **Tools -> AI Assistant -> Model Context Protocol (MCP)**.

---

## Security & Financial Safeguards

- **OAuth 2.1 + PKCE (`S256`) + RFC 7591 DCR + RFC 9207 `iss`:** Consent screen shows granular scopes and configurable **per-order** (default `5,000 BDT`) and **24-hour rolling** (default `10,000 BDT`) spend limits. You can also manage scoped Personal Access Tokens at [https://softochain.com/client/ai-access](https://softochain.com/client/ai-access).
- **Two-Step Ordering (`order_quote` -> `order_confirm`):** Quotes exact BDT cost and wallet impact first without charging, and waits for explicit user confirmation.
- **Destructive Guards:** `server_reinstall`, `server_cancel`, and `hosting_reseller_terminate` require explicit high-risk scopes and exact `confirm_hostname` or `confirm_domain` match.
- **Zero Secret Leakage:** Root passwords, hosting passwords, and reseller API secrets are masked by the server; SC Panel logins use 5-minute single-use SSO links (`hosting_scpanel_sso`).

---

## Support & Legal

- **AI Access Dashboard:** https://softochain.com/client/ai-access
- **Support:** https://softochain.com/contact (support@softochain.com)
- **Privacy Policy:** https://softochain.com/legal/privacy
- **Terms of Service:** https://softochain.com/legal/terms
- **License:** [Apache-2.0](LICENSE)
