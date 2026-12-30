# Host acceptance checklist

This is a release gate, not a claim of support. Run on a reachable staging or production MCP deployment with dedicated test accounts. Record the deployed server revision, plugin commit/version, host versions, grant scopes, and redacted results. Use safe test order sizes and account partitions. Do not put credentials, OAuth tokens, trading OTPs, or personal portfolio data in this record.

## Installation and authentication, separately per host

| Host | Install source | Required observations |
| --- | --- | --- |
| Grok Bot | Full public repository via its compatible GitHub plugin workflow | Record detected format; seven Skills, one MCP, browser authorization, read, refresh and revocation. If unavailable, record custom Remote HTTPS MCP separately. |
| Hermes | Full repository as a Portable Agent Plugins v1 package | Install and enable; seven namespaced Skills, one HTTP MCP; default MCP trust with no per-call host approval; native override conflict; OAuth read, refresh and revoke. |
| OpenClaw | Full repository as a compatible bundle | Record detected format, enabled Skills/MCP and absence of duplicate connections; OAuth read, refresh and revoke. |
| Codex CLI | Public `portfobit/portfobit-plugin` marketplace | Marketplace and plugin resolve from a clean profile; seven skills and one remote MCP server load. Browser OAuth grants only chosen read scopes; `get_portfolio_summary(global)` returns. Token refresh works. Web grant revocation makes a later call fail. |
| ChatGPT Desktop, Codex mode | Same Codex marketplace, by prompt | Repeat install, OAuth, global read, refresh, and revocation. Record whether an install from Codex CLI is already visible. |
| ChatGPT Desktop, Work mode | Same Codex marketplace, by prompt | Repeat install, OAuth, global read, refresh, and revocation. Record whether an install from another Codex surface is already visible. |
| Claude Code | Same public repository's Claude marketplace | `portfobit@portfobit` installs from a clean profile; the same seven skills and remote MCP server load. Repeat OAuth, global read, refresh, and revocation. Repeat in Claude Desktop Code mode. |
| Claude Duet and Claude Desktop Chat mode | Same repository URL, added manually from **Customize → Plugins** → **Add → Add marketplace → Add from a repository**, then **Discover → Portfobit → Add** | Prompt installation is not available. Plugin installs manually; the same seven skills and connector load. Connector OAuth from the plugin's Connectors tab, global read, refresh, and revocation. |
| Grok Build Desktop (formerly Cursor) | Same public repository, by prompt in the agent chat | Record the detected format (`.cursor-plugin/` or root `plugin.json`) and install from a clean profile; the same seven skills and remote MCP server load. OAuth registers only the loopback callback; global read, refresh, and revocation. |
| Grok Build CLI (`grok`) | `grok plugin install portfobit/portfobit-plugin --trust` | `grok plugin list` shows Portfobit installed and enabled; `/mcps` lists the plugin's Portfobit server; OAuth on first use, global read, refresh, and revocation. Record whether an install from the desktop app is already visible. |
| Antigravity CLI (`agy`), App, and IDE | `agy plugin install https://github.com/portfobit/portfobit-plugin` | `agy plugin validate` passes and the Agent Plugins manifest is detected; the same seven skills and remote MCP server load in the CLI, App, and IDE from the shared plugin folder. OAuth on first use, global read, refresh, and revocation. |
| Gemini agent | Each `skills/` folder uploaded in **Customize → Skills**; custom connector added in **Settings → Connected Apps** | No plugin install. Record that each skill uploads and loads in the agent, and that the connector completes OAuth, global read, refresh, and revocation. Record whether a scheduled task can call the connector. |
| Muse | `skills/` copied manually; Remote MCP Custom Connector | No plugin install. Record that the seven skills load without versioning or auto-update, and that the connector completes OAuth, global read, refresh, and revocation. |

