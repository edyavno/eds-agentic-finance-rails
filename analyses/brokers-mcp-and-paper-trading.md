---
type: analysis
title: "Which brokers have an MCP server, and which let an AI agent paper trade?"
summary: Nine brokers publish an official MCP server for AI agents. Alpaca, Aries and Kraken document paper trading for agents, Webull's local MCP defaults to a sandbox, and Public has no paper mode.
page_status: current
last_verified: '2026-12-26'
---

# Which brokers have an MCP server, and which let an AI agent paper trade?

Context: [investing and brokerage](../glossary.md#investing-and-brokerage)

Nine brokers and exchanges publish an official [MCP](../glossary.md#mcp) server that lets an AI agent connect to a trading account: Alpaca, Aries, Coinbase, Interactive Brokers, Kraken, Public, Robinhood, Scalable Capital and Webull.[^al-02][^ar-01][^cb-01][^ib-01][^kr-01][^pu-01][^rh-01][^sc-01][^wb-02] Only some of them document a way for an agent to [paper trade](../glossary.md#paper-trading), that is, to trade with simulated money. Alpaca has a separate paper endpoint,[^al-01][^al-03] Aries offers paper trading with a simulation account,[^ar-01][^ar-04] Kraken has paper services that run against live prices,[^kr-01][^kr-02] and Webull's local OpenAPI MCP defaults to a [sandbox](../glossary.md#sandbox).[^wb-03] Public says all orders are live, with no paper mode.[^pu-06] For Coinbase, Interactive Brokers, Robinhood and Scalable Capital, and for Webull's Cloud MCP, paper trading for agents is unknown.

Who approves each order is covered on [which brokers let AI agents trade, and who approves each order](../comparisons/launch-brokers.md). This is not investment advice, and the wiki does not rank brokers.

## Which brokers have an MCP server for AI agents?

Each row stands on its own. "Unknown" means no cited source confirms the value.

| Provider | Official MCP server | How it runs | Paper trading for agents | Sources |
|---|---|---|---|---|
| [Alpaca](../providers/alpaca.md) | Yes | Hosted Trading MCP, plus a local Trading MCP | Yes: a separate paper endpoint with a $100K simulated balance; the local server defaults to paper trading | [^al-03][^al-01][^al-09] |
| [Aries](../providers/aries.md) | Yes | Hosted MCP | Yes: an Aries simulation account, for eligible accounts; the same connection reaches live and simulation accounts, and the account ID in each order decides which one trades | [^ar-01][^ar-04][^ar-05] |
| [Coinbase](../providers/coinbase.md) | Yes | Remote MCP | unknown | [^cb-01] |
| [Interactive Brokers](../providers/interactive-brokers.md) | Yes | Remote MCP connector | unknown | [^ib-01] |
| [Kraken](../providers/kraken.md) | Yes | Local MCP server that runs on your own machine; no Kraken-hosted endpoint | Yes: `paper` (spot) and `futures-paper` services run against live prices with no authentication | [^kr-01][^kr-02] |
| [Public](../providers/public.md) | Yes | Hosted MCP | No: all orders are live | [^pu-02][^pu-06] |
| [Robinhood](../providers/robinhood.md) | Yes | Remote Trading MCP | unknown | [^rh-01] |
| [Scalable Capital](../providers/scalable-capital.md) | Yes | MCP server | unknown | [^sc-01] |
| [Webull](../providers/webull.md) | Yes | Hosted Cloud MCP, plus a local OpenAPI MCP | Local OpenAPI MCP defaults to the [UAT](../glossary.md#uat) sandbox; Cloud MCP: unknown | [^wb-02][^wb-03] |

Other brokers the wiki mentions:

- **tastytrade** documents a self-hosted MCP only, with no tastytrade-hosted endpoint. It defaults to production, and a read-only mode is available.[^tt-03][^tt-04] The wiki has no provider page for tastytrade, and whether it offers paper trading for agents is unknown.
- **Charles Schwab** is reported to block agents that log in on clients' behalf and any agent that moves money, while it pilots its own MCP server with Claude for select clients.[^bl-04][^bl-06][^bl-05] Paper trading for agents through that pilot is unknown.
- **Safra.** Valor International reports that Safra's brokerage in Brazil is launching Agentic Trader, which lets clients connect their own AI agent over MCP.[^sf-01] No page from Safra about it was found, so whether the MCP is official, and whether paper trading exists, are unknown. See [Safra](../providers/safra.md).

## Which brokers let an AI agent paper trade?

- **Alpaca: yes.** Paper mode starts with $100K in simulated funds.[^al-01] The hosted Trading MCP has a paper-trading twin at `https://paper-api.alpaca.markets/mcp`.[^al-03] The local server defaults to paper trading; live trading needs `ALPACA_PAPER_TRADE=false` and live keys.[^al-09] Alpaca's Trading API plugin is listed in the Grok Build Marketplace; Alpaca calls Grok Build the new name of Cursor. The plugin bundles two hosted MCP servers, `alpaca-trading-paper` for paper trading and `alpaca-trading` for live trading, and both can place orders.[^al-06]
- **Aries: yes.** Paper trading is available with an Aries simulation account, for eligible accounts.[^ar-01][^ar-04] The same connection reaches live and simulation accounts, and the account ID in each order decides which one trades, so Aries says one wrong account ID means a live order.[^ar-05] Aries also says choosing the simulation account in a prompt does not stop a tool call from naming a live account.[^ar-03]
- **Kraken: yes.** The `paper` (spot) and `futures-paper` services run against live prices with no authentication.[^kr-01][^kr-02] Kraken's quickstart set, `kraken-mcp -s market,paper,feedback`, needs no credentials, and no tool in it can trade live or move funds.[^kr-01]
- **Webull: yes for the local MCP, unknown for Cloud MCP.** The local OpenAPI MCP defaults to the UAT sandbox until you set `WEBULL_ENVIRONMENT=prod`.[^wb-03] A paper mode for the Cloud MCP is unknown.
- **Public: no.** Public says placing a trade through the hosted MCP is a real order using real money, and that all orders are live, with no paper trading mode.[^pu-02][^pu-06]
- **Coinbase, Interactive Brokers, Robinhood and Scalable Capital: unknown.** No cited source confirms a paper or sandbox option for agents at these brokers.

## Can I test a trading agent without real money?

Sometimes. Alpaca's paper endpoint, Aries's simulation account, Kraken's paper services and Webull's local sandbox let an agent trade without real money.[^al-01][^ar-01][^kr-01][^wb-03] At Public every order is live.[^pu-06] Where the wiki says unknown, it does not mean the broker has no paper trading; it means no cited source confirms one for agents.

## What is still unknown?

- Paper trading for agents at Coinbase, Interactive Brokers, Robinhood and Scalable Capital.
- A paper mode for Webull's Cloud MCP.
- Paper trading for agents at tastytrade, at Schwab through its MCP pilot, and at Safra.
- Whether Safra's MCP is official, because no page from Safra was found.[^sf-01]

## Frequently asked questions

### Which brokers have an MCP server?

Nine publish an official MCP server for AI agents: Alpaca, Aries, Coinbase, Interactive Brokers, Kraken, Public, Robinhood, Scalable Capital and Webull.[^al-02][^ar-01][^cb-01][^ib-01][^kr-01][^pu-01][^rh-01][^sc-01][^wb-02] tastytrade documents a self-hosted MCP only.[^tt-03] Schwab is piloting its own MCP server with Claude for select clients.[^bl-05]

### Which brokers let an AI agent paper trade?

Alpaca has a separate paper endpoint with a $100K simulated balance,[^al-01][^al-03] Aries offers paper trading with a simulation account,[^ar-01][^ar-04] and Kraken's paper services run against live prices with no authentication.[^kr-01][^kr-02] Webull's local OpenAPI MCP defaults to the UAT sandbox; a sandbox for its Cloud MCP is unknown.[^wb-03] Public has no paper mode.[^pu-06] For Coinbase, Interactive Brokers, Robinhood and Scalable Capital, a paper option for agents is unknown.

### Does Public have paper trading for AI agents?

No. Public says all orders through its hosted MCP are live, with no paper trading mode.[^pu-06] Public Pro, announced on 2026-12-15, is not live yet (waitlist now, first users in early 2027), and its release does not mention paper trading, so for Public Pro it is unknown.[^pu-19]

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
[^al-01]: [Alpaca - Trade with AI Using Alpaca's MCP Server](../sources/al-01.md). Alpaca, official, retrieved 2026-11-19.
[^al-03]: [GitHub - alpacahq/agentic: Multi-platform plugin marketplace for Alpaca APIs · GitHub](../sources/al-03.md). Alpaca (GitHub), official, retrieved 2026-11-19.
[^ar-04]: [MCP Servers for Trading: Which Brokers Have One (Aries guide)](../sources/ar-04.md). Aries (Finance.dev docs), official, retrieved 2026-12-26.
[^kr-02]: [kraken-cli - Kraken docs](../sources/kr-02.md). Kraken, official, retrieved 2026-11-19.
[^wb-03]: [GitHub - webull-inc/webull-openapi-mcp: Webull OpenAPI MCP · GitHub](../sources/wb-03.md). Webull (GitHub), official, retrieved 2026-11-19.
[^pu-06]: [How to Trade Stocks, Options & Crypto Using Claude](../sources/pu-06.md). Public.com, official, retrieved 2026-11-12.
[^al-09]: [Trading API MCP](../sources/al-09.md). Alpaca Docs, official, retrieved 2026-11-19.
[^ar-05]: [Paper Trading API: Test Orders Without a Second Key (Aries guide)](../sources/ar-05.md). Aries (Finance.dev docs), official, retrieved 2026-12-26.
[^pu-02]: [Connect the Public Hosted MCP Server to Claude, ChatGPT, Codex, Muse, Perplexity, and Grok - AI Trading Setup](../sources/pu-02.md). Public.com API docs, official, retrieved 2026-11-19.
[^tt-03]: [MCP Server · tastytrade Developer Docs](../sources/tt-03.md). tastytrade Developer Docs, official, retrieved 2026-11-12.
[^tt-04]: [OAuth2 authentication · tastytrade Developer Docs](../sources/tt-04.md). tastytrade Developer Docs, official, retrieved 2026-11-12.
[^bl-04]: [Schwab CEO says firm is blocking rogue AI agents from client accounts  - InvestmentNews](../sources/bl-04.md). InvestmentNews, third-party, retrieved 2026-11-12.
[^bl-06]: [Schwab and JPMorgan are blocking AI agents from moving customer money](../sources/bl-06.md). The Next Web, third-party, retrieved 2026-11-12.
[^bl-05]: [Schwab Announces Platform Enhancements Including MCP Server to Connect Clients’ AI Platforms With Their Schwab Accounts - Charles Schwab](../sources/bl-05.md). Charles Schwab, official, retrieved 2026-11-12.
[^sf-01]: [Safra lets clients connect their AI agents to its trading platform](../sources/sf-01.md). Valor International, third-party, retrieved 2026-12-15.
[^al-06]: [Live Trading Available On Grok Build: Your Alpaca Account in One Window](../sources/al-06.md). Alpaca, official, retrieved 2026-12-15.
[^ar-03]: [Configure Approval Prompts in Claude Code (Aries guide)](../sources/ar-03.md). Aries (Finance.dev docs), official, retrieved 2026-12-26.
[^pu-19]: [Introducing Public Pro: the first AI-native active trading platform](../sources/pu-19.md). Public (via PR Newswire), official, retrieved 2026-12-17.

---

<!-- footer: generated by afr footer; do not edit -->
[Suggest a correction](https://github.com/edyavno/eds-agentic-finance-rails/issues/new?title=Correction%3A%20analyses%2Fbrokers-mcp-and-paper-trading.md&body=Page%3A%20analyses%2Fbrokers-mcp-and-paper-trading.md%0A%0AWhat%20is%20wrong%3A%0A%0AWhat%20is%20right%3A%0A%0ASource%20link%20%28official%20page%20preferred%29%3A%0A) (opens a GitHub issue)
