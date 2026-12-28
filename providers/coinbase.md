---
type: provider
id: coinbase
title: Coinbase
summary: 'Coinbase for Agents: a remote MCP with OAuth for allowlisted clients, or a local CLI with an API key or Coinbase sign-in. Coinbase enforces trade limits, and a dedicated portfolio is optional.'
provider: Coinbase
page_status: current
last_verified: '2026-12-28'
status: official-mcp
can_place_orders: ['yes']
approval_model: [separate-account]
assets: [crypto spot, US derivatives (futures), eligible US equities, x402 payments]
order_types: unknown
auth: OAuth via login.coinbase.com for the remote MCP; Dynamic Client Registration and Client ID Metadata Documents supported, but clients are allowlisted; the local CLI uses a CDP API key or Coinbase sign-in (Device OAuth), which uses the default portfolio
endpoint: https://agents.coinbase.com/mcp
transport: [remote-http, cli]
reads_portfolio: 'yes'
paper_trading: unknown
limits: 'Maximum trade size in USD, a 24-hour volume limit and an auto-stop after a set percentage loss, set in the Coinbase app or on the web and enforced by Coinbase. Amounts are chosen by each user'
notifications: unknown
notes: The dedicated portfolio is optional; the main account can also be used. Isolated agent portfolios are spot-crypto only. Per-order confirmation depends on the AI client and, in ChatGPT, on which Coinbase connection you use.
field_sources:
  status: [cb-01, cb-07]
  can_place_orders: [cb-01]
  approval_model: [cb-01, cb-03, cb-07]
  assets: [cb-01]
  auth: [cb-01, cb-04, cb-19]
  endpoint: [cb-01, cb-04]
  transport: [cb-01]
  reads_portfolio: [cb-01]
  limits: [cb-10, cb-18, cb-19, cb-20]
---

# Coinbase

