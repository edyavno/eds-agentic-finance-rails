---
type: personal-money
id: meta-muse
title: Meta Muse
summary: Meta's personal AI agent. Its finance features use Plaid so people can connect bank, card, investment and mortgage accounts for personalized money guidance.
page_status: current
last_verified: '2026-12-17'
kind: personal-agent
operator: Meta
agent_can: Give personalized money guidance from accounts you connect through Plaid, such as balances, transactions, investment holdings and mortgage information. Separately, with your approval each time, buy online using Link by Stripe or a card saved in its Secure Credential Store. From 2026-11-24, shop Walmart through the Walmart Agent Gateway, shop Gopuff once you approve the order, and shop JD Sports in the UK. In the UK, from 2026-11-24, check out with Onelink built by Stripe or with Shop Pay at supported stores. In Germany, from 2026-12-07, pay with Link or with PayPal from a PayPal balance or a linked bank account
user_controls: You choose whether to connect accounts, and you can manage Plaid-powered connections in Plaid Portal. Muse always asks for your approval before completing a purchase, and you can disconnect a Connector at any time in Settings. On Walmart, you set an Agent Profile spending limit and approve purchases
mcp_server: unknown
endpoint: unknown
availability: Launched 2026-09-08 with Plaid-powered account connections in its finance features. From 2026-11-24 it can shop Walmart through the Walmart Agent Gateway, and JD Sports says Muse launched in the UK that day for people aged 18 or over. Meta's UK announcement says Muse is free for most uses, with subscription plans, on iOS, Android, muse.ai and WhatsApp. Meta says Muse is available to anyone aged 18 and over in the EU from 2026-12-07
field_sources:
  operator:
  - pb-01
  - pb-03
  agent_can:
  - pb-01
  - mm-01
  - wm-01
  - gp-01
  - jd-01
  - mm-04
  - mm-05
  user_controls:
  - pb-01
  - mm-01
  - mm-02
  - wm-01
  - wm-02
  - gp-01
  - jd-01
  - mm-04
  availability:
  - pb-01
  - wm-01
  - jd-01
  - mm-04
  - mm-06
---

# Meta Muse

