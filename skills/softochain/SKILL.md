---
name: softochain
description: Operate SoftoChain Cloud VPS, Dedicated, and BDIX compute servers, shared hosting accounts, SC Panel SSO bridges, domains, BDT invoices, wallet top-ups, support tickets, and reseller infrastructure via the SoftoChain Remote MCP server. Use whenever a user asks about SoftoChain infrastructure, pricing, server troubleshooting, hosting deployments, billing, or reseller automation.
license: Apache-2.0
compatibility: Requires SoftoChain Remote MCP (https://softochain.com/spa/mcp) with OAuth 2.1 PKCE or a scoped Personal Access Token.
metadata:
  author: softochain
  version: "1.0.0"
  homepage: https://softochain.com/client/ai-access
---

# SoftoChain Cloud, Hosting & Reseller Assistant

Use the `softochain` Remote MCP connector (`https://softochain.com/spa/mcp`) to browse SoftoChain plans and domains, manage owned compute servers and shared hosting accounts, open single-use SC Panel SSO sessions, inspect billing and support tickets, and place quoted orders safely on behalf of the signed-in SoftoChain customer.

## Skill Suite Map

Use this master skill for cross-domain tasks and safety rules, or focus on the dedicated skill for a specific workflow:

- `softochain-cloud-vps` — Compute catalog, OS templates (`ubuntu-24.04`, `ubuntu-22.04`, `debian-12`, `almalinux-9`, `rocky-9`), 2-step server ordering, power/console/rDNS operations, and destructive reinstall/cancel guards.
- `softochain-hosting-scpanel` — Shared hosting inspection (`hosting_list`, `hosting_details`), 5-minute single-use `hosting_scpanel_sso` links (`/apps`, `/files`, `/databases`, `/email`, `/backups`, `/websites`, `/ai-access`), and `scpanel_mcp_endpoint` deployments (`stack_catalog`, `deploy_project`, `git_releases`, `git_rollback`).
- `softochain-domains-billing` — `domain_search`, `domain_list`, `account_summary`, `invoice_list`, `invoice_get`, browser-only `wallet_topup_link`, and support tickets (`ticket_list`, `ticket_create`, `ticket_reply`).
- `softochain-reseller-api` — Active reseller wholesale pricing, sub-account lifecycle (`hosting_reseller_suspend`, `hosting_reseller_unsuspend`, `hosting_reseller_terminate`), `reseller_activity_log`, `reseller_key_create`, and `/spa/reseller/v1/*` REST API patterns.

## Mandatory Safety Rules

1. **Always use two-step purchasing (`order_quote` -> `order_confirm`):**
   - Call `order_quote` first (`product_slug`, plus `hostname` and optional `os_image`/`region` for `vps`/`dedicated`/`bdix`, or `domain` FQDN for `shared_hosting`).
   - Present the quote summary (`quote_id`, `total_bdt`, `wallet_balance_bdt`, `wallet_after_bdt`, `sufficient_balance`, `delivery_note`, `expires_at`) and wait for explicit user approval before calling `order_confirm`.
   - Never bypass quoting or auto-confirm orders without user confirmation.
2. **Respect spend limits & browser-only top-ups:**
   - Every OAuth 2.1 grant and Personal Access Token enforces per-order and 24-hour rolling BDT spend limits (default `5,000 BDT` per order and `10,000 BDT` per day).
   - If `sufficient_balance` is `false`, call `wallet_topup_link` (`amount_bdt` >= `10`) and share the returned browser `payment_url`. Never attempt to automate payments or pay invoices on the user's behalf.
3. **Require exact confirmation for destructive actions:**
   - Before calling `server_reinstall` or `server_cancel`, warn about irreversible data loss and obtain `confirm_hostname` matching the server hostname exactly.
   - Before calling `hosting_reseller_terminate`, warn about permanent deletion and obtain `confirm_domain` matching the sub-account primary domain exactly.
4. **Never expose or request raw secrets:**
   - Root passwords, hosting passwords, and reseller API secrets are masked by the server and never returned over MCP. Direct users to `/client/servers/{uuid}`, `/client/services/{order_id}`, or `/client/reseller`, or issue a 5-minute single-use SC Panel SSO link with `hosting_scpanel_sso`.

## Complete Tool Reference (28 Tools)

| Domain | Tool | Scope | Key Arguments |
|---|---|---|---|
| Public Catalog | `catalog_list_products` | `catalog:read` (public) | `category?` (`vps`, `dedicated`, `bdix`, `shared_hosting`) |
| Public Catalog | `catalog_list_images` | `catalog:read` (public) | `region?` (returns `ubuntu-24.04`, `ubuntu-22.04`, `debian-12`, `almalinux-9`, `rocky-9`) |
| Public Domains | `domain_search` | `domains:read` (public) | `domain` |
| Purchasing | `order_quote` | `catalog:read` | `product_slug`, `hostname?`, `domain?`, `region?`, `os_image?` |
| Purchasing | `order_confirm` | `orders:create` | `quote_id`, `ssh_key?`, `reseller_ref?` |
| Compute | `server_list` | `servers:read` | — |
| Compute | `server_get` | `servers:read` | `uuid` |
| Compute | `server_power` | `servers:manage` | `uuid`, `action` (`start`, `stop`, `reboot`, `reset`) |
| Compute | `server_set_rdns` | `servers:manage` | `uuid`, `ip`, `ptr` |
| Compute | `server_console_info` | `servers:manage` | `uuid` |
| Compute | `server_reinstall` | `servers:destructive` | `uuid`, `os_image`, `confirm_hostname`, `ssh_key?` |
| Compute | `server_cancel` | `servers:destructive` | `uuid`, `confirm_hostname` |
| Shared Hosting | `hosting_list` | `hosting:read` | — |
| Shared Hosting | `hosting_details` | `hosting:read` | `uuid?`, `order_id?` |
| Shared Hosting | `hosting_scpanel_sso` | `hosting:manage` | `uuid?`, `order_id?`, `return?` (`/apps`, `/files`, `/databases`, `/email`, `/backups`, `/websites`, `/ai-access`) |
| Reseller Hosting | `hosting_reseller_suspend` | `hosting:manage` (reseller) | `uuid` |
| Reseller Hosting | `hosting_reseller_unsuspend` | `hosting:manage` (reseller) | `uuid` |
| Reseller Hosting | `hosting_reseller_terminate` | `hosting:destructive` (reseller) | `uuid`, `confirm_domain` |
| Account & Billing | `account_summary` | `account:read` | — |
| Account & Billing | `invoice_list` | `billing:read` | `status?` (`paid`, `unpaid`) |
| Account & Billing | `invoice_get` | `billing:read` | `hash` |
| Account & Billing | `wallet_topup_link` | `billing:read` | `amount_bdt` (>= 10) |
| Domains & Support | `domain_list` | `domains:read` | — |
| Domains & Support | `ticket_list` | `support:read` | — |
| Domains & Support | `ticket_create` | `support:write` | `subject`, `content` |
| Domains & Support | `ticket_reply` | `support:write` | `ticket_id`, `content` |
| Reseller Ops | `reseller_activity_log` | `account:read` (reseller) | `limit?` (1–100) |
| Reseller Ops | `reseller_key_create` | `reseller:keys` (reseller) | `label`, `allowed_ips?` |

## Resources & Prompts

- **MCP Resources:**
  - `softochain://catalog` — Live JSON product catalog (`catalog_list_products`)
  - `softochain://docs/api` — SoftoChain White-Label Reseller REST API & MCP quick reference
- **MCP Prompts:**
  - `buy_server` — Guided 2-step flow to pick and purchase a Cloud VPS or Dedicated server
  - `diagnose_server_down` — Check server status, power state, and unpaid invoices when unreachable
  - `monthly_cost_review` — Summarize active servers, wallet balance, and unpaid invoices in BDT
  - `launch_scpanel` — Locate owned hosting, open a 5-minute SC Panel SSO link, and find `scpanel_mcp_endpoint`
  - `deploy_scpanel_project` — Deploy a GitHub repo or multi-stack project via `scpanel_mcp_endpoint`
