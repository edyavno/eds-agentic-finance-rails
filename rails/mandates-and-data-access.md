---
type: rail
title: Mandates and data access
summary: Protocols that record what a user authorized an agent to do, the US data-rights rule that may shape agent access to bank data, and what regulators in the UK, New York and Washington are asking.
page_status: current
last_verified: '2026-12-17'
---

# Mandates and data access

Context: [shopping and merchant payments](../glossary.md#shopping-and-merchant-payments), and [reading account data only, no money moving](../glossary.md#reading-account-data-only-no-money-moving)

This page covers two different jobs. First, a mandate can record what a person authorized an agent to pay. Second, separate rules cover whether an agent may read financial account data, usually without moving money. The sections below take those in turn.

A [mandate](../glossary.md#mandates) records what a user authorized an agent to do, and AP2 is a payments protocol built on them.[^pm-13]

Deutsche Bundesbank's September 2026 Monthly Report says the authorisation layer defines who grants a payment mandate to which agent and how that mandate can be encoded, reviewed and revoked in a machine-readable manner, and that mandates can only be issued to uniquely verifiable agents.[^bb-01]

## Which protocol uses mandates?

- **AP2 (Agent Payments Protocol):** a protocol for agent-initiated payments built on [mandates](../glossary.md#mandates), designed to work with A2A and [MCP](../glossary.md#mcp).[^pm-13] A reference implementation and samples are on GitHub.[^pm-12] Details: [AP2](../payments/ap2.md).

## What does a Japanese industry forum propose for mandates?

- Japan Personal AI Forum (JPAIF) describes itself as a forum bringing industry, academia and government together, founded on 2026-06-09.[^ja-01]
- On 2026-12-25 it published Personal AI Agenda 2026, a white paper that JPAIF calls Japan's first with personal AI as the title or subject, a claim it attributes to its own survey.[^ja-01][^ja-03]

- Its commerce recommendations are non-binding policy proposals: they are drafts under discussion and open to change, not law. JPAIF says the target dates are its own suggestions, not agreed with the government.[^ja-01]
- On how a [mandate](../glossary.md#mandates) is recorded, JPAIF proposes that what a person delegates — amount caps, the types of goods or services, an expiry date, whether returns are allowed — be kept as a record that cannot be altered, in a form the seller can also check, and cancellable by the person at any time.[^ja-02]
- The point of that record is verification of the scope of delegation. JPAIF proposes recording the mandate's content and scope so that the seller side can also verify it, before confirmation is limited to high-impact transactions.[^ja-02]
- It also proposes standard log items shared across providers: the delegation conditions, the final amount and terms the seller showed, whether the person approved, and the order and payment results.[^ja-02]

## What rules cover agent access to financial data?

This section is about reading or sharing account data, not about paying a merchant.

- **CFPB Section 1033 (personal financial data rights):** the rule went through a reconsideration notice in August 2025.[^pb-05] A November 2026 report says the rule, then at OMB, could become a vehicle to regulate AI agents.[^pb-04]
- **Aggregators:** Plaid powers account connections for Meta's Muse agent.[^pb-01] Plaid says it built [Data Transparency Messaging](../glossary.md#data-transparency-messaging) into its Link screen to help customers stay in compliance with the 1033 rule, so people see which data types an app requests and why.[^pb-16] JPMorganChase and Plaid renewed their data access agreement on 2025-09-16. The release says it includes a pricing structure and does not give the price, which is unknown.[^jp-01] Plaid's own MCP servers are for dashboard diagnostics and a [sandbox](../glossary.md#sandbox) coding toolkit, not end-user account access.[^pb-02] A September 27, 2026 CNBC article covers Muse as a personal agent, including consumers giving the AI access to banking and credit card statements.[^pb-03] More in [Personal money agents](../personal-money/README.md), including [Meta Muse](../personal-money/meta-muse.md), [Plaid MCP servers](../personal-money/plaid.md) and [Banks and outside agents](../personal-money/banks-and-outside-agents.md).

## What have a regulator and two banks said about agent authority?

On 2026-11-19 the Monetary Authority of Singapore (MAS) spoke about who is responsible when an agent acts for a customer. The UK's Financial Conduct Authority published firm and consumer pages on 2026-11-24, and good-practice examples on 2026-11-30. Citi and Chase put their answer in their user agreements.

**MAS**, in a keynote at the Singapore FinTech Festival:

- MAS says a bank does not know whether an agent acts with the customer's full authorisation and control, or within its mandate and instructions. It asks who is responsible if an agent transacts incorrectly or beyond its instructions.[^ma-01]
- MAS says some users give agents their login credentials to financial accounts. It says it would not advise giving personal agents such access, as there is insufficient assurance of safety.[^ma-01]
- MAS says it published work earlier this year on Safeguards for Agentic Finance at Runtime ([SAFR](../glossary.md#safr)). Its lessons include bounded autonomy, clearly established identity and authority, clear and specific mandates (permissible actions, limits and conditions), and controls proportionate to authority.[^ma-01]
- In the new phase of SAFR, MAS says it will facilitate the development of a [Know Your Agent](../glossary.md#know-your-agent-kya) protocol for trusted information exchange between customer agents and financial institutions. See [Agent identity](agent-identity.md#what-is-know-your-agent).[^ma-01]
- MAS says it will also set up an agentic money sandbox with the Future of Finance Institute. It combines AI agents and programmable money in two use cases: corporate treasury management and payments services.[^ma-01]
- In the payments use case, MAS says participating banks or payments providers will verify the agent's identity and authority and apply risk controls before executing a transaction.[^ma-01]
- MAS says consumers and businesses need to keep meaningful control over the objectives, mandate and actions of their agents, and that autonomy has to be bounded.[^ma-01]
- The text, date and participants of the Know Your Agent protocol, and the start date of the sandbox, are unknown.

**Federal Reserve**, in a 16 November 2026 speech by Governor Michael S. Barr:

- Barr said major banks now report finding AI agents attempting to take actions in retail customer accounts, without the bank being able to verify authenticity, consent, and alignment with customer instructions.[^fr-01]
- He called for strict authentication, explicit consent verification for specific actions, and technical controls limiting agent capabilities.[^fr-01] The rest of the speech is about financial stability and is not used here.

**Financial Conduct Authority (UK)**, in pages first published 2026-11-24:

- The firm page tells technology providers considering a UK agentic product to consider whether they are carrying out regulated activities, including payments services, financial promotions, credit broking or intermediation, or financial advice. The FCA says it has powers to intervene if regulated financial services are offered without authorisation, and will not hesitate to use them if necessary.[^fc-01]
- It tells regulated firms to consider how they know they are dealing with an agent, what consents are in place, what the agent may do, and whether it is appropriate to accept payments instructed by an AI agent, or from a digital wallet controlled by an AI agent.[^fc-01]
- The consumer page says that before allowing a tool to make transactions, people should understand how it works and what protections (if any) they might have if something goes wrong, and should consider how much responsibility they are comfortable giving away, including whether to consent to every transaction, set limits, or let decisions be made for them. It also warns of scams and of the risks of providing bank account details to AI agents.[^fc-02]

**Financial Conduct Authority (UK)**, in good-practice examples published 2026-11-30. The FCA says these are illustrative and do not create new requirements.[^fc-04]

- **For agent providers.** Check whether what the agent does with a customer's bank account could amount to a [payment initiation service](../glossary.md#payment-initiation-service) or an [account information service](../glossary.md#account-information-service), or to regulated advice, and be authorised where required.[^fc-04]
- **Consent and limits.** Use explicit, easily revocable consent with transaction limits, and make clear how to stop the agent. Get the consumer's consent before a payment or purchase, confirming key details such as the amount and payee.[^fc-04]
- **Data.** Use regulated routes such as [open banking](../glossary.md#open-banking) providers, rather than asking consumers for login details or passwords.[^fc-04]
- **For banks and other firms.** Check that the consumer has consented to what the agent is trying to do, for example through time-limited permissions, limits on actions or transactions, and active approval for specified actions. Where possible, record the agent's identity, authority and actions.[^fc-04]
- **Liability.** Providers should make clear who is liable if the agent acts incorrectly or takes an action the consumer didn't request, and firms should be clear on where liability sits. The FCA lists unclear liability, redress and dispute arrangements as an area for improvement.[^fc-04]

**Citi and Chase**, in their own user agreements:

- Citi says that if a customer gives an outside AI agent their Online Credentials, Citi will consider the agent's access and actions authorized by the customer.[^ci-01]
- Chase says a customer who permits a third party, including External AI, to access their accounts is deemed to authorize that third party to transact in the account.[^jp-02]
- The details and what is unknown are on [Banks and outside agents](../personal-money/banks-and-outside-agents.md#what-do-the-citi-and-chase-user-agreements-say).

Rules and risk are background here, not a focus. A January 27, 2026 FINRA blog, "Emerging Trend in [GenAI](../glossary.md#genai): Observations on AI Agents," discusses member firms' use of AI agents.[^id-05] FINRA's 2026 Annual Regulatory Oversight Report has a GenAI section on emerging agent trends, describing AI agents as systems that can autonomously perform and complete tasks on behalf of a user.[^id-06]

## What does FINRA's 2027 report say about AI agents?

FINRA published its 2027 Annual Regulatory Oversight Report on 2026-12-07, earlier than in prior years.[^id-09] Its AI section is about how member firms themselves use AI, including their own AI agents, not about customers' agents.[^id-08]

- **Use is growing.** 25% of firms reported using GenAI solutions, double the number from a year earlier, and many firms are beginning to use AI agents, which FINRA describes as systems that can autonomously complete single or multi-step tasks on behalf of users with minimal human intervention.[^id-08]
- **Risks it names.** Unexplained decisions, scope creep (an agent gradually going beyond its original limits), data misuse, compounding hallucination errors and regulatory noncompliance, which limited auditability may make worse.[^id-08]
- **Access limits.** Firms should define what systems and data agents can and cannot access, starting with very limited access, "while ensuring AI cannot reach trading, payment or account modification systems."[^id-08]
- **Approvals.** Firms should decide which actions agents can take without pre-approval and which need explicit human authorization, and set thresholds, while keeping all agent activity under human oversight and supervisory review.[^id-08]
- **Records and shutdown.** Agent actions should be logged in enough detail to reconstruct what happened and why, and firms should have procedures to suspend an agent immediately if concerning behavior appears, including who can decide.[^id-08]
- **Gradual rollout.** Deploy agents first with more human review, and expand autonomy only on demonstrated performance and clear criteria.[^id-08]

The 2026 report cited above stays on this page as the earlier edition.

## What do banks' own read-only connections allow?

Up, an Australian bank, launched Up MCP on 2026-11-30, an optional connection from eligible accounts to ChatGPT or Claude. Up says it is read-only: a connected AI "cannot transfer money, make payments, change account settings or take action on a customer's behalf." Access can be revoked at any time in the Up app.[^up-01] Up says the customer approves the connection in the Up app and Up login details aren't shared with the AI tool.[^up-02] See [Banks and outside agents](../personal-money/banks-and-outside-agents.md#what-do-banks-offer-their-own-customers-for-ai-tools).

BTG Pactual, a Brazilian bank, began a phased release on 2026-12-14 of an MCP connection to ChatGPT, Claude and Grok. News reports say it only reads information, with no payments, transfers, investments or redemptions, and that the client must give express authorization and can revoke it at any time.[^bt-01][^bt-02] The wiki found no page from BTG itself. See [Banks and outside agents](../personal-money/banks-and-outside-agents.md#what-do-banks-offer-their-own-customers-for-ai-tools).

## What are New York's regulator and a US senator asking?

Two US requests for answers came out in the same week. Neither is a rule.

**New York State Department of Financial Services (DFS)**, in a [request for information](../glossary.md#request-for-information-rfi) dated 3 December 2026:

- It is about consumers using AI agents for financial purposes, including shopping, trading and paying, whether the consumer picks the agent or a financial firm provides it.[^nd-01]
- It names harms such as missed payments, incorrect financial advice and unwanted purchases, and risks such as prompt injection, steering toward sponsored products, and not being able to tell whether a person or an agent acted.[^nd-01]
- Its 23 questions include how a consumer's authorization to an agent is documented, sent and kept as evidence of permission, how agents are kept to authorized actions, and who can stop an unauthorized action.[^nd-01]
- DFS seeks responses by 16 February 2027 and says it will use them to inform potential supervisory and regulatory actions.[^nd-01] What, if anything, follows is unknown.

**Senator Ruben Gallego**, in a 2 December 2026 letter to the CFPB, OCC, FDIC and Federal Reserve:

- He says banks may not be able to tell whether account activity comes from the customer, an agent within the customer's instructions, or an agent acting without authorization, and that recognizing an agent is not enough if the bank cannot tell what the consumer permitted.[^rg-01]
- He asks how consumers can limit an agent, for example to viewing only, what rules govern liability when an agent goes beyond its authorization (including Regulations E, Z and CC), and how agents fit the CFPB's Section 1033 data rights rule.[^rg-01]
- He asked for answers by 15 December 2026.[^rg-01] Whether the agencies replied is unknown.

In South Korea, a news report says 17 organizations, including KB Kookmin Bank and the national payments clearing institute, plan to verify agents' identities and the scope of authority customers delegate to them. See [Agent identity](agent-identity.md#what-is-know-your-agent).[^kb-01]

A second Korean news report, from 2026-12-03, says the Credit Finance Association met nine card companies on 2 December about card payments made through AI agent services, including an agent called Pickle. It says they discussed payment errors, consumer protection and who bears responsibility, agreed no countermeasures, and want financial authorities to issue guidelines first. It also says agent card payments conflict with the principle, under the Specialized Credit Finance Business Act, that cardholders must make payments themselves. This is a news report only; no statement from the association was found. See [Which merchants block AI shopping agents?](../payments/merchants-and-outside-agents.md#what-do-card-companies-in-korea-say-about-agent-card-payments)[^et-01]

## What does Australia's central bank say about agent payments?

On 9 December 2026 the Reserve Bank of Australia (RBA) published its position on agent payments, as part of its review of payments regulation.[^rb-01][^rb-02]

- **No rules yet.** The RBA says formal regulation would be premature, because agent payments do not yet operate at scale in Australia and there is limited evidence of harm. It may review the case if public-interest concerns are not addressed.[^rb-01]
- **What needs standards.** People who responded to the RBA named three areas: reliable ways to identify an agent or check that a payment is within the consumer's instructions; liability when an agent makes a mistaken or unauthorised payment, which current rules may not clearly allocate; and fraud, such as agents being manipulated or impersonated.[^rb-01]
- **Competition.** The RBA says agent payment protocols that leave out Australia's domestic debit network, or allow only one network's card to be presented, could reinforce barriers to competition. It also says new parties in the payment chain may charge merchants extra fees.[^rb-01]
- **What it wants.** Competition between payment providers and networks, merchants keeping the choice of how they accept payment, protocols that work across providers, protection against fraudulent and unauthorised payments, and clear accountability and liability when payments go wrong. It will watch the fees charged to merchants.[^rb-01]
- **Next step.** The RBA's media release says it will assess more evidence on agentic commerce before deciding whether to consider regulatory options.[^rb-02]

No timeline is given, so when or whether the RBA looks at rules again is unknown.

## What do Wells Fargo's terms and California's consumer bureau say?

Wells Fargo's Online Access Agreement, effective 2026-11-24, treats an AI agent's instructions as initiated and authorized by the customer, without further verification, and says the bank has no obligation to investigate them. It also lets the bank require customers to register their agents and block any agent's access.[^wf-01] See [Banks and outside agents](../personal-money/banks-and-outside-agents.md#what-does-the-wells-fargo-agreement-say).

Reuters reported on 2026-12-07 that California's consumer protection bureau is looking into whether bank terms like these unfairly shift AI-agent losses onto customers, and noted that Regulation E in most cases caps customer liability for unauthorized electronic transfers at $500.[^bl-15]

BBVA, in Spain, has put similar wording in its own customer contract. El Español reported on 2026-12-24 that BBVA updated its Contrato Multicanal (Multichannel Contract) with a clause on third-party AI tools, effective 2027-02-24, with a two-month cancellation window for customers.[^bv-01]
In the wording the report quotes, operations or contracts a customer makes using, based on or supported by third-party AI systems or models are binding on the customer, and BBVA is not responsible for the decisions, actions or errors of the third-party AI models or agents the customer uses.[^bv-01]
The report also quotes BBVA saying the change reinforces the principle that access credentials must not be handed to third parties, including AI agents, outside channels expressly enabled by BBVA.[^bv-01]
Crypto Briefing, an English-language outlet, reported the same change and says BBVA has signaled it could offer approved access channels for select AI models in the future.[^bv-02]
See [Banks and outside agents](../personal-money/banks-and-outside-agents.md#what-has-bbva-in-spain-changed-in-its-contract-about-ai-agents).

## What will EU markets regulators review in 2027?

The European Securities and Markets Authority (ESMA), the EU's financial markets regulator, said on 2026-12-01 that it will run a Common Supervisory Action with national regulators during 2027 on how investment firms use AI.[^es-01] It is a planned supervisory review of firms, not a new rule. It will look at:

- How chatbots and virtual assistants interact with clients, and tools that support investment or portfolio decisions.[^es-01]
- Who is responsible for AI tools and their outputs, how new uses are approved, staff training, and how firms oversee third-party or publicly available AI tools.[^es-01]
- How firms prevent inaccurate or misleading outputs, address bias and ensure human oversight.[^es-01]

Its findings are unknown until the review is done.

## What does Consumers International say about mandates and loyalty?

On 2026-11-25 Consumers International published "Whose Side is the Agent On? A Consumer Framework for Agentic Commerce", built on evidence from consumer advocates in 33 countries.[^cn-01]

- **What a mandate is.** The report's key terms define a [mandate](../glossary.md#mandates) as what the consumer has allowed the agent to do, within which limits and for how long.[^cn-02]
- **The gap it names.** Most of the infrastructure being built confirms who an agent is and what it may do, but not whose side the agent is on. A fully identified and authorised agent can still steer a consumer to the product that earns the most for the company behind the agent.[^cn-02]
- **Its main proposal.** A Baseline [Duty of Loyalty](../glossary.md#duty-of-loyalty) for agents that consumers appoint. Commissions, referral fees, paid placements and other payments from sellers to an agent's provider could not move an option up the agent's ranking, and fee-based recommendations without disclosure would be prohibited. The commitment would be carried in the agent's credentials and checked independently, and the report says it can be adopted without waiting for legislation.[^cn-02]
- **Loyalty is not the same as identity.** The report says a [Know Your Agent](../glossary.md#know-your-agent-kya) check can confirm that an agent is genuine, authorised and within its mandate while the consumer is still steered to the product that pays the highest referral fee. It also says loyalty does not stop agents earning money: consumer-paid subscriptions and disclosed seller fees can fit, if the fee does not influence ranking.[^cn-02]

This is a proposal from a consumer organisation, not a rule. Whether any payment network, agent provider or standards body has adopted it is unknown.

## What does Korea's Financial Services Commission plan for AI agents?

Korea's Financial Services Commission (FSC) announced on 30 December 2026 that it plans to phase in a pilot for AI agents in finance, starting in the first quarter of 2027. The pilot will run under a [regulatory sandbox](../glossary.md#regulatory-sandbox). The FSC chose this approach instead of overhauling the rules from the start.[^fs-01]

- **First phase.** Low-risk services, such as moving money between a user's own accounts and changing payment schedules, and payments for general commerce within specified limits. For those payments, financial companies such as banks, card companies and prepaid service providers will act as payment agents.[^fs-01]
- **Second phase.** Transfers to other people's accounts, and recommending and signing up for low-risk financial products, such as time deposits and travel insurance. The FSC will judge risk by looking at the product or service, the transaction and the kind of action the AI takes.[^fs-01]
- **Checks before a transaction.** An AI-powered transaction will run only after checking the agent's identity, the scope of granted authority (see [mandates](../glossary.md#mandates)) and the user's final approval.[^fs-01]
- **User control.** An agent's judgement will be kept separate from carrying out the action. The user must explicitly confirm and approve the final decision.[^fs-01]
- **Recommendations and records.** When an agent recommends services or products, it must present several alternatives and give the key reasons. Its actions and the reasons for its judgements will be logged in a standard format.[^fs-01]
- **Monitoring.** The FSC plans constant monitoring and feedback. Transaction limits, offering several alternatives and user approval will be additional requirements of the sandbox. After an interim assessment, the authorities may adjust or restrict services.[^fs-01]

The pilot will begin in the first quarter of 2027 with an application and selection process for participating companies. Before the pilot, the FSC and its taskforce will work on standards for the authority and responsibility of AI agents and on an AI code of conduct.[^fs-01]

The selected companies, the amounts of the transaction limits, the exact start day, the timing of the second phase and the text of the planned standards are unknown.[^fs-01] See [Agent payments](agent-payments.md#what-is-koreas-planned-k-agent-payment-protocol) and [Agent identity](agent-identity.md#how-will-koreas-planned-ai-agent-pilot-check-identity).

## What does the FCA advise consumers about AI agents and money?

On 29 December 2026, the UK Financial Conduct Authority (FCA) urged consumers to understand what they allow an AI agent to do before letting it act for them. That includes which financial information or accounts it can access and whether it can act without asking again.[^fc-05]

The FCA encourages consumers to:[^fc-05]

- Start by using AI for research before letting it act on their behalf.
- Understand what accounts or information an agent can access and what it can do without asking again. Never share banking passwords or login details with an AI agent.
- Set clear limits, check important actions and know how to stop the agent or remove its access.
- Check with their bank or financial provider whether agent access is permitted and what protections apply, and use the FCA Firm Checker to see whether a financial firm is authorised.

The FCA published these points with new consumer research. See [Banks and outside agents](../personal-money/banks-and-outside-agents.md#what-did-the-fcas-december-2026-survey-find-about-ai-agents) for the survey results.

## What does the Bank of Jamaica say about mandates?

Brian Langrin, Governor of the Bank of Jamaica, gave opening remarks for a panel at TBRX 2026 in Green Island on 4 December 2026. The Bank for International Settlements (BIS) posted the speech on 31 December 2026. The BIS says the views are the speaker's and do not necessarily reflect those of the BIS. The speech sets out views, not a rule.[^bj-01]

- **Delegation, not just a bank account.** He says agentic means AI that acts, not just advises. Authentication tells a regulator who the customer is, but agentic commerce also requires proof of what the agent was authorized to do.[^bj-01]
- **Mandate before money.** He says industry work on signed [mandates](../glossary.md#mandates) is promising, but he would not regulate around any single protocol. He asks that an agent's authority be checkable across providers, not locked inside one platform, and that it be machine-readable, bounded, revocable and auditable. On instant rails, where [settlement](../glossary.md#settlement) is final, that proof must be checked before the money moves. He defines a mandate as what the customer has allowed the agent to do, and says: "mandate before money."[^bj-01]

He sets out five principles for regulating agents:[^bj-01]

1. **Accountability stays with someone identifiable.** An AI agent must never create an accountability vacuum.
2. **Authority must be bounded:** how much, for what purpose, to whom and for how long. For higher-risk actions, a human should confirm again.
3. **Identity becomes layered:** the person or business, the agent acting for them, the institution behind that agent, and the person being paid. See [Agent identity](agent-identity.md#what-does-the-bank-of-jamaica-say-about-layered-identity).
4. **Auditability must be practical.** If a payment is challenged, a firm should be able to reconstruct what the agent saw, what authority applied and why the payment was allowed.
5. **Autonomy needs brakes.** The more freedom an agent has, the stronger the limits, monitoring, revocation, kill switches and human override must be.

He says he is not asking anyone to make agentic systems risk-free, but that the risk be attributable, observable and controllable.[^bj-01]

For banks and fintechs, he says delegating a decision to an agent does not delegate away their regulatory obligations. He expects them to know which agents can reach which tools, accounts and data; to set risk-based limits, watch agents after deployment and be able to revoke their authority quickly; and to keep real redress for customers, with a human who is accountable.[^bj-01]

On Jamaica, he says NIDS, its National Identification System, confirms who a customer is today. He describes a future model in which a person verifies once, sets clear limits for an agent, and those limits are checked before funds move, and says none of this is something NIDS or JAM-DEX does today.[^bj-01]

He says the Bank would rather regulate underlying functions and risks, such as payments, custody, identity and data access, than write rules around today's architecture. He says the Payments and Fintech Vision 2031 consultation will be published in the coming weeks. The publication date is unknown.[^bj-01]

## What is New York City asking about AI shopping agents?

The New York City Department of Consumer and Worker Protection (DCWP), the city's consumer protection agency, published a call for proposals on "agentic shoppers" in December 2026. It describes agentic shoppers as AI-powered tools that can help consumers research products and services, compare options, provide recommendations, and in some cases complete purchases on a user's behalf. It says agentic commerce may offer significant benefits, but also creates new, unstudied risks to consumers and consumer markets.[^ny-01]

- **Workshop.** On February 19, 2027, DCWP will host a workshop on how consumer protection regulators and advocates should prepare for and respond to the growth of agentic commerce. The full call describes a daylong workshop with two goals: to consolidate the state of learning about agentic commerce, and to provide recommendations on how DCWP and other consumer protection regulators should respond.[^ny-01]
- **Presentation proposals** of no more than 500 words must be submitted by January 8, 2027. Selected presenters will receive an email from DCWP by January 22, 2027.[^ny-01]
- **Written comments** proposing a regulatory approach, or offering analysis to help the Department determine its regulatory approach, must be submitted by March 16, 2027.[^ny-01]

This is a call for proposals and comments, not a proposed rule. The date of any later report, and whether any rulemaking follows, are unknown.

## How does a bank-set limit work for an agent payment?

In a UK pilot with Papa Johns, TrueLayer says an AI agent paid by [Pay by Bank](../glossary.md#pay-by-bank) using Lloyds' and NatWest's [variable recurring payment](../glossary.md#variable-recurring-payments-vrp) APIs. The customer sets up the mandate once, with limits per merchant or over set periods; the bank checks every payment and declines anything above the limit, and the customer can cancel at any time.[^tl-01] It ran in the FCA's Supercharged Sandbox.[^fc-03] See [TrueLayer agentic Pay by Bank](../payments/truelayer.md).

## Sources

[^pm-13]: [AP2 - Agent Payments Protocol Documentation](../sources/pm-13.md). AP2 Protocol, official, retrieved 2026-11-12.
[^bb-01]: [Agentic payments: when payments learn to think](../sources/bb-01.md). Deutsche Bundesbank, official, retrieved 2026-11-29.
[^pm-12]: [GitHub - google-agentic-commerce/AP2: Building a Secure and Interoperable Future for AI-Driven Payments. · GitHub](../sources/pm-12.md). Google (GitHub), official, retrieved 2026-11-12.
[^ja-01]: [Personal AI Agenda 2026 (パーソナルAI白書2026): landing page](../sources/ja-01.md). Japan Personal AI Forum (JPAIF), official, retrieved 2026-12-28.
[^ja-03]: [日本初「パーソナルAI白書2026」を一般社団法人Japan Personal AI Forumが公開 (JPAIF publishes Personal AI Agenda 2026)](../sources/ja-03.md). ASCII STARTUP (PR TIMES release by JPAIF), official, retrieved 2026-12-28.
[^ja-02]: [Personal AI Agenda 2026 (パーソナルAI白書2026) — full report PDF](../sources/ja-02.md). Japan Personal AI Forum (JPAIF), official, retrieved 2026-12-28.
[^pb-05]: [Federal Register](../sources/pb-05.md). Federal Register, official, retrieved 2026-11-12.
[^pb-04]: [AI agents scramble banks' fight with fintechs](../sources/pb-04.md). POLITICO, third-party, retrieved 2026-11-12.
[^pb-01]: [Plaid powers Meta's new AI agent, Muse - Plaid](../sources/pb-01.md). Plaid, official, retrieved 2026-11-12.
[^pb-16]: [Data Transparency Messaging migration guide (Plaid Docs)](../sources/pb-16.md). Plaid Docs, official, retrieved 2026-11-18.
[^jp-01]: [JPMorganChase and Plaid announce an extension to their data access agreement](../sources/jp-01.md). JPMorganChase, official, retrieved 2026-11-18.
[^pb-02]: [Resources - MCP Server - Plaid Docs](../sources/pb-02.md). Plaid Docs, official, retrieved 2026-11-12.
[^pb-03]: [Meta's Muse is attacking one of economy's most profitable weak spots](../sources/pb-03.md). CNBC, third-party, retrieved 2026-11-12.
[^ma-01]: [Keynote address by the Managing Director of the Monetary Authority of Singapore at the Singapore FinTech Festival 2026](../sources/ma-01.md). Monetary Authority of Singapore, official, retrieved 2026-11-20.
[^fr-01]: [Speech by Governor Barr: Some Potential Financial Stability Implications of Artificial Intelligence](../sources/fr-01.md). Board of Governors of the Federal Reserve System, official, retrieved 2026-11-23.
[^fc-01]: [Our approach to Agentic AI](../sources/fc-01.md). Financial Conduct Authority, official, retrieved 2026-11-25.
[^fc-02]: [Using AI agents](../sources/fc-02.md). Financial Conduct Authority, official, retrieved 2026-11-25.
[^fc-04]: [Personal AI agents: good practice and areas for improvement](../sources/fc-04.md). Financial Conduct Authority, official, retrieved 2026-12-04.
[^ci-01]: [Citi Online User Agreement (Section H: Use of Third-party AI Agents)](../sources/ci-01.md). Citi, official, retrieved 2026-11-20.
[^jp-02]: [Digital Services Agreement (J.P. Morgan Chase)](../sources/jp-02.md). JPMorgan Chase, official, retrieved 2026-11-20.
[^id-05]: [Emerging Trend in GenAI: Observations on AI Agents](../sources/id-05.md). FINRA, official, retrieved 2026-11-12.
[^id-06]: [GenAI: Continuing and Emerging Trends (FINRA 2026 oversight report)](../sources/id-06.md). FINRA, official, retrieved 2026-11-12.
[^id-09]: [FINRA Publishes 2027 Regulatory Oversight Report to Help Firms Enhance Investor Protection](../sources/id-09.md). FINRA, official, retrieved 2026-12-15.
[^id-08]: [Artificial Intelligence: Continuing and Emerging Trends (FINRA 2027 oversight report)](../sources/id-08.md). FINRA, official, retrieved 2026-12-15.
[^up-01]: [Introducing Up MCP, a new way to explore your money](../sources/up-01.md). Up, official, retrieved 2026-12-15.
[^up-02]: [Up MCP: Connecting your Up data to AI tools](../sources/up-02.md). Up (blog), official, retrieved 2026-12-15.
[^bt-01]: [BTG conecta contas ao ChatGPT e transforma o chatbot em “analista” da carteira (BTG connects accounts to ChatGPT and turns the chatbot into a portfolio “analyst”)](../sources/bt-01.md). Exame, third-party, retrieved 2026-12-17.
[^bt-02]: [BTG Pactual lança integração de contas de clientes com ChatGPT, Claude e Grok (BTG Pactual launches integration of client accounts with ChatGPT, Claude and Grok)](../sources/bt-02.md). TI Inside, third-party, retrieved 2026-12-17.
[^nd-01]: [Industry Letter: Request for Information Regarding Consumer-Facing Agentic AI](../sources/nd-01.md). New York State Department of Financial Services, official, retrieved 2026-12-04.
[^rg-01]: [Letter to the CFPB, OCC, FDIC and Federal Reserve on AI agent access to financial accounts](../sources/rg-01.md). Office of US Senator Ruben Gallego, official, retrieved 2026-12-04.
[^kb-01]: [KB Kookmin Bank Signs Agreement With KFTC to Build AI Agent Payment Ecosystem](../sources/kb-01.md). Financial News (Korea), English edition, third-party, retrieved 2026-12-04.
[^et-01]: [Exclusive: Card firms struggle to address AI Pickle payment security concerns](../sources/et-01.md). Electronic Times (Korea), English edition, third-party, retrieved 2026-12-07.
[^rb-01]: [Agentic Commerce Payments (Review of Payments System Regulation, Issues Prioritisation)](../sources/rb-01.md). Reserve Bank of Australia, official, retrieved 2026-12-09.
[^rb-02]: [Review of Payments System Regulation – Issues Prioritisation Paper (Media Release 2026-34)](../sources/rb-02.md). Reserve Bank of Australia, official, retrieved 2026-12-09.
[^wf-01]: [Wells Fargo Online Access Agreement](../sources/wf-01.md). Wells Fargo, official, retrieved 2026-12-11.
[^bl-15]: [US banks face pushback on efforts to shift liability for AI agents to consumers](../sources/bl-15.md). Reuters (republished by Kitco), third-party, retrieved 2026-12-11.
[^bv-01]: [BBVA actualiza los contratos de sus clientes con un descargo de responsabilidad ante el mal uso que hagan de la IA](../sources/bv-01.md). El Español, third-party, retrieved 2026-12-28.
[^bv-02]: [BBVA to bar customers from sharing bank passwords with AI agents from February 24](../sources/bv-02.md). Crypto Briefing, third-party, retrieved 2026-12-28.
[^es-01]: [ESMA and national authorities to examine the use of AI in investment services](../sources/es-01.md). European Securities and Markets Authority (ESMA), official, retrieved 2026-12-11.
[^cn-01]: [As AI Agents act on our behalf, whose interests do they serve?](../sources/cn-01.md). Consumers International, official, retrieved 2026-12-02.
[^cn-02]: [Whose Side is the Agent On? A Consumer Framework for Agentic Commerce (report PDF)](../sources/cn-02.md). Consumers International, official, retrieved 2026-12-02.
[^fs-01]: [FSC Plans to Phase In Pilot Implementation of AI Agents to Ensure Safe Adoption in Financial Sector](../sources/fs-01.md). Financial Services Commission (Korea), official, retrieved 2026-12-30.
[^fc-05]: [FCA urges consumers to stay in control, as 1 in 8 comfortable letting AI agents invest on their behalf](../sources/fc-05.md). Financial Conduct Authority, official, retrieved 2026-12-30.
[^bj-01]: [Regulatory perspectives on agentic banking, commerce and the new payments stack](../sources/bj-01.md). Bank of Jamaica (speech posted by the Bank for International Settlements), official, retrieved 2027-01-01.
[^ny-01]: [Call for Proposals on Agentic Shoppers](../sources/ny-01.md). New York City Department of Consumer and Worker Protection (DCWP), official, retrieved 2027-01-01.
[^tl-01]: [Papa Johns and TrueLayer complete UK’s first agentic Pay by Bank payment](../sources/tl-01.md). TrueLayer, official, retrieved 2026-11-30.
[^fc-03]: [Supercharged Sandbox](../sources/fc-03.md). Financial Conduct Authority, official, retrieved 2026-11-30.

---

<!-- footer: generated by afr footer; do not edit -->
[Suggest a correction](https://github.com/edyavno/eds-agentic-finance-rails/issues/new?title=Correction%3A%20rails%2Fmandates-and-data-access.md&body=Page%3A%20rails%2Fmandates-and-data-access.md%0A%0AWhat%20is%20wrong%3A%0A%0AWhat%20is%20right%3A%0A%0ASource%20link%20%28official%20page%20preferred%29%3A%0A) (opens a GitHub issue)
