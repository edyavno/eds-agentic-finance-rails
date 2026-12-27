---
type: rail
title: Remote MCP with OAuth
summary: How hosted broker MCP servers advertise their OAuth setup, how AI clients register with them, and why a broker's allowlist of clients still matters.
page_status: current
last_verified: '2026-12-25'
---

# Remote MCP with OAuth

Context: [investing and brokerage](../glossary.md#investing-and-brokerage)

Most launch brokers host an MCP server that clients reach over HTTP and authorize with OAuth.

## How does a client find a broker's OAuth setup?

Four servers in our sources publish OAuth protected-resource metadata at `/.well-known/oauth-protected-resource`, which tells a client where to sign in and which scopes exist:

| Server | Authorization server | Scopes advertised | Source |
|---|---|---|---|
| Robinhood `agent.robinhood.com/mcp/trading` | the same URL | `internal` | [^rh-13] |
| Coinbase `agents.coinbase.com/mcp` | `login.coinbase.com` | portfolios, accounts, orders, trades, transfers, products | [^cb-04] |
| Webull `api.webull.com` | `api.webull.com` | `account:read`, `order:read`, `order:write`, `market:read`, `instrument:read`, `instruction:all` | [^wb-09] |
| Public `mcp.public.com` | listed in metadata; product page gives `https://mcp.public.com/mcp` | `trading.read`, `trading.write`, `marketdata`, `openid` | [^pu-05][^pu-01] |

Fine-grained scopes (Coinbase, Webull) let a client ask for less than full access. A single broad scope (Robinhood's `internal`) means account-level settings do the limiting instead.

Public also documents a Claude and Claude Code connector for its MCP, and an official changelog entry covers Grok MCP connector setup with OAuth.[^pu-09][^pu-03]


## How do AI clients register with a broker's MCP server?

- Robinhood: an independent test found a dynamic client registration endpoint and PKCE.[^rh-02]
- Coinbase: supports Dynamic Client Registration and Client ID Metadata Documents, but still allowlists clients; registration does not grant every scope or tool.[^cb-01]
- Alpaca: hosted MCP setups ship fixed OAuth client IDs per client app.[^al-03]
- Aries: the hosted server at `https://mcp.aries.com/mcp` uses OAuth 2.1 with PKCE and dynamic client registration, with no API key or Client ID, except Microsoft Copilot Studio, which needs its own Client ID and manual OAuth setup.[^ar-01] If you don't use the connection for 7 days, you are asked to sign in again.[^ar-01]
- Coinbase Wallet MCP, a separate server at `https://wallet-mcp.coinbase.com` for self-custody wallets: you add it as a custom connector with OAuth sign-in, then allow the connection in Coinbase Wallet. Its setup guide covers Claude, ChatGPT, Perplexity, Claude Code, Codex, Cursor and Hermes.[^cb-15] See [Coinbase](../providers/coinbase.md#what-is-coinbase-wallet-mcp).

## What should builders check before connecting?

- Read the metadata before you build a consent screen; it tells you what a token can do.
- Expect allowlisting. A working registration call does not mean your client may trade.[^cb-01]

## What does Parchment's trading MCP server do?

Parchment is a venue for perpetual futures (leveraged crypto contracts with no set end date) on the Sui blockchain. Since 2026-12-23 it has run a public [MCP](../glossary.md#mcp) server for AI agents at `https://mcp.parchment.trade/mcp`.[^pc-01][^pc-03]

There are two endpoints:[^pc-01]

- `/mcp`, with no sign-in, for market data and account reads for any wallet whose address the request names.
- `/mcp/wallet`, which signs in with your Sui wallet over [OAuth](../glossary.md#oauth) and serves only your own account; builds and account reads for any other wallet are refused.

It offers two ways to trade, and both keep signing with you:[^pc-01][^pc-02]

- **Unsigned transactions, signed in your wallet.** The agent builds an unsigned transaction for an open, close, cancel, deposit, withdrawal, account setup, or granting or revoking an agent key. Each build comes with a plain-language summary and the risk numbers — entry, liquidation, fees and max loss — and a simulation. In a chat app such as Claude or ChatGPT, the build comes with a review-and-sign link: you read what it does and sign it in your own wallet, and nothing moves until you do.[^pc-01][^pc-02]
- **A granted agent key.** Your wallet can grant an agent key as a trading delegate. The grant lasts 30 days by default, up to 365, and renewing takes a new wallet signature. The key can open, close and cancel orders and set take-profit and stop-loss, but it can never withdraw or deposit, and Parchment pays the gas for its trades.[^pc-01]

The server never holds, asks for or signs with your keys, and it cannot trade on its own.[^pc-01]

Whether the server is restricted by geography is unknown.[^pc-01]

## Sources

[^rh-13]: [Robinhood Trading MCP: OAuth protected-resource metadata](../sources/rh-13.md). Robinhood (endpoint metadata), official, retrieved 2026-11-12.
[^cb-04]: [Coinbase for Agents MCP: OAuth protected-resource metadata](../sources/cb-04.md). Coinbase (endpoint metadata), official, retrieved 2026-11-12.
[^wb-09]: [Webull API: OAuth protected-resource metadata](../sources/wb-09.md). Webull (endpoint metadata), official, retrieved 2026-11-12.
[^pu-05]: [Public MCP: OAuth protected-resource metadata](../sources/pu-05.md). Public.com (endpoint metadata), official, retrieved 2026-11-12.
[^pu-01]: [Public MCP Server for trading on AI platforms](../sources/pu-01.md). Public.com, official, retrieved 2026-11-19.
[^pu-09]: [Claude & Claude Code Connector for Stock & Options Trading on Public MCP](../sources/pu-09.md). Public.com API docs, official, retrieved 2026-11-19.
[^pu-03]: [Public Trading API Changelog - Latest Updates & Release Notes](../sources/pu-03.md). Public.com API docs, official, retrieved 2026-11-12.
[^rh-02]: [Robinhood MCP Server: What 73 Tools and an OAuth Handshake Look Like Up Close — DeskTested](../sources/rh-02.md). DeskTested, third-party, retrieved 2026-11-12.
[^cb-01]: [Coinbase MCP - Coinbase Developer Documentation](../sources/cb-01.md). Coinbase Developer Platform, official, retrieved 2026-11-12.
[^al-03]: [GitHub - alpacahq/agentic: Multi-platform plugin marketplace for Alpaca APIs · GitHub](../sources/al-03.md). Alpaca (GitHub), official, retrieved 2026-11-19.
[^ar-01]: [One MCP for Stocks, Options, and Prediction Markets (Aries MCP)](../sources/ar-01.md). Aries (Finance.dev docs), official, retrieved 2026-12-26.
[^cb-15]: [Wallet MCP (Coinbase Developer Documentation)](../sources/cb-15.md). Coinbase Developer Platform, official, retrieved 2026-12-04.
[^pc-01]: [MCP server for AI agents (Parchment developer docs)](../sources/pc-01.md). Parchment (docs.parchment.trade), official, retrieved 2026-12-25.
[^pc-03]: [Parchment Launches MCP Server for Trading From Claude and Other AI Apps](../sources/pc-03.md). SuiWire, third-party, retrieved 2026-12-25.
[^pc-02]: [FAQ (Parchment docs)](../sources/pc-02.md). Parchment (docs.parchment.trade), official, retrieved 2026-12-25.

---

<!-- footer: generated by afr footer; do not edit -->
[Suggest a correction](https://github.com/edyavno/eds-agentic-finance-rails/issues/new?title=Correction%3A%20rails%2Fremote-mcp-oauth.md&body=Page%3A%20rails%2Fremote-mcp-oauth.md%0A%0AWhat%20is%20wrong%3A%0A%0AWhat%20is%20right%3A%0A%0ASource%20link%20%28official%20page%20preferred%29%3A%0A) (opens a GitHub issue)
