---
title: Index
summary: Every page in the wiki, generated from page headers.
page_status: current
---

# Index

Context: [shopping and merchant payments](glossary.md#shopping-and-merchant-payments), [investing and brokerage](glossary.md#investing-and-brokerage), and [reading account data only, no money moving](glossary.md#reading-account-data-only-no-money-moving)

**How AI agents connect to money**

How brokers, banks and payment networks let AI agents trade, pay and manage money, and who approves what.

Every page in the wiki, generated from page headers.

## For agents

- How to read and cite: [AGENTS.md](AGENTS.md). Entry point: [llms.txt](llms.txt).

## Start here

- [README.md](README.md): What this wiki is and how to use it
- [AGENTS.md](AGENTS.md): How to read and cite the wiki: where to start, source cards, unknowns, freshness
- [Overview - the race to be agent-friendly](overview.md): Which financial providers let AI agents read accounts, trade or pay, which keep them out, and what changed in 2026. Every fact links to its source.
- [Glossary](glossary.md): Short, plain-English definitions of recurring terms in this wiki, including MCP, OAuth, paper trading, payment tokens, open banking, and related agent-finance vocabulary.
- [Trading](trading.md): Trading: which brokers let AI agents trade, who approves, and every broker's key fields (generated)
- [FAQ: AI agents and money](faq.md): Short cited answers to common questions
- [Agentic payments](payments/README.md): Agentic payments: card networks, payment tokens, commerce and payment protocols
- [Personal money agents](personal-money/README.md): Personal money agents, bank AI tools, and how banks treat outside agents
- [Gaps - what we do not know yet](gaps.md): Open questions the wiki cannot answer yet, ranked: missing agent terms, order limits, paper trading and more, from unknown fields and reader feedback.

## Providers

- [Alpaca](providers/alpaca.md) (current): Alpaca's hosted Trading MCP uses OAuth for live and paper accounts; a local MCP and a CLI use API keys. No broker-side per-order approval is documented.
- [Aries](providers/aries.md) (current): Aries (RAM Financial LLC) hosts an official MCP server with OAuth sign-in for live and simulation accounts. Its order tools ask the AI to show each order first, but Aries says that is not an enforced approval.
- [Coinbase](providers/coinbase.md) (current): Coinbase for Agents: a remote MCP with OAuth for allowlisted clients, or a local CLI with an API key or Coinbase sign-in. Coinbase enforces trade limits, and a dedicated portfolio is optional.
- [Interactive Brokers](providers/interactive-brokers.md) (current): Remote MCP connector. By default the AI drafts trade instructions you review and submit; eligible accounts can enable Autonomous Trading in an AI Partition.
- [Kraken](providers/kraken.md) (current): Kraken ships a local MCP server with its CLI. It runs on your own machine, can trade live only when you turn on trading services, and asks you to approve each order, withdrawal or transfer.
- [Public](providers/public.md) (current): Public runs a hosted MCP server at mcp.public.com/mcp for Claude, ChatGPT, Codex, Meta Muse, Perplexity and Grok. Most apps sign in with OAuth; Muse uses a Public API key. Every trade is a real order, with no paper mode.
- [Robinhood](providers/robinhood.md) (current): Remote Trading MCP with OAuth. Agents read all Robinhood accounts but trade only in a dedicated agentic (MCP) account; per-order approval is an optional toggle.
- [Safra](providers/safra.md) (current): According to Valor International, Safra's brokerage in Brazil is launching Agentic Trader, which lets clients connect their own AI agent over MCP. Every transaction must be confirmed in the app or internet banking. Provider fields are unknown.
- [Scalable Capital](providers/scalable-capital.md) (current): Scalable Capital runs an MCP server with four access levels you set in its web app. Buy and sell orders need Full access, and each order needs your fresh, explicit confirmation of a preview.
- [Webull](providers/webull.md) (current): Webull's hosted Cloud MCP prepares trades you confirm in the Webull app; its local OpenAPI MCP places orders directly, with risk limits and a sandbox default.

## Payments

- [Agentic payments](payments/README.md) (current): How agent payments (also called agentic payments) work: card-network programs, payment tokens, wallets, protocols and agent cards, plus merchants that ban agents.
- [Aave MCP](payments/aave-mcp.md) (current): Aave's official MCP server for Aave V3 and V4. An agent can read markets and positions, including health factor, simulate an action, and prepare an unsigned transaction. The user's wallet signs every state change.
- [AgentBank](payments/agentbank.md) (current): An MCP server that lets an AI agent collect, hold, convert and send money, including to bank accounts in local currency, using crypto rails. The owner confirms every payment, and an approval threshold adds an extra check.
- [Amazon Bedrock AgentCore payments](payments/agentcore-payments.md) (current): AWS service that lets an agent pay for APIs, MCP servers and content over x402 and MPP within a per-session budget. Since 2026-11-19 it can also pay AWS Marketplace sellers in US dollars on the AWS bill, with no crypto wallet.
- [Agentic Commerce Protocol (ACP)](payments/agentic-commerce-protocol.md) (current): An open standard for buyers, their AI agents and businesses to complete purchases. OpenAI and Stripe maintain the spec, which is in beta.
- [AP2 (Agent Payments Protocol)](payments/ap2.md) (current): An open protocol that records what a user authorized an agent to buy as signed mandates: a Checkout Mandate for the merchant, a Payment Mandate for payment.
- [Cashfree Wallet](payments/cashfree-wallet.md) (current): A prepaid wallet in India, in invite-only beta, that an AI agent can pay bills from through Cashfree's AgentPay MCP server. The user sets a budget and can revoke access; the agent never sees card, UPI or bank details.
- [ChatGPT Wallet](payments/chatgpt-wallet.md) (current): OpenAI's wallet that lets an agent in ChatGPT pay for you. You approve each purchase with a biometric check, and the card network supplies a payment token so the agent and merchant never see your real card number.
- [GoCardless agentic payments](payments/gocardless.md) (current): A GoCardless-hosted MCP server lets a business's AI agent set up a Direct Debit mandate or take a one-off bank payment. A secure form opens in the chat, and the agent does not get the payer's bank details. It is in early access for UK merchants, built in the FCA AI Live Testing programme.
- [Lightspark Agent Accounts](payments/lightspark-agent-accounts.md) (current): Lightspark accounts where an AI agent holds, spends, sends and receives money within limits and approvals the account holder sets. It pays Visa merchants with a card valid for one purchase. Sold to companies that build agents.
- [Link wallet for agents](payments/link-wallet-for-agents.md) (current): Stripe's Link wallet for agents lets a person approve each purchase an agent makes, with a one-time card or shared payment token. Muse, Grok Bot, Instinct and Claude Duet use Link or a wallet like it.
- [Mastercard Agent Pay](payments/mastercard-agent-pay.md) (current): Mastercard's program for agent payments. Agents are registered and verified before they can pay, and they pay with agentic tokens. Merchants can verify agents with Web Bot Auth.
- [Which merchants block AI shopping agents?](payments/merchants-and-outside-agents.md) (current): Some merchants forbid AI agents from buying. eBay, United and Booking.com ban them without permission, while Target and Gmarket let in only agents they have approved.
- [paymove](payments/paymove.md) (current): A Polish payments company whose AI agents can browse a catalog and pay with BLIK. Since 26 November 2026 it also sells inside AI chats; the customer approves each payment in their banking app.
- [PayPal](payments/paypal.md) (current): PayPal offers an MCP server, run locally or hosted, and an agent toolkit that let AI agents use PayPal business APIs such as orders, invoices, subscriptions and disputes.
- [Rain Agent Vaults](payments/rain-agent-vaults.md) (current): Rain's funded balance for AI agents. The owner funds a vault and sets rules, and the agent pays with a single-use virtual Visa or Mastercard card issued for each purchase. Sold to companies that build agents.
- [Robinhood Agentic Credit Card](payments/robinhood-agentic-credit-card.md) (current): A virtual card inside the Robinhood Gold Card that your AI agent uses through the Robinhood Banking MCP. You approve each purchase or set a required monthly limit.
- [Stripe](payments/stripe.md) (current): Stripe offers shared payment tokens, which give a seller scoped, time-limited use of a customer's payment method for agent purchases, plus an official MCP server at mcp.stripe.com.
- [TrueLayer agentic Pay by Bank](payments/truelayer.md) (current): In a UK pilot with Papa Johns, an AI agent paid by Pay by Bank from the customer's linked bank account, within a spending limit the customer set with their bank. The customer approves in the bank app and can cancel at any time.
- [China UnionPay APOP and KYA](payments/unionpay-apop.md) (current): China UnionPay opened its agentic payment framework (APOP) to partners on 2026-12-21. Its KYA centre gives each AI agent a checkable identity, an authorization credential with limits, and a record of every step.
- [Visa CLI](payments/visa-cli.md) (current): A Visa Crypto Labs product: after a US Visa card check, an agent gets a signing key, is listed in the Visa Agent Directory, and can take paid tasks and pay HTTP 402 requests in OUSD within limits the owner set.
- [Visa Intelligent Commerce: how AI agents pay with Visa](payments/visa-intelligent-commerce.md) (current): Visa Intelligent Commerce is Visa's program for AI agent payments. Approved agent builders pay with tokenized Visa credentials under purchase instructions the consumer approved.
- [x402](payments/x402.md) (current): An open payment standard built on HTTP 402 Payment Required: the server asks for payment inside the request, and the client pays and retries. Coinbase uses it.

## Personal money agents

- [Personal money agents](personal-money/README.md) (current): AI agents that work with a person's bank and card data, the tools that connect them, banks' own AI tools, and how big banks treat outside agents.
- [Banks and outside agents](personal-money/banks-and-outside-agents.md) (current): What news reports say about big US banks blocking or limiting outside AI agents, including Chase's block on agents shopping with a card number, the read-only middle ground, and the US data-rights rule in the background.
- [Finances in ChatGPT](personal-money/chatgpt-finances.md) (current): Finances in ChatGPT reads your accounts through Plaid and credit reports through Experian, in the US. OpenAI says it cannot move money, pay bills, trade or change account settings.
- [Claude Duet](personal-money/claude-duet.md) (current): Claude Duet is Anthropic's proactive agent app, out of research preview since 2026-12-10. It is built to ask before it pays, sends or deletes, though Anthropic says not always, for example on scheduled tasks. It pays with a one-time Link card, and cannot trade or move money between accounts.
- [Claude Personal Finance](personal-money/claude-personal-finance.md) (current): Claude's Personal Finance feature reads your balances and transactions from banks you link through Plaid, read-only. It cannot move, manage or invest money. It is in beta on paid US plans.
- [Gemini with Google Wallet](personal-money/gemini-google-wallet.md) (current): Google's Gemini app can read your spending from Google Wallet and linked bank and card accounts to answer money questions. It is read-only and cannot move money.
- [Tasks in Gemini](personal-money/gemini-tasks.md) (current): Google's Tasks in Gemini can shop and check out with Google Pay, using the Agent Payments Protocol. You can set a hard spending cap, and it is designed to ask before buying, unless you set a routine action to Always allow.
- [Grok Bot](personal-money/grok-bot.md) (current): Grok Bot can read balances, spending and investments from accounts you link through Plaid, read-only. It can also shop from product cards and pay with a Link one-time card or X Money, with a prompt to approve each purchase.
- [Instinct](personal-money/instinct.md) (current): Instinct is a personal assistant that works in iMessage and WhatsApp. Plaid says it powers read-only account connections for US users, and Stripe says Link helps power its payments.
- [JPMorgan Smart Cash](personal-money/jpmorgan-smart-cash.md) (current): A JPMorgan Chase AI tool in a targeted pilot. Per a news report, it aims to predict a user's cash flow and move funds to maximize yield. Only a news source is cited.
- [LHV AI](personal-money/lhv.md) (current): LHV, an Estonian bank, lets customers connect Claude, ChatGPT or another MCP app to their accounts. The assistant prepares payments and investment orders, and the customer confirms each one in the LHV app.
- [Meta Muse](personal-money/meta-muse.md) (current): Meta's personal AI agent. Its finance features use Plaid so people can connect bank, card, investment and mortgage accounts for personalized money guidance.
- [Nous](personal-money/nous.md) (current): A UK household AI agent that tracks bills and subscriptions, switches providers and cancels services for you. You choose how much it decides on its own. It reads bank data through an FCA-regulated open banking provider but cannot move money.
- [OneBank AI Card](personal-money/onebank-ai-card.md) (current): OneBank, a Japanese wallet app, offers a virtual Visa prepaid card just for AI agents. You load up to ¥100,000, can cap spending per purchase, day and month, and get a push alert on every payment. Smartbank says its tests confirmed it works with Muse, Grok Bot and Instinct.
- [OpenAI dots](personal-money/openai-dots.md) (current): OpenAI's dots are always-on agents with their own cloud computer, now on ChatGPT Plus, Pro and Business plans worldwide. They can buy with a card saved on a merchant site, or with ChatGPT Wallet, after approval. Whether a dot can read your Finances data is unknown.
- [Perplexity Personal CFO](personal-money/perplexity-personal-cfo.md) (current): Perplexity lets people connect accounts through Plaid and ask about their own money, read-only. Plaid reports it in the US with Perplexity Computer, in 17 European countries as Personal CFO, and, from 2026-12-15, in the UK.
- [Pine Labs Staq Wallet](personal-money/pine-labs-staq-wallet.md) (current): Pine Labs, an Indian payments company, announced a separate prepaid wallet that an AI agent can pay from. You set a limit for each agent, approve every payment in the app, and the agent gets a one-time credential for each purchase. Access is a waitlist.
- [Plaid MCP servers](personal-money/plaid.md) (current): Plaid's MCP servers are developer tools: a hosted Dashboard MCP for diagnostics and a local sandbox MCP. They do not give agents access to users' accounts.
- [Starling Assistant](personal-money/starling-assistant.md) (current): Starling Bank's in-app AI assistant sets up payments from voice or text, and the customer approves each one with a tap. The Paypers reported on 2026-12-09 that agentic payments are now available in the app.
- [SukuPay](personal-money/sukupay.md) (current): SukuPay says its AI agent sends money from the US to Colombia from a single message in WhatsApp, Messenger, Telegram, ChatGPT or Claude, running on Stripe and settling in a stablecoin. Fees, limits and approval steps are unknown.
- [X Money](personal-money/x-money.md) (current): X Money is a US money account inside the X app, run by X Payments LLC with Cross River Bank. Through the Grok Bot plugin, an agent can read the balance and history, and send or pay with approval per action.

## Approval models

- [Approval models](approval-models/README.md) (current): The five ways brokers decide who approves an agent's order, from a walled-off account to no broker-side approval at all.
- [Approval model: AI Partition](approval-models/ai-partition.md) (current): An eligible client funds a partition inside their account where a connected AI may submit supported orders without approving each one.
- [Approval model: draft, then you submit](approval-models/draft-then-submit.md) (current): The agent writes a non-binding trade instruction; nothing happens until you review and submit it yourself in the broker's app.
- [Approval model: none at the broker](approval-models/none.md) (current): The broker executes what the agent sends. Any approval step has to live in your agent, MCP client or local server.
- [Approval model: per-order confirm](approval-models/per-order-confirm.md) (current): The agent prepares each order, and a person confirms it in the broker's own app before it reaches the market.
- [Approval model: separate account](approval-models/separate-account.md) (current): The agent can only trade in an account or portfolio you create and fund for it, so its reach is capped by what you deposit.

## Rails

- [Rails](rails/README.md) (current): The building blocks under agent access to money - how agents connect, authenticate, pay, prove who they are, and carry a user's mandate.
- [Agent identity](rails/agent-identity.md) (current): How agents can prove who they are to websites and merchants - signed HTTP requests, network-run trust protocols and proof-of-human delegation.
- [Agent payments](rails/agent-payments.md) (current): How agent payments work: card-network programs, scoped payment tokens, open commerce protocols and HTTP 402 payments. Also called agentic payments.
- [Institutional markets](rails/institutional-markets.md) (current): How AI agents negotiate and trade between firms, starting with a pilot Treasury bill negotiation by BNY and Microsoft in which humans approved the final terms and the agents could not execute.
- [Local MCP servers and CLIs](rails/local-mcp-and-cli.md) (current): Self-run MCP servers and CLIs authenticate with API keys you hold, so their guardrails are only as strong as your local setup.
- [Mandates and data access](rails/mandates-and-data-access.md) (current): Protocols that record what a user authorized an agent to do, the US data-rights rule that may shape agent access to bank data, and what regulators in the UK, New York and Washington are asking.
- [Remote MCP with OAuth](rails/remote-mcp-oauth.md) (current): How hosted broker MCP servers advertise their OAuth setup, how AI clients register with them, and why a broker's allowlist of clients still matters.

## Build it

- [Build it](build/README.md) (current): Practical notes for engineers and coding agents connecting to broker MCP servers safely.
- [Connect an MCP client](build/connect-an-mcp-client.md) (current): The connection commands and server URLs each launch broker documents for MCP clients, from the providers' own setup pages. Start with paper or sandbox.
- [Human-in-the-loop patterns](build/human-in-the-loop.md) (current): Where to put human approval in an agent trading flow, and why broker-side approval beats client-side approval.
- [Starter prompts](build/starter-prompts.md) (current): Copy-paste prompts for AI assistants: questions this wiki can answer, then prompts for coding agents. Cite pages and say unknown rather than guess.

## Comparisons

- [Comparisons](comparisons/README.md) (current): Side-by-side views of how providers handle approval, read access and safety for AI agents. Every value is sourced or says unknown.
- [Which brokers let AI agents trade, and who approves each order?](comparisons/launch-brokers.md) (current): Nine brokers and exchanges publish an official MCP server for AI agents. Side by side, they differ on who approves an order, who enforces the guardrail, and whether paper trading exists.

## Analyses

- [Analyses](analyses/README.md) (current): Saved answers to questions asked of the wiki, each with cited sources, on agent payment protocols, Visa and Mastercard agent payments, which AI agents can buy things, and Thanksgiving weekend shopping.
- [How do I give an AI agent a card with a spending limit?](analyses/ai-agent-card-spending-limit.md) (current): Set a monthly limit on a Robinhood Agentic Credit Card, or approve a one-time card or shared payment token through Stripe's Link wallet. Stripe also lets you set a threshold for Link balance spending.
- [AP2 vs ACP vs x402: which AI agent payment protocol does what?](analyses/ap2-vs-acp-vs-x402.md) (current): AP2 records what a person authorized an agent to do, ACP runs a checkout in an AI app, and x402 pays inside the request. All three are open specifications.
- [Which brokers have an MCP server, and which let an AI agent paper trade?](analyses/brokers-mcp-and-paper-trading.md) (current): Nine brokers publish an official MCP server for AI agents. Alpaca, Aries and Kraken document paper trading for agents, Webull's local MCP defaults to a sandbox, and Public has no paper mode.
- [Can ChatGPT, Grok or Claude buy things for me?](analyses/can-chatgpt-grok-or-claude-buy-things-for-me.md) (current): Sometimes, and always with an approval step. ChatGPT's dots, Grok Bot and Claude Duet can pay a merchant, while Finances in ChatGPT and Claude Personal Finance only read your accounts.
- [Personal-agent shopping, Thanksgiving and Black Friday 2026](analyses/holiday-agent-shopping-2026.md) (current): What Forter, Adobe, Accertify, Stripe, Shopify, Cloudflare and HUMAN Security reported about AI agent shopping from Thanksgiving to Cyber Monday 2026.
- [Visa Intelligent Commerce vs Mastercard Agent Pay](analyses/visa-vs-mastercard-agent-payments.md) (current): Both let an AI agent pay with a tokenized card credential. Visa lets approved agent builders pay under consumer-approved instructions, and Mastercard lets only registered agents pay.

## What changed

- [What changed](changelog/README.md) (current): Every update to the wiki, newest first, with the current size of the wiki in numbers. Generated from page headers.
- [What changed: 2027-01-01](changelog/2027-01-01.md) (current): The Bank of Jamaica's governor sets out principles for agent mandates; New York City's consumer agency calls for proposals on AI shopping agents; an independent estimate looks at x402 payment volume.
- [What changed: 2026-12-31](changelog/2026-12-31.md) (current): A new section on Rails explains the layers of agentic payments and the protocols for each, as described by the Deutsche Bundesbank.
- [What changed: 2026-12-30](changelog/2026-12-30.md) (current): Korea's Financial Services Commission plans a phased AI agent pilot; the UK FCA publishes consumer research and guidance on AI agents; Everli announces plans for grocery shopping by AI agents; Grok Bot explains how merchants can work with it.
- [What changed: 2026-12-29](changelog/2026-12-29.md) (current): New titles for the pages on merchants and outside agents and on Visa and Mastercard agent payments, and a new answer on giving an AI agent a card with a spending limit.
- [What changed: 2026-12-28](changelog/2026-12-28.md) (current): Japan's Personal AI Forum proposes draft rules for personal agents in payments; JCB and Google Cloud Japan sign an exploratory MOU; Meta announces seven more Muse connectors in Japan; BBVA updates its Spanish contract for AI agents; Amazon is reported in talks with OpenAI and Meta.
- [What changed: 2026-12-26](changelog/2026-12-26.md) (current): Aries (RAM Financial LLC) joins the brokers with an official MCP server: OAuth sign-in, live and simulation accounts, and order confirmations that Aries says depend on your AI client.
- [What changed: 2026-12-25](changelog/2026-12-25.md) (current): SmartBank's first-two-weeks AI Card data, China UnionPay's APOP and KYA framework, Parchment's MCP server, a UCP checkout survey, and a brokerage AI-tools report.
- [What changed: 2026-12-23](changelog/2026-12-23.md) (current): OpenRouter's guide on letting an AI agent buy OpenRouter credits over the Machine Payments Protocol, paying with OUSD or USDC.e on Tempo or by card through Link, added to Stripe, Link wallet for agents and agent payments.
- [What changed: 2026-12-17](changelog/2026-12-17.md) (current): A new page on Pine Labs Staq Wallet in India, plus updates on the new Gemini agent, Public Pro, Prava with Mastercard Agent Pay, MoneyHash, BTG Pactual's read-only MCP in Brazil, Sweetgreen ordering and OpenAI's report on website blocking.
- [What changed: 2026-12-15](changelog/2026-12-15.md) (current): A new answer on which brokers have an MCP server and which let an AI agent paper trade, a clearer Visa Intelligent Commerce title and description, and a dated list of merchants that news reports say block AI shopping agents.
- [What changed: 2026-12-14](changelog/2026-12-14.md) (current): OneBank's prepaid card for AI agents in Japan, Up's read-only MCP in Australia, FINRA's 2027 AI section, MONEI's agent checkout, x402's clearing scheme, Safra's Agentic Trader, Emirates NBD's agent controls and Starling's agentic payments reported live.
- [What changed: 2026-12-11](changelog/2026-12-11.md) (current): Claude Duet leaves research preview with Stripe tools for businesses, LHV's assistant payments and investing, Wells Fargo's AI agent terms, AgentCore checkout, Google UCP checkout, a Know Your Agent pilot, ESMA's 2027 AI review, MPP compared with x402, SukuPay remittances and a House letter to FSOC.
- [What changed: 2026-12-09](changelog/2026-12-09.md) (current): Stripe's agentic tokens and Link balance limits, Muse in the EU with PayPal in Germany, Australia's central bank, Lithic Strata, helloBill bill pay, and a report on JPMorgan and Chase cards.
- [What changed: 2026-12-07](changelog/2026-12-07.md) (current): Robinhood's analyst ratings tool, paymove's bank-app approval for payments in AI chats, a TermiX security notice, Coinbase's spot and derivatives chart by AI app, and Korean card companies on agent payments.
- [What changed: 2026-12-06](changelog/2026-12-06.md) (current): A short history note on the x402 page: HTTP 402 in the web standard, who introduced x402 and the x402 Foundation, and what the specification says about retries.
- [What changed: 2026-12-04](changelog/2026-12-04.md) (current): New York's questions and UK good practice on consumer AI agents, a US senator's letter, dots on ChatGPT Plus worldwide and at Gmarket, Coinbase Wallet MCP, Tasklet, EU bank figures, a payee-check preprint, Public 24/5 agents and Korea.
- [What changed: 2026-12-03](changelog/2026-12-03.md) (current): A broker comparison that answers who lets AI agents trade and who approves each order, a new answer on whether ChatGPT, Grok or Claude can buy things for you, a side-by-side of Visa and Mastercard agent payments, and an overview line for Grok Bot.
- [What changed: 2026-12-02](changelog/2026-12-02.md) (current): Final holiday-weekend figures from Forter, Adobe, HUMAN Security and Stripe's chief economist, Mastercard and Krungthai Bank's bank-account payments for agents, Meta Muse in the UK, and Consumers International's framework on mandates and loyalty.
- [What changed: 2026-12-01](changelog/2026-12-01.md) (current): Direct answers for AP2 vs ACP vs x402 and for Visa vs Mastercard agent payments. The payments section and the agent payments rail now use the phrases agent payments and agentic payments.
- [What changed: 2026-11-30](changelog/2026-11-30.md) (current): New analysis of personal-agent shopping over the 2026 Thanksgiving weekend, putting Cloudflare Radar, Forter, Accertify and Adobe figures side by side, with a per-agent request timeline, allowed versus blocked requests, and who can pay.
- [What changed: 2026-11-29](changelog/2026-11-29.md) (current): Context labels (shopping and merchant payments, investing and brokerage, or reading account data only, with no money moving). Section-switch cues on multi-job pages. Front-page Trading line now about placing trades. Added Bundesbank's September 2026 Monthly Report on agentic payments.
- [What changed: 2026-11-27](changelog/2026-11-27.md) (current): New pages for Tasks in Gemini, paymove and GoCardless. Cloudflare Radar and Forter holiday-traffic figures as of 27 Nov 2026, early afternoon ET. LianLian XCard as a Visa Intelligent Commerce Connect claim, and a short note on the x402 Lightning scheme.
- [What changed: 2026-11-25](changelog/2026-11-25.md) (current): Walmart's Agent Gateway is live with Muse, plus Gopuff and JD Sports UK. New Cashfree Wallet page. FCA agentic AI pages, PayPal Agentic VC merchant terms, Google AI Mode Wallet opt-in (read-only), and Akamai's blog on verifying Visa TAP.
- [What changed: 2026-11-23](changelog/2026-11-23.md) (current): Visa CLI, Klarna in Adyen Agentic checkout, Stripe agent fund tools, PayPal Agent Ready, pay.sh, and Aave's official MCP are on the payments pages. A Consumer Reports and Affirm draft covers payment choice; a Fed governor spoke about bank-account agents. Webull's local MCP adds Australia.
- [What changed: 2026-11-22](changelog/2026-11-22.md) (current): Stripe's chief economist shared Link agent-wallet spend figures, including nearly 80-fold growth from September to mid-November. The Link page has a spend diagram; Trading moved to /trading with a broker-approval diagram, and personal-money records are folded.
- [What changed: 2026-11-21](changelog/2026-11-21.md) (current): The starter prompts page now has research questions and coding-agent prompts, the front page has a Try a starter prompt link, and Coinbase has a table of which AI apps trade the most.
- [What changed: 2026-11-20](changelog/2026-11-20.md) (current): Citi and Chase user agreements, Singapore's planned Know Your Agent protocol, AWS AgentCore payments, Lightspark, BNY and Microsoft's Treasury bill negotiation, and six more updates.
- [What changed: 2026-11-19](changelog/2026-11-19.md) (current): Chase's reported block on agents that shop with a card number, how Stripe's Link gets around it, adding a Chase card to ChatGPT Wallet, connecting eight providers from your AI app, new pages for Public, Scalable Capital and Kraken, and Mastercard's developer MCP server and Agent Pay for Machines.
- [What changed: 2026-11-18](changelog/2026-11-18.md) (current): Coinbase Agent Controls and ChatGPT confirmation cards, Public's order gate, Visa Agentic Ready, a live Mastercard flight purchase, Plaid Agent Detection, Gemini, Starling and Wealth.com, plus Grok Bot, X Money, Claude, ChatGPT Finances, dots, Instinct and Perplexity.
- [What changed: 2026-11-17](changelog/2026-11-17.md) (current): A comparison of the AP2, ACP and x402 agent payment protocols, question-style headings, answer-first openings, shorter page descriptions and an Updated date label.
- [What changed: 2026-11-15](changelog/2026-11-15.md) (current): A shorter front page, a trading-only Trading page, a cited FAQ, record tables, a What changed home page, search and agent metadata, and new pages on ChatGPT Wallet, Rain Agent Vaults, AgentBank, Nous and merchants that forbid agents.
- [What changed: 2026-11-14](changelog/2026-11-14.md) (current): Added Payments and Personal money agents sections with one page per program, a What we cover overview on the front page, official ERC-8004, a glossary, and a front-page refresh.
- [What changed: 2026-11-13](changelog/2026-11-13.md) (current): Added a thin advisor-agents section, a third-party Schwab RIABiz source, official Coinbase agent-feedback docs, and related official and third-party source cards.
- [What changed: 2026-11-12](changelog/2026-11-12.md) (current): First draft of the wiki - five launch broker pages, 103 source cards, approval-model taxonomy and agent packaging.

## Schema

- [schema/provider.schema.json](schema/provider.schema.json): provider page headers
- [schema/source.schema.json](schema/source.schema.json): source card headers
- [schema/program.schema.json](schema/program.schema.json): payments and personal money program page headers
- [schema/page.schema.json](schema/page.schema.json): all other page headers

## Sources (423)

| Card | Subject | Publisher | Authority | Retrieved |
|---|---|---|---|---|
| [aa-01](sources/aa-01.md): Aave MCP | Aave MCP | Aave | official | 2026-11-23 |
| [aa-02](sources/aa-02.md): Get Started with Aave MCP | Aave MCP | Aave | official | 2026-11-23 |
| [aa-03](sources/aa-03.md): Aave MCP llms.txt | Aave MCP | Aave | official | 2026-11-23 |
| [aa-04](sources/aa-04.md): Aave MCP Safety | Aave MCP | Aave | official | 2026-11-23 |
| [aa-05](sources/aa-05.md): Aave MCP Tools | Aave MCP | Aave | official | 2026-11-23 |
| [aa-06](sources/aa-06.md): GitHub - aave/skills | Aave MCP | Aave (GitHub) | official | 2026-11-23 |
| [aa-07](sources/aa-07.md): @aave/mcp | Aave MCP | npm (package published by Aave) | official | 2026-11-23 |
| [ac-01](sources/ac-01.md): Accertify Black Friday Data Shows Dollar Volume Up 24.3% as Agentic Commerce Emerges | personal agents | Accertify | official | 2026-11-30 |
| [ad-01](sources/ad-01.md): Adobe Digital Insights: spending on key dates, 2026 | holiday shopping | Adobe | official | 2026-11-30 |
| [ad-02](sources/ad-02.md): Adobe Digital Insights 2026 holiday shopping report | holiday shopping | Adobe | official | 2026-11-30 |
| [ad-03](sources/ad-03.md): Adobe: U.S. Cyber Monday Hits Record $15.6 Billion Online with AI Traffic to Retail Sites Up 91% YoY | holiday shopping | Adobe | official | 2026-12-02 |
| [ag-01](sources/ag-01.md): Connect your AI agent to real-world money \| AgentBank | AgentBank | AgentBank | official | 2026-11-19 |
| [ag-02](sources/ag-02.md): Security and wallet control \| AgentBank | AgentBank | AgentBank | official | 2026-11-15 |
| [ag-03](sources/ag-03.md): AgentBank FAQ: banking for AI agents \| AgentBank | AgentBank | AgentBank | official | 2026-11-15 |
| [ag-04](sources/ag-04.md): Connect your agent - AgentBank docs | AgentBank | AgentBank | official | 2026-11-19 |
| [ag-05](sources/ag-05.md): Connect ChatGPT - AgentBank docs | AgentBank | AgentBank | official | 2026-11-19 |
| [ag-06](sources/ag-06.md): Connect Claude - AgentBank docs | AgentBank | AgentBank | official | 2026-11-19 |
| [ag-07](sources/ag-07.md): Account revocation - AgentBank docs | AgentBank | AgentBank | official | 2026-11-19 |
| [ag-08](sources/ag-08.md): Configure thresholds - AgentBank docs | AgentBank | AgentBank | official | 2026-11-19 |
| [ak-01](sources/ak-01.md): Make Holiday Shopping Agent-Ready with Visa TAP | Trusted Agent Protocol | Akamai | official | 2026-11-25 |
| [al-01](sources/al-01.md): Alpaca - Trade with AI Using Alpaca's MCP Server | Alpaca | Alpaca | official | 2026-11-19 |
| [al-02](sources/al-02.md): GitHub - alpacahq/alpaca-mcp-server: Alpaca’s official MCP Server lets you trade stocks, ETFs, crypto, and options, run data analysis, and build strat | Alpaca | Alpaca (GitHub) | official | 2026-11-19 |
| [al-03](sources/al-03.md): GitHub - alpacahq/agentic: Multi-platform plugin marketplace for Alpaca APIs · GitHub | Alpaca | Alpaca (GitHub) | official | 2026-11-19 |
| [al-04](sources/al-04.md): GitHub - alpacahq/alpaca-skills: Agent skills for Alpaca's Trading API and Broker API: drop-in SKILL.md files for AI coding assistants · GitHub | Alpaca | Alpaca (GitHub) | official | 2026-11-12 |
| [al-05](sources/al-05.md): GitHub - alpacahq/cli: CLI for Trading API · GitHub | Alpaca | Alpaca (GitHub) | official | 2026-11-12 |
| [al-06](sources/al-06.md): Live Trading Available On Grok Build: Your Alpaca Account in One Window | Alpaca | Alpaca | official | 2026-12-15 |
| [al-07](sources/al-07.md): Alpaca Launches MCP Servers in Public Beta for Broker Partners. | Alpaca | Alpaca | official | 2026-11-12 |
| [al-08](sources/al-08.md): Broker API MCP (Alpaca Docs) | Alpaca | Alpaca Docs | official | 2026-11-12 |
| [al-09](sources/al-09.md): Trading API MCP | Alpaca | Alpaca Docs | official | 2026-11-19 |
| [am-01](sources/am-01.md): Amazon is in talks with Meta and OpenAI about connecting their AI agents to its store | Amazon | The Next Web | third-party | 2026-12-28 |
| [am-02](sources/am-02.md): Amazon and Instinct partner to make agentic shopping easier | Amazon | Amazon | official | 2026-12-28 |
| [an-01](sources/an-01.md): Mastercard and Ant International Advance Trusted Agentic Commerce in Asia Pacific (Ant International page) | Mastercard Agent Pay | Mastercard (posted by Ant International) | official | 2026-11-20 |
| [an-02](sources/an-02.md): Mastercard and Ant International Advance Trusted Agentic Commerce in Asia Pacific (PR Newswire) | Mastercard Agent Pay | Mastercard (via PR Newswire) | official | 2026-11-20 |
| [ar-01](sources/ar-01.md): One MCP for Stocks, Options, and Prediction Markets (Aries MCP) | Aries | Aries (Finance.dev docs) | official | 2026-12-26 |
| [ar-02](sources/ar-02.md): Aries MCP Tools | Aries | Aries (Finance.dev docs) | official | 2026-12-26 |
| [ar-03](sources/ar-03.md): Configure Approval Prompts in Claude Code (Aries guide) | Aries | Aries (Finance.dev docs) | official | 2026-12-26 |
| [ar-04](sources/ar-04.md): MCP Servers for Trading: Which Brokers Have One (Aries guide) | Aries | Aries (Finance.dev docs) | official | 2026-12-26 |
| [ar-05](sources/ar-05.md): Paper Trading API: Test Orders Without a Second Key (Aries guide) | Aries | Aries (Finance.dev docs) | official | 2026-12-26 |
| [ar-06](sources/ar-06.md): OAuth2 Authentication Guide (Aries API) | Aries | Aries (Finance.dev docs) | official | 2026-12-26 |
| [ar-07](sources/ar-07.md): Disclosures (Aries) | Aries | Aries | official | 2026-12-26 |
| [ar-08](sources/ar-08.md): Pricing (Aries) | Aries | Aries | official | 2026-12-26 |
| [ar-09](sources/ar-09.md): Terms & Conditions (Aries) | Aries | Aries | official | 2026-12-26 |
| [ar-10](sources/ar-10.md): BrokerCheck firm summary: RAM Financial LLC (CRD 330235) | Aries | FINRA BrokerCheck | third-party | 2026-12-26 |
| [ar-11](sources/ar-11.md): Aries API: Stock Market API and MCP Server (Finance.dev welcome) | Aries | Aries (Finance.dev docs) | official | 2026-12-26 |
| [as-01](sources/as-01.md): State of Agentic Commerce · December 2026 (interim report) | State of Agentic Commerce interim report, December 2026 | agentic-commerce.sh | third-party | 2026-12-25 |
| [au-01](sources/au-01.md): AllUnity brings agentic payments to European businesses as an alternative to US tech infrastructure | AllUnity | AllUnity | official | 2026-12-09 |
| [aw-01](sources/aw-01.md): AWS Marketplace now supports agentic payments with AgentCore | Amazon Bedrock AgentCore payments | Amazon Web Services | official | 2026-11-20 |
| [aw-02](sources/aw-02.md): Enable AI agents to pay for AWS Marketplace x402 products with Amazon Bedrock AgentCore payments | Amazon Bedrock AgentCore payments | Amazon Web Services (AWS Machine Learning Blog) | official | 2026-11-20 |
| [aw-03](sources/aw-03.md): Amazon Bedrock AgentCore payments: Enable secure microtransaction payments for AI agents | Amazon Bedrock AgentCore payments | Amazon Web Services (AgentCore Developer Guide) | official | 2026-11-20 |
| [aw-04](sources/aw-04.md): Amazon Bedrock AgentCore payments now supports agentic e-commerce | AgentCore payments | Amazon Web Services | official | 2026-11-30 |
| [aw-05](sources/aw-05.md): AgentCore payments concepts | AgentCore payments | Amazon Web Services | official | 2026-11-30 |
| [aw-06](sources/aw-06.md): AgentCore payments now supports agentic commerce, with Stripe, PayPal and Amazon Pay | AgentCore payments | Amazon Web Services (AWS Machine Learning Blog) | official | 2026-12-11 |
| [ax-01](sources/ax-01.md): AXS Pioneers Agentic Bill Payments in South-East Asia, Opening Its Bill Payment Network to AI-Powered Partners | AXS agentic bill payments | AXS | official | 2026-11-20 |
| [bb-01](sources/bb-01.md): Agentic payments: when payments learn to think | Agentic payments | Deutsche Bundesbank | official | 2026-11-29 |
| [bg-01](sources/bg-01.md): OpenAI Says Fewer Websites Are Blocking ChatGPT AI Agents (Bloomberg, as published by Deccan Chronicle) | OpenAI agents and website blocking | Bloomberg (via Deccan Chronicle) | third-party | 2026-12-17 |
| [bj-01](sources/bj-01.md): Regulatory perspectives on agentic banking, commerce and the new payments stack | Agentic AI regulation | Bank of Jamaica (speech posted by the Bank for International Settlements) | official | 2027-01-01 |
| [bk-01](sources/bk-01.md): Booking.com: Terms and Conditions (Customer terms of service) | Booking.com | Booking.com | official | 2026-11-18 |
| [bl-01](sources/bl-01.md): JPMorgan blocks outside AI agents like Muse, Instinct from account access | JPMorgan Chase | CNBC | third-party | 2026-11-12 |
| [bl-02](sources/bl-02.md): Scoop: Unvetted AI agents are accessing U.S. bank accounts | Banks (JPM, MS, BofA, Citi, Wells) | Axios | third-party | 2026-11-12 |
| [bl-04](sources/bl-04.md): Schwab CEO says firm is blocking rogue AI agents from client accounts  - InvestmentNews | Charles Schwab | InvestmentNews | third-party | 2026-11-12 |
| [bl-05](sources/bl-05.md): Schwab Announces Platform Enhancements Including MCP Server to Connect Clients’ AI Platforms With Their Schwab Accounts \| Charles Schwab | Charles Schwab | Charles Schwab | official | 2026-11-12 |
| [bl-06](sources/bl-06.md): Schwab and JPMorgan are blocking AI agents from moving customer money | Charles Schwab | The Next Web | third-party | 2026-11-12 |
| [bl-07](sources/bl-07.md): JPMorgan CEO Dimon warns customers of 'liability transfer' with AI | JPMorgan Chase | Banking Dive | third-party | 2026-11-12 |
| [bl-08](sources/bl-08.md): Five Major Banks Are Blocking AI Agents From Logging Into Customer Accounts | Banks (JPM, MS, BofA, Citi, Wells) | Yahoo Finance | third-party | 2026-11-12 |
| [bl-09](sources/bl-09.md): Schwab and JPMorgan are blocking outside AI agents from accounts | Charles Schwab / JPMorgan | Quartz | third-party | 2026-11-12 |
| [bl-10](sources/bl-10.md): Schwab blocks outside AI agents and steers clients to Charley: the cash-sweep stakes for client-side agents | Charles Schwab | The Exchange (theexchange.tech) | third-party | 2026-11-12 |
| [bl-11](sources/bl-11.md): Schwab surprises analysts with extra rapid launch of own MCP servers, also leaping from read-only to agentic (get stuff done) AI; it leaves RIAs out for now, and makes Anthropic's days numbered as Schwab's exclusive LLM \| RIABiz | Charles Schwab | RIABiz | third-party | 2026-11-13 |
| [bl-12](sources/bl-12.md): AI bots are using credit cards. Banks are racing to keep up. (The Wall Street Journal, via Mint) | JPMorgan Chase | The Wall Street Journal (syndicated on Mint) | third-party | 2026-11-19 |
| [bl-13](sources/bl-13.md): JPMorgan Stops AI Agents From Using Customer Credit Cards (PYMNTS) | JPMorgan Chase | PYMNTS | third-party | 2026-11-19 |
| [bl-14](sources/bl-14.md): JPMorgan in Talks With AI Firms to Integrate Card Payments by Personal Agents (The Information) | JPMorgan Chase | The Information | third-party | 2026-12-09 |
| [bl-15](sources/bl-15.md): US banks face pushback on efforts to shift liability for AI agents to consumers | Bank AI agent terms | Reuters (republished by Kitco) | third-party | 2026-12-11 |
| [bn-01](sources/bn-01.md): BNY and Microsoft Complete First Agentic Negotiation of a U.S. Treasury Trade | BNY and Microsoft Treasury bill negotiation | BNY | official | 2026-11-20 |
| [bt-01](sources/bt-01.md): BTG conecta contas ao ChatGPT e transforma o chatbot em “analista” da carteira (BTG connects accounts to ChatGPT and turns the chatbot into a portfolio “analyst”) | BTG Pactual | Exame | third-party | 2026-12-17 |
| [bt-02](sources/bt-02.md): BTG Pactual lança integração de contas de clientes com ChatGPT, Claude e Grok (BTG Pactual launches integration of client accounts with ChatGPT, Claude and Grok) | BTG Pactual | TI Inside | third-party | 2026-12-17 |
| [bt-03](sources/bt-03.md): BTG Pactual lança integração de contas de clientes com ChatGPT, Claude e Grok (Valor Econômico) | BTG Pactual | Valor Econômico | third-party | 2026-12-17 |
| [bv-01](sources/bv-01.md): BBVA actualiza los contratos de sus clientes con un descargo de responsabilidad ante el mal uso que hagan de la IA | BBVA | El Español | third-party | 2026-12-28 |
| [bv-02](sources/bv-02.md): BBVA to bar customers from sharing bank passwords with AI agents from February 24 | BBVA | Crypto Briefing | third-party | 2026-12-28 |
| [cb-01](sources/cb-01.md): Coinbase MCP - Coinbase Developer Documentation | Coinbase | Coinbase Developer Platform | official | 2026-11-12 |
| [cb-03](sources/cb-03.md): Coinbase for Agents setup skill (skill.md) | Coinbase | Coinbase Developer Platform | official | 2026-11-12 |
| [cb-04](sources/cb-04.md): Coinbase for Agents MCP: OAuth protected-resource metadata | Coinbase | Coinbase (endpoint metadata) | official | 2026-11-12 |
| [cb-05](sources/cb-05.md): CDP MCP - Coinbase Developer Documentation | Coinbase | Coinbase Developer Platform | official | 2026-11-12 |
| [cb-06](sources/cb-06.md): Coinbase Developer Platform docs llms.txt | Coinbase | Coinbase Developer Platform | official | 2026-11-12 |
| [cb-07](sources/cb-07.md): Coinbase for Agents: Your AI Agent Can Now Trade and Pay with Coinbase | Coinbase | Coinbase | official | 2026-11-12 |
| [cb-08](sources/cb-08.md): Coinbase’s new tool can help agents trade and pay for premium research \| TechCrunch | Coinbase | TechCrunch | third-party | 2026-11-12 |
| [cb-09](sources/cb-09.md): Coinbase MCP - Coinbase Developer Documentation | Coinbase | Coinbase Developer Platform | official | 2026-11-19 |
| [cb-10](sources/cb-10.md): Coinbase for Agents introduces new Agent Controls | Coinbase | Coinbase | official | 2026-11-18 |
| [cb-11](sources/cb-11.md): Coinbase Advisor | Coinbase | Coinbase | official | 2026-11-20 |
| [cb-12](sources/cb-12.md): System Update: Take control of your money with Coinbase | Coinbase | Coinbase | official | 2026-11-20 |
| [cb-13](sources/cb-13.md): Coinbase on X: "Which AI agent is the most popular on Coinbase?" (with video chart) | Coinbase | Coinbase (@coinbase on X) | official | 2026-11-21 |
| [cb-14](sources/cb-14.md): Coinbase for Agents adds support for self-custody wallets | Coinbase | Coinbase | official | 2026-12-04 |
| [cb-15](sources/cb-15.md): Wallet MCP (Coinbase Developer Documentation) | Coinbase | Coinbase Developer Platform | official | 2026-12-04 |
| [cb-16](sources/cb-16.md): Introducing x402: a new standard for internet-native payments | x402 | Coinbase | official | 2026-12-06 |
| [cb-17](sources/cb-17.md): Coinbase Developer Platform on X: "Agentic trading varies by harness." (spot vs. derivatives chart) | Coinbase | Coinbase Developer Platform (@CoinbaseDev on X) | official | 2026-12-07 |
| [cb-18](sources/cb-18.md): Changelog - Coinbase Developer Documentation | Coinbase | Coinbase Developer Platform | official | 2026-12-28 |
| [cb-19](sources/cb-19.md): Coinbase MCP - Coinbase Developer Documentation | Coinbase | Coinbase Developer Platform | official | 2026-12-28 |
| [cb-20](sources/cb-20.md): Let Your Agent Pay - Coinbase Developer Documentation | Coinbase | Coinbase Developer Platform | official | 2026-12-28 |
| [cb-21](sources/cb-21.md): Wallet MCP (Coinbase Developer Documentation) | Coinbase | Coinbase Developer Platform | official | 2026-12-28 |
| [cf-01](sources/cf-01.md): Cashfree Wallet | Cashfree Wallet | Cashfree | official | 2026-11-25 |
| [cf-02](sources/cf-02.md): AgentPay MCP | Cashfree Wallet | Cashfree | official | 2026-11-25 |
| [cf-03](sources/cf-03.md): AgentPay MCP Integration Guide | Cashfree Wallet | Cashfree | official | 2026-11-25 |
| [ci-01](sources/ci-01.md): Citi Online User Agreement (Section H: Use of Third-party AI Agents) | Citi | Citi | official | 2026-11-20 |
| [cl-01](sources/cl-01.md): Use Personal Finance in Claude (Claude Help Center) | Claude Personal Finance | Anthropic | official | 2026-11-18 |
| [cl-02](sources/cl-02.md): Introducing Personal Finance in Claude | Claude Personal Finance | Anthropic | official | 2026-11-18 |
| [cl-03](sources/cl-03.md): Claude Duet safety, privacy and security | Claude Duet | Anthropic | official | 2026-11-18 |
| [cl-04](sources/cl-04.md): Introducing Claude Duet | Claude Duet | Anthropic | official | 2026-11-18 |
| [cl-05](sources/cl-05.md): Workload Authorization Grant (Claude by Anthropic) | Workload Authorization Grant | Anthropic | official | 2026-12-09 |
| [cl-06](sources/cl-06.md): Workload Authorization Grant (draft-carleton-workload-authz-grant) | Workload Authorization Grant | IETF Datatracker | official | 2026-12-09 |
| [cl-07](sources/cl-07.md): Claude Duet is out of research preview | Claude Duet | Anthropic (Claude changelog) | official | 2026-12-11 |
| [cn-01](sources/cn-01.md): As AI Agents act on our behalf, whose interests do they serve? | consumer protection and agent mandates | Consumers International | official | 2026-12-02 |
| [cn-02](sources/cn-02.md): Whose Side is the Agent On? A Consumer Framework for Agentic Commerce (report PDF) | consumer protection and agent mandates | Consumers International | official | 2026-12-02 |
| [cr-01](sources/cr-01.md): A Consumer-First Standard for AI Payments (Affirm and Consumer Reports case study) | Payment Choice Framework | Affirm and Consumer Reports | official | 2026-11-23 |
| [cr-02](sources/cr-02.md): GitHub - consumer-reports-innovation-lab/payment-choice-framework | Payment Choice Framework | Consumer Reports Innovation Lab (GitHub), with Affirm | official | 2026-11-23 |
| [ea-01](sources/ea-01.md): EBA Innovation Trends Factsheet 2026 | Agentic payments | European Banking Authority | official | 2026-12-04 |
| [eb-01](sources/eb-01.md): User Agreement \| eBay | eBay | eBay | official | 2026-11-15 |
| [em-01](sources/em-01.md): Over 2M Clients at Four Brokerages Used AI Trading Tools | Emergent summary of a paywalled brokerage AI-trading report | Emergent (emergent.sh) | third-party | 2026-12-25 |
| [en-01](sources/en-01.md): Emirates NBD becomes first bank in the region to launch agentic commerce capabilities and payment passkeys | Emirates NBD | Emirates NBD | official | 2026-12-15 |
| [eo-01](sources/eo-01.md): State of Agents 2026: what AI agents pay for onchain | x402 | Enterprise Onchain | third-party | 2027-01-01 |
| [es-01](sources/es-01.md): ESMA and national authorities to examine the use of AI in investment services | AI in investment services | European Securities and Markets Authority (ESMA) | official | 2026-12-11 |
| [et-01](sources/et-01.md): Exclusive: Card firms struggle to address AI Pickle payment security concerns | AI agent card payments in Korea | Electronic Times (Korea), English edition | third-party | 2026-12-07 |
| [ev-01](sources/ev-01.md): Everli Is Building Autonomous Grocery Shopping for the Age of AI Agents | Everli | Everli (via GlobeNewswire) | official | 2026-12-30 |
| [fc-01](sources/fc-01.md): Our approach to Agentic AI | Agentic AI regulation | Financial Conduct Authority | official | 2026-11-25 |
| [fc-02](sources/fc-02.md): Using AI agents | Agentic AI regulation | Financial Conduct Authority | official | 2026-11-25 |
| [fc-03](sources/fc-03.md): Supercharged Sandbox | TrueLayer | Financial Conduct Authority | official | 2026-11-30 |
| [fc-04](sources/fc-04.md): Personal AI agents: good practice and areas for improvement | Agentic AI regulation | Financial Conduct Authority | official | 2026-12-04 |
| [fc-05](sources/fc-05.md): FCA urges consumers to stay in control, as 1 in 8 comfortable letting AI agents invest on their behalf | Agentic AI regulation | Financial Conduct Authority | official | 2026-12-30 |
| [fr-01](sources/fr-01.md): Speech by Governor Barr: Some Potential Financial Stability Implications of Artificial Intelligence | Banks and outside agents | Board of Governors of the Federal Reserve System | official | 2026-11-23 |
| [fs-01](sources/fs-01.md): FSC Plans to Phase In Pilot Implementation of AI Agents to Ensure Safe Adoption in Financial Sector | Agentic AI regulation | Financial Services Commission (Korea) | official | 2026-12-30 |
| [ft-01](sources/ft-01.md): Agentic BFCM: how AI agents shop Black Friday & Cyber Monday 2026 | agentic commerce | Forter | official | 2026-11-27 |
| [ft-02](sources/ft-02.md): Agentic BFCM: how AI agents shop Black Friday & Cyber Monday 2026 | personal agents | Forter | official | 2026-11-30 |
| [ft-03](sources/ft-03.md): Forter Intelligence API: AI agent commerce, 7-day window | personal agents | Forter | official | 2026-11-30 |
| [ft-04](sources/ft-04.md): Forter Intelligence API: AI agent commerce, 7-day window (30 November 2026, 11:17 AM ET reading) | personal agents | Forter | official | 2026-11-30 |
| [ft-05](sources/ft-05.md): Cyber Week 2026: What AI Shopping Agents Did at Checkout | agentic commerce | Forter | official | 2026-12-02 |
| [gb-01](sources/gb-01.md): Grok Bot on X: "Grok Bot now connects to your finances" (with follow-up post) | Grok Bot | Grok Bot (@bot on X) | official | 2026-11-18 |
| [gb-02](sources/gb-02.md): Finance plugin README (cursor/plugins, third_party/finance) | Grok Bot | cursor/plugins (GitHub) | official | 2026-11-18 |
| [gb-03](sources/gb-03.md): Vault and secure sign-in (Grok Bot docs) | Grok Bot | xAI Docs | official | 2026-11-18 |
| [gb-04](sources/gb-04.md): Approvals, security, and privacy (Grok Bot docs) | Grok Bot | xAI Docs | official | 2026-11-18 |
| [gb-05](sources/gb-05.md): Grok Bot changelog | Grok Bot | xAI | official | 2026-11-18 |
| [gb-06](sources/gb-06.md): Grok Bot changelog | Grok Bot | xAI | official | 2026-11-30 |
| [gb-07](sources/gb-07.md): Let Grok Bot bring you customers (Grok Bot merchants) | Grok Bot | SpaceX Super Intelligence LLC | official | 2026-12-30 |
| [gb-08](sources/gb-08.md): Grok Bot on X: "Want your store, products, or dev tool to work with Bot?" | Grok Bot | Grok Bot (@bot on X) | official | 2026-12-30 |
| [gb-09](sources/gb-09.md): Vault and secure sign-in (Grok Bot docs, 2026-12-30) | Grok Bot | SpaceXSI Docs | official | 2026-12-30 |
| [gc-01](sources/gc-01.md): Take payments through AI agents | GoCardless | GoCardless | official | 2026-11-27 |
| [gc-02](sources/gc-02.md): What we learned building the UK’s first agentic bank payment | GoCardless | GoCardless | official | 2026-11-27 |
| [gc-03](sources/gc-03.md): How we collected the UK’s first agentic account-to-account payment with Trussell | GoCardless | GoCardless | official | 2026-11-27 |
| [gc-04](sources/gc-04.md): GoCardless brings agentic payments to UK household bills in partnership with AI startup helloBill | GoCardless | GoCardless | official | 2026-12-09 |
| [gg-01](sources/gg-01.md): Connect Google Wallet to Gemini for personal finance insights | Gemini and Google Wallet | Google | official | 2026-11-18 |
| [gg-02](sources/gg-02.md): Get info & personalized insights from Google Wallet with Gemini Apps | Gemini and Google Wallet | Google Gemini Apps Help | official | 2026-11-18 |
| [gg-03](sources/gg-03.md): A more tailored Google Search that’s uniquely yours | Gemini with Google Wallet | Google | official | 2026-11-25 |
| [gg-04](sources/gg-04.md): Put Gemini to work for you | Tasks in Gemini | Google | official | 2026-11-27 |
| [gg-05](sources/gg-05.md): UCP checkout expands across Google and more platforms | Universal Commerce Protocol | Google (The Keyword) | official | 2026-12-11 |
| [gg-06](sources/gg-06.md): Meet the new Gemini agent, built to stay steps ahead | Gemini agent | Google (The Keyword) | official | 2026-12-17 |
| [gm-01](sources/gm-01.md): “쇼핑비서로 더 편하게” G마켓, 챗GPT 기반 AI에이전트 ‘Dots’ 쇼핑 서비스 제공 (Gmarket offers shopping with ChatGPT-based AI agent Dots) | Merchant agent policies | Shinsegae Group Newsroom (Gmarket) | official | 2026-12-04 |
| [gp-01](sources/gp-01.md): Now Muse Can Do the Grocery Run, With Gopuff Delivering in Minutes | Meta Muse | Gopuff | official | 2026-11-25 |
| [hf-01](sources/hf-01.md): Ranking Member Maxine Waters and Congresswoman Brittany Pettersen Urge Immediate FSOC Action Amid Growing AI Threats to Americans’ Financial Accounts and U.S. Financial Stability | FSOC and AI | House Financial Services Committee Democrats | official | 2026-12-11 |
| [hu-01](sources/hu-01.md): How AI Agents Shopped on Black Friday and Cyber Monday | agentic commerce | HUMAN Security | official | 2026-12-02 |
| [ib-01](sources/ib-01.md): Interactive Brokers AI Hub | Interactive Brokers | Interactive Brokers | official | 2026-11-12 |
| [ib-02](sources/ib-02.md): Interactive Brokers Introduces Autonomous Trading | Interactive Brokers | Interactive Brokers | official | 2026-11-12 |
| [ib-03](sources/ib-03.md): IBKR Autonomous Trading: What the AI Partition Lets an AI Trade Without Asking, Read Off IBKR's Pages — DeskTested | Interactive Brokers | DeskTested | third-party | 2026-11-12 |
| [ib-04](sources/ib-04.md): Interactive Brokers (IBKR) connector \| Claude by Anthropic | Interactive Brokers | Anthropic (Claude connector directory) | third-party | 2026-11-12 |
| [ib-06](sources/ib-06.md): AI-Powered Portfolio Analysis & Trading Tools (IBKR AI Integrations) | Interactive Brokers | Interactive Brokers | official | 2026-11-12 |
| [ib-07](sources/ib-07.md): AI Instructions | Interactive Brokers | IBKR Guides | official | 2026-11-12 |
| [ib-08](sources/ib-08.md): Version 1.1.5 - Custom Connector, Connect From Any MCP Client | Interactive Brokers | IBKR Guides | official | 2026-11-12 |
| [id-01](sources/id-01.md): draft-ietf-webbotauth-httpsig-protocol-01 - HTTP Message Signatures for automated traffic | Web Bot Auth | IETF | official | 2026-11-12 |
| [id-02](sources/id-02.md): Web Bot Auth · Cloudflare bot solutions docs | Web Bot Auth | Cloudflare Docs | official | 2026-11-12 |
| [id-03](sources/id-03.md): The age of agents: cryptographically recognizing agent traffic \| Cloudflare Blog | Web Bot Auth | Cloudflare Blog | official | 2026-11-12 |
| [id-04](sources/id-04.md): Now available: AgentKit, Proof of Human for the agentic web | World AgentKit | World | official | 2026-11-12 |
| [id-05](sources/id-05.md): Emerging Trend in GenAI: Observations on AI Agents | FINRA | FINRA | official | 2026-11-12 |
| [id-06](sources/id-06.md): GenAI: Continuing and Emerging Trends (FINRA 2026 oversight report) | FINRA | FINRA | official | 2026-11-12 |
| [id-07](sources/id-07.md): ERC-8004: Trustless Agents | ERC-8004 | Ethereum Improvement Proposals | official | 2026-11-14 |
| [id-08](sources/id-08.md): Artificial Intelligence: Continuing and Emerging Trends (FINRA 2027 oversight report) | FINRA | FINRA | official | 2026-12-15 |
| [id-09](sources/id-09.md): FINRA Publishes 2027 Regulatory Oversight Report to Help Firms Enhance Investor Protection | FINRA | FINRA | official | 2026-12-15 |
| [ja-01](sources/ja-01.md): Personal AI Agenda 2026 (パーソナルAI白書2026): landing page | JPAIF Personal AI Agenda 2026 | Japan Personal AI Forum (JPAIF) | official | 2026-12-28 |
| [ja-02](sources/ja-02.md): Personal AI Agenda 2026 (パーソナルAI白書2026) — full report PDF | JPAIF Personal AI Agenda 2026 | Japan Personal AI Forum (JPAIF) | official | 2026-12-28 |
| [ja-03](sources/ja-03.md): 日本初「パーソナルAI白書2026」を一般社団法人Japan Personal AI Forumが公開 (JPAIF publishes Personal AI Agenda 2026) | JPAIF Personal AI Agenda 2026 | ASCII STARTUP (PR TIMES release by JPAIF) | official | 2026-12-28 |
| [ja-04](sources/ja-04.md): 「送料込み1万円以内」という指示にAIが送料別で購入したら、損失は誰が負担するのでしょうか？ (If the AI buys with shipping charged separately, who bears the loss?) | JPAIF Personal AI Agenda 2026 | TECHNO-EDGE | third-party | 2026-12-28 |
| [jc-01](sources/jc-01.md): JCB、Google Cloudと Agentic AI／Agentic Commerce 領域における協業検討に関する基本合意書（MOU）を締結 | JCB | JCB (PR TIMES) | official | 2026-12-28 |
| [jc-02](sources/jc-02.md): JCB and Google Cloud Japan Sign MOU to Develop Secure AI-Driven Payment Infrastructure | JCB | Fintech Observer | third-party | 2026-12-28 |
| [jd-01](sources/jd-01.md): JD partners with Meta as it launches Muse in UK | Meta Muse | JD Sports Fashion plc | official | 2026-11-25 |
| [jp-01](sources/jp-01.md): JPMorganChase and Plaid announce an extension to their data access agreement | JPMorgan and Plaid | JPMorganChase | official | 2026-11-18 |
| [jp-02](sources/jp-02.md): Digital Services Agreement (J.P. Morgan Chase) | JPMorgan Chase | JPMorgan Chase | official | 2026-11-20 |
| [kb-01](sources/kb-01.md): KB Kookmin Bank Signs Agreement With KFTC to Build AI Agent Payment Ecosystem | Agent identity | Financial News (Korea), English edition | third-party | 2026-12-04 |
| [kr-01](sources/kr-01.md): MCP server - Kraken docs | Kraken | Kraken | official | 2026-11-19 |
| [kr-02](sources/kr-02.md): kraken-cli - Kraken docs | Kraken | Kraken | official | 2026-11-19 |
| [kr-03](sources/kr-03.md): GitHub - krakenfx/kraken-cli: Kraken CLI · GitHub | Kraken | Kraken (GitHub) | official | 2026-11-19 |
| [lf-01](sources/lf-01.md): Linux Foundation is Launching the x402 Foundation and Welcoming the Contribution of the x402 Protocol | x402 | The Linux Foundation | official | 2026-12-06 |
| [lf-02](sources/lf-02.md): Linux Foundation Announces Operational Launch of x402 Foundation to Standardize Internet-Native Payments for AI Agents and Applications | x402 | The Linux Foundation | official | 2026-12-06 |
| [lh-01](sources/lh-01.md): LHV launches agentic payments and investing | LHV AI | LHV | official | 2026-12-11 |
| [li-01](sources/li-01.md): Meet Lithic Strata: Layered Controls for Agent Payments | Lithic Strata | Lithic | official | 2026-12-09 |
| [li-02](sources/li-02.md): Lithic Enables AI Agent Payments Powered by Visa Intelligent Commerce (Business Wire, via Yahoo Finance) | Lithic Strata | Lithic (Business Wire release, syndicated on Yahoo Finance) | official | 2026-12-09 |
| [ll-01](sources/ll-01.md): Lianlian DigiTech Launches LianLian XCard | LianLian XCard | Lianlian DigiTech (PR Newswire) | official | 2026-11-27 |
| [ls-01](sources/ls-01.md): Lightspark Launches Agent Accounts for AI Agents to Make and Receive Payments | Lightspark Agent Accounts | Lightspark (via GlobeNewswire) | official | 2026-11-20 |
| [ls-02](sources/ls-02.md): Agent Accounts (Lightspark documentation) | Lightspark Agent Accounts | Lightspark (documentation) | official | 2026-11-20 |
| [ma-01](sources/ma-01.md): Keynote address by the Managing Director of the Monetary Authority of Singapore at the Singapore FinTech Festival 2026 | Monetary Authority of Singapore (Know Your Agent) | Monetary Authority of Singapore | official | 2026-11-20 |
| [mb-01](sources/mb-01.md): AI shopping agents are having a moment, but Amazon and a growing number of sites threaten to stunt their growth | Merchants and AI shopping agents | CNBC | third-party | 2026-12-15 |
| [mb-02](sources/mb-02.md): Not so fast, bot: Companies are banning AI agents. Here's the list. | Companies banning or restricting AI agents | Business Insider | third-party | 2026-12-15 |
| [md-01](sources/md-01.md): 402 Payment Required | HTTP 402 | MDN (Mozilla) | third-party | 2026-12-06 |
| [mh-01](sources/mh-01.md): MoneyHash Launches a-stream, the Infrastructure Connecting Businesses to Every AI Agent | MoneyHash a-stream | MoneyHash (via Newswire.com) | official | 2026-12-17 |
| [mi-01](sources/mi-01.md): Trusted intelligence in banking, insurance, and capital markets: Six firms show how | BNY and Microsoft Treasury bill negotiation | Microsoft (Microsoft Cloud Blog) | official | 2026-11-20 |
| [mi-02](sources/mi-02.md): Microsoft Ignite 2026: Empowering human ambition, intelligence and trust | BNY and Microsoft Treasury bill negotiation | Microsoft (Microsoft Source) | official | 2026-11-20 |
| [mm-01](sources/mm-01.md): How Muse works with payments (Meta Help Center) | Meta Muse | Meta | official | 2026-11-18 |
| [mm-02](sources/mm-02.md): How Muse works with Connectors (Meta Help Center) | Meta Muse | Meta | official | 2026-11-18 |
| [mm-03](sources/mm-03.md): Introducing Muse (Meta newsroom) | Meta Muse | Meta | official | 2026-11-18 |
| [mm-04](sources/mm-04.md): Introducing Muse in the UK: A Personal AI Agent You Control | Meta Muse | Meta (Newsroom) | official | 2026-12-02 |
| [mm-05](sources/mm-05.md): Muse startet in Deutschland: der persönliche KI-Agent, den du steuerst | Meta Muse | Meta (German newsroom) | official | 2026-12-09 |
| [mm-06](sources/mm-06.md): Meet Muse, Your Personal AI Agent, Now in the EU | Meta Muse | Meta (Newsroom) | official | 2026-12-09 |
| [mm-07](sources/mm-07.md): 日本初、Museのポップアップイベント「Meet your Muse」が本日開始、国内で新たに7社との連携も発表 | Meta Muse | Meta (Newsroom) | official | 2026-12-28 |
| [mn-01](sources/mn-01.md): MONEI Checkout Is Now Ready for AI Shoppers | MONEI | MONEI | official | 2026-12-15 |
| [nd-01](sources/nd-01.md): Industry Letter: Request for Information Regarding Consumer-Facing Agentic AI | Agentic AI regulation | New York State Department of Financial Services | official | 2026-12-04 |
| [np-02](sources/np-02.md): PrimeXBT Launches AI-Assisted Trading with MCP Integration, Connecting ChatGPT and Claude to Trading Accounts | PrimeXBT | GlobeNewswire | official | 2026-11-12 |
| [ns-01](sources/ns-01.md): Frequently asked questions \| Nous | Nous | Nous | official | 2026-11-15 |
| [ns-02](sources/ns-02.md): Terms of use \| Nous | Nous | Nous | official | 2026-11-15 |
| [ns-03](sources/ns-03.md): We've raised $17M to get Nous into every household that's had enough of life admin | Nous | Nous | official | 2026-11-15 |
| [nt-01](sources/nt-01.md): NETS and Ant International Deepen Partnership to Empower Singapore’s Businesses for a Future in Agentic Commerce with Agentic Mobile Protocol | Agentic Mobile Protocol | NETS (Network for Electronic Transfers) | official | 2026-11-20 |
| [ny-01](sources/ny-01.md): Call for Proposals on Agentic Shoppers | Agentic commerce regulation | New York City Department of Consumer and Worker Protection (DCWP) | official | 2027-01-01 |
| [oa-01](sources/oa-01.md): Introducing ChatGPT Wallet | ChatGPT Wallet | OpenAI | official | 2026-11-15 |
| [oa-02](sources/oa-02.md): Making purchases with ChatGPT Wallet | ChatGPT Wallet | OpenAI Help Center | official | 2026-11-19 |
| [oa-03](sources/oa-03.md): ChatGPT Wallet terms | ChatGPT Wallet | OpenAI | official | 2026-11-15 |
| [oa-04](sources/oa-04.md): Accept payments - OpenAI Commerce | ChatGPT Wallet | OpenAI Developers | official | 2026-11-15 |
| [oa-05](sources/oa-05.md): Finances in ChatGPT (OpenAI Help Center) | ChatGPT Finances | OpenAI | official | 2026-11-18 |
| [oa-06](sources/oa-06.md): A new personal finance experience in ChatGPT (OpenAI) | ChatGPT Finances | OpenAI | official | 2026-11-18 |
| [oa-07](sources/oa-07.md): Dots privacy, security, and safety FAQs (OpenAI Help Center) | OpenAI dots | OpenAI | official | 2026-11-18 |
| [oa-08](sources/oa-08.md): Introducing dots (OpenAI) | OpenAI dots | OpenAI | official | 2026-11-18 |
| [oa-09](sources/oa-09.md): Getting started with your dot (OpenAI Help Center) | OpenAI dots | OpenAI | official | 2026-11-18 |
| [oa-10](sources/oa-10.md): Bringing dots to more people in ChatGPT | OpenAI dots | OpenAI | official | 2026-12-04 |
| [ob-01](sources/ob-01.md): ワンバンク、日本初のAIエージェント専用 プリペイドカード「AIカード」を提供開始 (OneBank launches "AI Card", a prepaid card for AI agents) | OneBank AI Card | Smartbank | official | 2026-12-15 |
| [ob-02](sources/ob-02.md): AIに買い物を頼むときに使える「AIカード」が登場しました (OneBank notice: the AI Card) | OneBank AI Card | OneBank (Smartbank) | official | 2026-12-15 |
| [ob-03](sources/ob-03.md): スマートバンク、国内のAIエージェント決済を後押しする共同実験パートナーを募集 (SmartBank Seeks Partners for Joint Experiments to Advance AI Agent Payments in Japan) | OneBank AI Card usage and agentic commerce partner program | SmartBank (Smartbank) | official | 2026-12-25 |
| [or-01](sources/or-01.md): Agent Credit Purchases - OpenRouter \| Documentation | OpenRouter agent credit purchases over the Machine Payments Protocol | OpenRouter | official | 2026-12-23 |
| [pa-01](sources/pa-01.md): GitHub - mphinance/awesome-broker-mcp: Which brokers can an AI actually trade through? A verified directory of broker MCP servers — official vs commun | awesome-broker-mcp | mphinance (GitHub) | third-party | 2026-11-12 |
| [pa-02](sources/pa-02.md): GitHub - BlockRunAI/awesome-finance-mcp: A curated list of MCP servers for AI finance agents · GitHub | awesome-finance-mcp | BlockRunAI (GitHub) | third-party | 2026-11-12 |
| [pa-03](sources/pa-03.md): GitHub - frankxai/awesome-payment-agent-skills: Web-first payment-agent skills: mandates, auth, settlement. Human spend cap required. · GitHub | awesome-payment-agent-skills | frankxai (GitHub) | third-party | 2026-11-12 |
| [pa-04](sources/pa-04.md): GitHub - mpp-best/awesome_mpp: A curated list of open-source AI agent payment & x402 projects, SDKs and tools. Full directory at mpp.best · GitHub | awesome_mpp | mpp-best (GitHub) | third-party | 2026-11-12 |
| [pa-05](sources/pa-05.md): GitHub - macoloye/awesome-finance-agent: A curated list of finance agent SDKs, MCP tools, wallet infrastructure, safeguards, simulation systems, and s | awesome-finance-agent | macoloye (GitHub) | third-party | 2026-11-12 |
| [pa-06](sources/pa-06.md): awesome-mcp-servers: Finance & Fintech section | awesome-mcp-servers (Finance & Fintech) | punkpeye (GitHub) | third-party | 2026-11-12 |
| [pa-07](sources/pa-07.md): FintechAI Directory — AI Tools for Finance, Curated by Finance Professionals | fintechai.directory | FintechAI Directory | third-party | 2026-11-12 |
| [pa-08](sources/pa-08.md): Mastercard Agent Pay explained: agentic tokens, Verifiable Intent and Know Your Agent \| Agentic Rails Atlas | Agentic Rails Atlas | atlas.merces.ai | third-party | 2026-11-12 |
| [pa-09](sources/pa-09.md): Fidelity Investments MCP: AI agent access (ChatGPT, Claude) | AgentBroker Index | agentbrokerindex.com | third-party | 2026-11-12 |
| [pa-10](sources/pa-10.md): How do I connect an AI agent to Interactive Brokers? | The Agentic Trader | theagentictrader.com | third-party | 2026-11-12 |
| [pb-01](sources/pb-01.md): Plaid powers Meta's new AI agent, Muse \| Plaid | Meta Muse / Plaid | Plaid | official | 2026-11-12 |
| [pb-02](sources/pb-02.md): Resources - MCP Server \| Plaid Docs | Plaid | Plaid Docs | official | 2026-11-12 |
| [pb-03](sources/pb-03.md): Meta's Muse is attacking one of economy's most profitable weak spots | Meta Muse | CNBC | third-party | 2026-11-12 |
| [pb-04](sources/pb-04.md): AI agents scramble banks' fight with fintechs | Regulation (CFPB 1033) | POLITICO | third-party | 2026-11-12 |
| [pb-05](sources/pb-05.md): Federal Register | CFPB 1033 | Federal Register | official | 2026-11-12 |
| [pb-06](sources/pb-06.md): Introducing Agent Detection: building trust in the age of agentic finance | Plaid | Plaid | official | 2026-11-18 |
| [pb-08](sources/pb-08.md): Plaid is powering personalized financial insights with Google Wallet in the Gemini app | Gemini and Google Wallet | Plaid | official | 2026-11-18 |
| [pb-09](sources/pb-09.md): Instinct gets the full financial picture with Plaid | Instinct | Plaid | official | 2026-11-18 |
| [pb-10](sources/pb-10.md): Plaid powers financial insights in Claude | Claude Personal Finance | Plaid | official | 2026-11-18 |
| [pb-11](sources/pb-11.md): ChatGPT personal finance experience, powered by Plaid | ChatGPT Finances | Plaid | official | 2026-11-18 |
| [pb-12](sources/pb-12.md): Plaid and Perplexity expand integration to power personalized financial insights | Perplexity Personal CFO | Plaid | official | 2026-11-18 |
| [pb-13](sources/pb-13.md): Perplexity brings Personal CFO to Europe with Plaid | Perplexity Personal CFO | Plaid | official | 2026-11-18 |
| [pb-14](sources/pb-14.md): Link overview (Plaid Docs) | Plaid | Plaid Docs | official | 2026-11-18 |
| [pb-15](sources/pb-15.md): Link OAuth guide (Plaid Docs) | Plaid | Plaid Docs | official | 2026-11-18 |
| [pb-16](sources/pb-16.md): Data Transparency Messaging migration guide (Plaid Docs) | Plaid | Plaid Docs | official | 2026-11-18 |
| [pb-17](sources/pb-17.md): Choosing how to initialize products (Plaid Docs) | Plaid | Plaid Docs | official | 2026-11-18 |
| [pb-18](sources/pb-18.md): Items API reference (Plaid Docs) | Plaid | Plaid Docs | official | 2026-11-18 |
| [pb-19](sources/pb-19.md): Transactions API reference (Plaid Docs) | Plaid | Plaid Docs | official | 2026-11-18 |
| [pb-20](sources/pb-20.md): Announcing Plaid Portal: An ongoing commitment to data privacy | Plaid | Plaid | official | 2026-11-18 |
| [pb-21](sources/pb-21.md): Can I remove app access or delete my data from Plaid? (Plaid Consumer Help Center) | Plaid | Plaid Consumer Help Center | official | 2026-11-18 |
| [pb-22](sources/pb-22.md): Product Updates: August 2026 (Plaid) | Plaid | Plaid | official | 2026-11-18 |
| [pb-23](sources/pb-23.md): Perplexity’s Personal CFO comes to the UK and Europe | Perplexity Personal CFO | Plaid | official | 2026-12-17 |
| [pc-01](sources/pc-01.md): MCP server for AI agents (Parchment developer docs) | Parchment MCP server for AI agents | Parchment (docs.parchment.trade) | official | 2026-12-25 |
| [pc-02](sources/pc-02.md): FAQ (Parchment docs) | Parchment FAQ, including the AI agents answer | Parchment (docs.parchment.trade) | official | 2026-12-25 |
| [pc-03](sources/pc-03.md): Parchment Launches MCP Server for Trading From Claude and Other AI Apps | SuiWire coverage of the Parchment MCP server launch | SuiWire | third-party | 2026-12-25 |
| [pl-01](sources/pl-01.md): Introducing Pine Labs Staq Wallet: Let AI agents pay, while you stay in control | Pine Labs Staq Wallet | Pine Labs | official | 2026-12-17 |
| [pm-01](sources/pm-01.md): Visa Developer Center | Visa Intelligent Commerce | Visa Developer | official | 2026-11-12 |
| [pm-02](sources/pm-02.md): MCP docs \| Visa Developer | Visa Intelligent Commerce | Visa Developer | official | 2026-11-12 |
| [pm-03](sources/pm-03.md): GitHub - visa/trusted-agent-protocol: Establishing a universal standard of trust between AI agents and merchants for the next phase of agentic commerc | Visa Trusted Agent Protocol | Visa (GitHub) | official | 2026-11-12 |
| [pm-04](sources/pm-04.md): Visa Opens the Door to AI-Driven Shopping for Businesses Worldwide \| Visa | Visa Intelligent Commerce | Visa | official | 2026-11-12 |
| [pm-05](sources/pm-05.md): Mastercard Agent Pay: secure, scalable and trusted agentic AI | Mastercard Agent Pay | Mastercard | official | 2026-11-12 |
| [pm-06](sources/pm-06.md): Agentic token framework: Driving trusted AI transactions | Mastercard Agent Pay | Mastercard | official | 2026-11-12 |
| [pm-07](sources/pm-07.md): GitHub - agentic-commerce-protocol/agentic-commerce-protocol: The Agentic Commerce Protocol (ACP) is an interaction model and open standard for connec | Agentic Commerce Protocol (OpenAI/Stripe) | ACP (GitHub) | official | 2026-11-12 |
| [pm-08](sources/pm-08.md): Shared payment tokens \| Stripe Documentation | Stripe | Stripe Docs | official | 2026-11-12 |
| [pm-09](sources/pm-09.md): Model Context Protocol (MCP) \| Stripe Documentation | Stripe | Stripe Docs | official | 2026-11-19 |
| [pm-10](sources/pm-10.md): MCP server quickstart guide \| PayPal Developer | PayPal | PayPal Developer | official | 2026-11-12 |
| [pm-11](sources/pm-11.md): Agent toolkit quickstart guide \| PayPal Developer | PayPal | PayPal Developer | official | 2026-11-12 |
| [pm-12](sources/pm-12.md): GitHub - google-agentic-commerce/AP2: Building a Secure and Interoperable Future for AI-Driven Payments. · GitHub | Google AP2 | Google (GitHub) | official | 2026-11-12 |
| [pm-13](sources/pm-13.md): AP2 - Agent Payments Protocol Documentation | Google AP2 | AP2 Protocol | official | 2026-11-12 |
| [pm-14](sources/pm-14.md): GitHub - x402-foundation/x402: A payments protocol for the internet. Built on HTTP. · GitHub | x402 | x402 Foundation (GitHub) | official | 2026-11-12 |
| [pm-15](sources/pm-15.md): x402 specification v2 | x402 | x402 Foundation (GitHub) | official | 2026-12-06 |
| [pm-16](sources/pm-16.md): Visa Expands Agentic Ready to Help Scale Trusted AI Commerce Globally | Visa Intelligent Commerce | Visa | official | 2026-11-18 |
| [pm-17](sources/pm-17.md): Travelport, Booked AI, Basis Theory, and Mastercard complete live end-to-end agentic flight purchase | Mastercard Agent Pay | Mastercard | official | 2026-11-18 |
| [pm-18](sources/pm-18.md): Model Context Protocol (MCP) \| Stripe Documentation (Markdown version) | Stripe | Stripe Docs | official | 2026-11-19 |
| [pm-19](sources/pm-19.md): Mastercard Developers Agent Toolkit | Mastercard Developers MCP server | Mastercard Developers | official | 2026-11-19 |
| [pm-20](sources/pm-20.md): Use the MCP SDK (Mastercard Developers Agent Toolkit FAQ) | Mastercard Developers MCP server | Mastercard Developers | official | 2026-11-19 |
| [pm-21](sources/pm-21.md): GitHub - Mastercard/developers-agent-toolkit | Mastercard Developers MCP server | Mastercard (GitHub) | official | 2026-11-19 |
| [pm-22](sources/pm-22.md): Mastercard unveils new tools and collaborations to power smarter, safer agentic commerce | Mastercard Developers MCP server | Mastercard | official | 2026-11-19 |
| [pm-23](sources/pm-23.md): What happens when AI agents start paying each other? Watch Mastercard Agent Pay for Machines in action | Mastercard Agent Pay for Machines | Mastercard | official | 2026-11-19 |
| [pm-24](sources/pm-24.md): Mastercard Open Finance US (Mastercard Developers documentation) | Mastercard Open Finance US | Mastercard Developers | official | 2026-11-19 |
| [pm-25](sources/pm-25.md): Visa Expands Agentic Ready to Help Scale Trusted AI Commerce across Europe | Visa Intelligent Commerce | Visa (Visa UK newsroom) | official | 2026-11-20 |
| [pm-26](sources/pm-26.md): CORRECTING and REPLACING Visa Expands Agentic Ready to Help Scale Trusted AI Commerce Globally | Visa Intelligent Commerce | Visa | official | 2026-11-20 |
| [pm-27](sources/pm-27.md): Visa CLI docs: Introduction | Visa CLI | Visa CLI docs (Visa Crypto Labs) | official | 2026-11-23 |
| [pm-28](sources/pm-28.md): Visa CLI docs: What's live today | Visa CLI | Visa CLI docs (Visa Crypto Labs) | official | 2026-11-23 |
| [pm-29](sources/pm-29.md): Adyen Merchants Can Now Offer Klarna in AI Agent Checkout | Klarna / Adyen Agentic | Klarna and Adyen (Business Wire release on Klarna's investor site) | official | 2026-11-23 |
| [pm-30](sources/pm-30.md): Give your agents controlled access to analyze your data and move funds | Stripe | Stripe | official | 2026-11-23 |
| [pm-31](sources/pm-31.md): Issuing for agents - Stripe Documentation | Stripe | Stripe Docs | official | 2026-11-23 |
| [pm-32](sources/pm-32.md): Agent Ready overview \| PayPal Developer | PayPal | PayPal Developer | official | 2026-11-23 |
| [pm-33](sources/pm-33.md): pay.sh | pay.sh | pay.sh | official | 2026-11-23 |
| [pm-34](sources/pm-34.md): PayPal Agentic Commerce Merchant Virtual Card Terms | PayPal | PayPal | official | 2026-11-25 |
| [pm-35](sources/pm-35.md): Mastercard and Krungthai Bank expand agentic commerce with bank account payments | Mastercard Agent Pay | Mastercard (via PR Newswire) | official | 2026-12-02 |
| [pr-01](sources/pr-01.md): Prava Integrates Mastercard Agent Pay and Verifiable Intent to Enable Trusted, User-Authorized Payments With AI Agents | Prava | Prava (via EIN Presswire) | official | 2026-12-17 |
| [pu-01](sources/pu-01.md): Public MCP Server for trading on AI platforms | Public | Public.com | official | 2026-11-19 |
| [pu-02](sources/pu-02.md): Connect the Public Hosted MCP Server to Claude, ChatGPT, Codex, Muse, Perplexity, and Grok \| AI Trading Setup | Public | Public.com API docs | official | 2026-11-19 |
| [pu-03](sources/pu-03.md): Public Trading API Changelog \| Latest Updates & Release Notes | Public | Public.com API docs | official | 2026-11-12 |
| [pu-04](sources/pu-04.md): GitHub - PublicDotCom/publicdotcom-mcp-server · GitHub | Public | Public.com (GitHub) | official | 2026-11-12 |
| [pu-05](sources/pu-05.md): Public MCP: OAuth protected-resource metadata | Public | Public.com (endpoint metadata) | official | 2026-11-12 |
| [pu-06](sources/pu-06.md): How to Trade Stocks, Options & Crypto Using Claude | Public | Public.com | official | 2026-11-12 |
| [pu-07](sources/pu-07.md): public.com llms.txt | Public | Public.com | official | 2026-11-12 |
| [pu-08](sources/pu-08.md): Release 0.1.0 · PublicDotCom/publicdotcom-mcp-server · GitHub | Public | Public.com (GitHub) | official | 2026-11-12 |
| [pu-09](sources/pu-09.md): Claude & Claude Code Connector for Stock & Options Trading on Public MCP | Public | Public.com API docs | official | 2026-11-19 |
| [pu-10](sources/pu-10.md): Release v0.11.0 · PublicDotCom/publicdotcom-mcp-server | Public | Public.com (GitHub) | official | 2026-11-18 |
| [pu-11](sources/pu-11.md): Enforce preflight and user confirmation on every order — 0.11.0 (pull request 19) | Public | Public.com (GitHub) | official | 2026-11-18 |
| [pu-12](sources/pu-12.md): ChatGPT & Codex Connector for Stock & Options Trading on Public MCP | Public | Public.com API docs | official | 2026-11-19 |
| [pu-13](sources/pu-13.md): Grok Connector for Stock & Options Trading on Public MCP | Public | Public.com API docs | official | 2026-11-19 |
| [pu-14](sources/pu-14.md): Meta Muse Connector for Stock & Options Trading on Public MCP | Public | Public.com API docs | official | 2026-11-19 |
| [pu-15](sources/pu-15.md): Perplexity Connector for Stock & Options Trading on Public MCP | Public | Public.com API docs | official | 2026-11-19 |
| [pu-16](sources/pu-16.md): Guides (Public.com API docs index) | Public | Public.com API docs | official | 2026-11-19 |
| [pu-17](sources/pu-17.md): Public on X: "Update: AI Agents on Public can now trade 24/5." | Public | Public (@public on X) | official | 2026-12-04 |
| [pu-18](sources/pu-18.md): 24/5: The basics | Public | Public.com Help Center | official | 2026-12-04 |
| [pu-19](sources/pu-19.md): Introducing Public Pro: the first AI-native active trading platform | Public Pro | Public (via PR Newswire) | official | 2026-12-17 |
| [pv-01](sources/pv-01.md): AI Payments | paymove | paymove | official | 2026-11-27 |
| [pv-02](sources/pv-02.md): paymove for agents | paymove | paymove | official | 2026-11-27 |
| [pv-03](sources/pv-03.md): Paymove Agentic Commerce launch: what we showed on 26 November 2026 | paymove | Paymove | official | 2026-12-07 |
| [py-01](sources/py-01.md): Sweetgreen Turns a Lunch Prompt Into an Order | Sweetgreen AI ordering | PYMNTS | third-party | 2026-12-17 |
| [py-02](sources/py-02.md): OpenAI Gets More Websites to Permit AI Agent Access | OpenAI agents and website blocking | PYMNTS | third-party | 2026-12-17 |
| [qs-01](sources/qs-01.md): Sweetgreen customers can now order through Muse | Sweetgreen AI ordering | QSR Magazine | third-party | 2026-12-17 |
| [ra-01](sources/ra-01.md): Personal agents are shopping this holiday season | personal agents | Cloudflare | official | 2026-11-27 |
| [ra-02](sources/ra-02.md): Cloudflare Radar BFCM 2026 official data feed | personal agents | Cloudflare | official | 2026-11-30 |
| [ra-03](sources/ra-03.md): Cloudflare Radar BFCM 2026 page text: which personal agents appear | personal agents | Cloudflare | official | 2026-11-30 |
| [ra-04](sources/ra-04.md): Cloudflare Radar Bots Directory: Grok Bot | personal agents | Cloudflare | official | 2026-11-30 |
| [rb-01](sources/rb-01.md): Agentic Commerce Payments (Review of Payments System Regulation, Issues Prioritisation) | Agent payments regulation in Australia | Reserve Bank of Australia | official | 2026-12-09 |
| [rb-02](sources/rb-02.md): Review of Payments System Regulation – Issues Prioritisation Paper (Media Release 2026-34) | Agent payments regulation in Australia | Reserve Bank of Australia | official | 2026-12-09 |
| [rf-01](sources/rf-01.md): RFC 2068, Hypertext Transfer Protocol -- HTTP/1.1 (section 10.4.3) | HTTP 402 | IETF (RFC Editor) | official | 2026-12-06 |
| [rf-02](sources/rf-02.md): RFC 9110, HTTP Semantics (section 15.5.3) | HTTP 402 | IETF (RFC Editor) | official | 2026-12-06 |
| [rg-01](sources/rg-01.md): Letter to the CFPB, OCC, FDIC and Federal Reserve on AI agent access to financial accounts | Agentic AI regulation | Office of US Senator Ruben Gallego | official | 2026-12-04 |
| [rh-01](sources/rh-01.md): Onboarding an external agent \| Robinhood | Robinhood | Robinhood | official | 2026-11-19 |
| [rh-02](sources/rh-02.md): Robinhood MCP Server: What 73 Tools and an OAuth Handshake Look Like Up Close — DeskTested | Robinhood | DeskTested | third-party | 2026-11-12 |
| [rh-04](sources/rh-04.md): Trading with your agent \| Robinhood | Robinhood | Robinhood | official | 2026-12-07 |
| [rh-05](sources/rh-05.md): Robinhood Agents \| Build Your AI Trading Agent | Robinhood | Robinhood | official | 2026-11-12 |
| [rh-06](sources/rh-06.md): robinhood.com llms.txt | Robinhood | Robinhood | official | 2026-11-19 |
| [rh-07](sources/rh-07.md): Robinhood Agents overview \| Robinhood | Robinhood | Robinhood | official | 2026-11-12 |
| [rh-08](sources/rh-08.md): Setting up an agent \| Robinhood | Robinhood | Robinhood | official | 2026-11-12 |
| [rh-09](sources/rh-09.md): Agentic Credit Card \| Robinhood | Robinhood (Agentic Credit Card) | Robinhood | official | 2026-11-19 |
| [rh-10](sources/rh-10.md): Robinhood is Now Open to Agents | Robinhood | Robinhood | official | 2026-11-19 |
| [rh-11](sources/rh-11.md): Robinhood now lets your AI agents trade stocks \| TechCrunch | Robinhood | TechCrunch | third-party | 2026-11-12 |
| [rh-12](sources/rh-12.md): Agent apps \| Robinhood | Robinhood | Robinhood | official | 2026-11-12 |
| [rh-13](sources/rh-13.md): Robinhood Trading MCP: OAuth protected-resource metadata | Robinhood | Robinhood (endpoint metadata) | official | 2026-11-12 |
| [rh-14](sources/rh-14.md): Robinhood on X: "See what the analysts think, without leaving your chat." | Robinhood | Robinhood (@RobinhoodApp on X) | official | 2026-12-07 |
| [rn-01](sources/rn-01.md): Rain Agent Vaults bring embedded payments to AI agents | Rain Agent Vaults | Rain | official | 2026-11-15 |
| [rn-02](sources/rn-02.md): Rain Agent Vaults \| Embedded payments for AI agents | Rain Agent Vaults | Rain | official | 2026-11-15 |
| [rp-01](sources/rp-01.md): Replit Agent can now buy for your business and help you reach customers | Replit Agent with Link | Replit | official | 2026-11-20 |
| [sc-01](sources/sc-01.md): How do I connect to Scalable MCP? \| Scalable Capital Help Center | Scalable Capital | Scalable Capital Help Center | official | 2026-11-19 |
| [sc-02](sources/sc-02.md): What can my AI assistant do with the Scalable MCP? \| Scalable Capital Help Center | Scalable Capital | Scalable Capital Help Center | official | 2026-11-19 |
| [sc-03](sources/sc-03.md): How are orders approved and protected when using Scalable MCP? \| Scalable Capital Help Center | Scalable Capital | Scalable Capital Help Center | official | 2026-11-19 |
| [sd-01](sources/sd-01.md): Know Your Human (KYH): Fraud prevention for agentic commerce | Sardine Know Your Human | Sardine | official | 2026-11-20 |
| [sd-02](sources/sd-02.md): Know Your Human (KYH) for Agentic Commerce \| Sardine | Sardine Know Your Human | Sardine | official | 2026-11-20 |
| [sf-01](sources/sf-01.md): Safra lets clients connect their AI agents to its trading platform | Safra Agentic Trader | Valor International | third-party | 2026-12-15 |
| [sh-01](sources/sh-01.md): Manage agentic checkout for ChatGPT | Merchants and outside agents | Shopify | official | 2026-11-30 |
| [sh-02](sources/sh-02.md): Tobi Lütke on X: "Big Black Friday for Shopify merchants" | personal agents | Tobi Lütke (@tobi on X), Shopify CEO | official | 2026-11-30 |
| [sh-03](sources/sh-03.md): Harley Finkelstein on X: "$7.6 billion on Black Friday" | personal agents | Harley Finkelstein (@harleyf on X), Shopify president | official | 2026-11-30 |
| [sh-04](sources/sh-04.md): Shopify's president puts AI agent sales up 3.3x as Black Friday opens (PPC Land) | personal agents | PPC Land | third-party | 2026-11-30 |
| [sk-01](sources/sk-01.md): SoK: Trust Boundaries Between Agent Commerce Protocols and Crypto Wallets (arXiv preprint) | Agent payment protocols | Shengwei You, Aditya Joshi, Andrey Kuehlkamp and Jarek Nabrzyski (University of Notre Dame), on arXiv | third-party | 2026-12-04 |
| [so-01](sources/so-01.md): Solana Foundation Launches Pay.sh in Collaboration with Google Cloud | pay.sh | Solana Foundation | official | 2026-11-23 |
| [so-02](sources/so-02.md): Pay-per-call & agents | MPP and x402 | Solana (developer documentation) | official | 2026-12-11 |
| [sp-01](sources/sp-01.md): Stripe helps Meta Muse shop with Link | Link wallet for agents | Stripe | official | 2026-11-18 |
| [sp-02](sources/sp-02.md): Giving agents the ability to pay (Stripe) | Link wallet for agents | Stripe | official | 2026-11-18 |
| [sp-03](sources/sp-03.md): Helping personal agents shop more intelligently and reliably with Link (Stripe) | Link wallet for agents | Stripe | official | 2026-11-18 |
| [sp-04](sources/sp-04.md): Ernie Tedeschi on X: "The agentic story on the eve of the 2026 holiday season" | Link wallet for agents | Ernie Tedeschi (@ernietedeschi on X), Stripe's chief economist, personal account | third-party | 2026-11-22 |
| [sp-05](sources/sp-05.md): Ernie Tedeschi on X: "Agentic data update: Black Friday was the busiest agentic day so far" | Link wallet for agents | Ernie Tedeschi (@ernietedeschi on X), Stripe's chief economist, personal account | third-party | 2026-11-30 |
| [sp-06](sources/sp-06.md): Ernie Tedeschi on X: "Agentic data update: Black Friday was the busiest day yet for agentic shopping; Cyber Monday was 2nd" | Link wallet for agents | Ernie Tedeschi (@ernietedeschi on X), Stripe's chief economist, personal account | third-party | 2026-12-02 |
| [sp-07](sources/sp-07.md): Agentic tokens - Stripe Documentation | Stripe | Stripe Docs | official | 2026-12-09 |
| [sp-08](sources/sp-08.md): Dan Hill on X: "Today we’re introducing Vault for agents." | Stripe | Dan Hill (@danhilltech on X), head of consumer product for Link at Stripe, personal account | third-party | 2026-12-09 |
| [sp-09](sources/sp-09.md): Pay with a Link balance - Stripe Documentation | Link wallet for agents | Stripe Docs | official | 2026-12-09 |
| [sp-10](sources/sp-10.md): How Stripe is designing Checkout for AI agents | Stripe | Stripe (stripe.dev blog) | official | 2026-12-09 |
| [sp-11](sources/sp-11.md): Use WebMCP to complete Stripe payments in a browser - Stripe Documentation | Stripe | Stripe Docs | official | 2026-12-09 |
| [sp-12](sources/sp-12.md): Launch and grow your business faster with Stripe in Claude Duet | Stripe | Stripe | official | 2026-12-11 |
| [sp-13](sources/sp-13.md): Stripe on X: "New: let your agent buy @OpenRouter credits instantly over the Machine Payments Protocol." | Stripe | Stripe | official | 2026-12-23 |
| [st-01](sources/st-01.md): 'Talk to transact': Starling customers can use their voice to send money | Starling Bank | Starling Bank | official | 2026-11-18 |
| [st-02](sources/st-02.md): Starling Bank makes agentic payments available in its app | Starling Bank | The Paypers | third-party | 2026-12-15 |
| [su-01](sources/su-01.md): SukuPay Launches Agentic Remittances: Send Money Home with One Sentence, No App Required | SukuPay | SukuPay (via ACCESS Newswire) | official | 2026-12-11 |
| [sw-01](sources/sw-01.md): Order sweetgreen in ChatGPT, Claude, and Muse | Sweetgreen AI ordering | Sweetgreen | official | 2026-12-17 |
| [tc-01](sources/tc-01.md): More banks say customers using AI agents are on their own — even if they get hacked (TechCrunch) | Banks (Citi, JPMorgan, Bank of America, PNC, Citizens) | TechCrunch | third-party | 2026-11-20 |
| [tg-01](sources/tg-01.md): Terms & Conditions : Target | Target | Target | official | 2026-11-18 |
| [tk-01](sources/tk-01.md): Give your agent a wallet | Link wallet for agents | Tasklet | official | 2026-12-04 |
| [tl-01](sources/tl-01.md): Papa Johns and TrueLayer complete UK’s first agentic Pay by Bank payment | TrueLayer | TrueLayer | official | 2026-11-30 |
| [tt-01](sources/tt-01.md): GitHub - tastytrade/tastytrade-mcp: MCP server for the tastytrade open API: quotes, positions, balances, and dry-run-gated order flow for LLM agents.  | tastytrade | tastytrade (GitHub) | official | 2026-11-12 |
| [tt-02](sources/tt-02.md): Open API MCP Brings AI to Your tastytrade Account | tastytrade | tastytrade | official | 2026-11-12 |
| [tt-03](sources/tt-03.md): MCP Server · tastytrade Developer Docs | tastytrade | tastytrade Developer Docs | official | 2026-11-12 |
| [tt-04](sources/tt-04.md): OAuth2 authentication · tastytrade Developer Docs | tastytrade | tastytrade Developer Docs | official | 2026-11-12 |
| [tx-01](sources/tx-01.md): TermiX on X: "TermiX Security Update — Quant Services Paused" | TermiX | TermiX (@termix_ai on X) | official | 2026-12-07 |
| [tx-02](sources/tx-02.md): TermiX on X: "TermiX Skills Security Alert" | TermiX | TermiX (@termix_ai on X) | official | 2026-12-07 |
| [ua-01](sources/ua-01.md): Contract of Carriage Document \| United Airlines | United Airlines | United Airlines | official | 2026-11-15 |
| [ua-02](sources/ua-02.md): Unauthorized third-party AI agents or assistants \| United Airlines | United Airlines | United Airlines | official | 2026-11-15 |
| [up-01](sources/up-01.md): Introducing Up MCP, a new way to explore your money | Up MCP | Up | official | 2026-12-15 |
| [up-02](sources/up-02.md): Up MCP: Connecting your Up data to AI tools | Up MCP | Up (blog) | official | 2026-12-15 |
| [uy-01](sources/uy-01.md): 中国银联正式启动智能体支付开放合作计划 (China UnionPay officially launches its agentic payment open cooperation plan) | China UnionPay APOP agentic payment open cooperation plan | China UnionPay (中国银联) | official | 2026-12-25 |
| [uy-02](sources/uy-02.md): 让 AI 的每一次行动都能被识别、授权、追溯与查验 (KYA: making every AI action identifiable, authorizable, traceable and verifiable) | UnionPay KYA (Know Your Agent) certification centre | China UnionPay (中国银联) | official | 2026-12-25 |
| [uy-03](sources/uy-03.md): UnionPay opens its agentic payment framework to partners and starts a Know Your Agent registry | China UnionPay APOP and KYA, English summary | China Fintech (chinafintech.com) | third-party | 2026-12-25 |
| [wb-01](sources/wb-01.md): Webull Agentic Trading — Let your AI agent trade the markets | Webull | Webull | official | 2026-11-19 |
| [wb-02](sources/wb-02.md): Webull Cloud MCP Server \| Webull API | Webull | Webull Developer | official | 2026-11-19 |
| [wb-03](sources/wb-03.md): GitHub - webull-inc/webull-openapi-mcp: Webull OpenAPI MCP · GitHub | Webull | Webull (GitHub) | official | 2026-11-19 |
| [wb-04](sources/wb-04.md): GitHub - webull-inc/webull-openapi-skills · GitHub | Webull | Webull (GitHub) | official | 2026-11-12 |
| [wb-05](sources/wb-05.md): GitHub - webull-inc/webull-openapi-cli · GitHub | Webull | Webull (GitHub) | official | 2026-11-12 |
| [wb-06](sources/wb-06.md): Webull Launches Model Context Protocol, Enabling Investors to Trade Through AI in Plain Language | Webull | PR Newswire | official | 2026-11-12 |
| [wb-07](sources/wb-07.md): Webull Expands Cloud MCP to Enable AI-Powered Trading Without Coding or Installation | Webull | Webull / PR Newswire | official | 2026-11-12 |
| [wb-08](sources/wb-08.md): Webull Launches ChatGPT, Claude & Grok Connectors, CLI, and Enhanced MCP to Expand AI-Powered Investing Tools | Webull | Webull / PR Newswire | official | 2026-11-19 |
| [wb-09](sources/wb-09.md): Webull API: OAuth protected-resource metadata | Webull | Webull (endpoint metadata) | official | 2026-11-12 |
| [wb-10](sources/wb-10.md): 「Webull MCP Server」および「Webull Agent Skills」の提供開始　日本株と米国株の取引ができる公式MCP Serverの提供は日本初（※） | Webull | Webull Securities Japan | official | 2026-11-12 |
| [wb-11](sources/wb-11.md): webull-openapi-mcp release 1.2.8 | Webull | Webull (GitHub) | official | 2026-11-23 |
| [wf-01](sources/wf-01.md): Wells Fargo Online Access Agreement | Wells Fargo | Wells Fargo | official | 2026-12-11 |
| [wf-02](sources/wf-02.md): We Are Updating Our Online Access Agreement | Wells Fargo | Wells Fargo | official | 2026-12-11 |
| [wm-01](sources/wm-01.md): Walmart’s Black Friday Deals Continue. Meta’s Muse Can Now Shop Them, Too. | Walmart Agent Gateway | Walmart | official | 2026-11-25 |
| [wm-02](sources/wm-02.md): Making It Possible for Agents to Shop on Behalf of Customers | Walmart Agent Gateway | Walmart | official | 2026-11-25 |
| [xf-01](sources/xf-01.md): Scheme: exact on Bitcoin Lightning (lnbtc) | x402 | x402 Foundation | official | 2026-11-27 |
| [xf-02](sources/xf-02.md): docs(specs): add clearing payment scheme specification (x402 pull request #4619) | x402 | x402 Foundation (GitHub) | official | 2026-12-15 |
| [xm-01](sources/xm-01.md): X Money plugin README (cursor/plugins, third_party/x-money) | X Money | cursor/plugins (GitHub) | official | 2026-11-18 |
| [xm-02](sources/xm-02.md): Cross River Powers X Money: The First P2P Payments Experience Built Into a U.S. Social Media Platform | X Money | Cross River Bank | third-party | 2026-11-18 |
| [xm-03](sources/xm-03.md): X Money overview (payments.x.com) | X Money | X Corp | official | 2026-11-18 |
| [xm-04](sources/xm-04.md): X Money Frequently Asked Questions | X Money | X Corp | official | 2026-11-18 |
| [xm-05](sources/xm-05.md): X Payments Money Transmitter Licenses | X Money | X Corp | official | 2026-11-18 |
| [xm-06](sources/xm-06.md): X Money Stored Value Account (CFPB prepaid account agreements database) | X Money | Consumer Financial Protection Bureau | third-party | 2026-11-18 |
| [xm-07](sources/xm-07.md): Weekly Banking Bulletin, July 24, 2026 (New York DFS) | X Money | New York State Department of Financial Services | third-party | 2026-11-18 |
| [xm-08](sources/xm-08.md): X Money on X: "𝕏 Money is rolling out to U.S. Premium and Premium+ subscribers starting today" | X Money | X Money (@XMoney on X) | official | 2026-11-18 |
| [xr-01](sources/xr-01.md): Cross River and Skyfire Deliver 100% Agent Checkout Success Through Know Your Agent | Know Your Agent | Cross River | official | 2026-12-11 |

---

<!-- footer: generated by afr footer; do not edit -->
[Suggest a correction](https://github.com/edyavno/eds-agentic-finance-rails/issues/new?title=Correction%3A%20index.md&body=Page%3A%20index.md%0A%0AWhat%20is%20wrong%3A%0A%0AWhat%20is%20right%3A%0A%0ASource%20link%20%28official%20page%20preferred%29%3A%0A) (opens a GitHub issue)
