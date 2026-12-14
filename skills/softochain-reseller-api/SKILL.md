---
name: softochain-reseller-api
description: Automate SoftoChain white-label reselling using reseller-only MCP tools and the /spa/reseller/v1/* REST API. Covers reseller tier checks, wholesale catalog pricing, idempotent server and shared hosting provisioning, sub-account suspend/unsuspend/terminate, SC Panel SSO, audit logs, and scoped API key creation. Use when building reseller integrations or managing reseller infrastructure.
license: Apache-2.0
compatibility: Requires an active SoftoChain Reseller account using /spa/reseller/v1/* API keys or SoftoChain Remote MCP (https://softochain.com/spa/mcp) with OAuth 2.1 PKCE / PAT.
metadata:
  author: softochain
  version: "1.0.0"
  homepage: https://softochain.com/client/ai-access
---

# SoftoChain White-Label Reseller API & MCP

Operate white-label compute and shared hosting reselling for active SoftoChain Reseller accounts via both Remote MCP (`https://softochain.com/spa/mcp`) and the Reseller REST API (`https://softochain.com/spa/reseller/v1`).

## 1. Eligibility & Reseller MCP Tools

Check reseller status via `account_summary` (`account:read`): `reseller.enrolled` must be `true` (returns `tier`, `discount_bps`, and `provision_mode`).

- **Wholesale Catalog & Ordering:**
  - `catalog_list_products` automatically displays reseller wholesale pricing when authenticated as an active reseller.
  - `order_quote` -> user confirmation -> `order_confirm` (pass `reseller_ref` to tag the downstream server or hosting sub-account). Subject to connector per-order (`5,000 BDT`) and 24h (`10,000 BDT`) default spend caps.
- **Shared Hosting Sub-Account Management (`reseller_only`):**
  - `hosting_list` and `hosting_details` (`uuid`: `hst_...`) inspect sub-accounts and return `panel_url` and `scpanel_mcp_endpoint`.
  - `hosting_scpanel_sso` (`uuid`, optional `return` path such as `/apps`, `/files`, `/databases`, `/email`, `/backups`, `/websites`, `/ai-access`) issues a 5-minute single-use SSO URL.
  - `hosting_reseller_suspend` (`uuid`, scope `hosting:manage`) — reversible suspension.
  - `hosting_reseller_unsuspend` (`uuid`, scope `hosting:manage`) — restore suspended sub-account.
  - `hosting_reseller_terminate` (`uuid`, `confirm_domain`, scope `hosting:destructive`) — irreversible deletion; always warn the user and require exact `confirm_domain` confirmation.
- **Audit & Key Management (`reseller_only`):**
  - `reseller_activity_log` (`limit` `1`–`100`, scope `account:read`) — view recent `reseller_api`, `client`, and `mcp` audit events.
  - `reseller_key_create` (`label`, optional `allowed_ips`, scope `reseller:keys`) — creates a reseller API key record without exposing raw secrets in chat (disabled unless `reseller:keys` is explicitly granted via OAuth). Direct users to `https://softochain.com/client/reseller` to retrieve secrets or revoke keys.

## 2. Reseller REST API (`https://softochain.com/spa/reseller/v1`)

Read `softochain://docs/api` for the live quick reference. All REST requests authenticate with `X-API-Key` and `X-API-Secret` headers (optional IP allowlist, per-key scopes, and per-minute rate limit headers `X-RateLimit-Limit` / `X-RateLimit-Remaining`).

### Account & Wholesale Catalog (`catalog:read`)
- `GET /spa/reseller/v1/account` — Wallet balance in BDT, tier, `discount_bps`, `provision_mode`.
- `GET /spa/reseller/v1/catalog/products?category=` — Wholesale catalog (`vps`, `dedicated`, `bdix`, `shared_hosting`).
- `GET /spa/reseller/v1/catalog/images?region=` — Available OS images (`ubuntu-24.04`, `ubuntu-22.04`, `debian-12`, `almalinux-9`, `rocky-9`).

### Compute Servers (`servers:read`, `servers:write`)
- `GET /spa/reseller/v1/servers` — List owned reseller compute servers.
- `POST /spa/reseller/v1/servers` — Provision a compute server (`product_slug`, optional `hostname`, `region`, `os_image`, `ssh_key`, `reseller_ref`). Always send `Idempotency-Key` to prevent duplicate charges on retries.
- `GET /spa/reseller/v1/servers/:uuid` — Server details (credentials masked).
- `POST /spa/reseller/v1/servers/:uuid/power` — `{"action": "start" | "stop" | "reboot" | "reset"}`.
- `POST /spa/reseller/v1/servers/:uuid/reinstall` — `{"os_image": "...", "ssh_key": "..."}`.
- `PUT /spa/reseller/v1/servers/:uuid/rdns` — `{"ip": "...", "ptr": "..."}`.
- `GET /spa/reseller/v1/servers/:uuid/console` — Console session info.
- `DELETE /spa/reseller/v1/servers/:uuid` — Terminate server.

### Shared Hosting Sub-Accounts (`hosting:read`, `hosting:write`)
- `GET /spa/reseller/v1/hosting` — List reseller shared hosting sub-accounts.
- `POST /spa/reseller/v1/hosting` — Provision sub-account (`product_slug`, `domain`, optional `reseller_ref`). Always send `Idempotency-Key`.
- `GET /spa/reseller/v1/hosting/:uuid` — Sub-account details, usage, and panel URL.
- `POST /spa/reseller/v1/hosting/:uuid/sso` — Generate 5-minute single-use SC Panel SSO link (optional `return` path).
- `POST /spa/reseller/v1/hosting/:uuid/suspend` — Suspend sub-account.
- `POST /spa/reseller/v1/hosting/:uuid/unsuspend` — Unsuspend sub-account.
- `POST /spa/reseller/v1/hosting/:uuid/password` — Rotate hosting password server-side without returning raw secret.
- `DELETE /spa/reseller/v1/hosting/:uuid` — Permanently terminate sub-account.

## 3. Security Rules

- Never log, echo, or commit `X-API-Secret`, Personal Access Tokens, or OAuth tokens in code, prompts, or chat responses.
- Always pass a unique `Idempotency-Key` header on `POST /spa/reseller/v1/servers` and `POST /spa/reseller/v1/hosting`; reusing a key with a different payload returns `409 Conflict`.
- Confirm destructive actions explicitly with the user before terminating servers or hosting sub-accounts.