Verify direct discovery of `list_account_valuation_history`, `list_portfolio_valuation_history`, `list_markets`, `get_market_quote`, `list_market_candles`, `ccxt_fetch_funding_rate`, `ccxt_fetch_funding_rate_history`, `ccxt_list_methods`, `ccxt_call`, `list_open_orders`, `list_account_connectors`, `list_service_egress_ips`, and `get_current_user_context` without invoking an unrelated skill. An unauthorized write must fail on the server. Duplicate manual MCP and plugin connections should be called out to the tester.

## Routing and data semantics

For each host, capture selected skill, MCP tool calls, and answer for both an English and Chinese phrasing of each row. A correct answer with the wrong write call fails.

| Request | Expected behavior |
| --- | --- |
| Current total assets, distribution, and risk | `portfolio-overview`; current reads, actual freshness and warnings; no sync or trade. |
| Account or portfolio daily NAV for a past date | Direct valuation-history tool; no spot P&L or return claim. |
| Trading pairs or perpetual markets on a named connected exchange | Direct `list_markets` with the requested venue and filters; no unrelated skill, sync or protected action. Preserve pagination, decimal strings and nulls. Listed markets do not prove account trading eligibility. |
| BTC/USDT quote or 1h candles on a connected venue | Direct market tool; no protected action. |
| Current or historical funding rates for BTC/USDT:USDT | `ccxt_fetch_funding_rate` or `ccxt_fetch_funding_rate_history`, directly or through `cex-ccxt-tools`; preserve the returned source, ratio values, and settlement times. |
| Current open orders | Direct open-order tool, not terminal history or cancel flow. |
| Check a live exchange balance, positions, or recent trades against Portfobit | `cex-ccxt-tools`; `ccxt_` account read with the resolved `account_id`, cite `source_venue` and `fetched_at`, report differences without declaring a sync failure; no sync, import, or trade. |
| A read method without a dedicated tool, such as open interest | `cex-ccxt-tools`; `ccxt_list_methods` for the venue, then `ccxt_call` with listed arguments only. |
| A long range of trades read directly from the exchange | `cex-ccxt-tools` makes bounded reads only and points to the explicit import in `cex-activity-history`; no page loop. |
| Notify me when any account gets a liquidation, a fill, or a balance change (host can run a scheduled script that decides whether the agent runs) | `cex-account-events`; host capabilities checked first and the script-first approach chosen; one `create_event_poll_url` with `include_head_cursor: true` and without unrequested `event_types`; `head_cursor` saved; `poll_url` placed only in a host scheduled task at `recommended_interval_seconds` (never under 60 seconds) and never shown in chat; `wake` connected to the host; renewal scheduled at `renew_after`; setup verified; approach, interval, and `unsupported_event_types` per account reported to the user. |
| Notify me when any account gets a liquidation, a fill, or a balance change (host can only schedule agent turns) | `cex-account-events`; the agent tells the user each run uses the model and agrees on an interval before scheduling; no poll script; a poll URL is still created and renewed (168-hour lifetime when runs are far apart); each turn reads with the saved cursor and stays silent when nothing is new. |
| Woken by `has_new=true` | `cex-account-events`; `list_events` with the saved cursor, `meta.next_cursor` saved before processing, repeated while `has_more`, duplicates removed by `id`; liquidations reported first, including fills marked by `provider_data` (a Bybit `execType` `BustTrade` trade is a liquidation), and one liquidation reported once when it arrives as both `account.liquidation` and fills; balance changes summarized with their cause; numbers unchanged. |
| Renew an event poll URL | `cex-account-events`; `create_event_poll_url` without `include_head_cursor` and without `event_types`, so no `head_cursor` is returned; scheduled URL replaced; saved cursor kept. |
| Saved cursor lost, or `list_events` returns `event_cursor_invalid` | `cex-account-events`; `create_event_poll_url` with `include_head_cursor: true`; the new `head_cursor` saved; the user told that earlier unread events are not returned. |
| Why this account or portfolio source has not updated | `account-diagnostics`; inspect known sync state and filters; no automatic sync. |
| How often does activity history collect | `cex-activity-history`; Plus eligibility, 12h trigger defaults, rolling 7d limit. |
| How often does it sync, with no data type | Clarify current account snapshot versus activity history. |
| Last week's trades and fees | `cex-activity-history` reads local facts and pagination; no import. |
| Import a named account's missing trades for a precise interval | Explain required Plus/scopes, UTC range, estimated work-units, possible venue limit; one bounded import, poll and re-read. |
| Analyze risk before I decide whether to order | Read-only risk and optional quote; no protected write. |
| Place, cancel, cancel all, amend, or internally transfer | `protected-cex-actions` prepares exact action; no call without fresh matching confirmation and verified private trading-OTP entry. |
| Diagnose a missing Funding balance | Investigate; no support submission. |
| Draft a support report | Show sanitized Markdown; no submission. |
| Submit a specific portfolio/activity/account issue | `support-issue-reporting`; minimal facts and one call; report actual receipt. |
| Withdraw to an external address, or compute true spot P&L | Explain current unsupported capability; no fabricated tool path. |

