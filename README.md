<div align="center">

<img src="assets/portfobit-logo.svg" alt="Portfobit" width="96" height="96">

# Portfobit Plugin

**Your Agent. Your Portfolio. Your Control.**

An open-source agent plugin: one Portfobit Remote MCP connection plus seven task skills.

[![License: MIT](https://img.shields.io/badge/license-MIT-00e639.svg)](LICENSE)
[![MCP: Streamable HTTP](https://img.shields.io/badge/MCP-Streamable%20HTTP-0566d9.svg)](https://docs.portfobit.com/mcp/overview)
[![Auth: OAuth](https://img.shields.io/badge/auth-browser%20OAuth-0566d9.svg)](https://docs.portfobit.com/mcp/authentication)

[Website](https://portfobit.com) · [Docs](https://docs.portfobit.com) · [Setup guide](https://docs.portfobit.com/guides/mcp-server-setup) · [MCP reference](https://docs.portfobit.com/mcp/overview)

</div>

Portfobit remains the source of account data, portfolio values, risk results, permissions, and protected actions. This plugin adds the connection and task guidance; it holds no data and no credentials.

## Install

Installation is guided by the Portfobit docs. On the [Portfobit](https://portfobit.com) homepage, choose your agent under **Plugin or MCP Server Setup** and paste its prompt into the agent, or open [Plugin or MCP Server Setup](https://docs.portfobit.com/guides/mcp-server-setup) and follow the guide for your agent. The guide also covers sign-in, your first exchange account, account events, updates, and uninstalling.

## What's inside

**One Remote MCP connection** to `https://mcp.portfobit.com/v1/mcp`. The connection carries no credentials: after installation the host opens browser OAuth, and you choose the permissions on Portfobit's authorization page.

**Seven skills** that add task guidance, not another data source or permission layer:

| Skill | Guided task |
| --- | --- |
| `portfolio-overview` | Current portfolio/account assets, source freshness, and server risk. |
| `cex-activity-history` | Stored CEX activity and gap explanation; a bounded import only on explicit request. |
| `cex-ccxt-tools` | Direct, bounded reads of a connected exchange through the `ccxt_` tools, including checks against stored data. |
| `cex-account-events` | Ongoing account events that wake the agent on liquidations, trades, balances, orders, positions, and connection status: host polling setup, renewal, cursor handling, and recovery. |
| `account-diagnostics` | Account connection, permissions, current snapshot sync, and missing portfolio source diagnosis. |
| `protected-cex-actions` | Guidance for five protected CEX actions, including exact parameters, explicit confirmation, and trading-OTP requirements. |
| `support-issue-reporting` | A concise, sanitized issue; submit only when explicitly requested. |

## What your agent can do

- **Portfolio and accounts:** current balances, positions, allocation, and risk; daily account and portfolio NAV history (`list_account_valuation_history`, `list_portfolio_valuation_history`). NAV changes are not spot profit and loss or investment returns.
- **Activity history:** live open orders; stored order history, trades, ledger entries, and exchange deposits and withdrawals; a bounded history import when you ask for one.
- **Market data:** trading pairs, precision, and limits for a connected exchange (`list_markets`), plus direct quotes and candles (`get_market_quote`, `list_market_candles`). Raw exchange prices are not Portfobit's portfolio valuation prices.
- **Live exchange reads:** the `ccxt_` tools read a connected exchange directly and return CCXT unified structures, including funding rates, order books, and account reads. They need `ccxt:read` and an active Plus or Pro plan, and never write.
- **Account events:** liquidations, trades, balances, orders, positions, and connection status through a poll URL that a host scheduled task checks (`create_event_poll_url`, `list_events`). They need `event:read` and an active Plus or higher plan.
- **Protected actions:** place, amend, or cancel orders and move funds between accounts on the same exchange, each with explicit confirmation and a trading OTP.

Full tool details are in the [MCP overview](https://docs.portfobit.com/mcp/overview).

## Security and permissions

- You choose the permissions during OAuth. `ccxt:read` is selected by default and can be cleared; `activity:write`, `trade:write`, and `transfer:write` are separate choices and are never presumed.
- A skill cannot bypass server-side authorization or plan limits. An unauthorized call fails on the server.
- No API key, OAuth token, event poll URL, exchange credential, or trading OTP belongs in chat or in this package.
- Withdrawals, transfers to external addresses, cross-exchange transfers, and P2P are never supported.
- Before entering exchange keys, read [Connect your first account](https://docs.portfobit.com/guides/connect-your-first-account) for the credential-entry choices. Website entry keeps the keys further from the model and host.

## Package layout

| Path | Format |
| --- | --- |
| `plugin.json`, `mcp.json` | Agent Plugins manifest and Streamable HTTP MCP declaration. |
| `.agents/plugins/` | Codex marketplace entry. |
| `.claude-plugin/`, `.mcp.json` | Claude plugin marketplace, manifest, and MCP declaration. |
| `.cursor-plugin/` | Cursor plugin marketplace and manifest. |
| `skills/` | One shared set of English skills used by every format. |
| `assets/` | Brand assets for this README. |
| `tests/` | Self-contained package checks and the maintainer host checklist. |

## Development

Validate the package from the repository root:

```sh
python3 tests/validate_package.py
```

To try an unpublished checkout, install it from the cloned directory.

Codex:

```sh
codex plugin marketplace add .
codex plugin add portfobit@portfobit
codex plugin list --marketplace portfobit
```

Claude Code:

```sh
claude plugin validate .
claude plugin marketplace add ./
claude plugin install portfobit@portfobit
claude plugin list
```

Remove a local install with `codex plugin remove portfobit@portfobit` and `codex plugin marketplace remove portfobit`, or `claude plugin uninstall portfobit@portfobit` and `claude plugin marketplace remove portfobit`. A local install alone does not prove that the public MCP service, OAuth, or account access works; release checks are in [tests/host-validation.md](tests/host-validation.md). See [AGENTS.md](AGENTS.md) for contributor guidance.

## License

[MIT](LICENSE)
