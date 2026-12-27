---
type: comparison
title: "Which brokers let AI agents trade, and who approves each order?"
summary: Nine brokers and exchanges publish an official MCP server for AI agents. Side by side, they differ on who approves an order, who enforces the guardrail, and whether paper trading exists.
page_status: current
last_verified: '2026-12-26'
---

# Which brokers let AI agents trade, and who approves each order?

Context: [investing and brokerage](../glossary.md#investing-and-brokerage)

Nine brokers and exchanges publish an official [MCP](../glossary.md#mcp) server that lets an AI agent connect to a trading account: Alpaca, Aries, Coinbase, Interactive Brokers, Kraken, Public, Robinhood, Scalable Capital and Webull.[^al-02][^ar-01][^cb-01][^ib-01][^kr-01][^pu-01][^rh-01][^sc-01][^wb-02] They differ most on who approves an agent's order and whether the broker or your own client enforces that guardrail. Some brokers ask you to confirm each order, some only draft it for you, some limit the agent to a separate funded account or partition, and Alpaca and Aries document no broker-side approval.

A [cheatsheet of who says yes and who enforces it](../approval-models/README.md#who-says-yes-and-who-enforces-it) places the five launch brokers on those two axes. Public, Scalable Capital and Kraken were added later, and Aries on 2026-12-26. This is not investment advice, and the wiki does not rank brokers. For which brokers have an MCP server and which let an AI agent paper trade, see [Which brokers have an MCP server, and which let an AI agent paper trade?](../analyses/brokers-mcp-and-paper-trading.md).

## Which brokers let AI agents trade, and who approves each order?

Each row stands on its own. "Unknown" means no cited source confirms the value.

| Provider | Default path | Optional or second path | Guardrail enforced by | Paper or sandbox for agents | Sources |
|---|---|---|---|---|---|
| [Alpaca](../providers/alpaca.md) | No broker-side approval documented, so approval has to live in your agent or client | Paper endpoint for testing | Your client | Yes: a separate [paper trading](../glossary.md#paper-trading) endpoint with a $100K simulated balance; the local server defaults to paper trading | [^al-05][^al-03][^al-01][^al-09] |
| [Aries](../providers/aries.md) | Order tools ask the AI to show you each order and wait for your OK; Aries calls this a prompted action, not an enforced approval | Client permission rules, such as Claude Code's `ask` rule, which Aries says are a client setting, not a broker-side check | Your client | Yes: an Aries simulation account, for eligible accounts; the account ID in each order decides whether the live or the simulation account trades | [^ar-01][^ar-04][^ar-03][^ar-05] |
| [Coinbase](../providers/coinbase.md) | Agent trades in the portfolios you pick at sign-in, which can include the main account | Dedicated portfolio (spot crypto only); Coinbase-enforced limits on trade size, 24-hour volume and loss (auto-stop) | Broker for portfolio scope and limits; per-order approval depends on the client, and the official ChatGPT plugin shows Coinbase confirmation cards | unknown | [^cb-03][^cb-07][^cb-01][^cb-10][^cb-09] |
| [Interactive Brokers](../providers/interactive-brokers.md) | AI Integration: you review and submit every instruction | Autonomous Trading in a funded [AI Partition](../glossary.md#ai-partition), for eligible accounts | Broker | unknown | [^ib-01][^ib-07][^ib-06] |
| [Kraken](../providers/kraken.md) | The MCP server runs locally on your machine and asks you to approve each order, withdrawal or transfer | Starting it with `--allow-dangerous` turns that prompt off | Your local server; a client that cannot show the prompt gets none, so your AI client's tool-approval setting is the only check | Yes: `paper` (spot) and `futures-paper` services run against live prices with no authentication | [^kr-01][^kr-02] |
| [Public](../providers/public.md) | Trades through the hosted MCP are real orders; Public says to review the preflight details before confirming | Dedicated accounts for MCP connections are optional | Whether the hosted server enforces the confirmation is unknown | No: all orders are live | [^pu-02][^pu-06][^pu-01] |
| [Robinhood](../providers/robinhood.md) | Agent trades in a separate agentic account; Trade approvals off by default for MCP accounts | Turn on Trade approvals to confirm each order | Broker | unknown | [^rh-01][^rh-04] |
| [Scalable Capital](../providers/scalable-capital.md) | Orders need the Full access level; a preview does not place an order, and the agent cannot place one without your renewed, explicit confirmation | Lower access levels let the agent read or manage watchlists, with no orders | Broker | unknown | [^sc-02][^sc-03] |
| [Webull](../providers/webull.md) | Cloud MCP: you confirm each trade in the Webull app | Local OpenAPI MCP: direct orders with local limits | Broker (Cloud); your server (local) | Local OpenAPI MCP defaults to the [UAT](../glossary.md#uat) [sandbox](../glossary.md#sandbox); Cloud MCP: unknown | [^wb-07][^wb-03] |

## What can the agent see at the five launch brokers?

The agent's read access differs by broker. Each row stands on its own.

| Provider | Read scope | Sources |
|---|---|---|
| Robinhood | All Robinhood accounts, positions, balances and order history | [^rh-01] |
| Coinbase | Portfolios selected on the approval screen | [^cb-03] |
| Webull | Account info, portfolio and watchlists (Cloud) | [^wb-02] |
| Interactive Brokers | Portfolio analysis and account data through the connector | [^ib-01] |
| Alpaca | Account, orders, positions, portfolio and market data | [^al-03] |

## What about brokers that are not in the table?

The wiki has no provider page for them, so most values are unknown. Two have notes on the [overview](../overview.md#who-has-official-agent-access):

- **tastytrade** documents a self-hosted MCP only, with no tastytrade-hosted endpoint. It defaults to production, and a read-only mode is available.[^tt-03][^tt-04]
- **Charles Schwab** is reported to block agents that log in on clients' behalf and any agent that moves money, while it pilots its own MCP server with Claude for select clients.[^bl-04][^bl-06][^bl-05]

## How did we compare them?

We read each provider's own documentation, announcements and code repositories. Every cell comes from those pages or from the provider page that cites them. Where they say nothing, the cell says unknown. The wiki does not give a ranking, because no cited source supports one. For every field, see [Trading](../trading.md#compare-every-broker) and each provider page.

## Frequently asked questions

### Which brokers let AI agents trade?

Nine publish an official MCP server for AI agents: Alpaca, Aries, Coinbase, Interactive Brokers, Kraken, Public, Robinhood, Scalable Capital and Webull.[^al-02][^ar-01][^cb-01][^ib-01][^kr-01][^pu-01][^rh-01][^sc-01][^wb-02] They differ on who approves each order, which the first table shows.

### Who approves an AI agent's trades?

It depends on the broker. Robinhood limits the agent to a separate account you fund, and per-order approval is an optional toggle.[^rh-01][^rh-04] With Webull's Cloud MCP you confirm each trade in the Webull app.[^wb-07] At Interactive Brokers the AI drafts instructions you review and submit by default.[^ib-01][^ib-07] Alpaca documents no broker-side approval.[^al-05][^al-03] Aries's order tools ask the AI to show you each order first, but Aries says that is a prompted action, not an enforced approval, and that whether it happens depends on the client and its settings.[^ar-04]

### Is it safe to let an AI agent trade?

The wiki cannot say whether a setup is safe for you. It shows who has to say yes and who enforces it. Broker-side approval cannot be skipped by switching clients, but client-side approval can: Coinbase documents one client that previews and asks before ordering while another orders in one turn, against the same server.[^cb-01] Kraken's prompt lives in the local server,[^kr-01] and whether Public's hosted server enforces its confirmation is unknown.[^pu-02][^pu-06] This is not investment advice.

### Can I test a trading agent without real money?

Sometimes. Alpaca has a separate paper endpoint with a $100K simulated balance,[^al-01][^al-03] Aries offers paper trading with a simulation account,[^ar-01][^ar-04] and Kraken's paper services run against live prices with no authentication.[^kr-01][^kr-02] Webull's local OpenAPI MCP defaults to the UAT sandbox; a sandbox for its Cloud MCP is unknown.[^wb-03] Public has no paper mode.[^pu-06] For Robinhood, Coinbase, Interactive Brokers and Scalable Capital, a paper option for agents is unknown.

## Sources

[^al-02]: [GitHub - alpacahq/alpaca-mcp-server: Alpaca’s official MCP Server lets you trade stocks, ETFs, crypto, and options, run data analysis, and build strat](../sources/al-02.md). Alpaca (GitHub), official, retrieved 2026-11-19.
[^ar-01]: [One MCP for Stocks, Options, and Prediction Markets (Aries MCP)](../sources/ar-01.md). Aries (Finance.dev docs), official, retrieved 2026-12-26.
[^cb-01]: [Coinbase MCP - Coinbase Developer Documentation](../sources/cb-01.md). Coinbase Developer Platform, official, retrieved 2026-11-12.
[^ib-01]: [Interactive Brokers AI Hub](../sources/ib-01.md). Interactive Brokers, official, retrieved 2026-11-12.
[^kr-01]: [MCP server - Kraken docs](../sources/kr-01.md). Kraken, official, retrieved 2026-11-19.
[^pu-01]: [Public MCP Server for trading on AI platforms](../sources/pu-01.md). Public.com, official, retrieved 2026-11-19.
[^rh-01]: [Onboarding an external agent - Robinhood](../sources/rh-01.md). Robinhood, official, retrieved 2026-11-19.
[^sc-01]: [How do I connect to Scalable MCP? - Scalable Capital Help Center](../sources/sc-01.md). Scalable Capital Help Center, official, retrieved 2026-11-19.
[^wb-02]: [Webull Cloud MCP Server - Webull API](../sources/wb-02.md). Webull Developer, official, retrieved 2026-11-19.
[^al-05]: [GitHub - alpacahq/cli: CLI for Trading API · GitHub](../sources/al-05.md). Alpaca (GitHub), official, retrieved 2026-11-12.
[^al-03]: [GitHub - alpacahq/agentic: Multi-platform plugin marketplace for Alpaca APIs · GitHub](../sources/al-03.md). Alpaca (GitHub), official, retrieved 2026-11-19.
[^al-01]: [Alpaca - Trade with AI Using Alpaca's MCP Server](../sources/al-01.md). Alpaca, official, retrieved 2026-11-19.
[^al-09]: [Trading API MCP](../sources/al-09.md). Alpaca Docs, official, retrieved 2026-11-19.
[^ar-04]: [MCP Servers for Trading: Which Brokers Have One (Aries guide)](../sources/ar-04.md). Aries (Finance.dev docs), official, retrieved 2026-12-26.
[^ar-03]: [Configure Approval Prompts in Claude Code (Aries guide)](../sources/ar-03.md). Aries (Finance.dev docs), official, retrieved 2026-12-26.
[^ar-05]: [Paper Trading API: Test Orders Without a Second Key (Aries guide)](../sources/ar-05.md). Aries (Finance.dev docs), official, retrieved 2026-12-26.
[^cb-03]: [Coinbase for Agents setup skill (skill.md)](../sources/cb-03.md). Coinbase Developer Platform, official, retrieved 2026-11-12.
[^cb-07]: [Coinbase for Agents: Your AI Agent Can Now Trade and Pay with Coinbase](../sources/cb-07.md). Coinbase, official, retrieved 2026-11-12.
[^cb-10]: [Coinbase for Agents introduces new Agent Controls](../sources/cb-10.md). Coinbase, official, retrieved 2026-11-18.
[^cb-09]: [Coinbase MCP - Coinbase Developer Documentation](../sources/cb-09.md). Coinbase Developer Platform, official, retrieved 2026-11-19.
[^ib-07]: [AI Instructions](../sources/ib-07.md). IBKR Guides, official, retrieved 2026-11-12.
[^ib-06]: [AI-Powered Portfolio Analysis & Trading Tools (IBKR AI Integrations)](../sources/ib-06.md). Interactive Brokers, official, retrieved 2026-11-12.
[^kr-02]: [kraken-cli - Kraken docs](../sources/kr-02.md). Kraken, official, retrieved 2026-11-19.
[^pu-02]: [Connect the Public Hosted MCP Server to Claude, ChatGPT, Codex, Muse, Perplexity, and Grok - AI Trading Setup](../sources/pu-02.md). Public.com API docs, official, retrieved 2026-11-19.
[^pu-06]: [How to Trade Stocks, Options & Crypto Using Claude](../sources/pu-06.md). Public.com, official, retrieved 2026-11-12.
[^rh-04]: [Trading with your agent - Robinhood](../sources/rh-04.md). Robinhood, official, retrieved 2026-12-07.
[^sc-02]: [What can my AI assistant do with the Scalable MCP? - Scalable Capital Help Center](../sources/sc-02.md). Scalable Capital Help Center, official, retrieved 2026-11-19.
[^sc-03]: [How are orders approved and protected when using Scalable MCP? - Scalable Capital Help Center](../sources/sc-03.md). Scalable Capital Help Center, official, retrieved 2026-11-19.
[^wb-07]: [Webull Expands Cloud MCP to Enable AI-Powered Trading Without Coding or Installation](../sources/wb-07.md). Webull / PR Newswire, official, retrieved 2026-11-12.
[^wb-03]: [GitHub - webull-inc/webull-openapi-mcp: Webull OpenAPI MCP · GitHub](../sources/wb-03.md). Webull (GitHub), official, retrieved 2026-11-19.
[^tt-03]: [MCP Server · tastytrade Developer Docs](../sources/tt-03.md). tastytrade Developer Docs, official, retrieved 2026-11-12.
[^tt-04]: [OAuth2 authentication · tastytrade Developer Docs](../sources/tt-04.md). tastytrade Developer Docs, official, retrieved 2026-11-12.
[^bl-04]: [Schwab CEO says firm is blocking rogue AI agents from client accounts  - InvestmentNews](../sources/bl-04.md). InvestmentNews, third-party, retrieved 2026-11-12.
[^bl-06]: [Schwab and JPMorgan are blocking AI agents from moving customer money](../sources/bl-06.md). The Next Web, third-party, retrieved 2026-11-12.
[^bl-05]: [Schwab Announces Platform Enhancements Including MCP Server to Connect Clients’ AI Platforms With Their Schwab Accounts - Charles Schwab](../sources/bl-05.md). Charles Schwab, official, retrieved 2026-11-12.

---

<!-- footer: generated by afr footer; do not edit -->
[Suggest a correction](https://github.com/edyavno/eds-agentic-finance-rails/issues/new?title=Correction%3A%20comparisons%2Flaunch-brokers.md&body=Page%3A%20comparisons%2Flaunch-brokers.md%0A%0AWhat%20is%20wrong%3A%0A%0AWhat%20is%20right%3A%0A%0ASource%20link%20%28official%20page%20preferred%29%3A%0A) (opens a GitHub issue)
