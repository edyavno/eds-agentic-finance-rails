---
type: rail
title: Agent identity
summary: How agents can prove who they are to websites and merchants - signed HTTP requests, network-run trust protocols and proof-of-human delegation.
page_status: current
last_verified: '2026-12-25'
---

# Agent identity

Context: [shopping and merchant payments](../glossary.md#shopping-and-merchant-payments), [investing and brokerage](../glossary.md#investing-and-brokerage), and [reading account data only, no money moving](../glossary.md#reading-account-data-only-no-money-moving)

Agents can prove who they are to websites and merchants by signing their web requests, as [Web Bot Auth](../glossary.md#web-bot-auth) and the card-network programs built on it do, by carrying proof that a real person delegated them, or through on-chain identity registries.[^id-01][^pm-03][^pm-06][^id-04][^id-07] The table lists each approach.

| Approach | What it is | Sources |
|---|---|---|
| Web Bot Auth | IETF draft using HTTP Message Signatures for automated traffic | [^id-01] |
| Cloudflare signed agents | Verification of Web Bot Auth signatures for bots and agents | [^id-02][^id-03] |
| [Trusted Agent Protocol](../glossary.md#trusted-agent-protocol-tap) (Visa) | Agent identity to merchants via HTTP Message Signatures | [^pm-03] |
| Akamai and Visa TAP | Akamai's blog says agents registered with Visa TAP are identified in Akamai's bot directory, and that Akamai verifies TAP signatures at the edge against credentials tied to Visa's agent directory. These are Akamai's own claims | [^ak-01] |
| [Visa Agent Directory](../glossary.md#visa-agent-directory) / [Visa CLI](../payments/visa-cli.md) | Visa CLI, a Visa Crypto Labs product, registers a newly connected agent's signing key in the Visa Agent Directory after the owner passes a US Visa card check. Since 2026-11-18, new agents are listed in the production directory | [^pm-27][^pm-28] |
| Mastercard Agent Pay | Uses Web Bot Auth at the [CDN](../glossary.md#cdn) to verify agents | [^pm-06] |
| Plaid Agent Detection | A financial company's check on whether a session is a person or an AI agent, and which AI provider, from device, behavior, automation and network signals. It detects agents rather than verifying a signed identity | [^pb-06] |
| OpenAI ChatGPT agents | OpenAI asks merchants to recognize its agents' signed requests with Web Bot Auth | [^oa-01] |
| Grok Bot | Grok Bot says it signs its requests with Web Bot Auth, identifies itself as `https://cursorusercontent.com`, and publishes public keys for merchants to check those signatures | [^gb-07] |
| World AgentKit | Proof-of-human delegation to agents, in beta | [^id-04] |
| ERC-8004 (Trustless Agents) | Draft Ethereum ERC for on-chain identity, reputation, and validation registries, so agents can be discovered and trusted across organizational boundaries without pre-existing trust. Status on the official page: Draft. | [^id-07] |
| Know Your Agent protocol (Monetary Authority of Singapore) | Planned. MAS says it will facilitate a protocol for banks and customer agents to exchange who the agent is, what authority and mandate it has, and what assurance exists about it. Text and date unknown | [^ma-01] |
| Agentic Negotiation Protocol (BNY) | BNY's framework for authorized agents from different firms to negotiate. BNY says it verifies participants and lets agents connect securely. Used in a Treasury bill pilot | [^bn-01] |
| Agent payment framework (South Korea) | Planned. A news report says 17 organizations, including the Korea Financial Telecommunications and Clearings Institute and KB Kookmin Bank, agreed to build a way to verify an agent's identity and the authority customers delegate to it, then run pilots. News report only | [^kb-01] |
| [Workload Authorization Grant (WAG)](../glossary.md#workload-authorization-grant-wag) | An open standard built on OAuth, from Anthropic and others, that gives each agent its own short-lived credential to sign in to tools such as MCP servers, instead of a shared key. Proposed as an IETF draft; in beta in Claude Tag and Claude Managed Agents. No finance company is named as using it | [^cl-05][^cl-06] |
| Know Your Human (Sardine) | Sardine's method to tie the customer's own device to an agent's session with a short-lived link and a one-time code. Sardine's own claims | [^sd-01][^sd-02] |
| China UnionPay KYA | A financial-grade certification centre that binds an institution code, a 32-character AgentID and a CFCA digital certificate into one identity per agent, checked at registration, with large-model, algorithm and ICP filings recorded. Runs on CFCA's existing system, so verifiers need no changes. See [China UnionPay APOP](../payments/unionpay-apop.md) | [^uy-01][^uy-02] |

## Why does agent identity matter for finance?

This section is about access to financial accounts, not about paying a merchant.

Banks in our sources say they block agents that log in with customer credentials or browser automation.[^bl-04][^bl-08] Signed, identifiable agent traffic is one way a provider could tell a sanctioned agent from an unvetted one.

[Agent Detection](../glossary.md#agent-detection) is the other side of the same problem. Plaid launched it on 2026-11-16 so that banks and fintechs can see whether a session is a person or an AI agent, and which AI provider the agent is linked to, even when the agent does not announce itself.[^pb-06]

Regulators are now asking the same question.

- **UK.** The Financial Conduct Authority's 30 November 2026 good-practice page says firms should decide which AI agents they will deal with, how to identify them and how to confirm their authority. Where possible, firms should record an agent's identity, authority and actions. It lists letting an agent hide or disguise its identity when it uses other websites as an area for improvement.[^fc-04]
- **New York.** The Department of Financial Services' 3 December 2026 [request for information](../glossary.md#request-for-information-rfi) asks how far it is possible to tell an action taken by a person from one taken by an agent, and what checks confirm it.[^nd-01]
- **US Congress.** In a 2 December 2026 letter to US bank regulators, Senator Ruben Gallego says that when an agent logs in with a customer's real credentials, a bank may not be able to tell whether the customer, an agent within its instructions or an agent acting without permission is at work. He says recognizing an agent is not enough if the bank cannot tell what the customer permitted.[^rg-01]
- **EU.** The European Banking Authority's 2026 factsheet says payments that agents start and complete without direct human involvement are likely to raise challenges around agent identity, authentication and transaction security.[^ea-01]

ERC-8004 says payments are orthogonal to the protocol and not covered here, but it gives examples of how x402 payments can enrich feedback signals.[^id-07]

On 2026-12-08 Anthropic introduced support for Workload Authorization Grant (WAG). Each agent gets its own short-lived credential from the platform it runs on, and presents it to a system's sign-in server, which checks that it came from a trusted platform and returns an access token. Anthropic says this means no shared keys, access limited to what the agent is allowed, and the option to cut off one agent without affecting others.[^cl-05] The IETF draft lists authors from Anthropic, Defakto, Okta, OpenAI and Ping Identity, according to Anthropic.[^cl-05] The IETF's own page says the draft is not endorsed by the IETF and has no formal standing in its standards process.[^cl-06] Anthropic names Datadog and PostHog as supporting it, but no bank, broker or payment company, so finance use is unknown.[^cl-05]

## What is Know Your Agent?

This term is used for both shopping and access to a financial account.

[Know Your Agent](../glossary.md#know-your-agent-kya) is a term for a bank or merchant learning who an agent is and what it may do. Several sources describe plans for it.

- The Monetary Authority of Singapore (MAS) says a bank does not know whether an agent acts on the customer's full authorisation and control, or within its mandate.[^ma-01]
- In the new phase of its [SAFR](../glossary.md#safr) work, MAS says it will facilitate the development of a Know Your Agent protocol for trusted information exchange between customer agents and financial institutions.[^ma-01]
- MAS lists what the exchange covers: who the agent is and whom it represents, what authority it has been given, what mandate it operates under, and what assurance exists about its provenance and reliability.[^ma-01]
- MAS says this gives banks the information to decide the terms and scope permitted to an agent, and to set up a dedicated secure channel for agent access.[^ma-01]
- MAS says it will work with industry on these common approaches and protocols.[^ma-01]
- In a separate release, NETS and Ant International say they will explore interoperability between Know-Your-Agent frameworks, to make onboarding more efficient and strengthen trust, accountability and risk visibility across both ecosystems.[^nt-01] See [Agent payments](agent-payments.md#is-there-an-agent-payment-protocol-for-mobile-wallets).
- Cross River, a US bank, and Skyfire say that in a Black Friday pilot on Cross River-issued cards, Skyfire's Know Your Agent tokens identified the agent behind each purchase, while card limits and velocity controls checked each one. The companies report 100% successful checkout submissions with the tokens versus 45% without, and 5x faster checkout. These are their own figures, and the sample size is unknown.[^xr-01]
- The protocol's text, date and participants are unknown.
- In South Korea, a 2 December 2026 news report says 17 organizations, including the Korea Financial Telecommunications and Clearings Institute (KFTC), KB Kookmin Bank and KB Kookmin Card, signed an agreement on 1 December to build a framework that verifies AI agents' identities and the scope of authority customers delegate to them, then run pilot tests. The chair of Korea's Financial Services Commission attended.[^kb-01] This comes from a news report only; KB Kookmin Bank's own release was not found. The framework's details and timing are unknown.
- China UnionPay focuses on building a KYA (Know Your Agent) certification centre as part of its agentic payment framework, announced 2026-12-21. It binds an institution code, a 32-character AgentID and a CFCA digital certificate into one identity per agent, checked at registration, with large-model filing, algorithm filing and ICP qualifications recorded at the same time.[^uy-01][^uy-02] The KYA page marks its interface documentation as coming soon.[^uy-02]
- UnionPay says the centre means a bank can find the responsible party behind every agent transaction, and an agent vendor no longer needs to build a separate identity check for each institution it works with.[^uy-01][^uy-03]
- A third-party English summary describes the centre as binding the three elements, checking them at registration and recording the filings, and says the plan invites agent service providers, merchants, acquirers, card issuers and wallet operators.[^uy-03]
- Details: [China UnionPay APOP](../payments/unionpay-apop.md).

## How will Korea's planned AI agent pilot check identity?

On 30 December 2026, Korea's Financial Services Commission (FSC) announced a plan to test AI agents in finance in phases, starting in the first quarter of 2027, under a [regulatory sandbox](../glossary.md#regulatory-sandbox). It is a plan, not a live service.[^fs-01]

Under the plan, an AI-powered transaction will run only after three checks: who the AI agent is, the scope of the authority it was given, and the user's final approval.[^fs-01] The FSC says the authorities will assess the reliability, appropriateness and security of AI agent models and prepare standard protocols.[^fs-01]

The Korea Financial Telecommunications & Clearings Institute (KFTC) presented its planned K-agent payment protocol at the same meeting. Only service providers that have registered and been verified in advance would take part in transactions.[^fs-01] See [Mandates and data access](mandates-and-data-access.md#what-does-koreas-financial-services-commission-plan-for-ai-agents) for the phases and [Agent payments](agent-payments.md#what-is-koreas-planned-k-agent-payment-protocol) for payments.

## What does the Bank of Jamaica say about layered identity?

In a speech posted by the Bank for International Settlements on 31 December 2026, Brian Langrin, Governor of the Bank of Jamaica, says identity becomes layered in an agentic world. He names four questions: the person or business, the agent acting for them, the institution behind that agent, and the person being paid. He says no single check answers them all.[^bj-01]

He says that today digital identity confirms who a customer is, but that an agentic world will also need confirmation that an identified agent is acting for a verified person or business, and only within what they have allowed it to do. He lists questions for any stack: who the person or business behind the payment is, which agent is acting and for whom, what that agent is allowed to do, whether the payment is inside that authority, and what evidence remains if someone challenges the transaction later.[^bj-01] See [Mandates and data access](mandates-and-data-access.md#what-does-the-bank-of-jamaica-say-about-mandates) for his five principles.

## How do merchants tell a person's agent from a bot?

This section is about shopping and merchant payments.

Sardine says a shopping agent usually shops through a cloud browser in a data center, so a merchant sees a data center IP address and a headless browser. Sardine says these are signals often seen in card testing or credential stuffing attacks.[^sd-01] Sardine's [Know Your Human](../glossary.md#know-your-human-kyh) is its answer: it captures signals from the customer's own device and ties them to the agent's session.[^sd-01] Sardine says the agent passes a few extra HTTP headers to the merchant, which uses Sardine to retrieve the customer's device and IP signals.[^sd-02] These are Sardine's claims about its own product. See [Which merchants block AI shopping agents?](../payments/merchants-and-outside-agents.md#what-does-sardine-say-about-agent-checkouts)

Akamai's blog says it verifies Visa TAP signatures at the edge, so a merchant can let a verified agent browse a catalog while checkout, login or account changes follow stricter rules. These are Akamai's own claims.[^ak-01]

HUMAN Security, a bot-detection company, reports requests from AI agents on sites it protects from Thanksgiving through Cyber Monday 2026 (26 to 30 November). It counts agents separately from crawlers and scrapers. It says the agents it tracks sent 73 times as many requests per day as over the same five days in 2025, and about 123 times as many on ecommerce sites. About one in 120 requests it observed came from an AI agent, and Meta's Muse sent 78% of agent requests. HUMAN says a blanket rule that blocks or allows every agent treats very different agents the same way, because Grok sent 4.5% of agent requests but placed 17% of agent orders. These are HUMAN's own figures for requests, not a count of orders or spend, and its order counts are unknown.[^hu-01]

Cloudflare Radar's Black Friday / Cyber Monday 2026 Spotlight, updated hourly, is a network-level look at personal-agent requests. When the page was read at about 1:17 PM ET (America/New_York) on 27 November 2026, it showed personal-agent share of requests up from 0.02% in the 1–7 October baseline to 0.05% in the last 7 days, 98.39% of personal-agent requests allowed and 1.61% blocked, and the United States as 75.4% of that global traffic. Requests to cart, payment and purchase pages were shown as all personal agents +535% versus the baseline, with Muse +919%, dots +148% and Gemini Tasks +784%.[^ra-01] Forter's own page, retrieved at about 1:16 PM ET the same day, reported that agentic orders on its merchant network so far that Cyber Week were 107 times a year earlier, and that 20% of agentic orders in the week of 16 November 2026 checked out through a commerce protocol. Those are Forter's vendor-reported figures.[^ft-01] See [Which merchants block AI shopping agents?](../payments/merchants-and-outside-agents.md#what-do-holiday-traffic-reports-say-about-personal-agents)

Bloomberg reported on 2026-12-16 that OpenAI says it is working on ways to tell websites that a visiting AI agent is authorized by an authentic ChatGPT user for "legitimate use cases" like shopping, and that it has been in talks with Shopify about "human-in-the-loop" approvals that "attest that the user gave their explicit consent to move through something like a checkout." Those are talks, not a launch. OpenAI also says it cut bot-blocking rates "more than in half" across the top 1,000 websites over a couple of weeks in November; the rates and the method are unknown. These are OpenAI's own claims as reported.[^bg-01][^py-02] See [Which merchants block AI shopping agents?](../payments/merchants-and-outside-agents.md#which-merchants-do-news-reports-say-block-ai-shopping-agents)

Grok Bot asks merchants to let requests with verified Web Bot Auth signatures through their CDN or bot manager. It says it does not sign requests for images, scripts or content inside embedded frames, and that merchants should not identify it by its User-Agent, which looks like ordinary Chrome.[^gb-07] See [How can merchants let Grok Bot browse and check out?](../payments/merchants-and-outside-agents.md#how-can-merchants-let-grok-bot-browse-and-check-out)

## How do agents from different firms identify each other?

This section is about agents acting for firms, including investing and brokerage.

BNY says its [Agentic Negotiation Protocol](../glossary.md#agentic-negotiation-protocol-anp) verifies participants and allows them to connect securely, so the agents can exchange offers and counteroffers.[^bn-01] See [Institutional markets](institutional-markets.md).

## Sources

[^id-01]: [draft-ietf-webbotauth-httpsig-protocol-01 - HTTP Message Signatures for automated traffic](../sources/id-01.md). IETF, official, retrieved 2026-11-12.
[^pm-03]: [GitHub - visa/trusted-agent-protocol: Establishing a universal standard of trust between AI agents and merchants for the next phase of agentic commerc](../sources/pm-03.md). Visa (GitHub), official, retrieved 2026-11-12.
[^pm-06]: [Agentic token framework: Driving trusted AI transactions](../sources/pm-06.md). Mastercard, official, retrieved 2026-11-12.
[^id-04]: [Now available: AgentKit, Proof of Human for the agentic web](../sources/id-04.md). World, official, retrieved 2026-11-12.
[^id-07]: [ERC-8004: Trustless Agents](../sources/id-07.md). Ethereum Improvement Proposals, official, retrieved 2026-11-14.
[^id-02]: [Web Bot Auth · Cloudflare bot solutions docs](../sources/id-02.md). Cloudflare Docs, official, retrieved 2026-11-12.
[^id-03]: [The age of agents: cryptographically recognizing agent traffic - Cloudflare Blog](../sources/id-03.md). Cloudflare Blog, official, retrieved 2026-11-12.
[^ak-01]: [Make Holiday Shopping Agent-Ready with Visa TAP](../sources/ak-01.md). Akamai, official, retrieved 2026-11-25.
[^pm-27]: [Visa CLI docs: Introduction](../sources/pm-27.md). Visa CLI docs (Visa Crypto Labs), official, retrieved 2026-11-23.
[^pm-28]: [Visa CLI docs: What's live today](../sources/pm-28.md). Visa CLI docs (Visa Crypto Labs), official, retrieved 2026-11-23.
[^pb-06]: [Introducing Agent Detection: building trust in the age of agentic finance](../sources/pb-06.md). Plaid, official, retrieved 2026-11-18.
[^oa-01]: [Introducing ChatGPT Wallet](../sources/oa-01.md). OpenAI, official, retrieved 2026-11-15.
[^gb-07]: [Let Grok Bot bring you customers (Grok Bot merchants)](../sources/gb-07.md). SpaceX Super Intelligence LLC, official, retrieved 2026-12-30.
[^ma-01]: [Keynote address by the Managing Director of the Monetary Authority of Singapore at the Singapore FinTech Festival 2026](../sources/ma-01.md). Monetary Authority of Singapore, official, retrieved 2026-11-20.
[^bn-01]: [BNY and Microsoft Complete First Agentic Negotiation of a U.S. Treasury Trade](../sources/bn-01.md). BNY, official, retrieved 2026-11-20.
[^kb-01]: [KB Kookmin Bank Signs Agreement With KFTC to Build AI Agent Payment Ecosystem](../sources/kb-01.md). Financial News (Korea), English edition, third-party, retrieved 2026-12-04.
[^cl-05]: [Workload Authorization Grant (Claude by Anthropic)](../sources/cl-05.md). Anthropic, official, retrieved 2026-12-09.
[^cl-06]: [Workload Authorization Grant (draft-carleton-workload-authz-grant)](../sources/cl-06.md). IETF Datatracker, official, retrieved 2026-12-09.
[^sd-01]: [Know Your Human (KYH): Fraud prevention for agentic commerce](../sources/sd-01.md). Sardine, official, retrieved 2026-11-20.
[^sd-02]: [Know Your Human (KYH) for Agentic Commerce - Sardine](../sources/sd-02.md). Sardine, official, retrieved 2026-11-20.
[^uy-01]: [中国银联正式启动智能体支付开放合作计划 (China UnionPay officially launches its agentic payment open cooperation plan)](../sources/uy-01.md). China UnionPay (中国银联), official, retrieved 2026-12-25.
[^uy-02]: [让 AI 的每一次行动都能被识别、授权、追溯与查验 (KYA: making every AI action identifiable, authorizable, traceable and verifiable)](../sources/uy-02.md). China UnionPay (中国银联), official, retrieved 2026-12-25.
[^bl-04]: [Schwab CEO says firm is blocking rogue AI agents from client accounts  - InvestmentNews](../sources/bl-04.md). InvestmentNews, third-party, retrieved 2026-11-12.
[^bl-08]: [Five Major Banks Are Blocking AI Agents From Logging Into Customer Accounts](../sources/bl-08.md). Yahoo Finance, third-party, retrieved 2026-11-12.
[^fc-04]: [Personal AI agents: good practice and areas for improvement](../sources/fc-04.md). Financial Conduct Authority, official, retrieved 2026-12-04.
[^nd-01]: [Industry Letter: Request for Information Regarding Consumer-Facing Agentic AI](../sources/nd-01.md). New York State Department of Financial Services, official, retrieved 2026-12-04.
[^rg-01]: [Letter to the CFPB, OCC, FDIC and Federal Reserve on AI agent access to financial accounts](../sources/rg-01.md). Office of US Senator Ruben Gallego, official, retrieved 2026-12-04.
[^ea-01]: [EBA Innovation Trends Factsheet 2026](../sources/ea-01.md). European Banking Authority, official, retrieved 2026-12-04.
[^nt-01]: [NETS and Ant International Deepen Partnership to Empower Singapore’s Businesses for a Future in Agentic Commerce with Agentic Mobile Protocol](../sources/nt-01.md). NETS (Network for Electronic Transfers), official, retrieved 2026-11-20.
[^xr-01]: [Cross River and Skyfire Deliver 100% Agent Checkout Success Through Know Your Agent](../sources/xr-01.md). Cross River, official, retrieved 2026-12-11.
[^uy-03]: [UnionPay opens its agentic payment framework to partners and starts a Know Your Agent registry](../sources/uy-03.md). China Fintech (chinafintech.com), third-party, retrieved 2026-12-25.
[^fs-01]: [FSC Plans to Phase In Pilot Implementation of AI Agents to Ensure Safe Adoption in Financial Sector](../sources/fs-01.md). Financial Services Commission (Korea), official, retrieved 2026-12-30.
[^bj-01]: [Regulatory perspectives on agentic banking, commerce and the new payments stack](../sources/bj-01.md). Bank of Jamaica (speech posted by the Bank for International Settlements), official, retrieved 2027-01-01.
[^hu-01]: [How AI Agents Shopped on Black Friday and Cyber Monday](../sources/hu-01.md). HUMAN Security, official, retrieved 2026-12-02.
[^ra-01]: [Personal agents are shopping this holiday season](../sources/ra-01.md). Cloudflare, official, retrieved 2026-11-27.
[^ft-01]: [Agentic BFCM: how AI agents shop Black Friday & Cyber Monday 2026](../sources/ft-01.md). Forter, official, retrieved 2026-11-27.
[^bg-01]: [OpenAI Says Fewer Websites Are Blocking ChatGPT AI Agents (Bloomberg, as published by Deccan Chronicle)](../sources/bg-01.md). Bloomberg (via Deccan Chronicle), third-party, retrieved 2026-12-17.
[^py-02]: [OpenAI Gets More Websites to Permit AI Agent Access](../sources/py-02.md). PYMNTS, third-party, retrieved 2026-12-17.

---

<!-- footer: generated by afr footer; do not edit -->
[Suggest a correction](https://github.com/edyavno/eds-agentic-finance-rails/issues/new?title=Correction%3A%20rails%2Fagent-identity.md&body=Page%3A%20rails%2Fagent-identity.md%0A%0AWhat%20is%20wrong%3A%0A%0AWhat%20is%20right%3A%0A%0ASource%20link%20%28official%20page%20preferred%29%3A%0A) (opens a GitHub issue)
