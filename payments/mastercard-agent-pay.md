---
type: payment
id: mastercard-agent-pay
title: Mastercard Agent Pay
summary: Mastercard's program for agent payments. Agents are registered and verified before they can pay, and they pay with agentic tokens. Merchants can verify agents with Web Bot Auth.
page_status: current
last_verified: '2026-12-17'
kind: card-network-program
operator: Mastercard
agent_can: Pay with agentic tokens once registered and verified, including through a merchant's normal card checkout form
user_controls: Mastercard says each transaction is checked against authenticated user intent and explicit consent before the action
mcp_server: unknown
endpoint: unknown
availability: unknown
field_sources:
  operator:
  - pm-05
  - pm-06
  agent_can:
  - pm-05
  - pm-06
  user_controls:
  - pm-05
---

# Mastercard Agent Pay

Context: [shopping and merchant payments](../glossary.md#shopping-and-merchant-payments)

Mastercard says only registered agents can transact with Agent Pay, and that payments are traceable through Mastercard network tokens. It covers both consumer and business use cases.[^pm-05]

## How it works

- **Register the agent.** Mastercard's Agent Pay Acceptance Framework registers and verifies AI agents before they may transact on the network. Each agent is uniquely identified.[^pm-06]
- **Pay with an agentic token.** Agents pay with agentic tokens, which Mastercard describes as dynamic, cryptographically secure credentials.[^pm-06] See [payment token](../glossary.md#payment-token).
- **Merchants verify the agent.** Merchants can check an agent with the Web Bot Auth standard at their content delivery network. A verified agent can then submit a Dynamic Token Verification Code in a normal card checkout form.[^pm-06] More on [agent identity](../rails/agent-identity.md).
- **User intent.** Mastercard says every transaction is verified by authenticated user intent and explicit consent before an action is taken.[^pm-05] In a 2026-11-12 announcement, Mastercard describes [Verifiable Intent](../glossary.md#verifiable-intent) as the link between the customer's approval and the payment.[^pm-17]

The framework story is dated 2025-10-14.[^pm-06]

## What did the live flight purchase show?

On 2026-11-12, Mastercard, Travelport, Booked AI and Basis Theory announced a live purchase by an AI travel agent. The agent searched, booked, paid for and ticketed a flight without the customer leaving the conversation.[^pm-17]

- **Payment.** Agent Pay made the payment with a tokenized credential. The card itself sat in Basis Theory's vault, and the agent never saw the card number.[^pm-17]
- **Approval.** The customer approved the specific booking and amount before payment. Verifiable Intent linked that approval to the payment so it could be checked against the customer's instructions. Mastercard says a payment that did not match would not have proceeded, and a further purchase would need a new approval.[^pm-17]
- **Merchant.** The airline stayed the merchant and processed the payment itself, with no intermediary checkout.[^pm-17]

The airline is described only as "a major airline". The date of the transaction and the volume are not given, so they are unknown.[^pm-17]

## What did the Ant International coffee purchase show?

On 2026-11-19 Mastercard announced two milestones in Asia Pacific. One is a live consumer transaction through Antom, Ant International's merchant payment and digitalization platform. The other is a completed [Agent Pay for Machines](#what-is-agent-pay-for-machines) pilot with Antom in Singapore.[^an-01][^an-02]

- **The purchase.** An AI agent bought a cup of coffee based on the consumer's pre-captured intent, with acceptance supported by Antom.[^an-01][^an-02]
- **What it ran on.** The transaction ran on Mastercard Agent Pay with [Verifiable Intent](../glossary.md#verifiable-intent), which created a verifiable record of what the consumer had authorized the agent to do.[^an-01][^an-02]
- **What Verifiable Intent is.** Mastercard says it is designed as an open, standards-based and protocol-agnostic trust layer that helps merchants and other participants establish trust in agent-initiated transactions by making consumer authorization verifiable.[^an-01]
- **The pilot.** Mastercard says Antom enabled the AI agent to use Agent Pay for Machines' credentialing, policy controls and payment authorization capabilities to buy digital services within parameters set by the business.[^an-01][^an-02] Mastercard also refers to its recent live demonstration of the product at Cloudflare Connect.[^an-01]

The announcement does not give the date, amount, merchant or country of the coffee purchase, so they are unknown.[^an-01]

## Does Mastercard have an MCP server?

Yes, but it is for developers and it serves documentation only. It is not Agent Pay. Mastercard Developers runs an official [MCP](../glossary.md#mcp) server that exposes product docs, API specs and guides as tools, so an AI assistant can answer questions about Mastercard's APIs.[^pm-19]

- **Address.** The remote server is at `https://developer.mcp.mastercard.com`. Mastercard recommends the remote option, which needs no local process. Its steps for ChatGPT say to choose "No Authentication" as the connection mechanism, so there is no sign-in.[^pm-19]
- **Cost and scope.** Mastercard says the MCP is exclusively for Mastercard Developers and the toolkit is completely free to use.[^pm-20]
- **Run it locally.** A local option runs with `npx -y @mastercard/developers-mcp`.[^pm-21] Mastercard says the local option suits agent developers or setups that need local tools or more customization.[^pm-19]
- **What the tools do.** The repository lists nine tools. They list Mastercard Developers services, fetch documentation and integration guides (including the OAuth and Open Finance guides), and list and describe API operations.[^pm-21] None of them is described as reading an account or moving money.
- **When it launched.** Mastercard's press release of 2025-09-10 announced the Agent Toolkit, which lets AI assistants and agentic tools access and interpret Mastercard's API documentation through an MCP server.[^pm-22]

This is the same kind of tool as [Plaid's developer MCP servers](../personal-money/plaid.md): it helps developers build, and it does not give an agent access to a person's money. Whether Agent Pay itself has an MCP server is unknown, so the `mcp_server` field above stays unknown.

## What is Agent Pay for Machines?

Agent Pay for Machines is a separate Mastercard offering, announced on 2026-10-20, that lets AI agents pay digital services such as AI models, data, computing power and APIs.[^pm-23] It builds on [x402](x402.md), an open protocol that lets digital services request payment online, and connects it with the Mastercard network.[^pm-23]

- **How a payment works.** A business gives an agent a job and a spending limit. When the agent reaches a paid service, the service answers "402 Payment Required". The agent creates a digitally signed payment voucher, a secure promise to pay within its approved limit. The provider verifies it and delivers the service.[^pm-23]
- **Who sets the limit.** Mastercard says businesses set the task, permissions and spending limit, and the agent transacts within those parameters rather than having unlimited spending authority.[^pm-23]
- **Early Access.** Mastercard says it is opening Early Access to developers: the first version of its buyer- and seller-side APIs, plus a toolkit, sandbox and documentation.[^pm-23]
- **Pilot partners.** Mastercard names Cloudflare, Ant International, AIsa, Base, BVNK, Coinbase and Hype as partners in its end-to-end pilots.[^pm-23] Coinbase's own agent payments are on its [provider page](../providers/coinbase.md).
- **"Introduced in June".** Mastercard's 2026-11-19 announcement says Agent Pay for Machines was "Introduced in June this year", and reports a completed pilot with Antom in Singapore.[^an-01][^an-02] Mastercard's page about it, cited above, is dated 2026-10-20. This wiki does not reconcile the two dates.

Price, countries and how to join Early Access are unknown. The page does not say.

## What about Mastercard Open Finance US?

Mastercard's developer documentation describes Open Finance US as API-based services for secure financial data sharing in consumer and small business applications, which can power payments, money management and lending. In the United States it is provided by Finicity, a Mastercard company.[^pm-24] The same page lists the Agent Toolkit under "For AI coding agents".[^pm-24] It is a tool for developers. Whether an AI agent can use it on a consumer's behalf is unknown, because the page does not say.

## What did Mastercard and Krungthai Bank announce?

On 2026-12-01 Mastercard and Krungthai Bank, a bank in Thailand, announced that they are bringing real-time payments to agentic commerce. Mastercard says shoppers in Thailand could pay for purchases made through an AI agent straight from a linked bank account, while merchants support those purchases through their existing set-up.[^pm-35]

- **How the payment could work.** The proposed solution may use existing payment infrastructure, including [PromptPay](../glossary.md#promptpay), Thailand's national real-time interbank payment system, "where applicable", to authorize an account-based payment.[^pm-35]
- **A proof of concept.** National ITMX's managing director is quoted calling it the first agentic commerce real-time payments transaction via PromptPay's [Request to Pay](../glossary.md#request-to-pay) service, and describing the work as a proof of concept.[^pm-35]
- **What merchants would see.** Mastercard's Joyce Bo says merchants will know when they are transacting with an agent, what it is authorized to do and by whom.[^pm-35]
- **How it relates to Agent Pay.** The release describes Agent Pay as bringing together agent identification, tokenized credentials and authentication, and says the Krungthai collaboration "builds on this momentum" by bringing bank account payments into agentic commerce. Whether the bank-account payment itself uses Agent Pay's agentic tokens is unknown.[^pm-35]

This is the first Agent Pay item on this wiki that involves a bank account rather than a card. A related bank-account case is [TrueLayer's Pay by Bank pilot](truelayer.md). The release gives no go-live date, approval step for the shopper, spending limits, fees or list of merchants, so those are unknown.

## Who says they work with it

- OpenAI says it built [ChatGPT Wallet](chatgpt-wallet.md) in partnership with American Express, Mastercard and Visa. It does not say whether Wallet uses Agent Pay.[^oa-01]
- Rain says its [Agent Vaults](rain-agent-vaults.md) support Mastercard Agent Pay.[^rn-01]
- Mastercard says it supports OpenAI's ChatGPT Wallet, where every purchase requires a security check and consumers keep their existing card rewards and dispute protections.[^pm-35]
- Travelport, Booked AI and Basis Theory took part in the live flight purchase above.[^pm-17]
- Antom, Ant International's merchant payment platform, took part in the coffee purchase and the Agent Pay for Machines pilot above.[^an-01]
- AXS, a Singapore bill payment network, says Mastercard is working with it to bring agentic bill payment capabilities into Mastercard's ecosystem, and that Mastercard will show its AI agents connecting to the AXS MCP server at the Singapore FinTech Festival 2026.[^ax-01] See [Agent payments](../rails/agent-payments.md#can-an-agent-pay-bills).
- Prava, a payments company for AI agents, said on 2026-12-15 that it has integrated Mastercard Agent Pay and [Verifiable Intent](../glossary.md#verifiable-intent), beginning in the United States. Companies building AI shopping, travel and concierge apps can use its API and SDK to let agents complete Mastercard payments for a user, with every purchase approved by the user and kept within limits the user sets, such as merchant, amount, frequency and duration. Prava says it is available now to eligible Prava customers in the U.S., subject to issuer participation and network availability. Pricing and which issuers take part are unknown.[^pr-01]

## Unknown

Whether Agent Pay itself has an MCP server, any public endpoint, availability by country, and fees. Price, countries and how to join Agent Pay for Machines Early Access are also unknown. The date, amount, merchant and country of the Antom coffee purchase are unknown too. For the Krungthai Bank proof of concept in Thailand, the go-live date, how the shopper approves a payment, limits and fees are unknown. No cited source confirms them, so the wiki says unknown.

See the [side-by-side comparison](../analyses/visa-vs-mastercard-agent-payments.md) of Visa and Mastercard agent payments. All programs: [Payments](README.md).

## Sources

[^pm-05]: [Mastercard Agent Pay: secure, scalable and trusted agentic AI](../sources/pm-05.md). Mastercard, official, retrieved 2026-11-12.
[^pm-06]: [Agentic token framework: Driving trusted AI transactions](../sources/pm-06.md). Mastercard, official, retrieved 2026-11-12.
[^pm-17]: [Travelport, Booked AI, Basis Theory, and Mastercard complete live end-to-end agentic flight purchase](../sources/pm-17.md). Mastercard, official, retrieved 2026-11-18.
[^an-01]: [Mastercard and Ant International Advance Trusted Agentic Commerce in Asia Pacific (Ant International page)](../sources/an-01.md). Mastercard (posted by Ant International), official, retrieved 2026-11-20.
[^an-02]: [Mastercard and Ant International Advance Trusted Agentic Commerce in Asia Pacific (PR Newswire)](../sources/an-02.md). Mastercard (via PR Newswire), official, retrieved 2026-11-20.
[^pm-19]: [Mastercard Developers Agent Toolkit](../sources/pm-19.md). Mastercard Developers, official, retrieved 2026-11-19.
[^pm-20]: [Use the MCP SDK (Mastercard Developers Agent Toolkit FAQ)](../sources/pm-20.md). Mastercard Developers, official, retrieved 2026-11-19.
[^pm-21]: [GitHub - Mastercard/developers-agent-toolkit](../sources/pm-21.md). Mastercard (GitHub), official, retrieved 2026-11-19.
[^pm-22]: [Mastercard unveils new tools and collaborations to power smarter, safer agentic commerce](../sources/pm-22.md). Mastercard, official, retrieved 2026-11-19.
[^pm-23]: [What happens when AI agents start paying each other? Watch Mastercard Agent Pay for Machines in action](../sources/pm-23.md). Mastercard, official, retrieved 2026-11-19.
[^pm-24]: [Mastercard Open Finance US (Mastercard Developers documentation)](../sources/pm-24.md). Mastercard Developers, official, retrieved 2026-11-19.
[^pm-35]: [Mastercard and Krungthai Bank expand agentic commerce with bank account payments](../sources/pm-35.md). Mastercard (via PR Newswire), official, retrieved 2026-12-02.
[^oa-01]: [Introducing ChatGPT Wallet](../sources/oa-01.md). OpenAI, official, retrieved 2026-11-15.
[^rn-01]: [Rain Agent Vaults bring embedded payments to AI agents](../sources/rn-01.md). Rain, official, retrieved 2026-11-15.
[^ax-01]: [AXS Pioneers Agentic Bill Payments in South-East Asia, Opening Its Bill Payment Network to AI-Powered Partners](../sources/ax-01.md). AXS, official, retrieved 2026-11-20.
[^pr-01]: [Prava Integrates Mastercard Agent Pay and Verifiable Intent to Enable Trusted, User-Authorized Payments With AI Agents](../sources/pr-01.md). Prava (via EIN Presswire), official, retrieved 2026-12-17.

---

<!-- footer: generated by afr footer; do not edit -->
[Suggest a correction](https://github.com/edyavno/eds-agentic-finance-rails/issues/new?title=Correction%3A%20payments%2Fmastercard-agent-pay.md&body=Page%3A%20payments%2Fmastercard-agent-pay.md%0A%0AWhat%20is%20wrong%3A%0A%0AWhat%20is%20right%3A%0A%0ASource%20link%20%28official%20page%20preferred%29%3A%0A) (opens a GitHub issue)
