---
name: softochain-hosting-scpanel
description: Order and inspect SoftoChain shared hosting accounts, generate 5-minute single-use SC Panel SSO login links with deep-link return paths, and connect to per-account scpanel_mcp_endpoint servers for multi-stack or GitHub deployments. Use when the user asks to manage shared hosting, open SC Panel, get an AI Access token, or deploy an app or repository onto SoftoChain hosting.
license: Apache-2.0
compatibility: Requires SoftoChain Remote MCP (https://softochain.com/spa/mcp) with OAuth 2.1 PKCE or a scoped Personal Access Token.
metadata:
  author: softochain
  version: "1.0.0"
  homepage: https://softochain.com/client/ai-access
---

# SoftoChain Shared Hosting & SC Panel SSO Bridge

Manage SoftoChain shared hosting accounts and launch secure SC Panel sessions or multi-stack deployments through the SoftoChain Remote MCP server (`https://softochain.com/spa/mcp`).

## 1. Order a Shared Hosting Plan

1. Call `catalog_list_products` with `category: "shared_hosting"` to view available plans and BDT pricing.
2. Call `order_quote` (`catalog:read`) with `product_slug` and `domain` (the primary domain FQDN, e.g. `client-site.com`). Do **not** pass `os_image` for `shared_hosting`.
3. Present `quote_id`, `total_bdt`, `wallet_balance_bdt`, `wallet_after_bdt`, `sufficient_balance`, `delivery_note`, and `expires_at` to the user. If `sufficient_balance` is `false`, call `wallet_topup_link` and share `payment_url`.
4. Only after explicit user confirmation, call `order_confirm` (`orders:create`) with `quote_id` (and optional `reseller_ref`).

## 2. Inspect Owned Hosting Accounts (`hosting:read`)

- `hosting_list`: Lists both direct hosting orders (`source: "direct"`, identified by `order_id`) and reseller sub-accounts (`source: "reseller_subaccount"`, identified by `uuid` `hst_...`). Each entry includes `domain`, `status`, `panel_url`, and `scpanel_mcp_endpoint` (`https://<domain>/mcp/`).
- `hosting_details`: Pass `uuid` (for reseller sub-accounts) or `order_id` (for direct orders) — if omitted, returns the user's most recent hosting account. Returns status, nameservers, usage, `scpanel_url`, `panel_url`, and `scpanel_mcp_endpoint`.
- Passwords are **always masked**. Direct users to `https://softochain.com/client/services/{order_id}` (direct) or `https://softochain.com/client/reseller` (reseller sub-accounts), or issue an SC Panel SSO link.

## 3. Generate 5-Minute SC Panel SSO Links (`launch_scpanel` Workflow)

Call `hosting_scpanel_sso` (scope `hosting:manage`) with optional `uuid` or `order_id`, plus an optional `return` path:

- Supported `return` paths:
  - `/apps` — Multi-Stack & GitHub app deployments
  - `/ai-access` — Create or manage an SC Panel AI Access token for `scpanel_mcp_endpoint`
  - `/websites` — Domains, SSL, and web settings
  - `/files` — File Manager
  - `/databases` — Databases & phpMyAdmin
  - `/email` — Email accounts & forwarding
  - `/backups` — Backups & snapshots
- Must be a safe relative path starting with `/` (never an external URL or `//`).
- Returns a single-use `url` / `sso_url` valid for 5 minutes (`expires_in: 300`). Never expose or request raw panel passwords.

## 4. Deploy GitHub & Multi-Stack Apps (`deploy_scpanel_project` Workflow)

1. Call `hosting_list` or `hosting_details` to obtain the account's `scpanel_mcp_endpoint` (`https://<domain>/mcp/`).
2. If the user does not yet have an SC Panel AI Access token for that account, call `hosting_scpanel_sso` with `return: "/ai-access"` (or `"/apps"`) so they can generate one in SC Panel.
3. On the account's `scpanel_mcp_endpoint`, use its deployment tools:
   - `stack_catalog` — Inspect supported runtimes and presets.
   - `deploy_project` — Run a 1-call GitHub or multi-stack project deployment (with optional database creation, SSL, and verification).
   - `git_releases` and `git_rollback` — Inspect release history and perform atomic rollbacks.

## 5. Reseller Sub-Account Controls (`reseller_only`)

Active resellers managing sub-accounts (`uuid` `hst_...`) may also use:
- `hosting_reseller_suspend` (`uuid`, scope `hosting:manage`) — Reversible suspension.
- `hosting_reseller_unsuspend` (`uuid`, scope `hosting:manage`) — Restore suspended sub-account.
- `hosting_reseller_terminate` (`uuid`, `confirm_domain`, scope `hosting:destructive`) — Permanently deletes the sub-account after explicit user warning and exact `confirm_domain` verification.
