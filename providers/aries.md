---
type: provider
id: aries
title: Aries
summary: Aries (RAM Financial LLC) hosts an official MCP server with OAuth sign-in for live and simulation accounts. Its order tools ask the AI to show each order first, but Aries says that is not an enforced approval.
provider: Aries
page_status: current
last_verified: '2026-12-26'
status: official-mcp
can_place_orders: ['yes']
approval_model: [none]
assets: [stocks, fractional shares, options (single-leg and 2 to 4 leg spreads), prediction markets (order tools limited to a closed beta)]
order_types: [market, limit, stop, stop-limit]
auth: "OAuth 2.1 with PKCE and dynamic client registration; no API key or Client ID, except Microsoft Copilot Studio"
endpoint: https://mcp.aries.com/mcp
endpoint_note: One endpoint serves live and simulation accounts; the account ID in each order decides which one trades.
transport: [remote-http]
reads_portfolio: 'yes'
paper_trading: 'yes'
limits: unknown
notifications: unknown
notes: Brokerage services are offered through RAM Financial LLC, doing business as Aries. Aries asks connected clients to show proposed orders, but says whether confirmation is enforced depends on the client and its settings.
field_sources:
  status: [ar-01, ar-04]
  can_place_orders: [ar-01, ar-02]
  approval_model: [ar-03, ar-04, ar-01]
  assets: [ar-01, ar-02]
  order_types: [ar-01, ar-02]
  auth: [ar-01, ar-04, ar-11]
  endpoint: [ar-01, ar-04, ar-11]
  transport: [ar-01, ar-11]
  reads_portfolio: [ar-01, ar-02]
  paper_trading: [ar-01, ar-04]
---

# Aries

