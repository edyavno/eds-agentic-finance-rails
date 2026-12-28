---
type: rail
title: Local MCP servers and CLIs
summary: Self-run MCP servers and CLIs authenticate with API keys you hold, so their guardrails are only as strong as your local setup.
page_status: current
last_verified: '2026-12-28'
---

# Local MCP servers and CLIs

Context: [investing and brokerage](../glossary.md#investing-and-brokerage)

Some providers publish servers or [CLIs](../glossary.md#cli) you run locally with API credentials.

| Provider | Local option | Credentials | Safety defaults | Sources |
|---|---|---|---|---|
| Alpaca | Trading [MCP](../glossary.md#mcp) v2 ([stdio](../glossary.md#stdio)) and CLI | [API key](../glossary.md#api-key) and secret | Tool filtering with `ALPACA_TOOLSETS`; CLI has no confirmation prompts | [^al-02][^al-05] |
| Webull | [OpenAPI](../glossary.md#openapi) MCP and CLI (alpha) | App Key and App Secret, [2FA](../glossary.md#2fa) | [UAT](../glossary.md#uat) [sandbox](../glossary.md#sandbox) by default; notional, quantity and symbol limits | [^wb-03][^wb-05] |
| Coinbase | CLI | CDP API key, or Coinbase account sign-in with [Device OAuth](../glossary.md#device-oauth) | API key scoped to chosen portfolios. Device OAuth uses the default portfolio; to restrict the CLI to a separate spot portfolio, use a scoped API key. `coinbase env <name> --logout` revokes the Device OAuth sign-in tokens | [^cb-01][^cb-19] |
| Public | Self-hosted MCP server (`publicdotcom-mcp-server`) | Not stated in the cited release notes | Release 0.11.0: optional per-order quantity and value limits in environment variables, a preflight of the exact order, and user confirmation (`auto`, `required` or `off`); `PUBLIC_COM_READ_ONLY=true` removes every tool not marked read-only | [^pu-11] |
| tastytrade | Self-hosted MCP only | [OAuth](../glossary.md#oauth)2 [refresh token](../glossary.md#refresh-token) in env vars | Defaults to production; read-only mode available | [^tt-03][^tt-04] |

A newsroom post describes real-time quotes, option chains with [Greeks](../glossary.md#greeks), single- and multi-leg orders, and [preflight](../glossary.md#preflight) cost estimates.[^tt-02]

Some banks host the MCP connection themselves instead of a local server. LHV in Estonia lets customers connect Claude, ChatGPT or any MCP app to their accounts; the assistant prepares payments and orders for shares, bonds and cryptocurrencies, and the customer confirms each one in the LHV app.[^lh-01] See [LHV AI](../personal-money/lhv.md).

Up, an Australian bank, launched Up MCP on 2026-11-30. It is an optional connection that lets customers link eligible accounts to ChatGPT or Claude; Up says it is read-only and "cannot transfer money, make payments, change account settings or take action on a customer's behalf", and access can be revoked at any time in the Up app.[^up-01] See [Banks and outside agents](../personal-money/banks-and-outside-agents.md#what-do-banks-offer-their-own-customers-for-ai-tools).

BTG Pactual, a Brazilian bank, began a phased release on 2026-12-14 of a hosted MCP connection that lets clients link investment, business and bank accounts to ChatGPT, Claude and Grok. News reports say it only reads information and that the client must give express authorization and can revoke it at any time.[^bt-01][^bt-02] No BTG page was found. See [Banks and outside agents](../personal-money/banks-and-outside-agents.md#what-do-banks-offer-their-own-customers-for-ai-tools).

Valor International reported on 2026-12-04 that Safra's brokerage in Brazil is launching Agentic Trader, which lets clients connect their own AI agent over MCP to check portfolios, balances and quotes and to start buy and sell orders on B3. Valor says every transaction must be confirmed on internet banking or in the mobile app. No Safra page was found.[^sf-01] See [Safra](../providers/safra.md).

## What should builders watch for with local servers?

- Never expose a local server to the internet. Alpaca warns its package has no remote auth.[^al-02]
- Check the default environment. Webull defaults to sandbox;[^wb-03] tastytrade defaults to production.[^tt-03] Webull publishes OpenAPI agent skills for its CLI, with configurable risk controls.[^wb-04]
- Limits set in [environment variables](../glossary.md#environment-variables) can be changed by anything that can edit that environment. Public's 0.11.0 limits work this way: the model cannot change them from the chat, but they are only as strong as your local setup.[^pu-11]
- Keep agent add-ons up to date, and keep wallet keys away from the agent. TermiX, which offers a "Skills" add-on for agents ([agent skill](../glossary.md#agent-skill)) and on-chain Quant strategy services, said on 2026-12-06 that it found a security vulnerability in an older version of TermiX Skills and told users to have their agent uninstall it unless it is the latest version. In a separate post it said an attack primarily affected its Quant services, which it paused, and told users to move assets from affected wallets to a secure wallet with a new [seed phrase](../glossary.md#seed-phrase). These are TermiX's own statements. Losses, how the attackers got in, whether the two are linked, and reimbursement are unknown.[^tx-01][^tx-02]
- Prefer a credential for each agent over one shared key. Anthropic's [Workload Authorization Grant](../glossary.md#workload-authorization-grant-wag), in beta since 2026-12-08, gives each agent its own short-lived credential for MCP servers, so one agent can be cut off without replacing a shared key. No finance provider in this wiki is named as supporting it.[^cl-05] See [Agent identity](agent-identity.md).
- Public's confirmation mode `off` never prompts, and a client that does not support elicitation under `auto` gets the preflight and limits but no prompt from the server. Public's pull request says nothing had yet run against a real API when it was written.[^pu-11]

## Sources

[^al-02]: [GitHub - alpacahq/alpaca-mcp-server: Alpaca’s official MCP Server lets you trade stocks, ETFs, crypto, and options, run data analysis, and build strat](../sources/al-02.md). Alpaca (GitHub), official, retrieved 2026-11-19.
[^al-05]: [GitHub - alpacahq/cli: CLI for Trading API · GitHub](../sources/al-05.md). Alpaca (GitHub), official, retrieved 2026-11-12.
[^wb-03]: [GitHub - webull-inc/webull-openapi-mcp: Webull OpenAPI MCP · GitHub](../sources/wb-03.md). Webull (GitHub), official, retrieved 2026-11-19.
[^wb-05]: [GitHub - webull-inc/webull-openapi-cli · GitHub](../sources/wb-05.md). Webull (GitHub), official, retrieved 2026-11-12.
[^cb-01]: [Coinbase MCP - Coinbase Developer Documentation](../sources/cb-01.md). Coinbase Developer Platform, official, retrieved 2026-11-12.
[^cb-19]: [Coinbase MCP - Coinbase Developer Documentation](../sources/cb-19.md). Coinbase Developer Platform, official, retrieved 2026-12-28.
[^pu-11]: [Enforce preflight and user confirmation on every order — 0.11.0 (pull request 19)](../sources/pu-11.md). Public.com (GitHub), official, retrieved 2026-11-18.
[^tt-03]: [MCP Server · tastytrade Developer Docs](../sources/tt-03.md). tastytrade Developer Docs, official, retrieved 2026-11-12.
[^tt-04]: [OAuth2 authentication · tastytrade Developer Docs](../sources/tt-04.md). tastytrade Developer Docs, official, retrieved 2026-11-12.
[^tt-02]: [Open API MCP Brings AI to Your tastytrade Account](../sources/tt-02.md). tastytrade, official, retrieved 2026-11-12.
[^lh-01]: [LHV launches agentic payments and investing](../sources/lh-01.md). LHV, official, retrieved 2026-12-11.
[^up-01]: [Introducing Up MCP, a new way to explore your money](../sources/up-01.md). Up, official, retrieved 2026-12-15.
[^bt-01]: [BTG conecta contas ao ChatGPT e transforma o chatbot em “analista” da carteira (BTG connects accounts to ChatGPT and turns the chatbot into a portfolio “analyst”)](../sources/bt-01.md). Exame, third-party, retrieved 2026-12-17.
[^bt-02]: [BTG Pactual lança integração de contas de clientes com ChatGPT, Claude e Grok (BTG Pactual launches integration of client accounts with ChatGPT, Claude and Grok)](../sources/bt-02.md). TI Inside, third-party, retrieved 2026-12-17.
[^sf-01]: [Safra lets clients connect their AI agents to its trading platform](../sources/sf-01.md). Valor International, third-party, retrieved 2026-12-15.
[^wb-04]: [GitHub - webull-inc/webull-openapi-skills · GitHub](../sources/wb-04.md). Webull (GitHub), official, retrieved 2026-11-12.
[^tx-01]: [TermiX on X: "TermiX Security Update — Quant Services Paused"](../sources/tx-01.md). TermiX (@termix_ai on X), official, retrieved 2026-12-07.
[^tx-02]: [TermiX on X: "TermiX Skills Security Alert"](../sources/tx-02.md). TermiX (@termix_ai on X), official, retrieved 2026-12-07.
[^cl-05]: [Workload Authorization Grant (Claude by Anthropic)](../sources/cl-05.md). Anthropic, official, retrieved 2026-12-09.

---

<!-- footer: generated by afr footer; do not edit -->
[Suggest a correction](https://github.com/edyavno/eds-agentic-finance-rails/issues/new?title=Correction%3A%20rails%2Flocal-mcp-and-cli.md&body=Page%3A%20rails%2Flocal-mcp-and-cli.md%0A%0AWhat%20is%20wrong%3A%0A%0AWhat%20is%20right%3A%0A%0ASource%20link%20%28official%20page%20preferred%29%3A%0A) (opens a GitHub issue)
