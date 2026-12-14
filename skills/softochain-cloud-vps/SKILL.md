---
name: softochain-cloud-vps
description: Browse SoftoChain Cloud VPS, Dedicated, and BDIX compute plans, check OS templates, quote and provision new servers safely in BDT, inspect server health, control power, configure reverse DNS, or run guarded OS reinstalls and cancellations. Use when the user asks to buy, inspect, reboot, troubleshoot, configure rDNS on, reinstall, or cancel a SoftoChain compute server.
license: Apache-2.0
compatibility: Requires SoftoChain Remote MCP (https://softochain.com/spa/mcp) with OAuth 2.1 PKCE or a scoped Personal Access Token.
metadata:
  author: softochain
  version: "1.0.0"
  homepage: https://softochain.com/client/ai-access
---

# SoftoChain Cloud VPS, Dedicated & BDIX Compute

Manage the full lifecycle of SoftoChain compute servers (`vps`, `dedicated`, `bdix`) through the SoftoChain Remote MCP server (`https://softochain.com/spa/mcp`).

## 1. Browse Plans & OS Templates

- Call `catalog_list_products` with `category` set to `"vps"`, `"dedicated"`, or `"bdix"` (or read `softochain://catalog`). Authenticated active resellers automatically see wholesale pricing.
- Call `catalog_list_images` (with optional `region`) to list supported Linux OS template IDs:
  - `ubuntu-24.04` (Ubuntu 24.04 LTS)
  - `ubuntu-22.04` (Ubuntu 22.04 LTS)
  - `debian-12` (Debian 12 Bookworm)
  - `almalinux-9` (AlmaLinux 9)
  - `rocky-9` (Rocky Linux 9)

## 2. Two-Step Server Provisioning (`buy_server` Workflow)

Never skip quoting or auto-confirm an order:

1. **Quote (`order_quote`, scope `catalog:read`):**
   - Pass `product_slug`, `hostname` (required for compute orders), and optional `region` and `os_image` (defaults to `ubuntu-24.04`).
   - Show the user `quote_id`, `total_bdt`, `monthly_bdt`, `setup_fee_bdt`, `wallet_balance_bdt`, `wallet_after_bdt`, `sufficient_balance`, `delivery_note`, and `expires_at` (10-minute TTL).
2. **Handle Insufficient Wallet Balance:**
   - If `sufficient_balance` is `false`, call `wallet_topup_link` with `amount_bdt` (>= `10`) and give the user the returned browser `payment_url`. Do not attempt automated payment.
3. **Confirm (`order_confirm`, scope `orders:create`):**
   - Only after explicit user confirmation, call `order_confirm` with `quote_id` (plus optional `ssh_key` and `reseller_ref`).
   - Default connector spend limits are `5,000 BDT` per order and `10,000 BDT` per 24 hours.

## 3. Day-2 Server Operations & Troubleshooting

- **Inventory & Specs (`servers:read`):**
  - `server_list` lists all owned compute servers.
  - `server_get` (`uuid`) returns white-label details, IPs, and capabilities without exposing raw root passwords.
- **Diagnose Unreachable Server (`diagnose_server_down` Workflow):**
  1. Call `server_list` (and `server_get` for the affected `uuid`).
  2. Call `invoice_list` (e.g. `status: "unpaid"`) to check whether the server is suspended due to an unpaid invoice.
  3. Inspect power/console status via `server_console_info` (`uuid`, scope `servers:manage`) — returns dashboard/console info without raw passwords and points to `https://softochain.com/client/servers/{uuid}`.
  4. Only run `server_power` (`uuid`, `action`: `"start"`, `"stop"`, `"reboot"`, `"reset"`) when appropriate and confirmed by the user for disruptive actions (`stop`, `reset`).
- **Reverse DNS (`servers:manage`):**
  - Call `server_set_rdns` with `uuid`, `ip`, and `ptr` to update the PTR record for an owned server IP.

## 4. Guarded Destructive Operations (`servers:destructive`)

- **Reinstall OS (`server_reinstall`):**
  - Wipes all server disks and installs `os_image` (plus optional `ssh_key`).
  - Warn the user about irreversible data loss and require explicit confirmation of `confirm_hostname` matching the server's exact hostname before calling.
  - New root passwords are never returned in MCP output; direct the user to `https://softochain.com/client/servers/{uuid}`.
- **Cancel Server (`server_cancel`):**
  - Permanently cancels and terminates the compute server.
  - Warn about irreversible deletion and require explicit confirmation of `confirm_hostname` matching the server's exact hostname before calling.
