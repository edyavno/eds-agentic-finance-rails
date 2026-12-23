---
type: payment
id: stripe
title: Stripe
summary: Stripe offers shared payment tokens, which give a seller scoped, time-limited use of a customer's payment method for agent purchases, plus an official MCP server at mcp.stripe.com.
page_status: current
last_verified: '2026-12-11'
kind: payment-credential
operator: Stripe
agent_can: Grant a seller a shared payment token for a purchase. Separately, call the Stripe API and search Stripe's docs through the Stripe MCP server
user_controls: Each token has usage and expiry limits, such as currency, maximum amount and an expiry window. MCP access is granted on Stripe's OAuth consent page and can be revoked, and Stripe can require you to approve certain MCP actions in the Dashboard
mcp_server: 'yes'
endpoint: https://mcp.stripe.com
availability: Shared payment tokens are in public preview in the US, Canada and select European countries
field_sources:
  operator:
  - pm-08
  - pm-09
  agent_can:
  - pm-08
  - pm-09
  user_controls:
  - pm-08
  - pm-09
  mcp_server:
  - pm-09
  endpoint:
  - pm-09
  availability:
  - pm-08
---

# Stripe

Context: [shopping and merchant payments](../glossary.md#shopping-and-merchant-payments)

Stripe's main agent pieces in the cited sources are shared payment tokens for agent purchases, [agentic tokens](#agentic-tokens-vault-for-agents) for platforms that build their own agent checkout, and an official [MCP](../glossary.md#mcp) server. Stripe also co-maintains [ACP](agentic-commerce-protocol.md).[^pm-07]

## Shared payment tokens

- A shared payment token (SPT) gives a seller scoped access to a customer's payment method for a purchase an agent starts.[^pm-08] See [payment token](../glossary.md#payment-token).
- The agent grants the token to the seller's Stripe profile. Each token has usage and expiry limits.[^pm-08]
- In a [sandbox](../glossary.md#sandbox), a test helper simulates limits an agent might set, such as currency, maximum amount and expiry window.[^pm-08]
- SPTs are in public preview, for agents, customers and sellers in the US, Canada and select European countries.[^pm-08]

## Agentic tokens (Vault for agents)

This is for companies that build their own agent and checkout, not for consumers directly.

On 2026-12-08 Dan Hill, who leads consumer product for Link at Stripe, introduced Vault for agents on his personal X account. He says agent developers can build their own payment experience, with full control over checkout, routing, disputes and refunds, without handling raw card data. Stripe handles card-data security compliance, automatic card updates and getting the card networks' [agentic tokens](../glossary.md#agentic-token). He says it works on its own or alongside Link.[^sp-08] Stripe's docs describe the product as agentic tokens:

- An agentic token is a [network token](../glossary.md#network-token) tied to the agent platform, not to one merchant.[^sp-07]
- Stripe connects to Visa Intelligent Commerce, Mastercard Agent Pay and American Express ACE for the platform. ACE currently needs a direct contract with American Express.[^sp-07]
- The first call registers the card and creates a purchase mandate that describes the approved purchase, merchant and spending limits, with a maximum amount and an expiry time. Each purchase then gets the token and a one-time security code (a cryptogram) for that amount, until the maximum is used up.[^sp-07]
- The first time a card is used with a platform, the card network might ask the customer to verify their identity.[^sp-07]
- It is in private preview for select users, who contact Stripe for access.[^sp-07]

Price and a general availability date are unknown.

## Stripe MCP server

- The server gives AI agents tools to use the Stripe API and search Stripe's docs and support articles.[^pm-09]
- Address: `https://mcp.stripe.com`.[^pm-09]
- Sign-in: [OAuth](../glossary.md#oauth) for clients acting for your Stripe user account, or an agent [API key](../glossary.md#api-key) for autonomous clients. Stripe says to give an agent key only the permissions the client needs.[^pm-09]
- With OAuth you can grant access to live accounts or sandboxes, set permissions for each, and revoke a session in your Stripe settings.[^pm-09]
- Stripe labels the MCP server a public preview. OAuth sessions last at most 14 days: refreshing tokens does not extend a session beyond 14 days from your first authorization, after which you reconnect.[^pm-09]
- **API key deadline.** Stripe's docs say: "Migrate by November 30, 2026. Starting in December, Stripe MCP will stop accepting full-access secret keys and restricted API keys without the Agent tag." Stripe says to replace such keys with new agent API keys or reconnect with OAuth.[^pm-09]
- **Team control.** An administrator can turn MCP access on or off for the whole team in the Dashboard, separately for live mode and sandboxes.[^pm-09]
- **Revoking access.** Your authorized MCP clients appear under OAuth sessions in your user settings; open a client's overflow menu and select Revoke access. An administrator can revoke another team member's sessions, one at a time or with Revoke all, under Team and security. Revoking applies only to the account or organization and the environment (live mode or a sandbox) you are viewing.[^pm-09]
- **Human confirmation.** Before an agent completes certain actions for you, Stripe can require you to review and approve the request in the Dashboard, through a link the agent gives you. This is separate from your MCP client's own tool-approval setting. After you click Approve, you tell the agent to retry. A request you do not approve within 24 hours expires.[^pm-09] The tool list marks sending money from a Treasury account, transfers between Stripe balances and currency conversion as needing human confirmation; the Treasury tools are in public preview.[^pm-09]
- **Stripe's advice.** Turn on your MCP client's tool-approval setting so you can review tool calls before they run, and take care when using the Stripe MCP alongside other servers, to avoid prompt injection attacks.[^pm-09]

### How do I connect Stripe's MCP server from my AI app?

Stripe recommends its agent plugins, which set up the MCP server and Stripe's [agent skills](../glossary.md#agent-skill) and keep them up to date. After installing the Stripe CLI, run `stripe agent setup`, which detects which agents you use.[^pm-09] For manual setup, Stripe gives these steps:[^pm-18]

| App | How to connect | Sources |
|---|---|---|
| Claude Code | Run `claude mcp add --transport http stripe https://mcp.stripe.com/`, then run `/mcp` to sign in with OAuth | [^pm-18] |
| Claude (web and desktop) | Install the official Stripe connector. On Team and Enterprise accounts, an owner must add it to the workspace before members can connect their Stripe accounts | [^pm-18] |
| Codex | Run `codex mcp add stripe --url https://mcp.stripe.com`. The ChatGPT desktop app, Codex CLI and Codex IDE extension share this configuration on your computer | [^pm-18] |
| ChatGPT | Install the official Stripe plugin, then connect your Stripe account and grant permissions in the OAuth window | [^pm-18] |
| Cursor | Use Stripe's Install in Cursor button, or add a `stripe` server with the URL `https://mcp.stripe.com` to `~/.cursor/mcp.json` | [^pm-09] |
| VS Code | Use Stripe's Install in VS Code button, or add the server to `.vscode/mcp.json` in your workspace | [^pm-18] |
| Other apps | Follow your app's MCP setup steps and use `https://mcp.stripe.com` as the server URL | [^pm-18] |

If you have feedback on the MCP server, Stripe asks you to email mcp@stripe.com; the server also has a `send_stripe_feedback` tool.[^pm-09][^pm-18]

## Checkout pages that agents can use (WebMCP)

In a 22 September 2026 engineering post, Stripe says it turned on [WebMCP](../glossary.md#webmcp) on all Stripe Checkout pages. A browser agent can call checkout actions as tools, such as reading the order summary, choosing a payment method or filling in the payment form, instead of working out the page. Stripe says merchants get this without changing their integration.[^sp-10] Stripe's docs list the supported pages as Checkout full page, the embedded form, Elements and the hosted invoice page, and tell agents to fall back to normal browser automation if a tool they need is missing.[^sp-11]

In Stripe's own tests, 60 runs across six models on a made-up store, every agent finished checkout. Agents using WebMCP used 42% fewer tokens, made 38% fewer tool calls and finished 39% faster.[^sp-10] These are Stripe's own figures. Rollout dates by page type are unknown.

## Treasury for agents

This section is about Stripe businesses, not consumer accounts. Stripe says more than 24,000 businesses already use Stripe Treasury for agents with read access to financial data, such as reviewing transactions, building cash flow models and reconciling payments. On 2026-11-19 Stripe said it was adding write access and customizable controls so agents can transfer funds, convert currencies and pay vendors within limits the business sets. Those money-movement capabilities are in public preview.[^pm-30]

A business connects a compatible AI tool, such as Claude or Codex, through Stripe's [MCP](../glossary.md#mcp) server and chooses what the agent can see, which actions it can take, and when a person must approve.[^pm-30]

- If the agent connects through [OAuth](../glossary.md#oauth) as an authorized user, it inherits that user's permissions, and the business must confirm every action that moves money, including a refund or payout.[^pm-30]
- The business can also give an agent its own identity with an agent API key, and set that key's permissions, expiry and rotation. By default, agent-initiated refunds, payouts and outbound transfers still need human approval. The business can change those rules, for example letting an agent process an ACH transfer under $50 automatically.[^pm-30]

## Stripe in Claude Duet

On 2026-12-10 Stripe said three of its products work in Anthropic's [Claude Duet](../personal-money/claude-duet.md), available in preview for businesses on Stripe through the Stripe plugin.[^sp-12]

- **Provisioning.** A new product in the Stripe MCP server. The agent finds, pays for and sets up accounts at software services, starting with Vercel, Supabase, Neon and Squarespace. When a paid service is needed, Duet presents the purchase for approval, and the business can set spending limits per service provider.[^sp-12]
- **Atlas.** Duet guides a founder through forming a US C corporation, LLC or subsidiary, including applying for a tax ID.[^sp-12]
- **Treasury.** Duet can review financial activity and prepare payments, transfers or currency conversions for the business to approve. See [Treasury for agents](#treasury-for-agents).[^sp-12]

Fees for Provisioning and default spending limits are not in the post, so they are unknown.

## Remittances through SukuPay

SukuPay, a Miami company, says in a press release that its remittance agent runs on Stripe: Stripe accepts the sender's debit card and runs the on-ramp, including identity verification, and Privy, a Stripe company, provides the wallet the agent moves funds from with the customer's consent. Funds move in a [stablecoin](../glossary.md#stablecoin) on [Tempo](../glossary.md#tempo). These are SukuPay's claims. See [SukuPay](../personal-money/sukupay.md).[^su-01]

## Issuing for agents

Separately, Stripe documents [Issuing](https://docs.stripe.com/issuing/agents) for agents as a private preview. A business can issue cards and credentials that agents use to buy, with spend controls, real-time authorization and transaction visibility, using Stripe Issuing APIs. Before a purchase, the business can decide what the agent can spend, where, and how much.[^pm-31]

Agents can pay through programmatic checkout, including a scoped [shared payment token](../glossary.md#payment-token) from an Issuing card for flows such as [MPP](../glossary.md#mpp) or Universal Commerce Protocol, or through a browser using virtual card credentials, including a single-use card. Access is by application or by contacting Stripe.[^pm-31]

## OpenRouter credit purchases over MPP

OpenRouter, a service that gives developers access to AI models, documents how an agent can buy OpenRouter credits with the [Machine Payments Protocol](../glossary.md#mpp) (MPP). On 2026-12-22 Stripe posted on X: "New: let your agent buy @OpenRouter credits instantly over the Machine Payments Protocol. Pay with OUSD on @tempo, other stablecoins, or cards."[^sp-13] The post links to OpenRouter's guide.[^or-01]

- **Setup.** An agent can add credits to a personal or organization account and check when they are ready. The account owner selects the account in Management Keys settings. If credit purchases are enabled for the account, the owner can create a Custom key with only Billing Read & Write (`billing:write`) and an expiration. An existing account-level Read and write key, or a Custom key with `billing:write`, can also buy credits. Workspace keys cannot buy credits.[^or-01]
- **Quote.** An unpaid purchase request returns HTTP 402 Payment Required, with one payment challenge for each available payment option. A challenge names the currency and the total charge, including fees. Requesting a quote does not charge you.[^or-01]
- **Tempo.** On [Tempo](../glossary.md#tempo), the agent pays with [OUSD](../glossary.md#ousd), the default [stablecoin](../glossary.md#stablecoin) when offered, or with USDC.e (Bridged USDC) if the quote offers it. The person paying funds the Tempo wallet before the payment command. The Tempo CLI has a `--max-spend` setting for the approved limit, including fees. The guide does not describe a separate approval by a person for each Tempo payment, so whether one is needed is unknown.[^or-01]
- **Card through Link.** The agent can pay by card with Link when the quote offers Stripe and the person paying has a US or Canadian Link account, using the command `link-cli mpp pay`. If Link returns an approval URL, the person paying opens it and approves the charge. See [Link wallet for agents](link-wallet-for-agents.md#can-an-agent-pay-for-openrouter-credits-with-link).[^or-01]
- **Fees and limits.** The default fee is 5% on Tempo, and 5.5% on Link with a $0.80 minimum. The minimum purchase is $5 in credits. Tempo payments are capped at $10,000 including fees. Fees can vary by account, so OpenRouter says to use the total in the quote.[^or-01]
- **When the credits are ready.** After payment, OpenRouter returns 202 Accepted with a purchase ID. That confirms the request was accepted, not that the credits are ready. When the status is `credited`, the credits are ready. Stripe's post uses the word "instantly",[^sp-13] but OpenRouter's guide separates acceptance from readiness. Payment challenges expire after 10 minutes.[^or-01]

Unknown: whether credit purchases are enabled for every account, and any daily or per-purchase dollar limits on Link card payments.

## Link wallet for agents

Stripe also runs Link, a consumer wallet that gives an agent a one-time-use card or a shared payment token for a purchase the person approves in Link. Muse, Grok Bot and Instinct use it. See [Link wallet for agents](link-wallet-for-agents.md).[^sp-02][^sp-01] Since 2026-12-08 an agent can also pay from a Link balance without asking each time, up to a threshold the customer sets.[^sp-09] See [spending without asking each time](link-wallet-for-agents.md#can-an-agent-spend-from-link-without-asking-each-time).

## Visa Agentic Ready

Visa lists Stripe among the initial participants in its [Agentic Ready](../glossary.md#agentic-ready) program for the acceptance ecosystem, announced 2026-11-17. Stripe says it is testing ways to recognize agent-initiated payments, strengthen merchant controls and improve approval rates.[^pm-26] Visa's release for Europe, dated 2026-11-18, also lists Stripe among its more than 85 initial acceptance participants there.[^pm-25] See [Visa Intelligent Commerce](visa-intelligent-commerce.md).

## AgentCore checkout

Since 2026-11-29, AWS's AgentCore payments can connect shopping agents to Stripe for checkout. Its SETUP mode, which lets a buyer approve a maximum amount for later charges, is Stripe only. See [AgentCore payments](agentcore-payments.md#how-does-checkout-for-shopping-agents-work).[^aw-04][^aw-05]

## Unknown

Fees for shared payment tokens. No cited source confirms it, so the wiki says unknown.

Also unknown: spending caps on Treasury sends and transfers made through the MCP server, and the countries where the MCP server is available. Default spend-limit values for Treasury write access, and when Issuing for agents will leave private preview, are also unknown. So are the price of agentic tokens and when they will leave private preview, and the fees and default spending limits for Provisioning in Claude Duet.

All programs: [Payments](README.md).

## Sources

[^pm-07]: [GitHub - agentic-commerce-protocol/agentic-commerce-protocol: The Agentic Commerce Protocol (ACP) is an interaction model and open standard for connec](../sources/pm-07.md). ACP (GitHub), official, retrieved 2026-11-12.
[^pm-08]: [Shared payment tokens - Stripe Documentation](../sources/pm-08.md). Stripe Docs, official, retrieved 2026-11-12.
[^sp-08]: [Dan Hill on X: "Today we’re introducing Vault for agents."](../sources/sp-08.md). Dan Hill (@danhilltech on X), head of consumer product for Link at Stripe, personal account, third-party, retrieved 2026-12-09.
[^sp-07]: [Agentic tokens - Stripe Documentation](../sources/sp-07.md). Stripe Docs, official, retrieved 2026-12-09.
[^pm-09]: [Model Context Protocol (MCP) - Stripe Documentation](../sources/pm-09.md). Stripe Docs, official, retrieved 2026-11-19.
[^pm-18]: [Model Context Protocol (MCP) - Stripe Documentation (Markdown version)](../sources/pm-18.md). Stripe Docs, official, retrieved 2026-11-19.
[^sp-10]: [How Stripe is designing Checkout for AI agents](../sources/sp-10.md). Stripe (stripe.dev blog), official, retrieved 2026-12-09.
[^sp-11]: [Use WebMCP to complete Stripe payments in a browser - Stripe Documentation](../sources/sp-11.md). Stripe Docs, official, retrieved 2026-12-09.
[^pm-30]: [Give your agents controlled access to analyze your data and move funds](../sources/pm-30.md). Stripe, official, retrieved 2026-11-23.
[^sp-12]: [Launch and grow your business faster with Stripe in Claude Duet](../sources/sp-12.md). Stripe, official, retrieved 2026-12-11.
[^su-01]: [SukuPay Launches Agentic Remittances: Send Money Home with One Sentence, No App Required](../sources/su-01.md). SukuPay (via ACCESS Newswire), official, retrieved 2026-12-11.
[^pm-31]: [Issuing for agents - Stripe Documentation](../sources/pm-31.md). Stripe Docs, official, retrieved 2026-11-23.
[^sp-13]: [Stripe on X: "New: let your agent buy @OpenRouter credits instantly over the Machine Payments Protocol."](../sources/sp-13.md). Stripe, official, retrieved 2026-12-23.
[^or-01]: [Agent Credit Purchases - OpenRouter - Documentation](../sources/or-01.md). OpenRouter, official, retrieved 2026-12-23.
[^sp-02]: [Giving agents the ability to pay (Stripe)](../sources/sp-02.md). Stripe, official, retrieved 2026-11-18.
[^sp-01]: [Stripe helps Meta Muse shop with Link](../sources/sp-01.md). Stripe, official, retrieved 2026-11-18.
[^sp-09]: [Pay with a Link balance - Stripe Documentation](../sources/sp-09.md). Stripe Docs, official, retrieved 2026-12-09.
[^pm-26]: [CORRECTING and REPLACING Visa Expands Agentic Ready to Help Scale Trusted AI Commerce Globally](../sources/pm-26.md). Visa, official, retrieved 2026-11-20.
[^pm-25]: [Visa Expands Agentic Ready to Help Scale Trusted AI Commerce across Europe](../sources/pm-25.md). Visa (Visa UK newsroom), official, retrieved 2026-11-20.
[^aw-04]: [Amazon Bedrock AgentCore payments now supports agentic e-commerce](../sources/aw-04.md). Amazon Web Services, official, retrieved 2026-11-30.
[^aw-05]: [AgentCore payments concepts](../sources/aw-05.md). Amazon Web Services, official, retrieved 2026-11-30.

---

<!-- footer: generated by afr footer; do not edit -->
[Suggest a correction](https://github.com/edyavno/eds-agentic-finance-rails/issues/new?title=Correction%3A%20payments%2Fstripe.md&body=Page%3A%20payments%2Fstripe.md%0A%0AWhat%20is%20wrong%3A%0A%0AWhat%20is%20right%3A%0A%0ASource%20link%20%28official%20page%20preferred%29%3A%0A) (opens a GitHub issue)