Context: [investing and brokerage](../glossary.md#investing-and-brokerage)

## Can an AI agent trade at Aries?

Yes. Aries MCP, also called Finance.dev MCP, is the official remote [MCP](../glossary.md#mcp) server from Aries, at `https://mcp.aries.com/mcp`.[^ar-01][^ar-11] Aries's comparison of brokers' MCP servers lists every server in it, including its own hosted one, as the broker's own.[^ar-04] You sign in to Aries in a browser with [OAuth](../glossary.md#oauth) and click Allow, with no [API key](../glossary.md#api-key) to copy.[^ar-01][^ar-11] Through it, an AI app can read your accounts and place, change and cancel stock and option orders.[^ar-02]

Brokerage services are offered through RAM Financial LLC (DBA "Aries"), a wholly owned subsidiary of Aries Financial, Inc. RAM Financial LLC is an SEC-registered broker-dealer and a member of FINRA and SIPC, and securities accounts are carried by Apex Clearing Corporation.[^ar-07] FINRA BrokerCheck lists RAM Financial LLC (CRD 330235) as active and approved, with a FINRA approval date of 02/13/2025 and SEC number 71221.[^ar-10] Aries's terms say you must be at least 18 years old to use the services and a U.S. resident.[^ar-09]

## What can an AI agent do at Aries?

| Feature | Value | Sources |
|---|---|---|
| Read portfolio | Yes: accounts, balances and buying power, positions, open orders, order history and watchlists | [^ar-01][^ar-02] |
| Place orders | Yes: place, change and cancel stock and option orders | [^ar-01][^ar-02] |
| Order types | Market, limit, stop and stop-limit | [^ar-01][^ar-02] |
| Assets | Stocks and options, including fractional shares on market orders and option spreads with 2 to 4 legs. Prediction markets can be searched and priced, and prediction order tools are limited to eligible accounts enrolled in a closed beta | [^ar-01][^ar-02] |
| Paper trading | Yes, with an Aries simulation account, for eligible accounts | [^ar-01][^ar-04] |
| Limits | unknown | |
| Notifications | unknown | |
| Cost | No separate fee for API or MCP server access, and no monthly API plan; $0 commissions apply to eligible electronically placed U.S.-listed stock, ETF, equity-option and ETF-option trades | [^ar-08][^ar-04][^ar-07] |

## How does Aries's agent connection work?

- **Server:** `https://mcp.aries.com/mcp`, over Streamable HTTP.[^ar-01][^ar-11]
- **Sign-in:** OAuth 2.1 with [PKCE](../glossary.md#pkce) and [dynamic client registration](../glossary.md#dynamic-client-registration). There is no API key or Client ID, except in Microsoft Copilot Studio, which needs its own Client ID and manual OAuth setup.[^ar-01][^ar-04]
- **Tools:** about 150, covering market data, research, prediction markets and your account. Tools that change your account are marked.[^ar-01][^ar-02]
- **Order preview:** `preview_order` estimates an order's cost, fees and buying-power impact before it is placed. Aries says a preview does not approve, block or place anything.[^ar-02][^ar-03]
- **Session:** if you don't use the connection for 7 days, you are asked to sign in again. To disconnect, you remove the Aries connector from your AI app.[^ar-01]
- **[Scopes](../glossary.md#scopes):** Aries's OAuth guide lists the scopes an app can ask for. `order:execution` covers placing, modifying and canceling orders, and none of the listed scopes names money transfers or withdrawals.[^ar-06] Aries says a token with `order:execution` can place, change and cancel orders, whatever the client is set to ask.[^ar-03]

## What guardrails and risks apply at Aries?

| Guardrail | Where it is enforced | Sources |
|---|---|---|
| Order tools tell the AI to show you each order and wait for your OK | Your AI client, if it follows the request. Aries calls this "a prompted action, not an enforced approval" and says whether it happens depends on the client and its settings | [^ar-01][^ar-04] |
| Client permission rules, such as Claude Code's `ask` rule for Aries tools | Your AI client. Aries says the prompt is a client setting, not a broker-side check, and it does not restrict what your access token can do | [^ar-03] |
| Simulation account for paper trading | The account ID in each order decides whether the live or the simulation account trades. Aries says one wrong account ID means a live order, and that choosing the simulation account in a prompt does not stop a tool call from naming a live account | [^ar-05][^ar-03] |
| Scopes on the access token | Aries, for what the token can do. Whether the MCP consent screen lets you leave out `order:execution` is unknown | [^ar-03][^ar-06] |

Aries warns that AI can make mistakes or submit unintended orders, and that a preview estimates the impact of an order but does not reserve a price or guarantee acceptance or execution.[^ar-01]

## How do you connect an agent to Aries?

1. In your AI app, add a custom connector or MCP server with the URL `https://mcp.aries.com/mcp`.[^ar-01]
2. Click Connect, sign in to Aries and click Allow.[^ar-01]
3. Start with questions that only read, and use a simulation account for first sessions.[^ar-03]
4. Set your AI client to ask before order tools run, and check the account ID in every proposed order. See [Human-in-the-loop patterns](../build/human-in-the-loop.md).[^ar-03]

## How do I connect Aries from my AI app?

Aries lists setup guides for Claude (web, desktop, mobile and Claude Code), ChatGPT, Cursor, Perplexity and Microsoft Copilot Studio, and says any app that supports remote MCP servers with OAuth sign-in can connect.[^ar-01] Aries says it uses the same URL in Claude, ChatGPT, Cursor and other apps.[^ar-04]

## What is still unknown about Aries?

- When the MCP server launched: unknown.
- Limits on agent orders, such as spending or order-size limits: unknown.
- Notifications to you when an agent places an order: unknown.
- Whether the MCP consent screen lets you leave out trading permission: unknown.
- Whether Aries offers a way to revoke an MCP connection from Aries itself, beyond removing the connector in your AI app: unknown.
- MCP-specific rate limits: unknown.

Every fact on this page links to a source card; "unknown" means no source we cite confirms it.

## What changed on this page?

- 2026-12-26: First version of this page.

## Sources

[^ar-01]: [One MCP for Stocks, Options, and Prediction Markets (Aries MCP)](../sources/ar-01.md). Aries (Finance.dev docs), official, retrieved 2026-12-26.
[^ar-11]: [Aries API: Stock Market API and MCP Server (Finance.dev welcome)](../sources/ar-11.md). Aries (Finance.dev docs), official, retrieved 2026-12-26.
[^ar-04]: [MCP Servers for Trading: Which Brokers Have One (Aries guide)](../sources/ar-04.md). Aries (Finance.dev docs), official, retrieved 2026-12-26.
[^ar-02]: [Aries MCP Tools](../sources/ar-02.md). Aries (Finance.dev docs), official, retrieved 2026-12-26.
[^ar-07]: [Disclosures (Aries)](../sources/ar-07.md). Aries, official, retrieved 2026-12-26.
[^ar-10]: [BrokerCheck firm summary: RAM Financial LLC (CRD 330235)](../sources/ar-10.md). FINRA BrokerCheck, third-party, retrieved 2026-12-26.
[^ar-09]: [Terms & Conditions (Aries)](../sources/ar-09.md). Aries, official, retrieved 2026-12-26.
[^ar-08]: [Pricing (Aries)](../sources/ar-08.md). Aries, official, retrieved 2026-12-26.
[^ar-03]: [Configure Approval Prompts in Claude Code (Aries guide)](../sources/ar-03.md). Aries (Finance.dev docs), official, retrieved 2026-12-26.
[^ar-06]: [OAuth2 Authentication Guide (Aries API)](../sources/ar-06.md). Aries (Finance.dev docs), official, retrieved 2026-12-26.
[^ar-05]: [Paper Trading API: Test Orders Without a Second Key (Aries guide)](../sources/ar-05.md). Aries (Finance.dev docs), official, retrieved 2026-12-26.

---

<!-- footer: generated by afr footer; do not edit -->
[Suggest a correction](https://github.com/edyavno/eds-agentic-finance-rails/issues/new?title=Correction%3A%20providers%2Faries.md&body=Page%3A%20providers%2Faries.md%0A%0AWhat%20is%20wrong%3A%0A%0AWhat%20is%20right%3A%0A%0ASource%20link%20%28official%20page%20preferred%29%3A%0A) (opens a GitHub issue)