Context: [investing and brokerage](../glossary.md#investing-and-brokerage), and [shopping and merchant payments](../glossary.md#shopping-and-merchant-payments)

## Can an AI agent trade at Coinbase?

Yes. Coinbase for Agents is a brokerage connection: it lets AI apps trade crypto, equities and derivatives and manage a portfolio. It also lets an agent make [x402](../glossary.md#x402) payments, which is a separate job from placing a trade.[^cb-01] It launched on 2026-06-11 with an [MCP](../glossary.md#mcp) server and a [CLI](../glossary.md#cli). At launch, crypto spot and derivatives were enabled and stocks were described as coming.[^cb-07] The current docs list eligible US stocks.[^cb-01]

There are two ways in: a remote MCP server at `https://agents.coinbase.com/mcp` using [OAuth](../glossary.md#oauth), and a local CLI that uses a CDP [API key](../glossary.md#api-key).[^cb-01] The CLI can also sign in with your Coinbase account instead of an API key.[^cb-19]

The CDP CLI/MCP for the developer platform is a separate product for wallets and payments, not consumer account access.[^cb-05]

## What can an AI agent do at Coinbase?

| Feature | Value | Sources |
|---|---|---|
| Read portfolio | Yes | [^cb-01] |
| Place orders | Yes, with a known limitation on some hosted clients (see below) | [^cb-01] |
| Order types | unknown | |
| Assets | Crypto spot, US derivatives (futures), eligible US equities | [^cb-01] |
| Payments | x402 payments for premium data from a USDC balance | [^cb-01] |
| Limits (size, spend) | Maximum trade size in USD, a 24-hour volume limit and an auto-stop after a set percentage loss, enforced by Coinbase. Trade-size and spend rules were announced as coming soon at launch | [^cb-10][^cb-07] |
| Notifications | unknown | |
| Paper or sandbox | unknown | |

## How does Coinbase's agent connection work?

- **Endpoint:** `https://agents.coinbase.com/mcp`, for example `claude mcp add coinbase --transport http https://agents.coinbase.com/mcp`.[^cb-01]
- **Auth:** OAuth with `login.coinbase.com` as the authorization server.[^cb-04] [Dynamic Client Registration](../glossary.md#dynamic-client-registration) and [Client ID Metadata Documents](../glossary.md#client-id-metadata-documents) are supported, but Coinbase still [allowlists](../glossary.md#allowlist) clients.[^cb-01]
- **[Scopes](../glossary.md#scopes) advertised:** include `mcp:orders:create`, `mcp:trades:create`, `mcp:transfers:create` and `mcp:portfolios:update`.[^cb-04]
- **Account boundary:** you choose which portfolios the agent can reach on the OAuth approval screen.[^cb-03] Isolated agent portfolios are spot crypto only; US derivatives work only in the default portfolio.[^cb-01]
- **CLI:** runs locally with a CDP API key; Coinbase calls it the most reliable way to execute trades across models.[^cb-01] You scope the API key to a chosen portfolio when you create it.[^cb-09]
- **CLI sign-in:** instead of a CDP API key, the CLI can sign in to your Coinbase account with [Device OAuth](../glossary.md#device-oauth). You approve the sign-in in a browser on the same computer or another device. This sign-in uses your default portfolio; to restrict the CLI to a separate spot portfolio, use a CDP API key scoped to that portfolio. Your approved scopes govern what the CLI can do. Running `coinbase env <name> --logout` revokes the sign-in tokens at Coinbase and logs out.[^cb-19]
- **Agent feedback:** official docs have a Send feedback section. They say you or your agent can send feedback about the Coinbase MCP through the `coinbase_feedback_submit` tool, that the team reads submitted feedback every day, that feedback is limited to 2,000 characters or less, and that each user can send up to 6 submissions per day. A tool table on the same page also says submissions are screened. The official docs describe this MCP tool and a local CLI command `coinbase feedback`; they do not document an HTTP path named `/feedback`.[^cb-09]

## What guardrails and risks apply at Coinbase?

| Guardrail | Where it is enforced | Sources |
|---|---|---|
| Dedicated portfolio chosen at sign-in | Server side (broker), optional | [^cb-03][^cb-07] |
| Main account access is also allowed | | [^cb-07] |
| Client allowlisting, including DCR clients | Server side (broker) | [^cb-01] |
| Maximum trade size and 24-hour volume limit | Server side (broker). Announced as "soon" at launch;[^cb-07] documented as available on 2026-11-11. A limit of 0 pauses all agent orders; with no limits set, orders are not capped | [^cb-10][^cb-07][^cb-19] |
| Auto-stop after a set percentage portfolio loss | Server side (broker). The agent stops placing trades until you turn trading back on in the Coinbase app.[^cb-10] You choose a max drop from 1% to 100%; the default is 100%, which turns the stop off. A stopped agent can still view and cancel orders. Raising the max drop or resuming the agent needs [2FA](../glossary.md#2fa) | [^cb-10][^cb-18][^cb-19] |
| Product permissions (crypto, equities, derivatives) | Marked "coming soon" by Coinbase, so not available yet | [^cb-10] |
| Per-order confirmation | Client side. Coinbase documents that Claude previews and asks to confirm, while ChatGPT creates the order in one turn.[^cb-01] The official Coinbase plugin for ChatGPT shows Coinbase confirmation cards instead, and the custom MCP connection trades without per-trade approval | [^cb-09] |
| KYT transaction monitoring on payments | Server side (broker) | [^cb-07] |
| Revoking an agent's access | In your Coinbase account, under Account > Security > Connections. Coinbase says deleting a local skill or clearing a chat is not the same as revoking access | [^cb-09] |
| CLI API key scope | Set when you create the key in the CDP Portal: you select the portfolio the agent trades from and enable Trade and Transfer. Transfer only moves money between your own portfolios and does not allow withdrawals to external addresses. US Derivatives (Futures) only work in your default portfolio, so that portfolio must be in the key's scope for futures | [^cb-09] |
| CLI sign-in with Coinbase account | Server side (broker). Uses the default portfolio and the scopes you approved. `coinbase env <name> --logout` revokes the sign-in tokens | [^cb-19] |
| Read and write permissions | Server side (broker). You approve which tools the agent can use and which portfolios it can reach when you connect it; Coinbase checks on every call | [^cb-19][^cb-20] |
| No withdrawals | Server side (broker). No Coinbase MCP or CLI tool can withdraw crypto or cash; x402 payments to catalog providers are the one exception | [^cb-19] |
| x402 payment limits | Server side (broker). Separate from order spend limits; `coinbase_x402_fetch` pays only catalog resources and their listed recipients | [^cb-20][^cb-19] |

The advertised scopes include transfers, so check which tools your client exposes before connecting a funded account.[^cb-04]

## What are Coinbase's Agent Controls?

Agent Controls are limits you set in the Coinbase app or on the web, from your logged-in account. They run on Coinbase's servers, not inside your agent, so the agent cannot bypass or change them.[^cb-10]

- **Maximum trade size:** a limit in USD for each trade.[^cb-10]
- **24-hour volume limit:** a cap on the total the agent can trade over 24 hours. A trade that would exceed it does not go through.[^cb-10]
- **Auto-stop:** a percentage-loss threshold for a portfolio. If the portfolio falls below it, the agent stops placing trades until you turn trading back on in the Coinbase app.[^cb-10]
- **Product permissions:** a choice of which product categories the agent can trade, such as crypto, equities and derivatives. Coinbase marks this "coming soon".[^cb-10]

Coinbase's post does not say whether auto-stop cancels open orders, so that is unknown.[^cb-10]

### How do the order spend limits work?

You view and edit order spend limits and the automatic stop at [coinbase.com/settings/agents](https://www.coinbase.com/settings/agents).[^cb-19][^cb-20]

- **Defaults:** if you set no limits, orders are not capped by Agent Controls. Standard exchange product limits and account balance or margin requirements still apply. Setting a limit to 0 pauses all agent orders.[^cb-19]
- **What they cover:** new orders, edits that change an order's size, price or stop price, and orders placed through ChatGPT confirmation cards. They apply to spot, futures, equities and international derivatives orders.[^cb-19]
- **What they do not cover:** closing a position, take-profit and stop-loss exits attached to an order, converting between assets, and transfers between your own portfolios. Cancelling an order is never blocked by the spend limits or the automatic stop.[^cb-19]

### How does the automatic stop work?

Coinbase's 2026-12-17 changelog describes the automatic stop in more detail. You choose a max drop from 1% to 100%. The default is 100%, which the settings page shows as **No limit**, so the automatic stop is off until you choose a lower value.[^cb-18][^cb-19]

- **Tracking:** one setting applies to every agent you connect, but Coinbase tracks each agent separately. Before certain actions, Coinbase checks the portfolio's dollar value and records the highest value seen for that agent in that portfolio. If the value has fallen more than your max drop below that high, Coinbase refuses the action and stops that agent in every portfolio. Your other agents and your own trading keep working. All CLI sessions signed in with Device OAuth on the same account count as one agent.[^cb-19]
- **Actions covered:** creating, editing and closing orders, converting between assets, and transfers between your portfolios.[^cb-19]
- **While stopped:** the agent can still list and view orders, cancel orders, and read its controls with `agent_controls_get`. Every other call is refused, including x402 payments.[^cb-19]
- **Changing or resuming:** lowering the max drop does not need 2FA; raising it does. To resume a stopped agent, select **Resume** next to it at coinbase.com/settings/agents. Resuming needs 2FA and clears that agent's recorded highs, so tracking starts again from its next action.[^cb-19]

### Can an agent read its own limits?

Yes. With the `agent_controls_get` tool on the remote MCP, an agent can read its active order limits and x402 payment limits, and whether the automatic stop has paused it. That pause status can also be unknown; Coinbase says to treat unknown as possibly paused.[^cb-19]

## What permissions does Coinbase ask for when you connect an agent?

When you connect an agent, you approve which tools it can use and which portfolios it can reach. Coinbase checks that approval on every call.[^cb-20] Reading balances, orders and prices needs read access. Anything that places orders or moves funds needs write access.[^cb-19]

No Coinbase MCP or CLI tool can withdraw crypto or cash. Transfers move funds only between your own portfolios. The one exception is an x402 payment to a data provider in Coinbase's catalog, within Coinbase's payment limits.[^cb-19]

## What limits apply to Coinbase x402 payments?

Coinbase enforces limits on x402 payments on its servers. These limits are separate from order spend limits and may change over time. Coinbase manages them; the agent can read the active limits with `agent_controls_get`.[^cb-19][^cb-20]

The `coinbase_x402_fetch` tool pays only for resources in the catalog Coinbase selects, which `coinbase_x402_resources` lists. The payment must go to the recipient listed for that resource. An optional `max_amount` can lower the cap for one request, but cannot raise it. It does not set a session or daily budget.[^cb-20][^cb-19] See [x402](../payments/x402.md#where-it-shows-up).

## What does the official ChatGPT plugin change?

Coinbase now offers an official plugin for ChatGPT, available to US Coinbase users. Coinbase confirmation cards cover placing, editing and cancelling orders and USD–USDC conversions. Read-only requests do not use cards, and ChatGPT's own tool permissions are separate.[^cb-09]

Coinbase says a custom MCP connection is the option for automated trading without approving each trade, and the only option that supports x402 and Global Derivatives. The ChatGPT trading integration does not expose x402 tools.[^cb-09]

## How do you connect an agent to Coinbase?

1. Create and fund a dedicated portfolio with only what the agent may use, then pick only that portfolio on the approval screen.[^cb-03]
2. Add the remote MCP in your client, or use the CLI with a CDP API key for terminal agents.[^cb-01]
3. If your agent only previews orders on a hosted client, ask it to execute explicitly or use the CLI, as Coinbase suggests.[^cb-01]
4. Set Agent Controls in the Coinbase app or on the web before you let the agent trade.[^cb-10]

Coinbase publishes an agent-readable [llms.txt](../glossary.md#llmstxt) at `https://docs.cdp.coinbase.com/llms.txt`, which lists Coinbase for Agents materials.[^cb-06]

See [Connect an MCP client](../build/connect-an-mcp-client.md).

## How do I connect Coinbase from my AI app?

Coinbase's docs list ten AI apps that can connect to its remote MCP.[^cb-09] In most of them you add Coinbase from a [connector](../glossary.md#connector) or plugin list and then sign in to your Coinbase account. Coinbase says support is expanding as clients are approved, and that having Dynamic Client Registration alone does not mean a client is available yet.[^cb-09]

| App | How to connect | Sources |
|---|---|---|
| ChatGPT | Two options. Custom MCP: open Plugins, click Add, then Add Custom MCP Server, enter `https://agents.coinbase.com/mcp`, keep OAuth, and sign in. If that option is missing, turn on developer mode in ChatGPT Settings. Coinbase says this is the option for automated trading without approving each trade. Official Coinbase plugin: for US Coinbase users, and it shows Coinbase confirmation cards for orders | [^cb-09] |
| Grok Bot | Click Marketplace, search for Coinbase, click Add, and sign in if prompted. If you already connected Coinbase in Grok, it should also appear in your Grok Bot account. Connectors are account-wide: one added by any Bot is available to all of your Bots, so limit access with a dedicated portfolio | [^cb-09] |
| Grok | Use Coinbase's Connect button, which opens Grok with the setup prompt, then click Connect on the Coinbase card in the reply. Or click Plugins, search for Coinbase, click Add, then Connect | [^cb-09] |
| Muse | Share Coinbase's page or setup guide with Muse and use the setup prompt, then sign in to Coinbase. No CDP API key is needed | [^cb-09] |
| Hermes | In the Hermes Agent app, click Capabilities, open the Connectors tab, search for Coinbase, pick Coinbase Agents and click Connect, then sign in | [^cb-09] |
| Supertake | On supertake.com, open Settings, scroll to Trading, click Connect on Coinbase, and follow the tooltip to turn on equities. Then sign in to Coinbase | [^cb-09] |
| Perplexity Computer | Use Coinbase's Connect button, or click Customize, search Connectors for Coinbase, and click Add Connector. Then sign in | [^cb-09] |
| Claude | Use Coinbase's one-step add button, or click Customize, open Connectors, click + then Add custom connector, and enter `https://agents.coinbase.com/mcp`. Then sign in | [^cb-09] |
| Claude Code | Run `claude mcp add coinbase --transport http https://agents.coinbase.com/mcp`, start Claude, run `/mcp`, and choose coinbase, then Authenticate | [^cb-09] |
| Codex CLI | Run `codex mcp add coinbase --url https://agents.coinbase.com/mcp` and sign in. If the browser does not open, run `codex mcp login coinbase` | [^cb-09] |

Coinbase's steps for ChatGPT, Hermes, Supertake and Claude say to choose which portfolios the agent can reach on the approval screen.[^cb-09] Coinbase's general advice is to create a separate portfolio first, fund it with only what you are willing to risk, and scope the agent's access to it.[^cb-09]

On hosted chat clients, high-reasoning and extended-thinking modes sometimes draft an order but stop short of placing it. Coinbase suggests asking the agent to place the order explicitly, or using the CLI.[^cb-09] For an app that is not on the list, Coinbase points to the CLI.[^cb-09]

To disconnect, revoke the connection at Coinbase under Account > Security > Connections. Deleting a local skill or clearing a chat does not revoke access.[^cb-09] For Grok Bot, see also [Can Grok Bot connect to Coinbase?](../personal-money/grok-bot.md#can-grok-bot-connect-to-coinbase)

## How is Coinbase Advisor different from an outside agent?

Coinbase has two separate AI products. This page's other sections are about outside agents you connect to your account. Coinbase Advisor is Coinbase's own AI inside its app.

- **What it is.** Coinbase calls Advisor an AI-powered, SEC-registered investment advisor inside the Coinbase app, rolling out first to Coinbase One members in the US.[^cb-12] Its page says early access is exclusively through Coinbase One, and that during the beta it is available to select users and otherwise to select Coinbase One subscribers at no additional cost, with fees for underlying Coinbase products still applying.[^cb-11]
- **Who runs it.** Coinbase says Advisor is provided by Coinbase Advisors, LLC, registered with the US Securities and Exchange Commission as an investment adviser and with the US Commodity Futures Trading Commission as a commodity trading advisor.[^cb-11]
- **Approval.** Coinbase says Advisor does not trade on your behalf. It describes a non-discretionary tool where trading is only done with your explicit permission, and you review, edit and authorize every action.[^cb-11]
- **Scope.** Coinbase says the beta supports spot crypto, derivatives, equities, automated dollar cost averaging strategies and USDC Lending, and that prediction markets are being built.[^cb-11]
- **How it differs.** Advisor is Coinbase's own advisor and is not one of the outside AI apps in the connection table above. Outside agents connect through Coinbase for Agents, where the limits are Agent Controls that Coinbase enforces on its servers.[^cb-12][^cb-10] Coinbase's own launch post describes Coinbase for Agents separately, as a way to let any AI agent execute strategies on your portfolio within boundaries you set.[^cb-12]
- **Caveats Coinbase gives.** Coinbase says outputs are limited and may be inaccurate or incomplete, that Advisor cannot replace your judgment, and that outcomes cannot be guaranteed.[^cb-11] It says it may use conversational data to improve models over time.[^cb-11]

The launch post is dated 2026-06-16.[^cb-12] The Advisor page itself is undated. The wiki has not read Advisor's terms or how it handles the account permissions that outside agents use, so those are unknown.

## What is Coinbase Wallet MCP?

Wallet MCP is a second, separate way in. It connects an agent to a [self-custody wallet](../glossary.md#self-custody-wallet) (Coinbase Wallet) instead of a Coinbase account. Coinbase announced it on 2026-11-28.[^cb-14]

- **What an agent can do.** Check balances and recent activity, trade and send tokens (plus perps and prediction markets in eligible regions), find and pay for [x402](../glossary.md#x402) services such as data providers, and use onchain apps through extensions, but only from your main balance.[^cb-14]
- **Two ways to approve.** In approval mode, the agent prepares an action for your main wallet, and you review and sign it through an approval link. In agent-wallet mode, a separate wallet with its own balance and an expiring signing grant lets the agent act within spending limits you save, without control of your main wallet.[^cb-15] The blog says you can set daily limits and disconnect the agent at any time.[^cb-14]
- **Limits.** You must save a spending limit before the agent can spend on its own; there is no starter allowance. The limit is in US dollars over a rolling 24-hour window and is shared across tools, apps and supported chains. Sends, token approvals, swaps and x402 payments count against it.[^cb-15]
- **Topping up.** Moving USDC or ETH on Base from your main wallet to the agent wallet needs your signature through an approval link. The default cap is $100 equivalent per request.[^cb-15]
- **Connecting.** The server is `https://wallet-mcp.coinbase.com`, added as a custom connector with OAuth sign-in. Coinbase's setup guide covers Claude, ChatGPT, Perplexity, Claude Code, Codex, Cursor and Hermes.[^cb-15][^cb-14]
- **Responsibility.** Coinbase's legal note says AI agents may fail and that you assume full responsibility for your agent's trades.[^cb-14]
- **Local Agent Wallet.** Coinbase also documents a third, experimental mode. The agent creates its own wallet from a new [private key](../glossary.md#private-key) stored on your computer. It signs its own transactions, with no Coinbase Wallet sign-in and no approval for each transaction. You cannot set a spending limit in this mode; Coinbase applies only [rate limits](../glossary.md#rate-limit) per wallet address. Coinbase does not store, secure or recover the key. It warns that any command running as your user, including one caused by [prompt injection](../glossary.md#prompt-injection), can read the key and sign transactions, and advises funding the wallet only with an amount you are willing to lose.[^cb-21]

Fees and the regions where the agent wallet is available are unknown.

## Which AI apps trade the most on Coinbase?

On 2026-11-21 Coinbase posted its own chart of where Coinbase for Agents trading comes from, in a 15-second video.[^cb-13] It is Coinbase's own figure; the wiki has not checked it against any other data.[^cb-13] Shares are of [notional trading volume](../glossary.md#notional-volume) by [LLM client](../glossary.md#llm-client). Labels are as Coinbase shows them. The table is ordered by share.[^cb-13]

| Rank | AI app | Share of notional volume | Sources |
|---|---|---|---|
| 1 | Grok Bot | 40.4% | [^cb-13] |
| 2 | Grok | 16.4% | [^cb-13] |
| 3 | Claude | 14.9% | [^cb-13] |
| 4 | Custom CLI | 12.8% | [^cb-13] |
| 5 | ChatGPT | 10.1% | [^cb-13] |
| 6 | Muse | 2.1% | [^cb-13] |
| 7 | Other | 1.8% | [^cb-13] |
| 8 | Claude Code | 1.5% | [^cb-13] |

The shares add up to 100%.[^cb-13]

| Field | Details | Sources |
|---|---|---|
| Title | "WHERE COINBASE FOR AGENTS TRADERS COME FROM" | [^cb-13] |
| Footnote | "% of notional trading volume by LLM client, 11/09 - 11/15" | [^cb-13] |
| Period | 11/09 - 11/15 (the video does not show a year; 2026 is inferred from the post date) | [^cb-13] |
| Source | Coinbase's official X post and the video attached to it | [^cb-13] |
| Unknown | Dollar totals; earlier weeks; what "Custom CLI", "Muse" and "Other" cover | [^cb-13] |

Coinbase's post says Grok Bot is the most popular AI agent on Coinbase "for now", that Claude, ChatGPT and custom setups are catching up fast, and that volume on Coinbase for Agents keeps hitting all-time highs.[^cb-13] The post gives no earlier weeks to compare, so how fast any share is changing is unknown.

## How do Coinbase for Agents users split spot and derivatives trading?

On 2026-12-04 Coinbase's developer account posted a second chart, this one of [spot](../glossary.md#spot-trading) versus [derivatives](../glossary.md#derivatives) trading per user, by AI app.[^cb-17] It is Coinbase's own chart; the wiki has not checked it against any other data.[^cb-17] Coinbase says "Derivatives" here means futures and perps.[^cb-17]

Both axes are multiples of the overall average user on a log scale, so 1x is the average.[^cb-17] The chart prints no number for any app. The table below says only where each app sits against the average, as read from the image; exact multiples are unknown.[^cb-17]

| AI app | Spot trading per user | Derivatives trading per user | Sources |
|---|---|---|---|
| Claude Code | Above average | Above average, the highest on the chart | [^cb-17] |
| Claude | Below average | Above average | [^cb-17] |
| Codex | Below average | Above average | [^cb-17] |
| Muse | Below average | Above average | [^cb-17] |
| Grok Bot | A little above average | About average | [^cb-17] |
| Grok | Above average | Below average | [^cb-17] |
| Custom CLI | Above average | Below average | [^cb-17] |
| ChatGPT | Below average | Below average | [^cb-17] |
| Perplexity | Below average | Below average | [^cb-17] |

Coinbase's post says Claude Code users trade everything, and a lot of it; Claude, Codex and Muse traders go for derivatives; and Grok Bot, Grok and Custom CLI traders lean spot.[^cb-17] The post uses the word "harness" for the AI app.[^cb-17] The chart's data period is 8/24 to 11/30, with no year shown. That is a different period from the 11/09 - 11/15 shares above, so the two charts should not be set side by side as one trend.[^cb-17][^cb-13]

## What is still unknown about Coinbase?

- Order types: unknown.
- Whether auto-stop cancels open orders, and when product permissions arrive: unknown.[^cb-10]
- [Paper trading](../glossary.md#paper-trading) for the consumer agent product: unknown. A news report's "separate sandbox" describes running the agent outside the main account, which reads like the isolated portfolio rather than paper trading.[^cb-08]
- Agent terms of use: not yet reviewed here.
- Advisor's terms, its price after the beta, and countries beyond the US: unknown.[^cb-11]
- The exact multiples behind the spot and derivatives chart, the number of users per app, and the year of its 8/24 to 11/30 period (2026 is inferred from the post date).[^cb-17]
- Dollar totals behind the 11/09 - 11/15 shares, the year shown on the chart (2026 is inferred), and shares for any other week.[^cb-13]
- Plan, country and workspace availability for most of the ten listed apps: unknown. Coinbase says only that the official ChatGPT plugin is currently for US Coinbase users, and that availability also depends on your ChatGPT account and workspace.[^cb-09]

Every fact on this page links to a source card; "unknown" means no source we cite confirms it.

## What changed on this page?

- 2026-12-28: Added details on the automatic stop and order spend limits, the tool an agent uses to read its limits, x402 payment controls, permissions approved at connection, CLI sign-in with a Coinbase account, and Wallet MCP's Local Agent Wallet mode.[^cb-18][^cb-19][^cb-20][^cb-21]
- 2026-12-07: Added Coinbase's 2026-12-04 chart of spot and derivatives trading per user, by AI app, next to the 11/09 - 11/15 shares.[^cb-17]
- 2026-12-04: Added Wallet MCP, which connects an agent to a self-custody Coinbase Wallet, with per-transaction approval or a separate agent wallet with spending limits.[^cb-14][^cb-15]
- 2026-11-21: Added Coinbase's own chart of which AI apps trade the most on Coinbase for Agents, 11/09 - 11/15.[^cb-13]
- 2026-11-20: Added how Coinbase Advisor, Coinbase's own AI, differs from outside agents.[^cb-11][^cb-12]
- 2026-11-19: Added how to connect Coinbase from each of the ten listed AI apps, how to revoke access, and the limits on a CLI API key.[^cb-09]
- 2026-11-18: Added Coinbase's Agent Controls (trade size, 24-hour volume, auto-stop) and the official ChatGPT plugin's confirmation cards.[^cb-10][^cb-09]
- 2026-11-14: Cited the official CDP docs llms.txt index.[^cb-06]
- 2026-11-13: Added the official `coinbase_feedback_submit` feedback tool, from Coinbase MCP docs.[^cb-09]
- 2026-11-12: First version of this page.

## Sources

[^cb-01]: [Coinbase MCP - Coinbase Developer Documentation](../sources/cb-01.md). Coinbase Developer Platform, official, retrieved 2026-11-12.
[^cb-07]: [Coinbase for Agents: Your AI Agent Can Now Trade and Pay with Coinbase](../sources/cb-07.md). Coinbase, official, retrieved 2026-11-12.
[^cb-19]: [Coinbase MCP - Coinbase Developer Documentation](../sources/cb-19.md). Coinbase Developer Platform, official, retrieved 2026-12-28.
[^cb-05]: [CDP MCP - Coinbase Developer Documentation](../sources/cb-05.md). Coinbase Developer Platform, official, retrieved 2026-11-12.
[^cb-10]: [Coinbase for Agents introduces new Agent Controls](../sources/cb-10.md). Coinbase, official, retrieved 2026-11-18.
[^cb-04]: [Coinbase for Agents MCP: OAuth protected-resource metadata](../sources/cb-04.md). Coinbase (endpoint metadata), official, retrieved 2026-11-12.
[^cb-03]: [Coinbase for Agents setup skill (skill.md)](../sources/cb-03.md). Coinbase Developer Platform, official, retrieved 2026-11-12.
[^cb-09]: [Coinbase MCP - Coinbase Developer Documentation](../sources/cb-09.md). Coinbase Developer Platform, official, retrieved 2026-11-19.
[^cb-18]: [Changelog - Coinbase Developer Documentation](../sources/cb-18.md). Coinbase Developer Platform, official, retrieved 2026-12-28.
[^cb-20]: [Let Your Agent Pay - Coinbase Developer Documentation](../sources/cb-20.md). Coinbase Developer Platform, official, retrieved 2026-12-28.
[^cb-06]: [Coinbase Developer Platform docs llms.txt](../sources/cb-06.md). Coinbase Developer Platform, official, retrieved 2026-11-12.
[^cb-12]: [System Update: Take control of your money with Coinbase](../sources/cb-12.md). Coinbase, official, retrieved 2026-11-20.
[^cb-11]: [Coinbase Advisor](../sources/cb-11.md). Coinbase, official, retrieved 2026-11-20.
[^cb-14]: [Coinbase for Agents adds support for self-custody wallets](../sources/cb-14.md). Coinbase, official, retrieved 2026-12-04.
[^cb-15]: [Wallet MCP (Coinbase Developer Documentation)](../sources/cb-15.md). Coinbase Developer Platform, official, retrieved 2026-12-04.
[^cb-21]: [Wallet MCP (Coinbase Developer Documentation)](../sources/cb-21.md). Coinbase Developer Platform, official, retrieved 2026-12-28.
[^cb-13]: [Coinbase on X: "Which AI agent is the most popular on Coinbase?" (with video chart)](../sources/cb-13.md). Coinbase (@coinbase on X), official, retrieved 2026-11-21.
[^cb-17]: [Coinbase Developer Platform on X: "Agentic trading varies by harness." (spot vs. derivatives chart)](../sources/cb-17.md). Coinbase Developer Platform (@CoinbaseDev on X), official, retrieved 2026-12-07.
[^cb-08]: [Coinbase’s new tool can help agents trade and pay for premium research - TechCrunch](../sources/cb-08.md). TechCrunch, third-party, retrieved 2026-11-12.

---

<!-- footer: generated by afr footer; do not edit -->
[Suggest a correction](https://github.com/edyavno/eds-agentic-finance-rails/issues/new?title=Correction%3A%20providers%2Fcoinbase.md&body=Page%3A%20providers%2Fcoinbase.md%0A%0AWhat%20is%20wrong%3A%0A%0AWhat%20is%20right%3A%0A%0ASource%20link%20%28official%20page%20preferred%29%3A%0A) (opens a GitHub issue)
