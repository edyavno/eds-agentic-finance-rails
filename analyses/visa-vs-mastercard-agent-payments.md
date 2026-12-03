---
type: analysis
title: "How do Visa and Mastercard agent payments compare?"
summary: Both let an AI agent pay with a tokenized card credential. Visa lets approved agent builders pay under consumer-approved instructions, and Mastercard lets only registered agents pay.
page_status: current
last_verified: '2026-12-02'
---

# How do Visa and Mastercard agent payments compare?

Context: [shopping and merchant payments](../glossary.md#shopping-and-merchant-payments)

Both card networks let an AI agent pay with a tokenized credential instead of the raw card number, but they gate agents in different ways.[^pm-01][^pm-06] [Visa Intelligent Commerce](../payments/visa-intelligent-commerce.md) lets approved agent builders pay with tokenized Visa credentials, under purchase instructions the consumer approved.[^pm-01] [Mastercard Agent Pay](../payments/mastercard-agent-pay.md) lets only registered, verified agents pay, using agentic tokens, and Mastercard says each transaction is checked against authenticated user intent and explicit consent.[^pm-05][^pm-06] Fees, merchant coverage, and how widely each program is live in production are unknown.

This page expands the short comparison on [Agent payments](../rails/agent-payments.md#how-do-visa-and-mastercard-agent-payments-compare).

## How do Visa and Mastercard agent payments compare?

Each row stands on its own. "Unknown" means no cited source confirms the value.

| Question | Visa Intelligent Commerce | Mastercard Agent Pay | Sources |
|---|---|---|---|
| Who can join? | Agent providers, wallet providers and agent enablers. Production needs Visa onboarding and approval at each step from sandbox to certification to production, plus onboarding to Visa's Trusted Agent Protocol, Visa Token Service and Visa Payment Passkeys | Agents are registered and verified under Mastercard's Agent Pay Acceptance Framework before they may transact, and each agent is uniquely identified. It covers consumer and business use cases | [^pm-01][^pm-05][^pm-06] |
| What credential does the agent use? | Tokenized Visa credentials. Only tokenizable credit, debit and prepaid cards enrolled in Visa's Cloud Token Framework qualify | Agentic tokens, which Mastercard describes as dynamic, cryptographically secure credentials | [^pm-01][^pm-06] |
| How is the consumer's approval recorded? | Consumer-approved purchase instructions, with Visa Payment Passkeys and device binding | Every transaction is verified by authenticated user intent and explicit consent. [Verifiable Intent](../glossary.md#verifiable-intent) links the customer's approval to the payment | [^pm-01][^pm-05][^pm-17] |
| How does a merchant recognize the agent? | Visa's [Trusted Agent Protocol](../glossary.md#trusted-agent-protocol-tap), with agents registered in the Visa Agent Registry Service | Merchants can check an agent with the [Web Bot Auth](../glossary.md#web-bot-auth) standard at their content delivery network. A verified agent then submits a Dynamic Token Verification Code in a normal card checkout form | [^pm-01][^pm-03][^pm-06] |
| What else is in the program? | Intelligent Commerce Connect, in pilot with select partners as of 2026-04-08, accepts several agent protocols and lets agents pay with Visa and non-Visa cards. Agentic Ready tests agent-initiated transactions: 175+ issuers across 45 markets, opened to merchants and payment providers on 2026-11-17 with more than 140 participants | Agent Pay for Machines, announced 2026-10-20, lets agents pay digital services and builds on [x402](../payments/x402.md). A live flight purchase (2026-11-12) and a coffee purchase through Antom were announced | [^pm-04][^pm-26][^pm-23][^pm-17][^an-01] |
| Can it pay from a bank account? | unknown on the cited Visa pages | A proof of concept with Krungthai Bank in Thailand would let shoppers pay for agent purchases from a linked bank account, possibly over PromptPay. The go-live date, approval step, limits and fees are unknown | [^pm-35] |
| Is there an MCP server for it? | The Visa Intelligent Commerce docs describe an [MCP](../glossary.md#mcp) integration with a sandbox host; a production address is unknown | Mastercard runs a developer MCP server that serves documentation only. Whether Agent Pay itself has one is unknown | [^pm-01][^pm-02][^pm-19] |
| Fees and production coverage | unknown | unknown | |

## What do they have in common?

Both use tokenized credentials instead of the raw card number,[^pm-01][^pm-06] and both tie a purchase to what the consumer approved.[^pm-01][^pm-05] Both also require the agent to be known to the network first: Visa asks for registration in its Visa Agent Registry Service,[^pm-01] and Mastercard registers and verifies each agent.[^pm-06]

## Which AI apps use them?

OpenAI says it built [ChatGPT Wallet](../payments/chatgpt-wallet.md) in partnership with American Express, Mastercard and Visa, and does not say whether Wallet uses either program.[^oa-01] Mastercard says it supports ChatGPT Wallet.[^pm-35] Rain says its [Agent Vaults](../payments/rain-agent-vaults.md) support both Visa Intelligent Commerce and Mastercard Agent Pay.[^rn-01] Which consumer AI apps support Visa Intelligent Commerce today is unknown.

## What is still unknown?

- Fees for both programs.
- How widely each program is live in production, and how many Agentic Ready participants are live.
- A production MCP address for Visa Intelligent Commerce, and whether Agent Pay has an MCP server.
- Availability of Agent Pay by country.
- The go-live date, approval step, limits and fees for the Krungthai Bank proof of concept.

## Frequently asked questions

### What is the difference between Visa Intelligent Commerce and Mastercard Agent Pay?

Visa Intelligent Commerce is for approved agent builders, who pay with tokenized Visa credentials under consumer-approved instructions.[^pm-01] Mastercard Agent Pay lets only registered, verified agents pay, using agentic tokens.[^pm-05][^pm-06]

### Does the agent see my card number?

Both programs use tokenized credentials instead of the raw card number.[^pm-01][^pm-06] In Mastercard's live flight purchase, the card sat in Basis Theory's vault and the agent never saw the card number.[^pm-17]

### Can an agent pay from my bank account instead of a card?

Mastercard has announced a proof of concept with Krungthai Bank in Thailand that would let shoppers pay for agent purchases from a linked bank account.[^pm-35] Whether Visa offers this is unknown on the cited pages.

### Which program is cheaper or more widely accepted?

Unknown. No cited source gives fees or merchant coverage for either program.

## Sources

[^pm-01]: [Visa Developer Center](../sources/pm-01.md). Visa Developer, official, retrieved 2026-11-12.
[^pm-06]: [Agentic token framework: Driving trusted AI transactions](../sources/pm-06.md). Mastercard, official, retrieved 2026-11-12.
[^pm-05]: [Mastercard Agent Pay: secure, scalable and trusted agentic AI](../sources/pm-05.md). Mastercard, official, retrieved 2026-11-12.
[^pm-17]: [Travelport, Booked AI, Basis Theory, and Mastercard complete live end-to-end agentic flight purchase](../sources/pm-17.md). Mastercard, official, retrieved 2026-11-18.
[^pm-03]: [GitHub - visa/trusted-agent-protocol: Establishing a universal standard of trust between AI agents and merchants for the next phase of agentic commerc](../sources/pm-03.md). Visa (GitHub), official, retrieved 2026-11-12.
[^pm-04]: [Visa Opens the Door to AI-Driven Shopping for Businesses Worldwide - Visa](../sources/pm-04.md). Visa, official, retrieved 2026-11-12.
[^pm-26]: [CORRECTING and REPLACING Visa Expands Agentic Ready to Help Scale Trusted AI Commerce Globally](../sources/pm-26.md). Visa, official, retrieved 2026-11-20.
[^pm-23]: [What happens when AI agents start paying each other? Watch Mastercard Agent Pay for Machines in action](../sources/pm-23.md). Mastercard, official, retrieved 2026-11-19.
[^an-01]: [Mastercard and Ant International Advance Trusted Agentic Commerce in Asia Pacific (Ant International page)](../sources/an-01.md). Mastercard (posted by Ant International), official, retrieved 2026-11-20.
[^pm-35]: [Mastercard and Krungthai Bank expand agentic commerce with bank account payments](../sources/pm-35.md). Mastercard (via PR Newswire), official, retrieved 2026-12-02.
[^pm-02]: [MCP docs - Visa Developer](../sources/pm-02.md). Visa Developer, official, retrieved 2026-11-12.
[^pm-19]: [Mastercard Developers Agent Toolkit](../sources/pm-19.md). Mastercard Developers, official, retrieved 2026-11-19.
[^oa-01]: [Introducing ChatGPT Wallet](../sources/oa-01.md). OpenAI, official, retrieved 2026-11-15.
[^rn-01]: [Rain Agent Vaults bring embedded payments to AI agents](../sources/rn-01.md). Rain, official, retrieved 2026-11-15.

---

<!-- footer: generated by afr footer; do not edit -->
[Suggest a correction](https://github.com/edyavno/eds-agentic-finance-rails/issues/new?title=Correction%3A%20analyses%2Fvisa-vs-mastercard-agent-payments.md&body=Page%3A%20analyses%2Fvisa-vs-mastercard-agent-payments.md%0A%0AWhat%20is%20wrong%3A%0A%0AWhat%20is%20right%3A%0A%0ASource%20link%20%28official%20page%20preferred%29%3A%0A) (opens a GitHub issue)