Context: [reading account data only, no money moving](../glossary.md#reading-account-data-only-no-money-moving), and [shopping and merchant payments](../glossary.md#shopping-and-merchant-payments)

Muse is Meta's personal AI agent. It launched on 2026-09-08 with Plaid-powered account connections in its finance features.[^pb-01]

## What it does with money

- People can connect financial accounts through Plaid to share balances, transactions, investment holdings, mortgage information and more.[^pb-01] Plaid is a [data aggregator](../glossary.md#data-aggregator).
- Plaid says Muse gives personalized guidance and helps people take steps toward their financial goals.[^pb-01]
- A CNBC report says people who gave Muse access to bank and card statements used it as a budgeting coach and to cancel unneeded subscriptions.[^pb-03]

## How does Muse pay for things?

The points above are about reading account data. This section is about paying a merchant at checkout, which is a separate job.

- **With your approval.** Meta says Muse can help you make purchases online and always asks for your approval before completing one.[^mm-01]
- **Link by Stripe.** Meta recommends paying with Link by Stripe, which issues a one-time card number for each purchase so your real card number stays private.[^mm-01] Stripe says Meta integrated Link's wallet for agents with Muse for US consumers, and that you approve the transaction total in the chat.[^sp-01] See [Link wallet for agents](../payments/link-wallet-for-agents.md). Stripe's chief economist, writing on a personal account on 2026-11-20, says Link's agent wallet powers payments for personal agents including Muse, Instinct, and Grok, and that daily spend on Link Agent Wallet was nearly 80-fold higher in mid-November than at the start of September, measured as a [seven-day rolling average](../glossary.md#seven-day-rolling-average). The figures are for Link agent spend as a whole, not for Muse alone.[^sp-04] See [How much are agents spending?](../payments/link-wallet-for-agents.md#how-much-are-agents-spending).
- **A saved card.** Muse can also log in with credentials saved in its Secure Credential Store and pay with a saved credit card. Meta says you are responsible for all transactions Muse makes on your behalf.[^mm-01]
- **In the UK.** Meta's UK announcement of 2026-11-24 says Muse can check out with "Onelink built by Stripe", a wallet for agents that Meta says generates a unique digital version of your card that only agents using Onelink can access. It also says Muse can check out with Shop Pay from Shopify at supported stores, using the payment and shipping details you already saved with Shop Pay. Meta says PayPal is "coming soon".[^mm-04]
- **In Germany.** Meta's German announcement of 2026-12-07 says that at checkout Muse can pay through Link: once the purchase amount is confirmed, Link's wallet for agents lets Muse pay without revealing the actual card number. It also says shoppers can now pay with PayPal across Germany, currently from a PayPal balance or a linked bank account, and that eligible purchases through Muse get PayPal Buyer Protection if its conditions are met.[^mm-05] Meta's EU-wide post of the same day names no payment provider.[^mm-06]
- **Bank accounts.** Meta's payments help page names only Link by Stripe and a saved credit card. It does not say Muse can pay from a bank account.[^mm-01] In Germany, PayPal can draw on a linked bank account for a purchase.[^mm-05] That is paying a merchant, not paying a bill or sending money.

## Where can Muse shop?

- **Walmart.** From 2026-11-24, customers can shop Walmart through Muse via the [Walmart Agent Gateway](../glossary.md#agent-gateway-walmart). Muse passes the shopping list, and you set up an [Agent Profile](../glossary.md#agent-profile) the first time you add an item to your cart, inside your Walmart account, including a spending limit. You can set spending limits, approve purchases and check which purchases were made by the agent. Checkout uses a card saved in the Walmart account, and Walmart's return policy still applies.[^wm-01]
- Walmart's 2026-10-21 announcement of the Agent Gateway said customers must approve agent purchases by default, that Walmart may require additional approvals even for purchases within the spending limit, that you can delete an Agent Profile at any time, and that agents do not receive payment-card information and cannot add or change a customer's payment methods. Those are the published control rules from October. The 2026-11-24 article is the source for Muse being live.[^wm-02][^wm-01]
- **Gopuff.** Gopuff said on 2026-11-24 that Muse can find items at the nearest Gopuff, build an order, and check out once you approve. Before anything is purchased, Muse shows what is in stock and when it will arrive, then asks for approval.[^gp-01]
- **Sweetgreen.** QSR Magazine reported on 2026-12-15 that Sweetgreen customers can now order through Muse, for pickup and first-party delivery orders at all Sweetgreen restaurants. Each order arrives as a link to Sweetgreen's online ordering, where the customer reviews the bag, applies loyalty rewards and checks out with saved payment methods.[^qs-01] Sweetgreen's own page lists Muse alongside ChatGPT and Claude, and says the customer finishes at Sweetgreen.[^sw-01] See [Which merchants block AI shopping agents?](../payments/merchants-and-outside-agents.md#can-merchants-let-agents-check-out)
- **JD Sports.** JD Sports Fashion plc said on 2026-11-24 that it is a UK launch connector partner for Muse. Through the connector, customers can discover, compare and purchase JD products in Muse. JD says users are in full control, with Muse checking before it spends, sends or shares. It says Muse is available to anyone aged 18 and over in the UK from that day on iOS, Android and muse.ai, and is coming to Meta's AI glasses in the months ahead.[^jd-01]
- **UK launch.** Meta says Muse is available to anyone aged 18 and over in the UK from 2026-11-24 on iOS, Android, muse.ai and WhatsApp, and is coming to Meta's AI glasses in the months ahead. It is free to use for most of what people need, with subscription plans for those who want to do more. Meta names UK partners including Marks & Spencer, Debenhams Group, ASOS, Currys, easyJet and Jet2, and says Muse asks for your go-ahead before important actions such as making a purchase.[^mm-04]

## Is Muse available in the EU?

Yes, since 2026-12-07. Meta says Muse is available to anyone aged 18 and over in the EU from that day on iOS, Android and muse.ai, free for most uses, with subscription plans. It asks before actions such as sending an email or making a purchase, cannot see passwords or card details, and shows everything it has done.[^mm-06] In Germany, Meta names local partners including trivago, idealo, SIXT, GetYourGuide, MediaMarktSaturn, Flix, Kleinanzeigen, ahead and Le Petit Chef, and says Muse is also on WhatsApp there.[^mm-05]

## What about Japan?

Meta's Japanese newsroom says Muse became available in Japan on 2026-10-23, the first market outside North America, and that from then to 2026-12-22 the app held first place in Japan's App Store free-app ranking on all but one day.[^mm-07]
On 2026-12-23 Meta announced seven new Japanese service connections: freee products led by freee Accounting, HIS, NEWT, STORES, TimeTree, Asoview! and Ikyu.com, in addition to earlier connections with Mercari, Money Forward ME and Ticket Pia.[^mm-07]
Meta says the new connections will proceed in stages, so which of the seven are live today is unknown.[^mm-07]
What each new connection lets Muse do, including any checkout or permission steps, is not stated in the announcement, so it is unknown.

## What you control

- You choose whether to connect an account, and you can manage Plaid-powered connections in Plaid Portal.[^pb-01] [How a Plaid connection works](plaid.md#how-does-a-plaid-connection-work) and [what you can do in Plaid Portal](plaid.md#what-can-you-control-in-plaid-portal) explain the steps.
- Muse checks with you before sensitive actions such as sending an email or making a purchase, and shows an audit trail of what it has done and plans to do.[^mm-03]
- By default Muse will not take many important actions without your approval, and you can disconnect a Connector at any time in Settings. Information Muse already used may remain in its memories and your conversation history.[^mm-02]
- On Walmart, you set a spending limit in your Agent Profile, approve purchases, and can delete the profile at any time.[^wm-01][^wm-02]

## A prepaid card for AI agents in Japan

On 2026-12-08 Smartbank launched the [OneBank AI Card](onebank-ai-card.md), a virtual Visa prepaid card for AI agents in Japan. Smartbank says that for Muse, the card is registered by choosing Link or Shop Pay under Settings, then Wallet. As of that day, Smartbank says its own internal tests confirmed the card works with Muse, Grok Bot and Instinct.[^ob-01]

## How banks reacted (news reports)

- CNBC says bank stocks fell in September when Muse topped the app download charts, on fears that people would use agents to move money to higher-yield accounts.[^bl-01]
- POLITICO says JPMorgan's CEO urged customers not to give their passwords to Meta.[^pb-04]

More on this: [Banks and outside agents](banks-and-outside-agents.md).

## Unknown

Whether Muse can pay bills or send money from a bank account (Meta's payments page names only Link by Stripe and a saved credit card), and whether it has an official MCP server or other developer access. No cited source confirms it, so the wiki says unknown. Meta's Connectors help page does not name a financial or Plaid connector, so how Muse's Plaid connection appears in Settings is also unknown. Which other agents can use the Walmart Agent Gateway, and the default spending-limit figures, are also unknown. Whether "Onelink built by Stripe", the name Meta uses in its UK announcement, is the same wallet as Link by Stripe in the US is not stated, so it is unknown. Muse's UK spending limits and the date PayPal arrives in the UK are also unknown. Whether PayPal works with Muse in EU countries other than Germany, and Muse's spending limits in the EU, are unknown.

Cloudflare Radar's Black Friday / Cyber Monday 2026 Spotlight, when read at about 1:17 PM ET (America/New_York) on 27 November 2026, showed requests from Muse to cart, payment and purchase pages at +919% in the last 7 days versus the 1–7 October baseline. The figures are updated hourly.[^ra-01]

All pages: [Personal money agents](README.md).

## Sources

[^pb-01]: [Plaid powers Meta's new AI agent, Muse - Plaid](../sources/pb-01.md). Plaid, official, retrieved 2026-11-12.
[^pb-03]: [Meta's Muse is attacking one of economy's most profitable weak spots](../sources/pb-03.md). CNBC, third-party, retrieved 2026-11-12.
[^mm-01]: [How Muse works with payments (Meta Help Center)](../sources/mm-01.md). Meta, official, retrieved 2026-11-18.
[^sp-01]: [Stripe helps Meta Muse shop with Link](../sources/sp-01.md). Stripe, official, retrieved 2026-11-18.
[^sp-04]: [Ernie Tedeschi on X: "The agentic story on the eve of the 2026 holiday season"](../sources/sp-04.md). Ernie Tedeschi (@ernietedeschi on X), Stripe's chief economist, personal account, third-party, retrieved 2026-11-22.
[^mm-04]: [Introducing Muse in the UK: A Personal AI Agent You Control](../sources/mm-04.md). Meta (Newsroom), official, retrieved 2026-12-02.
[^mm-05]: [Muse startet in Deutschland: der persönliche KI-Agent, den du steuerst](../sources/mm-05.md). Meta (German newsroom), official, retrieved 2026-12-09.
[^mm-06]: [Meet Muse, Your Personal AI Agent, Now in the EU](../sources/mm-06.md). Meta (Newsroom), official, retrieved 2026-12-09.
[^wm-01]: [Walmart’s Black Friday Deals Continue. Meta’s Muse Can Now Shop Them, Too.](../sources/wm-01.md). Walmart, official, retrieved 2026-11-25.
[^wm-02]: [Making It Possible for Agents to Shop on Behalf of Customers](../sources/wm-02.md). Walmart, official, retrieved 2026-11-25.
[^gp-01]: [Now Muse Can Do the Grocery Run, With Gopuff Delivering in Minutes](../sources/gp-01.md). Gopuff, official, retrieved 2026-11-25.
[^qs-01]: [Sweetgreen customers can now order through Muse](../sources/qs-01.md). QSR Magazine, third-party, retrieved 2026-12-17.
[^sw-01]: [Order sweetgreen in ChatGPT, Claude, and Muse](../sources/sw-01.md). Sweetgreen, official, retrieved 2026-12-17.
[^jd-01]: [JD partners with Meta as it launches Muse in UK](../sources/jd-01.md). JD Sports Fashion plc, official, retrieved 2026-11-25.
[^mm-07]: [日本初、Museのポップアップイベント「Meet your Muse」が本日開始、国内で新たに7社との連携も発表](../sources/mm-07.md). Meta (Newsroom), official, retrieved 2026-12-28.
[^mm-03]: [Introducing Muse (Meta newsroom)](../sources/mm-03.md). Meta, official, retrieved 2026-11-18.
[^mm-02]: [How Muse works with Connectors (Meta Help Center)](../sources/mm-02.md). Meta, official, retrieved 2026-11-18.
[^ob-01]: [ワンバンク、日本初のAIエージェント専用 プリペイドカード「AIカード」を提供開始 (OneBank launches "AI Card", a prepaid card for AI agents)](../sources/ob-01.md). Smartbank, official, retrieved 2026-12-15.
[^bl-01]: [JPMorgan blocks outside AI agents like Muse, Instinct from account access](../sources/bl-01.md). CNBC, third-party, retrieved 2026-11-12.
[^pb-04]: [AI agents scramble banks' fight with fintechs](../sources/pb-04.md). POLITICO, third-party, retrieved 2026-11-12.
[^ra-01]: [Personal agents are shopping this holiday season](../sources/ra-01.md). Cloudflare, official, retrieved 2026-11-27.

---

<!-- footer: generated by afr footer; do not edit -->
[Suggest a correction](https://github.com/edyavno/eds-agentic-finance-rails/issues/new?title=Correction%3A%20personal-money%2Fmeta-muse.md&body=Page%3A%20personal-money%2Fmeta-muse.md%0A%0AWhat%20is%20wrong%3A%0A%0AWhat%20is%20right%3A%0A%0ASource%20link%20%28official%20page%20preferred%29%3A%0A) (opens a GitHub issue)
