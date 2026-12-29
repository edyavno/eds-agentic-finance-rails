---
type: gaps
title: Gaps - what we do not know yet
summary: 'Open questions the wiki cannot answer yet, ranked: missing agent terms, order limits, paper trading and more, from unknown fields and reader feedback.'
page_status: current
last_verified: '2026-12-25'
---

# Gaps

Context: [shopping and merchant payments](glossary.md#shopping-and-merchant-payments), [investing and brokerage](glossary.md#investing-and-brokerage), [reading account data only, no money moving](glossary.md#reading-account-data-only-no-money-moving), and sending cash or paying a bill

The biggest open questions are the brokers' agent terms and agreements, none of which are collected yet, and the limits on agent orders. Items come from unknown fields, sources that need a second check and reader feedback, and are removed when a source closes them. Nothing here is a claim about the providers.

## Highest priority

1. **Terms and agreements: none collected.** Needed: Robinhood agentic disclosures and crypto agreement, IBKR Autonomous Trading terms, Coinbase agent terms, Webull, Public, Scalable Capital, Kraken and Aries MCP terms.
2. **Limits.** IBKR AI Partition funding limits ("limits apply"),[^ib-02] Coinbase trade-size and spend rules (announced as coming soon at launch,[^cb-07] since documented as available with the amounts set by each user,[^cb-10] while whether auto-stop cancels open orders is unknown), Public's hosted server (whether it has the 0.11.0 order gate with limits and confirmation),[^pu-11] Scalable Capital order size and spend limits, and order rate limits for every provider.
3. **Paper trading for agents** at Robinhood, Coinbase, IBKR, Webull Cloud MCP and Scalable Capital.
4. **Order types** for Coinbase, Webull, IBKR, Public and Scalable Capital agent orders. Alpaca's are now documented for its Trading MCP server.[^al-09]
   - **Public's 24/5 agent trading.** Which agents, assets and order types it covers, and whether agent limits differ outside regular hours, are not in Public's post.[^pu-17] See [Public](providers/public.md#can-an-ai-agent-trade-at-public).
5. **IBKR Autonomous Trading asset list.** An independent review found IBKR's descriptions inconsistent.[^ib-03]
6. **Primary statements from blockers.** The JPMorgan and Morgan Stanley evidence is from news reports.[^bl-01][^bl-02]
   - Citi's and Chase's own user agreements are now cited on [Banks and outside agents](personal-money/banks-and-outside-agents.md#what-do-the-citi-and-chase-user-agreements-say).[^ci-01][^jp-02] The day each changed is unknown. Bank of America, Citizens and PNC are known only from a TechCrunch report, and PNC's wording is unknown.[^tc-01]
   - Wells Fargo's own agreement is now cited too, effective 2026-11-24.[^wf-01] Bank of America's own page is known only from a Reuters report.[^bl-15]
7. **Aries agent access.** When the MCP server launched, limits on agent orders, notifications when an agent places an order, whether the MCP consent screen lets you leave out trading permission, and whether Aries can revoke an MCP connection itself are not in the Aries pages read.[^ar-01][^ar-03] See [Aries](providers/aries.md#what-is-still-unknown-about-aries).
8. **Independent tests.** Only Robinhood and IBKR have independent write-ups in our sources.[^rh-02][^ib-03]

## Payments and personal money agents

The items below are not brokerage trades. They cover agents paying merchants, tools that only read account data, and bank or cash-movement questions. Each bullet says which.

- **Fees** for agent payments: none of the cited [payments](payments/README.md) sources give them.
- **Production MCP addresses** for Visa Intelligent Commerce and Mastercard Agent Pay. Mastercard does have an official MCP server, but it serves developer documentation only, so whether Agent Pay has an MCP for payments is still unknown.[^pm-19][^pm-20] See [Mastercard Agent Pay](payments/mastercard-agent-pay.md#does-mastercard-have-an-mcp-server).
- **Agent Pay for Machines.** Price, countries and how to join Early Access are not stated on Mastercard's announcement page.[^pm-23]
- **Mastercard and Krungthai Bank (Thailand).** Go-live date, how the shopper approves a payment, limits, fees and merchants for the bank-account proof of concept, and whether it uses Agent Pay's agentic tokens, are not stated in Mastercard's release.[^pm-35]
- **Duty of loyalty.** Whether any payment network, agent provider or standards body has adopted Consumers International's proposed Baseline Duty of Loyalty.[^cn-02]
- **Mastercard Open Finance US.** Whether an AI agent can use it on a consumer's behalf. Mastercard's developer page does not say.[^pm-24]
- **Who approves what** under ACP and x402. It depends on the agent or wallet, and the cited specs do not say.
- **Primary sources** for [JPMorgan Smart Cash](personal-money/jpmorgan-smart-cash.md), which rests on one news report, and for most bank positions on [Banks and outside agents](personal-money/banks-and-outside-agents.md).
- **Whether Meta Muse can pay bills or send money from a bank account.** Meta's payments page names only Link by Stripe and a saved credit card for purchases. In Germany, since 2026-12-07, Muse can pay merchants with PayPal from a linked bank account, which is a purchase, not a bill payment or transfer.[^mm-05] Whether PayPal works with Muse in other EU countries, and whether Muse offers developer access, are also unknown.
- **Whether OpenAI dots can read Finances data.** The dots pages read for this wiki do not mention Finances or Plaid.
- **Agent access to X Money beyond Grok Bot.** The plugin README describes Grok Bot, X's own help pages do not mention agents, and no source gives the separate agent limits.
- **Perplexity's own description of Personal CFO.** The wiki relies on Plaid's posts, because Perplexity's page could not be fetched.
- **The price in the JPMorgan and Plaid data agreement.** The press release says it includes a pricing structure but gives no figure.
- **Whether Chase's card block applies to agents that use ChatGPT Wallet.** The Wall Street Journal report on the block does not mention Wallet, and OpenAI's help page does not mention the block.[^bl-12][^oa-02] The Information's 2026-12-07 report, from one unnamed source, describes Wallet as Chase's first direct integration, set up by verifying in Chase's own app, and describes the declines as applying to card numbers customers give an agent directly. It does not say in so many words whether any Wallet purchase is declined, so this stays open.[^bl-14]
- **JPMorgan's talks with AI firms.** The only source is one news report with one unnamed source. Which firms are involved, and whether any deal follows, are unknown.[^bl-14] See [Banks and outside agents](personal-money/banks-and-outside-agents.md#what-did-the-information-report-in-december).
- **Whether ChatGPT Wallet runs on** Visa Intelligent Commerce or Mastercard Agent Pay. OpenAI names the networks as partners but not the programs.[^oa-01]
- **Nous's own FCA status.** Nous names its FCA-regulated open banking provider, but no cited source says whether Nous itself is authorised or an appointed representative.[^ns-02]
- **Merchant rules beyond eBay, United, Target, Booking.com and Gmarket**, and whether eBay, United or Booking.com grant permission to any agent today.[^eb-01][^ua-02][^tg-01][^bk-01]
- **The airline, date and volume** in the live Mastercard Agent Pay flight purchase. The announcement names none of them.[^pm-17]
- **Know Your Agent protocol.** The Monetary Authority of Singapore says it will facilitate one. Its speech gives no protocol text, date or participants, and no start date for its agentic money sandbox.[^ma-01]
- **Amazon Bedrock AgentCore payments.** The list of AWS Regions and the prices are not in the pages read. The pages do not describe a per-purchase approval step beyond the session budget.[^aw-01][^aw-02][^aw-03] See [AgentCore payments](payments/agentcore-payments.md).
- **Lightspark Agent Accounts.** Price, the countries where consumers can use it, and the MCP address.[^ls-01][^ls-02] See [Lightspark Agent Accounts](payments/lightspark-agent-accounts.md).
- **The Ant International coffee purchase on Agent Pay.** The date, amount, merchant and country are not given. Mastercard's 2026-11-19 text says Agent Pay for Machines was "Introduced in June this year", while the Mastercard page the wiki cites for it is dated 2026-10-20, and the two are not reconciled.[^an-01][^pm-23]
- **AXS agentic bill payments.** The consumer launch date, the MCP address, and which agents can use it beyond those AXS names.[^ax-01]
- **NETS and Ant International's AMP.** The agreement is a memorandum of understanding to explore. No dates or documentation are given.[^nt-01]
- **Coinbase Advisor.** Availability beyond select Coinbase One subscribers, and whether Coinbase's Agent Controls apply to it.[^cb-11][^cb-12]
- **Visa Agentic Ready in Europe.** Whether the 85 or more European acceptance participants are part of the 140 or more in Visa's global figure.[^pm-25][^pm-26]
- **Sardine Know Your Human.** No independent test, and no merchant or agent is named as using it.[^sd-01][^sd-02]
- **Replit Agent purchases with Link and Visa.** Price, countries beyond the US, and whether Link's purchase protections apply.[^rp-01]
- **BNY and Microsoft's Treasury bill negotiation.** The bill's tenor, size and price, the date of the trade itself, and any public specification for BNY's Agentic Negotiation Protocol.[^bn-01] See [Institutional markets](rails/institutional-markets.md).

- **Visa CLI.** Invitation terms, fees, default spend limits, the exact MCP path, and whether live HTTP 402 payments use the [x402](payments/x402.md) protocol. The status docs tell merchants to test payment handling with an MPP server.[^pm-27][^pm-28] See [Visa CLI](payments/visa-cli.md).
- **Klarna in Adyen Agentic checkout.** The URL of Klarna's open payment-handler specification, and the AI platforms where the checkout runs, are not in the announcement.[^pm-29] See [Payments](payments/README.md#klarna-in-adyen-agentic-checkout).
- **Payment Choice Framework.** Affirm and Consumer Reports published a draft for review only, not for real-world use. Test results do not establish improved consumer outcomes or readiness for consumer use.[^cr-01][^cr-02] See [Personal money agents](personal-money/README.md#how-should-an-agent-choose-a-way-to-pay).
- **Stripe agentic tokens (Vault for agents).** Price and general availability are not in Stripe's docs, which say the product is in private preview.[^sp-07] See [Stripe](payments/stripe.md#agentic-tokens-vault-for-agents).
- **Link balance approval thresholds.** Stripe's docs give no default or maximum threshold, and Link balance is not available in New York.[^sp-09] See [Link wallet for agents](payments/link-wallet-for-agents.md#can-an-agent-spend-from-link-without-asking-each-time).
- **Stripe Issuing for agents.** The product is in private preview. Access is by application or by contacting Stripe, and the pages cited are for business accounts, not consumers.[^pm-31] See [Stripe](payments/stripe.md#issuing-for-agents).

- **Aave MCP.** Fees, numeric rate limits, audits of the MCP server, and usage numbers are not in the pages cited. The docs say clients should handle 401 and 429 responses, but they give no figures.[^aa-02] See [Aave MCP](payments/aave-mcp.md).
- **Walmart Agent Gateway.** Which other agents besides [Muse](personal-money/meta-muse.md) can use it, and the default spending-limit figures, are not in the pages cited.[^wm-01][^wm-02]
- **Cashfree Wallet.** Fees, the launch date, any particular wallet licence, and numeric rate limits are not in the pages cited.[^cf-01][^cf-03] See [Cashfree Wallet](payments/cashfree-wallet.md).
- **PayPal Agentic VC.** Which agent commerce services trigger settlement by an Agentic VC is determined by PayPal and is not listed in the merchant terms.[^pm-34] See [PayPal](payments/paypal.md#agentic-vc-merchant-virtual-card-terms).
- **Google Search AI Mode and Wallet.** The 2026-11-23 blog post does not name the countries where the opt-in Wallet connection is available.[^gg-03] See [Gemini with Google Wallet](personal-money/gemini-google-wallet.md#what-about-search-ai-mode).
- **FCA agentic AI pages.** A linked Digital Regulation Cooperation Forum joint statement PDF was not opened for this wiki.[^fc-01]
- **Akamai and Visa TAP.** The account of edge verification is Akamai's own blog, not a Visa source.[^ak-01] See [Agent identity](rails/agent-identity.md).
- **Tasks in Gemini.** Default cap amounts, which merchants it can check out with, and whether Google Pay checkout works outside the United States are not in the post cited.[^gg-04] See [Tasks in Gemini](personal-money/gemini-tasks.md).
- **paymove.** Whether the listed ChatGPT, Claude and Grok connections are live is not in the pages cited.[^pv-01] The 26 November launch post names no bank, country or AI assistant, and does not say whether its live payment used BLIK.[^pv-03] Fees for customers are unknown. See [paymove](payments/paymove.md).
- **GoCardless agentic payments.** Fees, the MCP endpoint, and whether the product is generally available are not in the pages cited.[^gc-01] For helloBill's bill-paying assistant, the date customers can use it and its fees are not in the release.[^gc-04] See [GoCardless agentic payments](payments/gocardless.md).
- **LianLian XCard.** The countries, fees, and the Visa Intelligent Commerce Connect claim are from Lianlian DigiTech's own press release, not a Visa page.[^ll-01] See [Visa Intelligent Commerce](payments/visa-intelligent-commerce.md).
- **Holiday-traffic figures.** Cloudflare Radar and Forter numbers change (Radar hourly; Forter says peak-season figures refresh every hour and others daily). Forter's figures are its own vendor-reported numbers from its merchant network.[^ra-01][^ft-01]
- **Final Cyber Week figures.** Forter, Adobe and HUMAN Security each measure something different (orders, U.S. online spend and clicks from AI services, and agent requests). None of them gives a total in dollars or an order count for agent shopping across the weekend, and Stripe's chief economist gives Link only as a run rate.[^ft-05][^ad-03][^hu-01][^sp-06] The Information reports $20 million through Link over Black Friday to Cyber Monday, without saying where the figure comes from.[^bl-14]
- **x402 Lightning scheme.** The `lnbtc` scheme describes a machine-to-machine invoice and preimage flow. It does not describe a person approving a payment.[^xf-01] See [x402](payments/x402.md).
- **Liability for agent payments.** Deutsche Bundesbank's September 2026 Monthly Report names payments without a mandate, unwanted purchases and fraudulent merchants as cases that need clear liability agreements, and says that rules governing the consent, authorisation and authentication of payments are used to regulate liability.[^bb-01]
- **Australia's central bank on agent payments.** The RBA says formal regulation is premature and may revisit it, but gives no timeline.[^rb-01][^rb-02] See [Mandates and data access](rails/mandates-and-data-access.md#what-does-australias-central-bank-say-about-agent-payments).
- **Lithic Strata.** Which card programs use it, and its price, are not in Lithic's release; it is in private beta.[^li-02] See [Visa Intelligent Commerce](payments/visa-intelligent-commerce.md#who-says-they-work-with-it).
- **AllUnity's x402 facilitator.** Volumes, fees and which agents use it are not in the release.[^au-01] See [Payments](payments/README.md#allunitys-euro-x402-facilitator).
- **Workload Authorization Grant in finance.** No bank, broker or payment company is named as supporting it.[^cl-05] See [Agent identity](rails/agent-identity.md).
- **New York's request for information on consumer agents.** Responses are due 16 February 2027. Whether any rule or guidance follows is unknown.[^nd-01] See [Mandates and data access](rails/mandates-and-data-access.md#what-are-new-yorks-regulator-and-a-us-senator-asking).
- **Senator Gallego's questions to US bank regulators.** He asked for answers by 15 December 2026. Whether the agencies replied, and what they said, is unknown.[^rg-01]
- **Whether agent payment protocols keep the payee intact.** A University of Notre Dame preprint, not peer reviewed, finds that none of the AP2, ACP, Visa TAP or x402 combinations it studied that carry a payee address protects it all the way to the wallet signature. Whether the protocol maintainers agree, or have changed anything, is unknown.[^sk-01] See [AP2 vs ACP vs x402](analyses/ap2-vs-acp-vs-x402.md#does-the-approved-payee-reach-the-wallet).
- **EU banks and agent payments.** The European Banking Authority gives survey shares (14% working on agentic AI in payments) but names no bank and no product.[^ea-01]
- **Coinbase Wallet MCP.** Fees, the regions where the agent wallet is available, and the full list of supported AI apps beyond those in the setup guide. The docs say there is no starter spending allowance; you set the limit.[^cb-14][^cb-15] See [Coinbase](providers/coinbase.md#what-is-coinbase-wallet-mcp).
- **Tasklet agent purchases.** The countries, fees, and whether Link's purchase protections apply to Tasklet orders are not in the post.[^tk-01] See [Link wallet for agents](payments/link-wallet-for-agents.md#how-does-tasklet-buy-with-link).
- **Gmarket and outside agents.** Which agents besides OpenAI's dots Gmarket has approved, and the agreed scope, are not in the release.[^gm-01]
- **TermiX security incident.** TermiX's own posts do not give losses, the number of wallets or users affected, how the attackers got in, whether the Skills vulnerability and the attack on its Quant services are linked, or whether users will be reimbursed.[^tx-01][^tx-02] See [Local MCP servers and CLIs](rails/local-mcp-and-cli.md#what-should-builders-watch-for-with-local-servers).
- **Korean card companies and AI agent payments.** The only source is a machine-translated news report on a 2 December meeting. It names no measures, and no statement from the Credit Finance Association or from Pickle was found. Any guidance from Korean financial authorities is unknown.[^et-01] See [Which merchants block AI shopping agents?](payments/merchants-and-outside-agents.md#what-do-card-companies-in-korea-say-about-agent-card-payments)
- **Robinhood's analyst ratings tool.** Which company supplies the ratings is not named; Robinhood's video says only "third party market data providers".[^rh-14] See [Robinhood](providers/robinhood.md).
- **South Korea's agent payment framework.** The only source read is a machine-translated news report. KB Kookmin Bank's own release was not found, and the framework's details and pilot dates are unknown.[^kb-01]
- **Claude Duet and scheduled tasks.** Anthropic says Duet won't always ask first before an important action such as a purchase, for example on a scheduled task, while its safety article says paying is never covered by a "don't ask me again" rule. How these fit together, and when Duet reaches the EEA, the UK and Switzerland, are unknown.[^cl-07][^cl-03] See [Claude Duet](personal-money/claude-duet.md).
- **Stripe Provisioning in Claude Duet.** Fees and default spending limits are not in Stripe's post.[^sp-12]
- **LHV AI.** Fees, how long a proposal stays valid, and whether UK customers can use it are not in LHV's release.[^lh-01] See [LHV AI](personal-money/lhv.md).
- **Bank terms and the law.** Whether California's consumer bureau or other states act on terms like Wells Fargo's, and how Regulation E applies to agent transactions, are unknown.[^bl-15][^wf-01] Answers to the House Democrats' letter to FSOC were requested by 22 December 2026; they are lawmakers, not a regulator.[^hf-01]
- **AgentCore checkout.** Pricing is not in AWS's post, and the pre-approved amount for later charges is Stripe only at launch.[^aw-06]
- **UCP checkout on more platforms.** Google gives no dates for PayPal and WooCommerce onboarding or for Tasks in Gemini.[^gg-05]
- **Cross River and Skyfire pilot.** The 100% and 45% checkout figures are the companies' own, from a Black Friday pilot; the number of purchases, merchants and consumers is not given.[^xr-01]
- **ESMA's review of AI in investment services.** It runs during 2027; findings are unknown.[^es-01] See [Mandates and data access](rails/mandates-and-data-access.md#what-will-eu-markets-regulators-review-in-2027).
- **MPP compared with x402.** The side-by-side comparison cited is Solana's developer documentation, which has no date and no adoption figures, not MPP's own specification.[^so-02]
- **SukuPay.** Fees, limits and how each send is approved are not in SukuPay's press release.[^su-01] See [SukuPay](personal-money/sukupay.md).
- **OneBank AI Card.** Whether it is available outside Japan, and fees other than reissue, are not stated.[^ob-01] See [OneBank AI Card](personal-money/onebank-ai-card.md).
- **OneBank AI Card first two weeks.** The exact payment count and yen volume behind SmartBank's usage figures for 2026-12-08 to 2026-12-21, and the share of payments declined, are not given; SmartBank says several hundred payments.[^ob-03] See [OneBank AI Card](personal-money/onebank-ai-card.md).
- **China UnionPay APOP.** Which issuers and merchants are live participants, fees, and whether the framework works for cross-border payments outside mainland China are not stated in the pages read.[^uy-01][^uy-02] See [China UnionPay APOP](payments/unionpay-apop.md).
- **Parchment MCP.** Whether the MCP server is restricted by geography is not stated in the docs read, and no independent test of the server was found.[^pc-01][^pc-03] See [Remote MCP with OAuth](rails/remote-mcp-oauth.md#what-does-parchments-trading-mcp-server-do).
- **UCP checkout profiles.** The third-party interim report found UCP profiles at only 11 of 147 stores and says a missing profile may reflect a block, an error or a different address, so how many stores actually support UCP checkout is unknown.[^as-01]
- **Up MCP.** Which accounts are eligible, and any fees, are not stated.[^up-01] See [Banks and outside agents](personal-money/banks-and-outside-agents.md#what-do-banks-offer-their-own-customers-for-ai-tools).
- **FINRA's 2027 report.** It covers member firms' own AI agents, not customers' agents, and whether FINRA will issue further rulemaking or guidance on AI is not settled; FINRA says it is assessing this.[^id-08] See [Mandates and data access](rails/mandates-and-data-access.md#what-does-finras-2027-report-say-about-ai-agents).
- **MONEI agent checkout.** Pricing and how many merchants use it are not stated.[^mn-01]
- **x402 clearing scheme.** The specification lists the Base mainnet operator address as reserved until mainnet launch, and the x402 docs say the scheme is available on Base Sepolia, a test network.[^xf-02] See [x402](payments/x402.md#where-it-shows-up).
- **Safra Agentic Trader.** Only a news report by Valor International was found, with no Safra page, so every provider field is unknown.[^sf-01] See [Safra](providers/safra.md).
- **Emirates NBD Agentic Control Centre.** Which AI agents can be connected, and whether each agent purchase needs the cardholder's approval, are not stated.[^en-01]
- **Starling agentic payments.** The report that they are available comes from The Paypers; no Starling newsroom post was found, and the article does not say how each payment is approved in this update.[^st-02] See [Starling Assistant](personal-money/starling-assistant.md#is-it-available-now).

## Unknown fields by provider

See the `unknown` values in [data/providers.csv](data/providers.csv) or the [Trading](trading.md) page.

## Leads and other directories (not evidence)

These cards are prior art or competing directories. They are leads only: use them to find official sources, not to back a provider field or a factual claim about a broker or rail.

- Broker and finance MCP lists: awesome-broker-mcp,[^pa-01] awesome-finance-mcp,[^pa-02] awesome-finance-agent,[^pa-05] and the Finance & Fintech section of awesome-mcp-servers.[^pa-06]
- Agent-payments lists: awesome-payment-agent-skills[^pa-03] and awesome_mpp.[^pa-04]
- Other directories and explainers: FintechAI Directory,[^pa-07] Agentic Rails Atlas (Mastercard Agent Pay explainer),[^pa-08] AgentBroker Index (Fidelity page),[^pa-09] and The Agentic Trader (Interactive Brokers guide).[^pa-10]

## Sources

[^ib-02]: [Interactive Brokers Introduces Autonomous Trading](sources/ib-02.md). Interactive Brokers, official, retrieved 2026-11-12.
[^cb-07]: [Coinbase for Agents: Your AI Agent Can Now Trade and Pay with Coinbase](sources/cb-07.md). Coinbase, official, retrieved 2026-11-12.
[^cb-10]: [Coinbase for Agents introduces new Agent Controls](sources/cb-10.md). Coinbase, official, retrieved 2026-11-18.
[^pu-11]: [Enforce preflight and user confirmation on every order — 0.11.0 (pull request 19)](sources/pu-11.md). Public.com (GitHub), official, retrieved 2026-11-18.
[^al-09]: [Trading API MCP](sources/al-09.md). Alpaca Docs, official, retrieved 2026-11-19.
[^pu-17]: [Public on X: "Update: AI Agents on Public can now trade 24/5."](sources/pu-17.md). Public (@public on X), official, retrieved 2026-12-04.
[^ib-03]: [IBKR Autonomous Trading: What the AI Partition Lets an AI Trade Without Asking, Read Off IBKR's Pages — DeskTested](sources/ib-03.md). DeskTested, third-party, retrieved 2026-11-12.
[^bl-01]: [JPMorgan blocks outside AI agents like Muse, Instinct from account access](sources/bl-01.md). CNBC, third-party, retrieved 2026-11-12.
[^bl-02]: [Scoop: Unvetted AI agents are accessing U.S. bank accounts](sources/bl-02.md). Axios, third-party, retrieved 2026-11-12.
[^ci-01]: [Citi Online User Agreement (Section H: Use of Third-party AI Agents)](sources/ci-01.md). Citi, official, retrieved 2026-11-20.
[^jp-02]: [Digital Services Agreement (J.P. Morgan Chase)](sources/jp-02.md). JPMorgan Chase, official, retrieved 2026-11-20.
[^tc-01]: [More banks say customers using AI agents are on their own — even if they get hacked (TechCrunch)](sources/tc-01.md). TechCrunch, third-party, retrieved 2026-11-20.
[^wf-01]: [Wells Fargo Online Access Agreement](sources/wf-01.md). Wells Fargo, official, retrieved 2026-12-11.
[^bl-15]: [US banks face pushback on efforts to shift liability for AI agents to consumers](sources/bl-15.md). Reuters (republished by Kitco), third-party, retrieved 2026-12-11.
[^ar-01]: [One MCP for Stocks, Options, and Prediction Markets (Aries MCP)](sources/ar-01.md). Aries (Finance.dev docs), official, retrieved 2026-12-26.
[^ar-03]: [Configure Approval Prompts in Claude Code (Aries guide)](sources/ar-03.md). Aries (Finance.dev docs), official, retrieved 2026-12-26.
[^rh-02]: [Robinhood MCP Server: What 73 Tools and an OAuth Handshake Look Like Up Close — DeskTested](sources/rh-02.md). DeskTested, third-party, retrieved 2026-11-12.
[^pm-19]: [Mastercard Developers Agent Toolkit](sources/pm-19.md). Mastercard Developers, official, retrieved 2026-11-19.
[^pm-20]: [Use the MCP SDK (Mastercard Developers Agent Toolkit FAQ)](sources/pm-20.md). Mastercard Developers, official, retrieved 2026-11-19.
[^pm-23]: [What happens when AI agents start paying each other? Watch Mastercard Agent Pay for Machines in action](sources/pm-23.md). Mastercard, official, retrieved 2026-11-19.
[^pm-35]: [Mastercard and Krungthai Bank expand agentic commerce with bank account payments](sources/pm-35.md). Mastercard (via PR Newswire), official, retrieved 2026-12-02.
[^cn-02]: [Whose Side is the Agent On? A Consumer Framework for Agentic Commerce (report PDF)](sources/cn-02.md). Consumers International, official, retrieved 2026-12-02.
[^pm-24]: [Mastercard Open Finance US (Mastercard Developers documentation)](sources/pm-24.md). Mastercard Developers, official, retrieved 2026-11-19.
[^mm-05]: [Muse startet in Deutschland: der persönliche KI-Agent, den du steuerst](sources/mm-05.md). Meta (German newsroom), official, retrieved 2026-12-09.
[^bl-12]: [AI bots are using credit cards. Banks are racing to keep up. (The Wall Street Journal, via Mint)](sources/bl-12.md). The Wall Street Journal (syndicated on Mint), third-party, retrieved 2026-11-19.
[^oa-02]: [Making purchases with ChatGPT Wallet](sources/oa-02.md). OpenAI Help Center, official, retrieved 2026-11-19.
[^bl-14]: [JPMorgan in Talks With AI Firms to Integrate Card Payments by Personal Agents (The Information)](sources/bl-14.md). The Information, third-party, retrieved 2026-12-09.
[^oa-01]: [Introducing ChatGPT Wallet](sources/oa-01.md). OpenAI, official, retrieved 2026-11-15.
[^ns-02]: [Terms of use - Nous](sources/ns-02.md). Nous, official, retrieved 2026-11-15.
[^eb-01]: [User Agreement - eBay](sources/eb-01.md). eBay, official, retrieved 2026-11-15.
[^ua-02]: [Unauthorized third-party AI agents or assistants - United Airlines](sources/ua-02.md). United Airlines, official, retrieved 2026-11-15.
[^tg-01]: [Terms & Conditions : Target](sources/tg-01.md). Target, official, retrieved 2026-11-18.
[^bk-01]: [Booking.com: Terms and Conditions (Customer terms of service)](sources/bk-01.md). Booking.com, official, retrieved 2026-11-18.
[^pm-17]: [Travelport, Booked AI, Basis Theory, and Mastercard complete live end-to-end agentic flight purchase](sources/pm-17.md). Mastercard, official, retrieved 2026-11-18.
[^ma-01]: [Keynote address by the Managing Director of the Monetary Authority of Singapore at the Singapore FinTech Festival 2026](sources/ma-01.md). Monetary Authority of Singapore, official, retrieved 2026-11-20.
[^aw-01]: [AWS Marketplace now supports agentic payments with AgentCore](sources/aw-01.md). Amazon Web Services, official, retrieved 2026-11-20.
[^aw-02]: [Enable AI agents to pay for AWS Marketplace x402 products with Amazon Bedrock AgentCore payments](sources/aw-02.md). Amazon Web Services (AWS Machine Learning Blog), official, retrieved 2026-11-20.
[^aw-03]: [Amazon Bedrock AgentCore payments: Enable secure microtransaction payments for AI agents](sources/aw-03.md). Amazon Web Services (AgentCore Developer Guide), official, retrieved 2026-11-20.
[^ls-01]: [Lightspark Launches Agent Accounts for AI Agents to Make and Receive Payments](sources/ls-01.md). Lightspark (via GlobeNewswire), official, retrieved 2026-11-20.
[^ls-02]: [Agent Accounts (Lightspark documentation)](sources/ls-02.md). Lightspark (documentation), official, retrieved 2026-11-20.
[^an-01]: [Mastercard and Ant International Advance Trusted Agentic Commerce in Asia Pacific (Ant International page)](sources/an-01.md). Mastercard (posted by Ant International), official, retrieved 2026-11-20.
[^ax-01]: [AXS Pioneers Agentic Bill Payments in South-East Asia, Opening Its Bill Payment Network to AI-Powered Partners](sources/ax-01.md). AXS, official, retrieved 2026-11-20.
[^nt-01]: [NETS and Ant International Deepen Partnership to Empower Singapore’s Businesses for a Future in Agentic Commerce with Agentic Mobile Protocol](sources/nt-01.md). NETS (Network for Electronic Transfers), official, retrieved 2026-11-20.
[^cb-11]: [Coinbase Advisor](sources/cb-11.md). Coinbase, official, retrieved 2026-11-20.
[^cb-12]: [System Update: Take control of your money with Coinbase](sources/cb-12.md). Coinbase, official, retrieved 2026-11-20.
[^pm-25]: [Visa Expands Agentic Ready to Help Scale Trusted AI Commerce across Europe](sources/pm-25.md). Visa (Visa UK newsroom), official, retrieved 2026-11-20.
[^pm-26]: [CORRECTING and REPLACING Visa Expands Agentic Ready to Help Scale Trusted AI Commerce Globally](sources/pm-26.md). Visa, official, retrieved 2026-11-20.
[^sd-01]: [Know Your Human (KYH): Fraud prevention for agentic commerce](sources/sd-01.md). Sardine, official, retrieved 2026-11-20.
[^sd-02]: [Know Your Human (KYH) for Agentic Commerce - Sardine](sources/sd-02.md). Sardine, official, retrieved 2026-11-20.
[^rp-01]: [Replit Agent can now buy for your business and help you reach customers](sources/rp-01.md). Replit, official, retrieved 2026-11-20.
[^bn-01]: [BNY and Microsoft Complete First Agentic Negotiation of a U.S. Treasury Trade](sources/bn-01.md). BNY, official, retrieved 2026-11-20.
[^pm-27]: [Visa CLI docs: Introduction](sources/pm-27.md). Visa CLI docs (Visa Crypto Labs), official, retrieved 2026-11-23.
[^pm-28]: [Visa CLI docs: What's live today](sources/pm-28.md). Visa CLI docs (Visa Crypto Labs), official, retrieved 2026-11-23.
[^pm-29]: [Adyen Merchants Can Now Offer Klarna in AI Agent Checkout](sources/pm-29.md). Klarna and Adyen (Business Wire release on Klarna's investor site), official, retrieved 2026-11-23.
[^cr-01]: [A Consumer-First Standard for AI Payments (Affirm and Consumer Reports case study)](sources/cr-01.md). Affirm and Consumer Reports, official, retrieved 2026-11-23.
[^cr-02]: [GitHub - consumer-reports-innovation-lab/payment-choice-framework](sources/cr-02.md). Consumer Reports Innovation Lab (GitHub), with Affirm, official, retrieved 2026-11-23.
[^sp-07]: [Agentic tokens - Stripe Documentation](sources/sp-07.md). Stripe Docs, official, retrieved 2026-12-09.
[^sp-09]: [Pay with a Link balance - Stripe Documentation](sources/sp-09.md). Stripe Docs, official, retrieved 2026-12-09.
[^pm-31]: [Issuing for agents - Stripe Documentation](sources/pm-31.md). Stripe Docs, official, retrieved 2026-11-23.
[^aa-02]: [Get Started with Aave MCP](sources/aa-02.md). Aave, official, retrieved 2026-11-23.
[^wm-01]: [Walmart’s Black Friday Deals Continue. Meta’s Muse Can Now Shop Them, Too.](sources/wm-01.md). Walmart, official, retrieved 2026-11-25.
[^wm-02]: [Making It Possible for Agents to Shop on Behalf of Customers](sources/wm-02.md). Walmart, official, retrieved 2026-11-25.
[^cf-01]: [Cashfree Wallet](sources/cf-01.md). Cashfree, official, retrieved 2026-11-25.
[^cf-03]: [AgentPay MCP Integration Guide](sources/cf-03.md). Cashfree, official, retrieved 2026-11-25.
[^pm-34]: [PayPal Agentic Commerce Merchant Virtual Card Terms](sources/pm-34.md). PayPal, official, retrieved 2026-11-25.
[^gg-03]: [A more tailored Google Search that’s uniquely yours](sources/gg-03.md). Google, official, retrieved 2026-11-25.
[^fc-01]: [Our approach to Agentic AI](sources/fc-01.md). Financial Conduct Authority, official, retrieved 2026-11-25.
[^ak-01]: [Make Holiday Shopping Agent-Ready with Visa TAP](sources/ak-01.md). Akamai, official, retrieved 2026-11-25.
[^gg-04]: [Put Gemini to work for you](sources/gg-04.md). Google, official, retrieved 2026-11-27.
[^pv-01]: [AI Payments](sources/pv-01.md). paymove, official, retrieved 2026-11-27.
[^pv-03]: [Paymove Agentic Commerce launch: what we showed on 26 November 2026](sources/pv-03.md). Paymove, official, retrieved 2026-12-07.
[^gc-01]: [Take payments through AI agents](sources/gc-01.md). GoCardless, official, retrieved 2026-11-27.
[^gc-04]: [GoCardless brings agentic payments to UK household bills in partnership with AI startup helloBill](sources/gc-04.md). GoCardless, official, retrieved 2026-12-09.
[^ll-01]: [Lianlian DigiTech Launches LianLian XCard](sources/ll-01.md). Lianlian DigiTech (PR Newswire), official, retrieved 2026-11-27.
[^ra-01]: [Personal agents are shopping this holiday season](sources/ra-01.md). Cloudflare, official, retrieved 2026-11-27.
[^ft-01]: [Agentic BFCM: how AI agents shop Black Friday & Cyber Monday 2026](sources/ft-01.md). Forter, official, retrieved 2026-11-27.
[^ft-05]: [Cyber Week 2026: What AI Shopping Agents Did at Checkout](sources/ft-05.md). Forter, official, retrieved 2026-12-02.
[^ad-03]: [Adobe: U.S. Cyber Monday Hits Record $15.6 Billion Online with AI Traffic to Retail Sites Up 91% YoY](sources/ad-03.md). Adobe, official, retrieved 2026-12-02.
[^hu-01]: [How AI Agents Shopped on Black Friday and Cyber Monday](sources/hu-01.md). HUMAN Security, official, retrieved 2026-12-02.
[^sp-06]: [Ernie Tedeschi on X: "Agentic data update: Black Friday was the busiest day yet for agentic shopping; Cyber Monday was 2nd"](sources/sp-06.md). Ernie Tedeschi (@ernietedeschi on X), Stripe's chief economist, personal account, third-party, retrieved 2026-12-02.
[^xf-01]: [Scheme: exact on Bitcoin Lightning (lnbtc)](sources/xf-01.md). x402 Foundation, official, retrieved 2026-11-27.
[^bb-01]: [Agentic payments: when payments learn to think](sources/bb-01.md). Deutsche Bundesbank, official, retrieved 2026-11-29.
[^rb-01]: [Agentic Commerce Payments (Review of Payments System Regulation, Issues Prioritisation)](sources/rb-01.md). Reserve Bank of Australia, official, retrieved 2026-12-09.
[^rb-02]: [Review of Payments System Regulation – Issues Prioritisation Paper (Media Release 2026-34)](sources/rb-02.md). Reserve Bank of Australia, official, retrieved 2026-12-09.
[^li-02]: [Lithic Enables AI Agent Payments Powered by Visa Intelligent Commerce (Business Wire, via Yahoo Finance)](sources/li-02.md). Lithic (Business Wire release, syndicated on Yahoo Finance), official, retrieved 2026-12-09.
[^au-01]: [AllUnity brings agentic payments to European businesses as an alternative to US tech infrastructure](sources/au-01.md). AllUnity, official, retrieved 2026-12-09.
[^cl-05]: [Workload Authorization Grant (Claude by Anthropic)](sources/cl-05.md). Anthropic, official, retrieved 2026-12-09.
[^nd-01]: [Industry Letter: Request for Information Regarding Consumer-Facing Agentic AI](sources/nd-01.md). New York State Department of Financial Services, official, retrieved 2026-12-04.
[^rg-01]: [Letter to the CFPB, OCC, FDIC and Federal Reserve on AI agent access to financial accounts](sources/rg-01.md). Office of US Senator Ruben Gallego, official, retrieved 2026-12-04.
[^sk-01]: [SoK: Trust Boundaries Between Agent Commerce Protocols and Crypto Wallets (arXiv preprint)](sources/sk-01.md). Shengwei You, Aditya Joshi, Andrey Kuehlkamp and Jarek Nabrzyski (University of Notre Dame), on arXiv, third-party, retrieved 2026-12-04.
[^ea-01]: [EBA Innovation Trends Factsheet 2026](sources/ea-01.md). European Banking Authority, official, retrieved 2026-12-04.
[^cb-14]: [Coinbase for Agents adds support for self-custody wallets](sources/cb-14.md). Coinbase, official, retrieved 2026-12-04.
[^cb-15]: [Wallet MCP (Coinbase Developer Documentation)](sources/cb-15.md). Coinbase Developer Platform, official, retrieved 2026-12-04.
[^tk-01]: [Give your agent a wallet](sources/tk-01.md). Tasklet, official, retrieved 2026-12-04.
[^gm-01]: [“쇼핑비서로 더 편하게” G마켓, 챗GPT 기반 AI에이전트 ‘Dots’ 쇼핑 서비스 제공 (Gmarket offers shopping with ChatGPT-based AI agent Dots)](sources/gm-01.md). Shinsegae Group Newsroom (Gmarket), official, retrieved 2026-12-04.
[^tx-01]: [TermiX on X: "TermiX Security Update — Quant Services Paused"](sources/tx-01.md). TermiX (@termix_ai on X), official, retrieved 2026-12-07.
[^tx-02]: [TermiX on X: "TermiX Skills Security Alert"](sources/tx-02.md). TermiX (@termix_ai on X), official, retrieved 2026-12-07.
[^et-01]: [Exclusive: Card firms struggle to address AI Pickle payment security concerns](sources/et-01.md). Electronic Times (Korea), English edition, third-party, retrieved 2026-12-07.
[^rh-14]: [Robinhood on X: "See what the analysts think, without leaving your chat."](sources/rh-14.md). Robinhood (@RobinhoodApp on X), official, retrieved 2026-12-07.
[^kb-01]: [KB Kookmin Bank Signs Agreement With KFTC to Build AI Agent Payment Ecosystem](sources/kb-01.md). Financial News (Korea), English edition, third-party, retrieved 2026-12-04.
[^cl-07]: [Claude Duet is out of research preview](sources/cl-07.md). Anthropic (Claude changelog), official, retrieved 2026-12-11.
[^cl-03]: [Claude Duet safety, privacy and security](sources/cl-03.md). Anthropic, official, retrieved 2026-11-18.
[^sp-12]: [Launch and grow your business faster with Stripe in Claude Duet](sources/sp-12.md). Stripe, official, retrieved 2026-12-11.
[^lh-01]: [LHV launches agentic payments and investing](sources/lh-01.md). LHV, official, retrieved 2026-12-11.
[^hf-01]: [Ranking Member Maxine Waters and Congresswoman Brittany Pettersen Urge Immediate FSOC Action Amid Growing AI Threats to Americans’ Financial Accounts and U.S. Financial Stability](sources/hf-01.md). House Financial Services Committee Democrats, official, retrieved 2026-12-11.
[^aw-06]: [AgentCore payments now supports agentic commerce, with Stripe, PayPal and Amazon Pay](sources/aw-06.md). Amazon Web Services (AWS Machine Learning Blog), official, retrieved 2026-12-11.
[^gg-05]: [UCP checkout expands across Google and more platforms](sources/gg-05.md). Google (The Keyword), official, retrieved 2026-12-11.
[^xr-01]: [Cross River and Skyfire Deliver 100% Agent Checkout Success Through Know Your Agent](sources/xr-01.md). Cross River, official, retrieved 2026-12-11.
[^es-01]: [ESMA and national authorities to examine the use of AI in investment services](sources/es-01.md). European Securities and Markets Authority (ESMA), official, retrieved 2026-12-11.
[^so-02]: [Pay-per-call & agents](sources/so-02.md). Solana (developer documentation), official, retrieved 2026-12-11.
[^su-01]: [SukuPay Launches Agentic Remittances: Send Money Home with One Sentence, No App Required](sources/su-01.md). SukuPay (via ACCESS Newswire), official, retrieved 2026-12-11.
[^ob-01]: [ワンバンク、日本初のAIエージェント専用 プリペイドカード「AIカード」を提供開始 (OneBank launches "AI Card", a prepaid card for AI agents)](sources/ob-01.md). Smartbank, official, retrieved 2026-12-15.
[^ob-03]: [スマートバンク、国内のAIエージェント決済を後押しする共同実験パートナーを募集 (SmartBank Seeks Partners for Joint Experiments to Advance AI Agent Payments in Japan)](sources/ob-03.md). SmartBank (Smartbank), official, retrieved 2026-12-25.
[^uy-01]: [中国银联正式启动智能体支付开放合作计划 (China UnionPay officially launches its agentic payment open cooperation plan)](sources/uy-01.md). China UnionPay (中国银联), official, retrieved 2026-12-25.
[^uy-02]: [让 AI 的每一次行动都能被识别、授权、追溯与查验 (KYA: making every AI action identifiable, authorizable, traceable and verifiable)](sources/uy-02.md). China UnionPay (中国银联), official, retrieved 2026-12-25.
[^pc-01]: [MCP server for AI agents (Parchment developer docs)](sources/pc-01.md). Parchment (docs.parchment.trade), official, retrieved 2026-12-25.
[^pc-03]: [Parchment Launches MCP Server for Trading From Claude and Other AI Apps](sources/pc-03.md). SuiWire, third-party, retrieved 2026-12-25.
[^as-01]: [State of Agentic Commerce · December 2026 (interim report)](sources/as-01.md). agentic-commerce.sh, third-party, retrieved 2026-12-25.
[^up-01]: [Introducing Up MCP, a new way to explore your money](sources/up-01.md). Up, official, retrieved 2026-12-15.
[^id-08]: [Artificial Intelligence: Continuing and Emerging Trends (FINRA 2027 oversight report)](sources/id-08.md). FINRA, official, retrieved 2026-12-15.
[^mn-01]: [MONEI Checkout Is Now Ready for AI Shoppers](sources/mn-01.md). MONEI, official, retrieved 2026-12-15.
[^xf-02]: [docs(specs): add clearing payment scheme specification (x402 pull request #4619)](sources/xf-02.md). x402 Foundation (GitHub), official, retrieved 2026-12-15.
[^sf-01]: [Safra lets clients connect their AI agents to its trading platform](sources/sf-01.md). Valor International, third-party, retrieved 2026-12-15.
[^en-01]: [Emirates NBD becomes first bank in the region to launch agentic commerce capabilities and payment passkeys](sources/en-01.md). Emirates NBD, official, retrieved 2026-12-15.
[^st-02]: [Starling Bank makes agentic payments available in its app](sources/st-02.md). The Paypers, third-party, retrieved 2026-12-15.
[^pa-01]: [GitHub - mphinance/awesome-broker-mcp: Which brokers can an AI actually trade through? A verified directory of broker MCP servers — official vs commun](sources/pa-01.md). mphinance (GitHub), third-party, retrieved 2026-11-12.
[^pa-02]: [GitHub - BlockRunAI/awesome-finance-mcp: A curated list of MCP servers for AI finance agents · GitHub](sources/pa-02.md). BlockRunAI (GitHub), third-party, retrieved 2026-11-12.
[^pa-05]: [GitHub - macoloye/awesome-finance-agent: A curated list of finance agent SDKs, MCP tools, wallet infrastructure, safeguards, simulation systems, and s](sources/pa-05.md). macoloye (GitHub), third-party, retrieved 2026-11-12.
[^pa-06]: [awesome-mcp-servers: Finance & Fintech section](sources/pa-06.md). punkpeye (GitHub), third-party, retrieved 2026-11-12.
[^pa-03]: [GitHub - frankxai/awesome-payment-agent-skills: Web-first payment-agent skills: mandates, auth, settlement. Human spend cap required. · GitHub](sources/pa-03.md). frankxai (GitHub), third-party, retrieved 2026-11-12.
[^pa-04]: [GitHub - mpp-best/awesome_mpp: A curated list of open-source AI agent payment & x402 projects, SDKs and tools. Full directory at mpp.best · GitHub](sources/pa-04.md). mpp-best (GitHub), third-party, retrieved 2026-11-12.
[^pa-07]: [FintechAI Directory — AI Tools for Finance, Curated by Finance Professionals](sources/pa-07.md). FintechAI Directory, third-party, retrieved 2026-11-12.
[^pa-08]: [Mastercard Agent Pay explained: agentic tokens, Verifiable Intent and Know Your Agent - Agentic Rails Atlas](sources/pa-08.md). atlas.merces.ai, third-party, retrieved 2026-11-12.
[^pa-09]: [Fidelity Investments MCP: AI agent access (ChatGPT, Claude)](sources/pa-09.md). agentbrokerindex.com, third-party, retrieved 2026-11-12.
[^pa-10]: [How do I connect an AI agent to Interactive Brokers?](sources/pa-10.md). theagentictrader.com, third-party, retrieved 2026-11-12.

---

<!-- footer: generated by afr footer; do not edit -->
[Suggest a correction](https://github.com/edyavno/eds-agentic-finance-rails/issues/new?title=Correction%3A%20gaps.md&body=Page%3A%20gaps.md%0A%0AWhat%20is%20wrong%3A%0A%0AWhat%20is%20right%3A%0A%0ASource%20link%20%28official%20page%20preferred%29%3A%0A) (opens a GitHub issue)
