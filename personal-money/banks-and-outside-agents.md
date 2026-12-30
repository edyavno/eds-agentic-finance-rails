---
type: personal-money
title: Banks and outside agents
summary: What news reports say about big US banks blocking or limiting outside AI agents, including Chase's block on agents shopping with a card number, the read-only middle ground, and the US data-rights rule in the background.
page_status: current
last_verified: '2026-12-17'
---

# Banks and outside agents

Context: [reading account data only, no money moving](../glossary.md#reading-account-data-only-no-money-moving), [shopping and merchant payments](../glossary.md#shopping-and-merchant-payments), and sending cash or paying a bill

Most of what is known here comes from news reports, not from the banks. Each line says which.

## The short version

- Several big US banks block outside AI agents that log in with a customer's password.[^bl-01][^bl-02][^bl-08]
- Most allow, or are moving toward, read-only access through approved data connections.[^bl-02] See [open banking](../glossary.md#open-banking).
- JPMorgan Chase also blocks agents that shop with a card number a customer gives them, according to a Wall Street Journal report.[^bl-12][^bl-13] See [shopping with a card](#what-about-shopping-with-a-card).
- The Information reported on 2026-12-07, from one unnamed source, that JPMorgan is in talks with several AI firms about letting their agents use Chase cards directly. JPMorgan declined to comment.[^bl-14] See [the December report](#what-did-the-information-report-in-december).
- Some banks are building their own AI tools, such as [JPMorgan Smart Cash](jpmorgan-smart-cash.md)[^bl-01] and, in the UK, [Starling Assistant](starling-assistant.md).[^st-01]
- Citi and JPMorgan Chase now say in their own user agreements that if you give an outside AI agent your login, they treat the agent's actions as yours.[^ci-01][^jp-02] See [the Citi and Chase terms](#what-do-the-citi-and-chase-user-agreements-say).
- Wells Fargo's Online Access Agreement, effective 2026-11-24, says an AI agent's instructions are treated as yours without further verification, that the bank has no obligation to investigate them, and that "Your use of any AI Agent is AT YOUR OWN RISK."[^wf-01] See [the Wells Fargo terms](#what-does-the-wells-fargo-agreement-say).
- Reuters reported on 2026-12-07 that California's consumer protection bureau is looking into whether such terms unfairly shift AI-agent losses onto customers.[^bl-15] Two House Democrats asked US regulators on 2026-12-09 to address unauthorized AI agent access to financial accounts.[^hf-01]
- In Estonia, LHV lets customers connect Claude, ChatGPT or another MCP app to the bank, and confirm each payment or order the assistant prepares in the LHV app.[^lh-01] See [LHV AI](lhv.md).
- The UK's Financial Conduct Authority published pages on 2026-11-24 for firms and for consumers about AI agents in financial services.[^fc-01][^fc-02]
- In Australia, Up launched Up MCP on 2026-11-30, an optional, read-only connection from eligible accounts to ChatGPT or Claude. Up says a connected AI "cannot transfer money, make payments, change account settings or take action on a customer's behalf."[^up-01] See [banks' own connections for AI tools](#what-do-banks-offer-their-own-customers-for-ai-tools).
- In the UAE, Emirates NBD launched an Agentic Control Centre in its ENBD X app on 2026-12-14, where cardholders can review and manage the AI agents connected to their cards and set monthly and per-transaction limits.[^en-01] See [banks' own connections for AI tools](#what-do-banks-offer-their-own-customers-for-ai-tools).
- In Spain, El Español reported that BBVA updated its Multichannel Contract with a clause on third-party AI tools effective 2027-02-24, under which operations made with or relying on such tools are binding on the customer. A statement attributed to BBVA says access credentials must not be handed to third parties, including AI agents, outside channels expressly enabled by BBVA.[^bv-01]

## Bank by bank (news reports)

- **JPMorgan Chase.** Its CEO said it will not allow outside agents into customer accounts. A spokeswoman confirmed the bank blocks external AI agents from acting for retail customers, and said it supports customer-authorized data sharing through open banking providers. CNBC says agents can see some data, such as balances, read-only through Plaid or another connector, but cannot send money or pay a bill. There is no timeline for more access.[^bl-01] The Wall Street Journal later reported that Chase also blocks agents when consumers give the bots their card information, according to people familiar with the matter. See [shopping with a card](#what-about-shopping-with-a-card).[^bl-12]
- **Morgan Stanley.** Has begun blocking third-party agents from its platforms, according to people familiar with the decision. A spokesperson said the bank had not seen "rogue AI agents accessing our platforms."[^bl-02]
- **Citi.** Says it does not let third-party AI agents log into customer accounts or transact directly, but allows some read-only access through approved open-banking providers, as reported by Yahoo Finance.[^bl-08]
- **Bank of America and Wells Fargo.** Named among the banks limiting third-party agent access. The cited reports give no bank-specific detail.[^bl-02][^bl-08]
  Wells Fargo's own agreement is now cited [below](#what-does-the-wells-fargo-agreement-say). Reuters reports that Bank of America added a page warning that customers who give AI agents their login credentials will be held responsible for any resulting activity.[^bl-15]
- **Schwab.** Covered on the [overview](../overview.md), because it blocks some agents while running its own MCP pilot.

## What do the Citi and Chase user agreements say?

These two come from the banks' own terms, not from news reports. Both say an outside AI agent you give your login to acts with your authority.

**Citi.** Its Online User Agreement says it was last updated November 2026 to add a new Section H on third-party AI agents. The exact day is unknown.[^ci-01]

- Section H cautions customers against using any third-party AI agent to access their accounts or use digital services through Citi Online or Citi Mobile.[^ci-01]
- If a customer gives their Online Credentials to a third-party AI agent, or otherwise lets it access their accounts, Citi says it will consider any access and actions taken by the agent as authorized by the customer.[^ci-01]
- Citi says the same applies if those credentials are further shared, leaked or otherwise distributed to other persons or AI agents.[^ci-01]
- Citi says it has no responsibility to investigate the authority or validity of such actions, even if they conflict with the customer's instructions to the agent. It says the customer is responsible for errors from the agent's incorrect interpretation or execution, and for unintended actions or actions beyond the authority given.[^ci-01]
- Citi says that by letting an agent access their accounts the customer authorizes Citi to disclose their information, including sensitive personal information, to the agent, and that the Citi Privacy Notice does not apply to the agent.[^ci-01]
- The terms say they do not apply to AI agents, tools or features that Citi itself provides.[^ci-01]

**JPMorgan Chase.** Its Digital Services Agreement is marked "Last updated: November 2026". The exact day is unknown.[^jp-02]

- A notice says that, effective 2026-10-27, third parties, including External AI, automated tools or data aggregators, are prohibited from using the customer's Login Credentials to access Chase's digital platforms or the customer's accounts or services.[^jp-02]
- Chase says it permits third-party applications and tools, including External AI, to access customer account data through approved application programming interfaces (APIs) with the customer's authorization.[^jp-02]
- Chase tells customers who have shared Login Credentials with any third party to change them.[^jp-02]
- If a customer permits, directs or facilitates a third party, including External AI, to access their accounts, Chase says the customer is deemed to expressly authorize that third party to transact in the account and the actions it initiates. Chase says it will treat that party's actions or instructions as evidence of the customer's authorization.[^jp-02]
- Chase says the customer is responsible for resulting errors, including unintended actions, transactions the customer did not intend and actions that exceed the authority given.[^jp-02]
- The agreement says that, subject to applicable law, the customer assumes the entire risk for the fraudulent, unauthorized or otherwise improper use of their login credentials.[^jp-02]
- The wiki read an excerpt of the agreement, not the whole document.[^jp-02]

## What does the Wells Fargo agreement say?

This comes from the bank's own terms. Wells Fargo's Online Access Agreement, version effective 2026-11-24, has a Section 15 on AI agents.[^wf-01] Its summary of changes says requests submitted through a third-party AI tool may be treated as if they came directly from you, and that Wells Fargo may restrict or block access from certain third-party AI tools.[^wf-02]

- **What counts.** An AI agent is any software that takes autonomous, semi-autonomous or non-autonomous action on someone's behalf.[^wf-01]
- **Not the bank's tool.** Wells Fargo says it does not provide, control or endorse AI agents and does not monitor their security or data handling. Using one means consenting to sharing your account and personal information with it.[^wf-01]
- **Treated as you.** Unless law or regulation says otherwise, if you give an agent your login or otherwise authorize it, its instructions and transactions are deemed initiated and authorized by you, without further verification, and the bank has no obligation to investigate them.[^wf-01]
- **Your risk.** "Your use of any AI Agent is AT YOUR OWN RISK." You are responsible for monitoring the agent, keeping it within the authority you gave, the accuracy of your instructions and, unless law says otherwise, its errors, unintended actions and actions beyond its authority.[^wf-01]
- **Revoking access.** You must revoke an agent's access yourself and remain responsible for its activity until you notify the bank.[^wf-01]
- **Bank controls.** The bank may require you to register your agents, change or end API access for agents, and limit or block any agent's access.[^wf-01]
- **Age.** Customers under 18 may not let an agent use the service.[^wf-01]

## What do reports and a regulator say about other banks' new terms?

- TechCrunch reported on 2026-11-18 that Citi had changed its terms of service that week.[^tc-01]
- TechCrunch says JPMorgan and Bank of America "announced similar policies last month", and that PNC changed its terms on the day of the article.[^tc-01]
- TechCrunch says Citizens emailed its customers that week, warning that they are on the hook for anything their AI assistant does, according to an email TechCrunch saw.[^tc-01]
- These are TechCrunch's accounts. The wiki has not seen Bank of America's, Citizens' or PNC's own wording, so those details are unknown, and PNC's wording is unknown.[^tc-01]
- The Monetary Authority of Singapore said on 2026-11-19 that it would not advise giving personal agents login credentials to financial accounts, as there is insufficient assurance of safety.[^ma-01] See [Mandates and data access](../rails/mandates-and-data-access.md#what-have-a-regulator-and-two-banks-said-about-agent-authority).
- Reuters reported on 2026-12-07 that California's consumer protection bureau is looking into whether the largest US banks are unfairly seeking to hold customers responsible for losses tied to AI agents. Rohit Chopra, secretary of the California Business and Consumer Services Agency, told Reuters: "I am concerned the banks are trying to pass off on consumers a liability that should be the banks' or the AI provider's."[^bl-15]
- Reuters also says JPMorgan amended its digital services agreement in October, that Regulation E in most cases caps a customer's liability for unauthorized electronic transfers at $500, and that the banks did not comment on how it applies to agents. These are Reuters' accounts.[^bl-15]
- Representatives Maxine Waters and Brittany Pettersen, Democrats on the House Financial Services Committee, wrote to the Financial Stability Oversight Council (FSOC) before its 2026-12-10 meeting. They cited reports of unauthorized AI access to customers' accounts and banks blocking third-party agents, and asked FSOC's AI Working Group to address "unauthorized AI agent access to financial accounts". They are lawmakers, not a regulator, and asked for written answers by 2026-12-22.[^hf-01]
- In a 16 November 2026 speech, Federal Reserve Governor Michael S. Barr said major banks now report finding AI agents attempting to take actions in retail customer accounts, without the bank being able to verify authenticity, consent, and alignment with customer instructions. He called for strict authentication, explicit consent verification for specific actions, and technical controls limiting agent capabilities.[^fr-01]
- The UK's Financial Conduct Authority (FCA) published firm and consumer pages on 2026-11-24. The firm page tells technology providers to consider whether they are carrying out regulated activities, including payments services, and says the FCA has powers to intervene if regulated financial services are offered without authorisation. It tells regulated firms to consider how they know they are dealing with an agent, what consents are in place, what the agent may do, and whether it is appropriate to accept payments instructed by an AI agent, or from a digital wallet controlled by an AI agent.[^fc-01] The consumer page says people should understand how a tool works and what protections they might have if something goes wrong, and consider whether to consent to every transaction, set limits, or let decisions be made for them. It also warns of scams and of the risks of providing bank account details to AI agents.[^fc-02] See [Mandates and data access](../rails/mandates-and-data-access.md#what-have-a-regulator-and-two-banks-said-about-agent-authority).
- GoCardless, a UK payments company, says it was selected for the FCA's Live AI Testing Programme and, working alongside that programme, completed what it calls the UK's first agentic account-to-account payment, a recurring donation to Trussell. A GoCardless-hosted MCP server can set up a Direct Debit mandate or a one-off bank payment; a secure form opens in the chat, and the agent does not get the payer's bank details. The product is in early access for UK merchants taking payments in GBP.[^gc-01][^gc-02][^gc-03] See [GoCardless agentic payments](../payments/gocardless.md).

## What do banks offer their own customers for AI tools?

Some banks now offer their own way for customers to connect AI tools, or to control agents that use their cards.

**Up (Australia), Up MCP.** On 2026-11-30 Up announced Up MCP, an optional way for customers to link eligible Up accounts to AI tools such as ChatGPT and Claude over [MCP](../glossary.md#mcp) and ask questions about their financial activity, such as categorising weekend spending or finding subscriptions. Up says it is the first Australian bank to let customers connect their financial data to ChatGPT and Claude.[^up-01]

- **Read-only.** "Up MCP is read-only, meaning connected AI can analyse approved account information but cannot transfer money, make payments, change account settings or take action on a customer's behalf."[^up-01] The blog says it is optional and off by default.[^up-02]
- **Permission and revoking.** Customers must choose to connect, and no data is shared without their permission. "Access can be revoked at any time directly in the Up app."[^up-01]
- **Login details.** The customer approves the connection in the Up app, and Up login details aren't shared with the AI tool.[^up-02]
- **After disconnecting.** Up warns that how an AI service uses shared information is outside Up's control, and that disconnecting does not delete information the service has already received.[^up-02]
- Unlike [LHV AI](lhv.md), which lets an assistant prepare payments and investment orders for the customer to confirm, Up MCP cannot move money.[^lh-01]
- Which accounts are eligible, and any fees, are unknown.

**Emirates NBD (UAE), Agentic Control Centre.** On 2026-12-14 Emirates NBD said it introduced agentic commerce capabilities and payment passkeys through its ENBD X mobile banking app, and called itself the first bank in the region to enable the feature.[^en-01]

- **Agent controls.** The Agentic Control Centre in the ENBD X app lets cardholders review and manage AI agents connected to their cards, set monthly spending and individual transaction limits, and monitor purchases made on their behalf.[^en-01]
- **Payment passkeys.** Emirates NBD is also introducing [payment passkeys](../glossary.md#passkey), which combine payment tokenisation with device biometrics such as fingerprint and facial recognition, in place of passwords and one-time passcodes. It says it is the first bank in the region to let customers create both Visa and Mastercard payment passkeys for their credit cards.[^en-01]
- Which AI agents can be connected, and whether each agent purchase needs the cardholder's approval, are unknown.

**BTG Pactual (Brazil), MCP connection to ChatGPT, Claude and Grok.** On 2026-12-14 news reports said BTG Pactual began a phased release of an [MCP](../glossary.md#mcp) connection that lets clients in its Investimentos (investments), Empresas (business) and Banking segments connect their accounts to ChatGPT, Claude and Grok.[^bt-01][^bt-02][^bt-03] The wiki found no page from BTG itself, so this section rests on three news reports in Portuguese.

- **Read-only.** The reports say the connector only reads information. It does not make payments, transfers, investments or redemptions, and Exame adds that the assistant can at most simulate a scenario.[^bt-01][^bt-02]
- **Permission and revoking.** The reports say the connection is made only with the client's express authorization, through secure authentication at BTG Pactual. Using an AI platform does not turn sharing on, and the client can see active connections and revoke them at any time.[^bt-01][^bt-02]
- **Rollout.** It is being released to clients in phases.[^bt-01][^bt-03]
- BTG's own terms, the dates for each client group, and any fees are unknown.

## What has BBVA in Spain changed in its contract about AI agents?

This account rests on two news reports. No public BBVA notice is published online, so the bank's own document is known only through the quotations those reports reproduce.[^bv-01]

- El Español, a Spanish news outlet, reported on 2026-12-24 that BBVA sent customers an update to its Contrato Multicanal (Multichannel Contract) adding a clause on the use of third-party AI tools, and that the BBVA app's terms are updated too.[^bv-01]
- The clause takes effect on 2027-02-24. Customers can cancel the Multichannel Contract during the two months after receiving the notice; otherwise the bank treats them as accepting the change.[^bv-01]
- In the wording El Español quotes, operations or contracts made using, based on or supported by third-party AI systems or models are binding on the customer, who must take the resulting responsibilities.[^bv-01]
- The same quoted text says BBVA will not be responsible for the decisions, actions or errors of third-party AI models or agents the customer uses, and that such tools can make mistakes, misread instructions or take actions the customer did not foresee.[^bv-01]
- The quoted text also says BBVA may limit, suspend or interrupt a customer's activity for security, fraud-prevention or data-protection reasons.[^bv-01]
- A statement the article attributes to BBVA says the change reinforces existing principles, including that access credentials must not be handed to third parties, including AI agents, outside channels expressly enabled by BBVA.[^bv-01]
- Crypto Briefing, an English-language news outlet, reported the same change on 2026-12-26, attributing it to a post from Kalshi, and says BBVA has signaled it could offer approved access channels for select AI models in the future.[^bv-02]

## What did the FCA's December 2026 survey find about AI agents?

The UK Financial Conduct Authority (FCA) published consumer research on 29 December 2026. Attest conducted it for the FCA in December 2026 among a nationally representative sample of 667 UK adults aged 18 and over.[^fc-05]

- **Investing.** When asked to imagine having £100 to invest, 12% said they would be comfortable letting a personal AI agent invest without approving every trade. In that scenario, 8% would allow the agent to invest within limits they had set, and 4% would allow it without predefined limits or approval.[^fc-05]
- **Other actions.** 19% would be comfortable letting an agent recommend and carry out a switch of a financial product, and 18% a purchase, after the agent received their approval.[^fc-05]
- **Moving money and paying.** 50% would not be comfortable letting an agent move money between their accounts, and 48% would not be comfortable letting it pay a bill or a friend.[^fc-05]
- **Benefits and use.** Saving time on research was one benefit consumers saw (34%). 30% of 18–24-year-olds said they had already used a personal AI agent, compared with 16% of all adults.[^fc-05]
- **Protection.** 32% would not expect any protection if an AI agent made an investment that lost money, and 18% did not know what protection might apply. The FCA says protections depend on the circumstances and the firms involved.[^fc-05]

The FCA tells consumers never to share banking passwords or login details with an AI agent, and to check with their bank or financial provider whether agent access is permitted and what protections apply.[^fc-05] Its full guidance is on [Mandates and data access](../rails/mandates-and-data-access.md#what-does-the-fca-advise-consumers-about-ai-agents-and-money).

## What does Korea's planned AI agent pilot mean for banks?

On 30 December 2026, Korea's Financial Services Commission (FSC) announced plans for a pilot starting in the first quarter of 2027 under a [regulatory sandbox](../glossary.md#regulatory-sandbox). The first phase includes agents moving money between a user's own accounts, changing payment schedules and making general commerce payments within specified limits. For those payments, banks, card companies and prepaid service providers are examples of the financial companies that would act as payment agents.[^fs-01]

Each AI-powered transaction would require checks of the agent's identity, the scope of its authority and the user's final approval. Which banks or other companies will take part is unknown; the application and selection process begins in the first quarter of 2027.[^fs-01] Details: [Mandates and data access](../rails/mandates-and-data-access.md#what-does-koreas-financial-services-commission-plan-for-ai-agents).

## Why banks say they are worried

- Banks are finding unvetted agents inside customer accounts. These usually log in with the customer's permission and password, which most banks' rules forbid. Some agents appear to act on their own, beyond the user's instructions.[^bl-02]
- Many banks cannot tell whether account activity is directed by the user.[^bl-02]
- Reuters could not independently verify the specific incidents, according to Yahoo Finance.[^bl-08]

## The middle ground

Reading data is one thing, and moving money is another. Banks already allow read-only connections for budgeting apps.[^bl-02] Yahoo Finance says a standard way to give agents scoped, limited power to transact does not exist yet.[^bl-08] For a card-based approach with limits, see the [Robinhood Agentic Credit Card](../payments/robinhood-agentic-credit-card.md).

Banks are also getting tools to tell agents apart. On 2026-11-16 Plaid launched [Agent Detection](../glossary.md#agent-detection), which lets a bank see whether a session is a person or an AI agent and which AI provider the agent is linked to, so it can decide how to handle each one.[^pb-06]

## What is the JPMorgan and Plaid data agreement?

On 2025-09-16 JPMorganChase and Plaid announced a renewed data access agreement that continues to let their shared customers use products that rely on their bank data. The press release says the agreement includes a pricing structure and sets out commitments on safe, secure and consistent access, and that it would not affect Plaid's current customer agreements and pricing. The release does not give the price.[^jp-01] The price is unknown. Plaid is the [data aggregator](../glossary.md#data-aggregator) behind several personal agents: see [Plaid](plaid.md#which-assistants-connect-through-plaid).

## What about shopping with a card?

On 2026-11-13 the Wall Street Journal reported, citing people familiar with the matter, that JPMorgan Chase has been blocking agents when consumers give the bots their card information. The same report says Chase has been slow to allow other solutions that rival banks are trying, and has been at odds with the Visa and Mastercard [agentic tokens](../glossary.md#agentic-token) that Stripe's Link uses.[^bl-12] PYMNTS summarized the report the same way.[^bl-13]

- **Other banks.** The report says cards from Bank of America, Capital One and Citigroup are being used by agents when consumers enable them.[^bl-12][^bl-13]
- **Link and Chase cards.** The report says Stripe's mechanism can be used for Chase cards and other issuers. For those, Stripe's wallet uses a one-time [virtual card](../glossary.md#virtual-card) for the purchase amount, then charges the shopper's own card.[^bl-12] See [Link wallet for agents](../payments/link-wallet-for-agents.md#does-link-work-with-chase-cards).
- **ChatGPT Wallet and Chase.** OpenAI's help page says that to add a Chase card to [ChatGPT Wallet](../payments/chatgpt-wallet.md#how-do-i-add-a-chase-card), you must be the primary cardholder and approve the connection in the Chase mobile app.[^oa-02] The report above is about agents given a card number, and it does not mention Wallet. A later report in The Information describes Wallet as Chase's own integration, set up through the Chase app, and describes the declines as applying to card numbers given to an agent directly. It does not say in so many words whether any Wallet purchase is declined.[^bl-14] See [below](#what-did-the-information-report-in-december).

### What did The Information report in December?

On 2026-12-07 The Information reported, citing one person familiar with the matter, that JPMorgan Chase is in talks with several leading AI firms about direct integrations that would let agents use customers' Chase cards to buy for them. JPMorgan declined to comment.[^bl-14] Everything in this section is the report's account.

- **Who leads it.** The report says Saad Khatri, JPMorgan's managing director of payments, leads the effort.[^bl-14]
- **The first integration.** It describes OpenAI's [ChatGPT Wallet](../payments/chatgpt-wallet.md) as the bank's first such integration, where Chase customers add their cards after verifying their identity in Chase's own app.[^bl-14]
- **Card numbers given to agents.** It says the bank has been declining transactions when it detects agents using card numbers that customers gave the agent directly.[^bl-14]
- **Network tokens.** It says JPMorgan has not allowed Visa and Mastercard to turn Chase cards into [agentic tokens](../glossary.md#agentic-token) for agent payments.[^bl-14]
- **Other agents today.** It says Muse and Instinct users can add Chase cards indirectly through Stripe's Link or Shopify's Shop Pay, where Stripe issues a single-use virtual card, so the charge shows on the customer's card as coming from Stripe.[^bl-14] See [Link wallet for agents](../payments/link-wallet-for-agents.md#does-link-work-with-chase-cards).
- **Others' responses.** Visa told the publication it works closely with issuers including JPMorgan Chase. Mastercard and Stripe did not comment, and Meta and Instinct declined to comment.[^bl-14]

Which AI firms are in the talks, and whether any deal follows, are unknown.

## The data-rights rule (background)

Rules are background here, not a focus. The CFPB's personal financial data rights rule (Section 1033) went through a reconsideration notice in August 2025.[^pb-05] A November 2026 POLITICO report says bank lobbyists see the rule, then at the White House budget office, as a possible way to regulate AI agents.[^pb-04] More on [Mandates and data access](../rails/mandates-and-data-access.md).

## Unknown

Whether California's consumer bureau or other states act on the banks' new terms, how Regulation E applies to agent transactions, and how US regulators answer the House Democrats' letter.[^bl-15][^hf-01] Primary statements from most of these banks, and the price in the JPMorgan and Plaid agreement. Whether Chase's card block applies to agents that use ChatGPT Wallet is also unknown; a December news report describes Wallet as Chase's own integration but does not answer it directly.[^bl-14] Which AI firms JPMorgan is talking to is unknown. The exact days on which Citi's and Chase's terms changed are unknown, and so are Bank of America's, Citizens' and PNC's own wording. This is listed on [gaps](../gaps.md).

All pages: [Personal money agents](README.md).

## Sources

[^bl-01]: [JPMorgan blocks outside AI agents like Muse, Instinct from account access](../sources/bl-01.md). CNBC, third-party, retrieved 2026-11-12.
[^bl-02]: [Scoop: Unvetted AI agents are accessing U.S. bank accounts](../sources/bl-02.md). Axios, third-party, retrieved 2026-11-12.
[^bl-08]: [Five Major Banks Are Blocking AI Agents From Logging Into Customer Accounts](../sources/bl-08.md). Yahoo Finance, third-party, retrieved 2026-11-12.
[^bl-12]: [AI bots are using credit cards. Banks are racing to keep up. (The Wall Street Journal, via Mint)](../sources/bl-12.md). The Wall Street Journal (syndicated on Mint), third-party, retrieved 2026-11-19.
[^bl-13]: [JPMorgan Stops AI Agents From Using Customer Credit Cards (PYMNTS)](../sources/bl-13.md). PYMNTS, third-party, retrieved 2026-11-19.
[^bl-14]: [JPMorgan in Talks With AI Firms to Integrate Card Payments by Personal Agents (The Information)](../sources/bl-14.md). The Information, third-party, retrieved 2026-12-09.
[^st-01]: ['Talk to transact': Starling customers can use their voice to send money](../sources/st-01.md). Starling Bank, official, retrieved 2026-11-18.
[^ci-01]: [Citi Online User Agreement (Section H: Use of Third-party AI Agents)](../sources/ci-01.md). Citi, official, retrieved 2026-11-20.
[^jp-02]: [Digital Services Agreement (J.P. Morgan Chase)](../sources/jp-02.md). JPMorgan Chase, official, retrieved 2026-11-20.
[^wf-01]: [Wells Fargo Online Access Agreement](../sources/wf-01.md). Wells Fargo, official, retrieved 2026-12-11.
[^bl-15]: [US banks face pushback on efforts to shift liability for AI agents to consumers](../sources/bl-15.md). Reuters (republished by Kitco), third-party, retrieved 2026-12-11.
[^hf-01]: [Ranking Member Maxine Waters and Congresswoman Brittany Pettersen Urge Immediate FSOC Action Amid Growing AI Threats to Americans’ Financial Accounts and U.S. Financial Stability](../sources/hf-01.md). House Financial Services Committee Democrats, official, retrieved 2026-12-11.
[^lh-01]: [LHV launches agentic payments and investing](../sources/lh-01.md). LHV, official, retrieved 2026-12-11.
[^fc-01]: [Our approach to Agentic AI](../sources/fc-01.md). Financial Conduct Authority, official, retrieved 2026-11-25.
[^fc-02]: [Using AI agents](../sources/fc-02.md). Financial Conduct Authority, official, retrieved 2026-11-25.
[^up-01]: [Introducing Up MCP, a new way to explore your money](../sources/up-01.md). Up, official, retrieved 2026-12-15.
[^en-01]: [Emirates NBD becomes first bank in the region to launch agentic commerce capabilities and payment passkeys](../sources/en-01.md). Emirates NBD, official, retrieved 2026-12-15.
[^bv-01]: [BBVA actualiza los contratos de sus clientes con un descargo de responsabilidad ante el mal uso que hagan de la IA](../sources/bv-01.md). El Español, third-party, retrieved 2026-12-28.
[^wf-02]: [We Are Updating Our Online Access Agreement](../sources/wf-02.md). Wells Fargo, official, retrieved 2026-12-11.
[^tc-01]: [More banks say customers using AI agents are on their own — even if they get hacked (TechCrunch)](../sources/tc-01.md). TechCrunch, third-party, retrieved 2026-11-20.
[^ma-01]: [Keynote address by the Managing Director of the Monetary Authority of Singapore at the Singapore FinTech Festival 2026](../sources/ma-01.md). Monetary Authority of Singapore, official, retrieved 2026-11-20.
[^fr-01]: [Speech by Governor Barr: Some Potential Financial Stability Implications of Artificial Intelligence](../sources/fr-01.md). Board of Governors of the Federal Reserve System, official, retrieved 2026-11-23.
[^gc-01]: [Take payments through AI agents](../sources/gc-01.md). GoCardless, official, retrieved 2026-11-27.
[^gc-02]: [What we learned building the UK’s first agentic bank payment](../sources/gc-02.md). GoCardless, official, retrieved 2026-11-27.
[^gc-03]: [How we collected the UK’s first agentic account-to-account payment with Trussell](../sources/gc-03.md). GoCardless, official, retrieved 2026-11-27.
[^up-02]: [Up MCP: Connecting your Up data to AI tools](../sources/up-02.md). Up (blog), official, retrieved 2026-12-15.
[^bt-01]: [BTG conecta contas ao ChatGPT e transforma o chatbot em “analista” da carteira (BTG connects accounts to ChatGPT and turns the chatbot into a portfolio “analyst”)](../sources/bt-01.md). Exame, third-party, retrieved 2026-12-17.
[^bt-02]: [BTG Pactual lança integração de contas de clientes com ChatGPT, Claude e Grok (BTG Pactual launches integration of client accounts with ChatGPT, Claude and Grok)](../sources/bt-02.md). TI Inside, third-party, retrieved 2026-12-17.
[^bt-03]: [BTG Pactual lança integração de contas de clientes com ChatGPT, Claude e Grok (Valor Econômico)](../sources/bt-03.md). Valor Econômico, third-party, retrieved 2026-12-17.
[^bv-02]: [BBVA to bar customers from sharing bank passwords with AI agents from February 24](../sources/bv-02.md). Crypto Briefing, third-party, retrieved 2026-12-28.
[^fc-05]: [FCA urges consumers to stay in control, as 1 in 8 comfortable letting AI agents invest on their behalf](../sources/fc-05.md). Financial Conduct Authority, official, retrieved 2026-12-30.
[^fs-01]: [FSC Plans to Phase In Pilot Implementation of AI Agents to Ensure Safe Adoption in Financial Sector](../sources/fs-01.md). Financial Services Commission (Korea), official, retrieved 2026-12-30.
[^pb-06]: [Introducing Agent Detection: building trust in the age of agentic finance](../sources/pb-06.md). Plaid, official, retrieved 2026-11-18.
[^jp-01]: [JPMorganChase and Plaid announce an extension to their data access agreement](../sources/jp-01.md). JPMorganChase, official, retrieved 2026-11-18.
[^oa-02]: [Making purchases with ChatGPT Wallet](../sources/oa-02.md). OpenAI Help Center, official, retrieved 2026-11-19.
[^pb-05]: [Federal Register](../sources/pb-05.md). Federal Register, official, retrieved 2026-11-12.
[^pb-04]: [AI agents scramble banks' fight with fintechs](../sources/pb-04.md). POLITICO, third-party, retrieved 2026-11-12.

---

<!-- footer: generated by afr footer; do not edit -->
[Suggest a correction](https://github.com/edyavno/eds-agentic-finance-rails/issues/new?title=Correction%3A%20personal-money%2Fbanks-and-outside-agents.md&body=Page%3A%20personal-money%2Fbanks-and-outside-agents.md%0A%0AWhat%20is%20wrong%3A%0A%0AWhat%20is%20right%3A%0A%0ASource%20link%20%28official%20page%20preferred%29%3A%0A) (opens a GitHub issue)