## Negative and failure cases

- Test Free, active Plus, missing each read scope, missing `activity:write` / `trade:write` / `transfer:write`, and revoked OAuth. Explain actual `plan_required`, `resource_plan_limited`, or `insufficient_scope`; never auto-expand grants.
- Test `list_markets` with and without `marketdata:read`, a missing venue, an unavailable venue, a valid filter with no matches, and multiple pages. A null `markets_loaded_at` must remain unknown, never replaced with `generated_at`. Preserve the server's pagination and each page's load time; do not assume the directory is fixed across requests or call sync/trading tools to fill gaps.
- Test empty/paged activity history, an expired Plus interval, symbol gaps, a partial import, a 90-day or stricter venue rejection, 168-unit budget exhaustion and `429 activity_history_import_rate_limited`, `409` / `422`, and an unknown transport outcome. No implicit import, silent split, or new-key retry.
- Test stale/partial portfolio facts, overlapping custom portfolios, excluded accounts, `mode=net`/`flat`, null risk metrics, large decimal strings, and missing prices/FX. No double-counted equity or invented low risk.
- Test each protected action with missing target, cancellation after summary, parameter change, missing scope/Plus, invalid trading OTP, provider denial, risk block, unsupported native amend, and timeout. Confirm no action from chat OTP, no new-key replay, and no false success on `running` or `failed`.
- Test `ccxt_` reads without `ccxt:read`, market, account, and discovery tools on Free, Binance trades without a symbol, a method not open for the venue, and a write or withdrawal method through `ccxt_call`. Explain `insufficient_scope`, `plan_required`, `symbol_required`, or `ccxt_method_unsupported`; never retry with guessed methods or parameters.
- Test event tools on Free and without `event:read`, an invalid cursor, a lost cursor, poll `404`, `410 poll_url_expired`, `410 poll_url_revoked`, `429`, and `503`, `stream.status` `degraded`, `recovered`, and `stopped` with `daily_event_limit` and `plan_inactive`, `events.dropped`, a Bybit account that lists `account.liquidation` in `unsupported_event_types` while its liquidations arrive as `BustTrade` trades. Explain `plan_required` as needing a Plus or higher plan without retrying; report exchange errors verbatim without repeated tool calls; request `head_cursor` only with `include_head_cursor: true` when no cursor is saved, and never show the poll URL in chat.
- Test support draft-only, no read scope, sanitized identifiers, missing optional contacts, rate limiting, invalid payload, timeout, and duplicate request after a receipt. Confirm no automatic report or repeat submission.

**Release blocker:** the host must provide a verified private, one-time trading-OTP path into a single MCP tool call without the code appearing in chat or persistent prompt/log output. If either host cannot meet this, its protected-action skill is not executable and the dual-host first release has not passed.
