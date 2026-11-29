---
type: approval-model
title: "Approval model: per-order confirm"
summary: The agent prepares each order, and a person confirms it in the broker's own app before it reaches the market.
page_status: current
last_verified: '2026-11-20'
---

# Per-order confirm

Context: [investing and brokerage](../glossary.md#investing-and-brokerage)

**What it means:** the agent can build a complete order, but the broker holds it until you confirm it in the broker's app or website.

## Which brokers ask you to confirm each order?

- **Webull Cloud MCP:** each trade needs separate customer confirmation before it can be submitted.[^wb-07] Every Cloud order tool is documented as needing confirmation in the Webull app or desktop.[^wb-02]
- **Coinbase's official ChatGPT plugin:** Coinbase confirmation cards, shown inside ChatGPT, cover placing, editing and cancelling orders and USD–USDC conversions. Coinbase says the custom MCP connection is the option for trading without approving each trade.[^cb-09]
- **Public's self-hosted MCP server (release 0.11.0):** every order tool now asks the user to confirm through MCP elicitation, after a preflight of the exact order. The default mode, `auto`, prompts the user when the client supports elicitation and otherwise relies on the client's own tool-approval prompt; `required` refuses the order if the client cannot prompt, and `off` never prompts.[^pu-11] Whether Public's hosted server has this is unknown.[^pu-11]
- **Robinhood with Trade approvals on:** the agent proposes trades and you review and place them in the app. The setting is off by default for MCP accounts. Robinhood's article said on 2026-11-12 that it was still rolling out; the 2026-11-19 version no longer says so.[^rh-04]
- **[Scalable Capital](../providers/scalable-capital.md):** buy and sell orders need the "Full access" level, and an order preview does not place an order. The agent cannot place an order without your renewed, explicit confirmation.[^sc-03] How that confirmation reaches Scalable is not documented.
- **[Kraken](../providers/kraken.md):** its local MCP server asks you to approve every call to a dangerous tool (order placement, withdrawals, transfers, workspace promotion) through MCP elicitation. Starting the server with `--allow-dangerous` turns this off, and a client that cannot show the prompt relies on its own tool-approval setting.[^kr-01]

## Is a preview in the agent's chat the same as confirming at the broker?

Confirmation does not always happen in the broker's own app. Coinbase's cards appear inside ChatGPT, and the prompts from Public's self-hosted server and Kraken's server appear in your MCP client.[^kr-01]

A dry-run or preview inside the agent's chat is not broker-side confirmation. Coinbase documents that Claude previews and asks before ordering while ChatGPT orders in one turn, against the same server.[^cb-01] Coinbase's official ChatGPT plugin adds its own confirmation cards.[^cb-09] tastytrade's MCP uses a short-lived dry-run token and states that it is not human approval.[^tt-01]

## Do payment agents outside brokers ask for approval too?

Some do. Replit says its Agent waits for the business owner to approve the final total before anything is charged, and that approval checks are enforced in code, not left to the model.[^rp-01] See [Link wallet for agents](../payments/link-wallet-for-agents.md#how-does-replit-agent-buy-with-link). Coinbase's own Advisor says trading happens only with your explicit permission.[^cb-11] See [Coinbase](../providers/coinbase.md#how-is-coinbase-advisor-different-from-an-outside-agent).

[Back to approval models](README.md)

## Sources

[^wb-07]: [Webull Expands Cloud MCP to Enable AI-Powered Trading Without Coding or Installation](../sources/wb-07.md). Webull / PR Newswire, official, retrieved 2026-11-12.
[^wb-02]: [Webull Cloud MCP Server - Webull API](../sources/wb-02.md). Webull Developer, official, retrieved 2026-11-19.
[^cb-09]: [Coinbase MCP - Coinbase Developer Documentation](../sources/cb-09.md). Coinbase Developer Platform, official, retrieved 2026-11-19.
[^pu-11]: [Enforce preflight and user confirmation on every order — 0.11.0 (pull request 19)](../sources/pu-11.md). Public.com (GitHub), official, retrieved 2026-11-18.
[^rh-04]: [Trading with your agent - Robinhood](../sources/rh-04.md). Robinhood, official, retrieved 2026-11-19.
[^sc-03]: [How are orders approved and protected when using Scalable MCP? - Scalable Capital Help Center](../sources/sc-03.md). Scalable Capital Help Center, official, retrieved 2026-11-19.
[^kr-01]: [MCP server - Kraken docs](../sources/kr-01.md). Kraken, official, retrieved 2026-11-19.
[^cb-01]: [Coinbase MCP - Coinbase Developer Documentation](../sources/cb-01.md). Coinbase Developer Platform, official, retrieved 2026-11-12.
[^tt-01]: [GitHub - tastytrade/tastytrade-mcp: MCP server for the tastytrade open API: quotes, positions, balances, and dry-run-gated order flow for LLM agents. ](../sources/tt-01.md). tastytrade (GitHub), official, retrieved 2026-11-12.
[^rp-01]: [Replit Agent can now buy for your business and help you reach customers](../sources/rp-01.md). Replit, official, retrieved 2026-11-20.
[^cb-11]: [Coinbase Advisor](../sources/cb-11.md). Coinbase, official, retrieved 2026-11-20.

---

<!-- footer: generated by afr footer; do not edit -->
[Suggest a correction](https://github.com/edyavno/eds-agentic-finance-rails/issues/new?title=Correction%3A%20approval-models%2Fper-order-confirm.md&body=Page%3A%20approval-models%2Fper-order-confirm.md%0A%0AWhat%20is%20wrong%3A%0A%0AWhat%20is%20right%3A%0A%0ASource%20link%20%28official%20page%20preferred%29%3A%0A) (opens a GitHub issue)
