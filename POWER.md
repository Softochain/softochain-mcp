---
name: softochain
displayName: "SoftoChain"
description: "Manage SoftoChain Cloud VPS, shared hosting, SC Panel SSO links, domains, invoices, and support tickets via Remote MCP."
keywords:
  - softochain
  - cloud-vps
  - shared-hosting
  - sc-panel
  - hosting
  - domain
  - dns
  - invoice
  - support-ticket
  - reseller
---

# SoftoChain Power for AWS Kiro

Connect Kiro directly to SoftoChain's Remote Streamable HTTP MCP endpoint (`https://softochain.com/spa/mcp`) over OAuth 2.1 + PKCE (`S256`) or a scoped Personal Access Token created at `https://softochain.com/client/ai-access`.

## Key Workflows

- **Public Discovery (No Auth Required):** Browse Cloud VPS, Dedicated, BDIX, and Shared Hosting plans (`catalog_list_products`), OS templates (`catalog_list_images`), and domain availability (`domain_search`).
- **Compute Servers & Reverse DNS:** List owned Cloud VPS instances (`server_list`), inspect hardware/IPs (`server_get`), run power actions (`server_power`), update PTR records (`server_set_rdns`), or open console links (`server_console_info`).
- **Shared Hosting & SC Panel SSO:** List shared hosting accounts (`hosting_list`), inspect disk/nameservers (`hosting_details`), and mint 5-minute single-use SC Panel login links (`hosting_scpanel_sso`) for `/files`, `/databases`, `/email`, `/backups`, `/websites`, or `/ai-access`.
- **Two-Step Ordering Safety:** Always call `order_quote` first to inspect exact BDT pricing and wallet balance, wait for explicit user approval, then confirm with `order_confirm` under active spend caps (default 5,000 BDT/order, 10,000 BDT/day).
- **Billing & Support:** Check wallet balance (`account_summary`), inspect invoices (`invoice_list`, `invoice_get`), list owned domains (`domain_list`), and manage support tickets (`ticket_list`, `ticket_create`, `ticket_reply`).
- **Destructive Guards:** `server_reinstall`, `server_cancel`, and `hosting_reseller_terminate` require explicit high-risk scopes and exact `confirm_hostname` or `confirm_domain` matches. Passwords and reseller API secrets are never returned over MCP.
