---
type: rail
title: Agent payments
summary: 'How agent payments work: card-network programs, scoped payment tokens, open commerce protocols and HTTP 402 payments. Also called agentic payments.'
page_status: current
last_verified: '2026-12-25'
---

# Agent payments

Context: [shopping and merchant payments](../glossary.md#shopping-and-merchant-payments), and sending cash or paying a bill

Agent payments, also called [agentic payments](../glossary.md#agentic-payments), are how AI agents pay: through card-network programs, limited payment tokens, open commerce protocols and payments built into a web request.[^pm-01][^pm-05][^pm-08][^pm-07][^pm-14] The table lists each rail; every program also has its own page in [Agentic payments](../payments/README.md).

| Rail | What it is | Sources |
|---|---|---|
| [Visa Intelligent Commerce](../payments/visa-intelligent-commerce.md) | Lets agent providers transact with Visa credentials, with network-level controls, consumer-approved instructions and tokenized credentials; an MCP is available | [^pm-01][^pm-02][^pm-04] |
| [Lithic Strata](../payments/visa-intelligent-commerce.md#who-says-they-work-with-it) | Lithic, a company that runs card programs for other firms, says its Strata service gets an agent a single-use Visa credential limited to one approved purchase, through Visa Intelligent Commerce. Private beta for eligible US Visa card programs | [^li-02][^li-01] |
| LianLian XCard | A Lianlian DigiTech press release says this business card, which lets authorised AI agents pay within set limits, is powered by Visa Intelligent Commerce Connect | [^ll-01] |
| [Visa CLI](../payments/visa-cli.md) | After a US Visa card check, an agent gets a signing key, is listed in the [Visa Agent Directory](../glossary.md#visa-agent-directory), and can pay HTTP 402 requests in [OUSD](../glossary.md#ousd) within owner-set limits | [^pm-27][^pm-28] |
| [Mastercard Agent Pay](../payments/mastercard-agent-pay.md) | Registered, verified agents and agentic tokens | [^pm-05][^pm-06] |
| [Mastercard Agent Pay for Machines](../payments/mastercard-agent-pay.md#what-is-agent-pay-for-machines) | Agents pay digital services within a business-set spending limit, signing a payment voucher; builds on x402; Early Access for developers | [^pm-23] |
| [Mastercard and Krungthai Bank (Thailand)](../payments/mastercard-agent-pay.md#what-did-mastercard-and-krungthai-bank-announce) | A [proof of concept](../glossary.md#proof-of-concept) for paying for agent purchases from a linked bank account, possibly over PromptPay, rather than with a card | [^pm-35] |
| [Mastercard Developers MCP](../payments/mastercard-agent-pay.md#does-mastercard-have-an-mcp-server) | Official MCP server for Mastercard's developer documentation; not a way to pay | [^pm-19][^pm-20] |
| [Agentic Commerce Protocol (ACP)](../payments/agentic-commerce-protocol.md) | Open standard for buyers, their agents and businesses; the spec is maintained by OpenAI and Stripe | [^pm-07] |
| [Stripe Shared Payment Tokens](../payments/stripe.md) | A scoped, expiring payment credential with usage limits for agent purchases | [^pm-08] |
| [Stripe agentic tokens (Vault for agents)](../payments/stripe.md#agentic-tokens-vault-for-agents) | For companies that build their own agent checkout: Stripe stores the cards and gets Visa, Mastercard and American Express agentic tokens, with a purchase mandate and a one-time code for each purchase. Private preview | [^sp-07][^sp-08] |
| [Stripe Treasury for agents](../payments/stripe.md#treasury-for-agents) | Business accounts only, in public preview: agents can read financial data and, within limits the business sets, transfer funds, convert currencies and pay vendors | [^pm-30] |
| [OpenRouter agent credit purchases](../payments/stripe.md#openrouter-credit-purchases-over-mpp) | An agent buys OpenRouter credits over the [Machine Payments Protocol](../glossary.md#mpp), paying with [OUSD](../glossary.md#ousd) or USDC.e on [Tempo](../glossary.md#tempo), or by card through Link. The owner gives the agent a billing-only key with an expiration; on the Link path, the person approves the charge if Link returns an approval URL. A 202 Accepted response means the purchase was accepted, not that the credits are ready | [^or-01] |
| [PayPal Agent Ready](../payments/paypal.md#agent-ready) | Lets Braintree and PayPal merchants accept agent checkout on ChatGPT, Google AI Mode and Gemini over [ACP](../glossary.md#acp) or [UCP](../glossary.md#ucp) | [^pm-32] |
| [Stripe MCP](../payments/stripe.md#stripe-mcp-server) | Official Stripe MCP server for API actions and knowledge search, at `https://mcp.stripe.com`, with OAuth or agent API keys | [^pm-09] |
| [PayPal MCP server and Agent Toolkit](../payments/paypal.md) | MCP server that runs locally or remotely | [^pm-10][^pm-11] |
| [Aave MCP](../payments/aave-mcp.md) | Official MCP for Aave V3 and V4 markets and positions; the agent prepares unsigned transactions, and the user's wallet signs every state change | [^aa-01][^aa-03][^aa-04] |
| [Cashfree Wallet](../payments/cashfree-wallet.md) | A wallet in India whose AgentPay MCP server pays everyday bills through [BBPS](../glossary.md#bbps), within a budget or mandate the user approved | [^cf-01][^cf-02][^cf-03] |
| [paymove](../payments/paymove.md) | Agents in Poland can browse a catalog and pay with [BLIK](../glossary.md#blik); each payment is confirmed in the customer's banking app. An x402 balance mode exists but is switched off. Since 2026-11-26 paymove also says businesses can sell inside AI chats, at EUR 0 a month and 1.29% per transaction | [^pv-01][^pv-03] |
| [GoCardless agentic payments](../payments/gocardless.md) | A GoCardless-hosted MCP server can set up a Direct Debit mandate or take a one-off bank payment, with a secure form and final approval. Early access in the UK, in the FCA AI Live Testing programme | [^gc-01][^gc-02] |
| [TrueLayer agentic Pay by Bank](../payments/truelayer.md) | In a UK pilot with Papa Johns, an AI agent paid by Pay by Bank over Lloyds' and NatWest's variable recurring payment APIs, within a limit the customer set with their bank. Run in the FCA's Supercharged Sandbox | [^tl-01][^fc-03] |
| [x402](../payments/x402.md) | Open, HTTP-native payment standard built on HTTP 402 | [^pm-14][^pm-15] |
| AllUnity Agentic Facilitator | A German e-money company runs an x402 [facilitator](../glossary.md#facilitator) that pays sellers in its euro, Swiss franc, Swedish krona or US dollar [e-money tokens](../glossary.md#e-money-token). It says it holds no funds or keys. See [Payments](../payments/README.md#allunitys-euro-x402-facilitator) | [^au-01] |
| [pay.sh](https://pay.sh/) | A client and gateway for x402 and MPP payments in stablecoins on Solana, launched 2026-05-05 by the Solana Foundation with Google Cloud | [^pm-33][^so-01] |
| [Amazon Bedrock AgentCore payments](../payments/agentcore-payments.md) | AWS service for agents to pay over x402 and MPP within per-session budgets. Since 2026-11-19 it can also pay AWS Marketplace sellers in US dollars on the AWS bill | [^aw-01][^aw-03] |
| [UCP checkout on Google](../payments/ap2.md#where-it-fits) | Google's checkout through the Universal Commerce Protocol, in Gemini, AI Mode and Search; Shopify is extending it to all eligible merchants in the US, Canada and Australia, with PayPal and WooCommerce "in the near future" | [^gg-05] |
| [Cross River and Skyfire Know Your Agent pilot](agent-identity.md#what-is-know-your-agent) | In a Black Friday pilot on Cross River-issued cards, Skyfire's tokens identified the agent behind each purchase; the companies report 100% checkout success with them versus 45% without | [^xr-01] |
| [SukuPay](../personal-money/sukupay.md) | An agent that sends money from the US to Colombia from one message, on Stripe and the OUSD stablecoin, according to SukuPay's press release | [^su-01] |
| [OneBank AI Card](../personal-money/onebank-ai-card.md) | A virtual Visa prepaid card for AI agents from OneBank in Japan, loaded with up to ¥100,000, with caps per purchase, day and month and a push alert on each payment | [^ob-01][^ob-02] |
| [China UnionPay APOP](../payments/unionpay-apop.md) | China UnionPay opened its agentic payment framework to partners on 2026-12-21: six core services including agent identity, intent records, an authorization credential carrying amount limits, merchants and a time window, and a network upgrade so issuers can see and control agent transactions | [^uy-01][^uy-03] |
| [Pine Labs Staq Wallet](../personal-money/pine-labs-staq-wallet.md) | A separate prepaid wallet in India: the agent gets a one-time credential for each purchase, within a limit set for that agent, and the customer approves every payment in the app. Waitlist | [^pl-01] |
| [Prava](../payments/mastercard-agent-pay.md#who-says-they-work-with-it) | A developer API and SDK in the US that lets AI apps make Mastercard Agent Pay payments, each approved by the user within limits they set | [^pr-01] |
| [MoneyHash a-stream](../payments/merchants-and-outside-agents.md#can-merchants-let-agents-check-out) | A merchant-side layer in early access: a customer approves a purchase once, with a spending limit and an end date, and each payment is checked against it | [^mh-01] |
| [MONEI agent checkout](../payments/merchants-and-outside-agents.md#can-merchants-let-agents-check-out) | MONEI's hosted checkout offers payment tools to agents through WebMCP; in UCP checkouts, a card payment gets a single-use token tied to one checkout, capped at one amount and valid for 15 minutes, and Bizum payments are approved in the buyer's banking app | [^mn-01] |
| [Emirates NBD Agentic Control Centre](../personal-money/banks-and-outside-agents.md#what-do-banks-offer-their-own-customers-for-ai-tools) | In the ENBD X app, cardholders can review and manage AI agents connected to their cards, set monthly and per-transaction limits, and monitor purchases made for them | [^en-01] |
| [Lightspark Agent Accounts](../payments/lightspark-agent-accounts.md) | Accounts where an agent holds and spends money within limits and approvals the owner sets; pays Visa merchants with a card valid for one purchase | [^ls-01] |

## How do Visa and Mastercard agent payments compare?

[Visa Intelligent Commerce](../payments/visa-intelligent-commerce.md) lets approved agent builders pay with tokenized Visa credentials, under purchase instructions the consumer approved.[^pm-01] [Mastercard Agent Pay](../payments/mastercard-agent-pay.md) lets only registered, verified agents pay, using agentic tokens, and Mastercard says each transaction is checked against authenticated user intent and explicit consent.[^pm-05][^pm-06] Both use tokenized credentials instead of the raw card number.[^pm-01][^pm-06] Mastercard has also announced a proof of concept with Krungthai Bank in Thailand that would let shoppers pay for agent purchases from a linked bank account, possibly over [PromptPay](../glossary.md#promptpay), not only with a card.[^pm-35] Fees, merchant coverage, and how widely each program is live in production are unknown. See the [side-by-side comparison](../analyses/visa-vs-mastercard-agent-payments.md) for who can join, the credential, how approval is recorded and how merchants recognize the agent.

## What does a Japanese policy forum propose about confirming agent payments?

Japan Personal AI Forum (JPAIF), the industry–academia–government forum behind the Personal AI Agenda 2026 white paper (see [Mandates and data access](mandates-and-data-access.md#what-does-a-japanese-industry-forum-propose-for-mandates)), published three draft proposals to the Japanese government on 2026-12-25 about purchases made through AI agents.[^ja-01]
The proposals are non-binding policy proposals: they are not law and not agreed with the government, and JPAIF says the proposals and their target dates are at a draft stage and may change.[^ja-01]

- **Tiered confirmation instead of approving everything.** JPAIF proposes that small, cancellable routine purchases could run automatically within conditions set in advance in a [mandate](../glossary.md#mandates).[^ja-02] High-priced goods, non-refundable goods, subscriptions, and purchases where the price or terms changed just before ordering would each need the person's explicit confirmation each time.[^ja-02]
- **Why tiered.** JPAIF's reasoning is that requiring the person to confirm every purchase would spoil the point of delegating, while letting high-value purchases complete without any check would worry consumers. It proposes recording the delegation reliably and asking for the person's final confirmation only on high-impact transactions, so confirmation screens do not cause approval fatigue.[^ja-01]
- **When something goes wrong.** JPAIF proposes a shared first-response procedure across providers: whichever provider a person contacts about a wrong order — the AI provider, the seller or the payment provider — the providers work together and quickly start considering stopping shipment or cancelling the payment.[^ja-04]
- **Testing before rules.** JPAIF also proposes a government-led pilot ground with retailers, payment providers, agent providers and consumer groups, testing normal purchases plus abnormal cases such as orders beyond the delegated scope and last-minute price changes.[^ja-02]

These are proposals to the government, not requirements any payment program follows today. Whether any Japanese provider or ministry acts on them is unknown.

## Which brokers also let agents pay?

The rest of this page is about paying merchants or services. A few brokers also offer a payment feature, which is separate from placing a trade.

- Coinbase for Agents lets an agent pay for data and research with x402 from a USDC balance.[^cb-01]
- Coinbase's Wallet MCP, announced 2026-11-28, lets an agent find and pay for x402 services from a self-custody Coinbase Wallet, either with your signature each time or from a separate agent wallet within a daily limit you set.[^cb-14][^cb-15] See [Coinbase](../providers/coinbase.md#what-is-coinbase-wallet-mcp).
- Robinhood's Agentic Credit Card gives an agent a dedicated virtual card through Robinhood Banking's MCP server, with a spending limit you set and a choice of manual approvals.[^rh-10][^rh-09] Details: [Robinhood Agentic Credit Card](../payments/robinhood-agentic-credit-card.md).

For the three open protocols side by side, see [AP2 vs ACP vs x402](../analyses/ap2-vs-acp-vs-x402.md).

Each program has its own page, with a sourced record, in the [Payments](../payments/README.md) section. AP2, which records what a user authorized, is on [AP2](../payments/ap2.md).

## Can an agent pay bills?

Paying a bill is not the same as checking out at a merchant, and it is not a trade.

In Singapore, AXS has opened its bill payment network to AI agents. AXS says it does this through its [MCP](../glossary.md#mcp) server.[^ax-01]

- AXS says the network covers more than 800 billing organisations in Singapore, with access to billing services being progressively rolled out.[^ax-01]
- AXS says Visa and Mastercard are working with it to bring agentic bill payments into their own ecosystems. It also names a pilot with the Grab AI Assistant, powered by Grab payments.[^ax-01]
- AXS says Visa and Mastercard will show their AI agents connecting to its MCP server at the Singapore FinTech Festival 2026. Visa's demonstration will use Visa Intelligent Commerce and an agentic token.[^ax-01] See [Visa Intelligent Commerce](../payments/visa-intelligent-commerce.md) and [Mastercard Agent Pay](../payments/mastercard-agent-pay.md).
- AXS says the solution is designed around four standards and frameworks: MCP, the Universal Commerce Protocol (UCP), [AP2](../payments/ap2.md), and the Monetary Authority of Singapore's [SAFR](../glossary.md#safr) (Safeguards for Agentic Finance at Runtime). AXS says SAFR guides safeguards such as payment limits, user approvals and transaction accountability.[^ax-01]
- AXS says the necessary user authorisations are built in.[^ax-01]
- Singapore's regulator says it will build on SAFR with a Know Your Agent protocol. See [Mandates and data access](mandates-and-data-access.md#what-have-a-regulator-and-two-banks-said-about-agent-authority).[^ma-01]
- AXS also says HSBC and Green Link Digital Bank are collaborating with it through the Monetary Authority of Singapore's PathFin.ai initiative. It says it is exploring with Green Link Digital Bank how agents can help business customers manage and pay bills.[^ax-01]
- The consumer launch date, the MCP address and the full list of agents that can use it are unknown.

In India, [Cashfree Wallet](../payments/cashfree-wallet.md) lets an agent pay everyday bills through India's [Bharat Bill Payment System (BBPS)](../glossary.md#bbps). The AgentPay MCP server is at `https://mcp.cashfree.com/agentpay/mcp`. The consumer wallet is in invite-only beta. The user sets a budget or approves a monthly mandate, can revoke access, and the agent never sees card, UPI or bank details. Travel, food, groceries and shopping are listed as coming soon. Fees, the launch date and numeric limits are unknown.[^cf-01][^cf-02][^cf-03]

In the UK, GoCardless said on 2026-12-08 that helloBill, a British AI company, is the first business to build GoCardless's agent payments into its own service. helloBill's assistant, Bill, can pay a household bill when the customer asks, and asks for authorisation before any payment. The customer approves each payment in their own bank through [Pay by Bank](../glossary.md#pay-by-bank). It starts with energy bills, with broadband and other household services later.[^gc-04] See [GoCardless agentic payments](../payments/gocardless.md#can-a-consumer-app-use-it-to-pay-bills). The customer launch date and fees are unknown.

## Is there an agent payment protocol for mobile wallets?

The Agentic Mobile Protocol ([AMP](../glossary.md#agentic-mobile-protocol-amp)) is an open payment protocol built by Ant International for digital wallets, super apps, smart devices and other mobile interfaces, so AI agents can execute payments. Ant International says it launched in April 2026.[^nt-01]

- NETS says that in September Ant International announced that 10 leading Alipay+ wallets and seven global acquiring partners were working with AMP on their own agentic commerce plans.[^nt-01]
- On 2026-11-19, NETS (Network for Electronic Transfers, which calls itself Singapore's leading payment services group) and Ant International signed a memorandum of understanding at the Singapore Fintech Festival 2026. It is to explore a collaboration around NETS' digital payments services and AMP.[^nt-01]
- NETS says it will become the first national payment rail to join AMP.[^nt-01]
- The two say they will explore letting NETS App wallet users give trusted authorisation for AI agents to start and complete payments through AMP, and NETS deploying AMP in its merchant acquiring infrastructure.[^nt-01]
- They also say they will explore interoperability between [Know Your Agent](../glossary.md#know-your-agent-kya) frameworks.[^nt-01]
- The agreement is to explore, not a launch. The release gives no dates and links no documentation, so those are unknown.

## How many EU banks are working on agent payments?

The European Banking Authority's Innovation Trends Factsheet, published 3 December 2026, says 14% of EU and EEA banks are working on agentic AI in payments: 5% use it, 8% are pilot testing and 1% are developing it. The figures come from the EBA's own autumn 2026 survey of banks.[^ea-01]

- The EBA says payments that agents start and complete without direct human involvement are likely to raise challenges around agent identity, authentication and transaction security.[^ea-01]
- It says that without safeguards, handing payments to agents could bring new risks to consumers, such as unintended payments and fraud.[^ea-01]
- The factsheet names no bank or product, so which banks these are is unknown.

## What is Korea's planned K-agent payment protocol?

On 30 December 2026, Korea's Financial Services Commission (FSC) announced a planned pilot for AI agents in finance, starting in the first quarter of 2027 under a [regulatory sandbox](../glossary.md#regulatory-sandbox). The first phase includes payments for general commerce within specified limits. Financial companies, such as banks, card companies and prepaid service providers, will act as payment agents for these payments.[^fs-01]

At the FSC's meeting, the Korea Financial Telecommunications & Clearings Institute (KFTC) presented its plan to run the K-agent payment protocol as a domestic standard. Authorized agents would use it to connect to payment service providers.[^fs-01]

- Only service providers that registered and were verified in advance could take part.[^fs-01]
- The protocol would keep transaction records, check each stage of execution and look for suspicious transactions before payment.[^fs-01]
- It is meant to be compatible with international open standards.[^fs-01]
- KFTC plans a [proof of concept](../glossary.md#proof-of-concept) with 16 companies through February 2027, then to make the protocol available for the pilot.[^fs-01]

KFTC, the Korea Credit Information Service (KCIS) and the Financial Security Institute (FSI) will set payment, data and security standards by February 2027 for the first phase. KCIS plans common data records and risk ratings for AI-powered services. FSI plans security standards, including extra authentication based on a transaction's risk, screening for suspicious transactions and a checklist for companies' internal checks; FSI will carry out final verification.[^fs-01]

The names of the 16 companies, the text of the protocol and standards, and the amounts of the payment limits are unknown.[^fs-01] Every AI-powered transaction in the plan requires the user's final approval; see [Mandates and data access](mandates-and-data-access.md#what-does-koreas-financial-services-commission-plan-for-ai-agents).

## Is the approved payee protected all the way to payment?

Not always, according to an independent study of AP2, ACP, Visa's Trusted Agent Protocol and x402 when a crypto wallet pays. It is a preprint and has not been peer reviewed. The authors found that none of the protocol combinations they studied that carry a payee address keeps it protected through to the wallet's signature.[^sk-01] Details: [AP2 vs ACP vs x402](../analyses/ap2-vs-acp-vs-x402.md#does-the-approved-payee-reach-the-wallet).

## Sources

[^pm-01]: [Visa Developer Center](../sources/pm-01.md). Visa Developer, official, retrieved 2026-11-12.
[^pm-05]: [Mastercard Agent Pay: secure, scalable and trusted agentic AI](../sources/pm-05.md). Mastercard, official, retrieved 2026-11-12.
[^pm-08]: [Shared payment tokens - Stripe Documentation](../sources/pm-08.md). Stripe Docs, official, retrieved 2026-11-12.
[^pm-07]: [GitHub - agentic-commerce-protocol/agentic-commerce-protocol: The Agentic Commerce Protocol (ACP) is an interaction model and open standard for connec](../sources/pm-07.md). ACP (GitHub), official, retrieved 2026-11-12.
[^pm-14]: [GitHub - x402-foundation/x402: A payments protocol for the internet. Built on HTTP. · GitHub](../sources/pm-14.md). x402 Foundation (GitHub), official, retrieved 2026-11-12.
[^pm-02]: [MCP docs - Visa Developer](../sources/pm-02.md). Visa Developer, official, retrieved 2026-11-12.
[^pm-04]: [Visa Opens the Door to AI-Driven Shopping for Businesses Worldwide - Visa](../sources/pm-04.md). Visa, official, retrieved 2026-11-12.
[^li-02]: [Lithic Enables AI Agent Payments Powered by Visa Intelligent Commerce (Business Wire, via Yahoo Finance)](../sources/li-02.md). Lithic (Business Wire release, syndicated on Yahoo Finance), official, retrieved 2026-12-09.
[^li-01]: [Meet Lithic Strata: Layered Controls for Agent Payments](../sources/li-01.md). Lithic, official, retrieved 2026-12-09.
[^ll-01]: [Lianlian DigiTech Launches LianLian XCard](../sources/ll-01.md). Lianlian DigiTech (PR Newswire), official, retrieved 2026-11-27.
[^pm-27]: [Visa CLI docs: Introduction](../sources/pm-27.md). Visa CLI docs (Visa Crypto Labs), official, retrieved 2026-11-23.
[^pm-28]: [Visa CLI docs: What's live today](../sources/pm-28.md). Visa CLI docs (Visa Crypto Labs), official, retrieved 2026-11-23.
[^pm-06]: [Agentic token framework: Driving trusted AI transactions](../sources/pm-06.md). Mastercard, official, retrieved 2026-11-12.
[^pm-23]: [What happens when AI agents start paying each other? Watch Mastercard Agent Pay for Machines in action](../sources/pm-23.md). Mastercard, official, retrieved 2026-11-19.
[^pm-35]: [Mastercard and Krungthai Bank expand agentic commerce with bank account payments](../sources/pm-35.md). Mastercard (via PR Newswire), official, retrieved 2026-12-02.
[^pm-19]: [Mastercard Developers Agent Toolkit](../sources/pm-19.md). Mastercard Developers, official, retrieved 2026-11-19.
[^pm-20]: [Use the MCP SDK (Mastercard Developers Agent Toolkit FAQ)](../sources/pm-20.md). Mastercard Developers, official, retrieved 2026-11-19.
[^sp-07]: [Agentic tokens - Stripe Documentation](../sources/sp-07.md). Stripe Docs, official, retrieved 2026-12-09.
[^sp-08]: [Dan Hill on X: "Today we’re introducing Vault for agents."](../sources/sp-08.md). Dan Hill (@danhilltech on X), head of consumer product for Link at Stripe, personal account, third-party, retrieved 2026-12-09.
[^pm-30]: [Give your agents controlled access to analyze your data and move funds](../sources/pm-30.md). Stripe, official, retrieved 2026-11-23.
[^or-01]: [Agent Credit Purchases - OpenRouter - Documentation](../sources/or-01.md). OpenRouter, official, retrieved 2026-12-23.
[^pm-32]: [Agent Ready overview - PayPal Developer](../sources/pm-32.md). PayPal Developer, official, retrieved 2026-11-23.
[^pm-09]: [Model Context Protocol (MCP) - Stripe Documentation](../sources/pm-09.md). Stripe Docs, official, retrieved 2026-11-19.
[^pm-10]: [MCP server quickstart guide - PayPal Developer](../sources/pm-10.md). PayPal Developer, official, retrieved 2026-11-12.
[^pm-11]: [Agent toolkit quickstart guide - PayPal Developer](../sources/pm-11.md). PayPal Developer, official, retrieved 2026-11-12.
[^aa-01]: [Aave MCP](../sources/aa-01.md). Aave, official, retrieved 2026-11-23.
[^aa-03]: [Aave MCP llms.txt](../sources/aa-03.md). Aave, official, retrieved 2026-11-23.
[^aa-04]: [Aave MCP Safety](../sources/aa-04.md). Aave, official, retrieved 2026-11-23.
[^cf-01]: [Cashfree Wallet](../sources/cf-01.md). Cashfree, official, retrieved 2026-11-25.
[^cf-02]: [AgentPay MCP](../sources/cf-02.md). Cashfree, official, retrieved 2026-11-25.
[^cf-03]: [AgentPay MCP Integration Guide](../sources/cf-03.md). Cashfree, official, retrieved 2026-11-25.
[^pv-01]: [AI Payments](../sources/pv-01.md). paymove, official, retrieved 2026-11-27.
[^pv-03]: [Paymove Agentic Commerce launch: what we showed on 26 November 2026](../sources/pv-03.md). Paymove, official, retrieved 2026-12-07.
[^gc-01]: [Take payments through AI agents](../sources/gc-01.md). GoCardless, official, retrieved 2026-11-27.
[^gc-02]: [What we learned building the UK’s first agentic bank payment](../sources/gc-02.md). GoCardless, official, retrieved 2026-11-27.
[^tl-01]: [Papa Johns and TrueLayer complete UK’s first agentic Pay by Bank payment](../sources/tl-01.md). TrueLayer, official, retrieved 2026-11-30.
[^fc-03]: [Supercharged Sandbox](../sources/fc-03.md). Financial Conduct Authority, official, retrieved 2026-11-30.
[^pm-15]: [x402 specification v2](../sources/pm-15.md). x402 Foundation (GitHub), official, retrieved 2026-12-06.
[^au-01]: [AllUnity brings agentic payments to European businesses as an alternative to US tech infrastructure](../sources/au-01.md). AllUnity, official, retrieved 2026-12-09.
[^pm-33]: [pay.sh](../sources/pm-33.md). pay.sh, official, retrieved 2026-11-23.
[^so-01]: [Solana Foundation Launches Pay.sh in Collaboration with Google Cloud](../sources/so-01.md). Solana Foundation, official, retrieved 2026-11-23.
[^aw-01]: [AWS Marketplace now supports agentic payments with AgentCore](../sources/aw-01.md). Amazon Web Services, official, retrieved 2026-11-20.
[^aw-03]: [Amazon Bedrock AgentCore payments: Enable secure microtransaction payments for AI agents](../sources/aw-03.md). Amazon Web Services (AgentCore Developer Guide), official, retrieved 2026-11-20.
[^gg-05]: [UCP checkout expands across Google and more platforms](../sources/gg-05.md). Google (The Keyword), official, retrieved 2026-12-11.
[^xr-01]: [Cross River and Skyfire Deliver 100% Agent Checkout Success Through Know Your Agent](../sources/xr-01.md). Cross River, official, retrieved 2026-12-11.
[^su-01]: [SukuPay Launches Agentic Remittances: Send Money Home with One Sentence, No App Required](../sources/su-01.md). SukuPay (via ACCESS Newswire), official, retrieved 2026-12-11.
[^ob-01]: [ワンバンク、日本初のAIエージェント専用 プリペイドカード「AIカード」を提供開始 (OneBank launches "AI Card", a prepaid card for AI agents)](../sources/ob-01.md). Smartbank, official, retrieved 2026-12-15.
[^ob-02]: [AIに買い物を頼むときに使える「AIカード」が登場しました (OneBank notice: the AI Card)](../sources/ob-02.md). OneBank (Smartbank), official, retrieved 2026-12-15.
[^uy-01]: [中国银联正式启动智能体支付开放合作计划 (China UnionPay officially launches its agentic payment open cooperation plan)](../sources/uy-01.md). China UnionPay (中国银联), official, retrieved 2026-12-25.
[^uy-03]: [UnionPay opens its agentic payment framework to partners and starts a Know Your Agent registry](../sources/uy-03.md). China Fintech (chinafintech.com), third-party, retrieved 2026-12-25.
[^pl-01]: [Introducing Pine Labs Staq Wallet: Let AI agents pay, while you stay in control](../sources/pl-01.md). Pine Labs, official, retrieved 2026-12-17.
[^pr-01]: [Prava Integrates Mastercard Agent Pay and Verifiable Intent to Enable Trusted, User-Authorized Payments With AI Agents](../sources/pr-01.md). Prava (via EIN Presswire), official, retrieved 2026-12-17.
[^mh-01]: [MoneyHash Launches a-stream, the Infrastructure Connecting Businesses to Every AI Agent](../sources/mh-01.md). MoneyHash (via Newswire.com), official, retrieved 2026-12-17.
[^mn-01]: [MONEI Checkout Is Now Ready for AI Shoppers](../sources/mn-01.md). MONEI, official, retrieved 2026-12-15.
[^en-01]: [Emirates NBD becomes first bank in the region to launch agentic commerce capabilities and payment passkeys](../sources/en-01.md). Emirates NBD, official, retrieved 2026-12-15.
[^ls-01]: [Lightspark Launches Agent Accounts for AI Agents to Make and Receive Payments](../sources/ls-01.md). Lightspark (via GlobeNewswire), official, retrieved 2026-11-20.
[^ja-01]: [Personal AI Agenda 2026 (パーソナルAI白書2026): landing page](../sources/ja-01.md). Japan Personal AI Forum (JPAIF), official, retrieved 2026-12-28.
[^ja-02]: [Personal AI Agenda 2026 (パーソナルAI白書2026) — full report PDF](../sources/ja-02.md). Japan Personal AI Forum (JPAIF), official, retrieved 2026-12-28.
[^ja-04]: [「送料込み1万円以内」という指示にAIが送料別で購入したら、損失は誰が負担するのでしょうか？ (If the AI buys with shipping charged separately, who bears the loss?)](../sources/ja-04.md). TECHNO-EDGE, third-party, retrieved 2026-12-28.
[^cb-01]: [Coinbase MCP - Coinbase Developer Documentation](../sources/cb-01.md). Coinbase Developer Platform, official, retrieved 2026-11-12.
[^cb-14]: [Coinbase for Agents adds support for self-custody wallets](../sources/cb-14.md). Coinbase, official, retrieved 2026-12-04.
[^cb-15]: [Wallet MCP (Coinbase Developer Documentation)](../sources/cb-15.md). Coinbase Developer Platform, official, retrieved 2026-12-04.
[^rh-10]: [Robinhood is Now Open to Agents](../sources/rh-10.md). Robinhood, official, retrieved 2026-11-19.
[^rh-09]: [Agentic Credit Card - Robinhood](../sources/rh-09.md). Robinhood, official, retrieved 2026-11-19.
[^ax-01]: [AXS Pioneers Agentic Bill Payments in South-East Asia, Opening Its Bill Payment Network to AI-Powered Partners](../sources/ax-01.md). AXS, official, retrieved 2026-11-20.
[^ma-01]: [Keynote address by the Managing Director of the Monetary Authority of Singapore at the Singapore FinTech Festival 2026](../sources/ma-01.md). Monetary Authority of Singapore, official, retrieved 2026-11-20.
[^gc-04]: [GoCardless brings agentic payments to UK household bills in partnership with AI startup helloBill](../sources/gc-04.md). GoCardless, official, retrieved 2026-12-09.
[^nt-01]: [NETS and Ant International Deepen Partnership to Empower Singapore’s Businesses for a Future in Agentic Commerce with Agentic Mobile Protocol](../sources/nt-01.md). NETS (Network for Electronic Transfers), official, retrieved 2026-11-20.
[^ea-01]: [EBA Innovation Trends Factsheet 2026](../sources/ea-01.md). European Banking Authority, official, retrieved 2026-12-04.
[^fs-01]: [FSC Plans to Phase In Pilot Implementation of AI Agents to Ensure Safe Adoption in Financial Sector](../sources/fs-01.md). Financial Services Commission (Korea), official, retrieved 2026-12-30.
[^sk-01]: [SoK: Trust Boundaries Between Agent Commerce Protocols and Crypto Wallets (arXiv preprint)](../sources/sk-01.md). Shengwei You, Aditya Joshi, Andrey Kuehlkamp and Jarek Nabrzyski (University of Notre Dame), on arXiv, third-party, retrieved 2026-12-04.

---

<!-- footer: generated by afr footer; do not edit -->
[Suggest a correction](https://github.com/edyavno/eds-agentic-finance-rails/issues/new?title=Correction%3A%20rails%2Fagent-payments.md&body=Page%3A%20rails%2Fagent-payments.md%0A%0AWhat%20is%20wrong%3A%0A%0AWhat%20is%20right%3A%0A%0ASource%20link%20%28official%20page%20preferred%29%3A%0A) (opens a GitHub issue)
