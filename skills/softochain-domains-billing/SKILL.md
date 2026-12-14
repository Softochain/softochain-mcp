---
name: softochain-domains-billing
description: Search domain availability and BDT pricing, list owned domains, review SoftoChain wallet balance and monthly spend, inspect paid or unpaid invoices, generate browser-only wallet top-up links, and create or reply to support tickets. Use when the user asks about domain availability, renewals, invoices, wallet balance, top-up links, or SoftoChain support tickets.
license: Apache-2.0
compatibility: Requires SoftoChain Remote MCP (https://softochain.com/spa/mcp) with OAuth 2.1 PKCE or a scoped Personal Access Token.
metadata:
  author: softochain
  version: "1.0.0"
  homepage: https://softochain.com/client/ai-access
---

# SoftoChain Domains, Invoices, Wallet & Support

Handle domain lookups, account balance and invoice reviews, browser-only wallet top-ups, and support tickets via the SoftoChain Remote MCP server (`https://softochain.com/spa/mcp`).

## 1. Domain Availability & Inventory (`domains:read`)

- **`domain_search` (public):** Check availability and registration pricing in BDT for a full domain name (e.g. `example.com`). Domain registration itself is completed by the user at `https://softochain.com/domains`.
- **`domain_list` (authenticated):** List domains owned by the signed-in customer with status and `expires_at` dates.

## 2. Account Summary & Monthly Cost Review (`monthly_cost_review` Workflow)

1. Call `account_summary` (`account:read`) to check `wallet_balance_bdt`, `currency` (`BDT`), `server_count`, and `reseller` enrollment (`enrolled`, `tier`, `discount_bps`, `provision_mode`).
2. Call `server_list` (`servers:read`) and/or `hosting_list` (`hosting:read`) to summarize active infrastructure.
3. Call `invoice_list` (`billing:read`, optional `status`: `"paid"` or `"unpaid"`) to inspect up to 25 recent invoices.
4. Call `invoice_get` (`hash`, scope `billing:read`) to retrieve line items (`title`, `price`, `quantity`) and the browser payment/receipt URL (`pay_url`: `https://softochain.com/client/invoices/{hash}`).

## 3. Browser-Only Wallet Top-Ups (`billing:read`)

- When a user's wallet balance is below a quote's `total_bdt` or the user asks to add funds:
  - Call `wallet_topup_link` with `amount_bdt` (minimum `10` BDT).
  - Share the returned `payment_url` (and `invoice_hash` if returned) so the user can complete payment directly in their browser.
- **Safety rule:** Never attempt to automate payments, submit gateway forms, or pay invoices on the user's behalf.

## 4. Support Tickets (`support:read`, `support:write`)

- **`ticket_list`:** View recent support tickets (`id`, `subject`, `status`, `created_at`, `updated_at`).
- **`ticket_create`:** Open a new ticket with `subject` and `content`.
- **`ticket_reply`:** Append a reply to an existing owned ticket by `ticket_id` (integer) and `content`.
