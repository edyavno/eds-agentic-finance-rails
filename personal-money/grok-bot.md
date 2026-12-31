---
type: personal-money
id: grok-bot
title: Grok Bot
summary: Grok Bot can read balances, spending and investments from accounts you link through Plaid, read-only. It can also shop from product cards and pay with a Link one-time card or X Money, with a prompt to approve each purchase.
page_status: current
last_verified: '2026-12-15'
kind: personal-agent
operator: xAI
agent_can: Through its Finance integration, answer questions about balances, spending, subscriptions and investments from bank, card and investment accounts linked through Plaid, read-only. Separately, shop from product cards and pay at checkout with Stripe Link or X Money, with an approval step for each purchase. From version 1.3.0, a single-product card on iPhone and Android shows Buy now when the chat can buy it
user_controls: You choose whether to link accounts and can unlink them anytime. A financial connection is read-only. A Link purchase shows the amount to Allow or Deny, and every X Money action that moves money needs its own approval. After a bank or brokerage connector returns data, the Bot asks before sharing it anywhere else. A purchase that needs approval shows an approval card. If a bank refuses a saved card, Vault marks it Needs an update and the Bot asks for the refused detail first
mcp_server: 'yes'
endpoint: https://connectors-gateway.grok.com/gateway/v1/finance/mcp
availability: The Finance integration was announced on 2026-09-26 and needs Grok Bot 0.49 or newer. Plans and regions for it are unknown
field_sources:
  operator:
  - gb-02
  agent_can:
  - gb-01
  - gb-02
  - gb-05
  - gb-06
  user_controls:
  - gb-01
  - gb-02
  - gb-05
  - gb-06
  mcp_server:
  - gb-02
  endpoint:
  - gb-02
  availability:
  - gb-01
  - gb-02
---

# Grok Bot

Context: [reading account data only, no money moving](../glossary.md#reading-account-data-only-no-money-moving), [shopping and merchant payments](../glossary.md#shopping-and-merchant-payments), and [investing and brokerage](../glossary.md#investing-and-brokerage)

Grok Bot can read your balances, spending and investments from accounts you link through Plaid, and it can shop from product cards and pay at checkout with Stripe Link or X Money. Reading accounts is read-only, and each purchase waits for your approval.[^gb-01][^gb-02][^gb-05][^gb-06]

## How does Grok Bot connect to your accounts?

- **The announcement.** On 2026-09-26 Grok Bot's official X account said the Bot now connects to your finances: you link bank, card and investment accounts with the new Finance integration, then ask Bot to help with spending and investments.[^gb-01]
- **Plaid does the linking.** The follow-up post says accounts connect through Plaid, access is read-only, Grok Bot never sees your logins, and you can unlink anytime.[^gb-01] Plaid is a [data aggregator](../glossary.md#data-aggregator). [How a Plaid connection works](plaid.md#how-does-a-plaid-connection-work) explains the steps.
- **What is shared.** The plugin's README lists contact details, account and balance information, transactions, credit and loans, and investments. It says Grok syncs and stores linked account data, which the connector needs in order to work, and that Grok Bot's privacy mode still controls whether conversations are stored or used for training.[^gb-02]
- **An MCP server.** The Finance plugin connects the Bot to a remote [MCP](../glossary.md#mcp) server hosted by xAI at the address in the header. The README says it needs no sign-in prompt in the client, because the Grok account linked to the caller is used.[^gb-02]
- **A caution in the README.** The README repeats a general warning that third-party connectors are not built or maintained by xAI and that people should review permissions before connecting.[^gb-02]

## What can it do with money?

- **Read.** Ask about balances, recent spending, subscriptions and investments across linked accounts.[^gb-02]
- **Not move money.** The README says a financial connection is read-only, so it cannot be used to move money into or out of bank accounts.[^gb-02]
- **Pay.** Grok Bot's changelog says that from v0.30.0 (2026-08-28) a Bot that wants to buy something shows a card with the amount to Allow or Deny, and Link then completes the payment. From v0.70.2 (2026-10-11), Bots can pay with X Money or Stripe Link.[^gb-05] See [Link wallet for agents](../payments/link-wallet-for-agents.md) and [X Money](x-money.md).
- **How much agents spend through Link.** Stripe's chief economist, writing on a personal account on 2026-11-20, says Link's agent wallet powers payments for personal agents including Muse, Instinct, and Grok, and that daily spend on Link Agent Wallet was nearly 80-fold higher in mid-November than at the start of September, measured as a [seven-day rolling average](../glossary.md#seven-day-rolling-average). The figures are for Link agent spend as a whole, not for Grok Bot alone.[^sp-04] See [How much are agents spending?](../payments/link-wallet-for-agents.md#how-much-are-agents-spending).
- **Wallets in settings.** Grok Bot's Vault page lists payment accounts, which are wallets you can connect such as Link, X Money or Shop Pay, and a default payment method that the Bot pays with first.[^gb-03]

## How does shopping checkout work?

- **Product cards and Buy now.** From v0.78.1 (2026-10-27), shopping results appear as cards with a photo, rating, price and store. On a product page, in-stock options come first, options no store has are disabled, and Buy now starts an order you approve.[^gb-06]
- **Deals and promo codes.** In the 1.1.0 notes, listed under the 2026-11-18 heading, product results can show the percent off the list price, and a promo code the Bot finds is entered at checkout. Deal Watcher checks other stores for a lower price before you pay and names every store it checked.[^gb-06]
- **Buy now on your phone.** From v1.3.0 (2026-11-24), a single-product card on iPhone and Android shows Buy now whenever the chat can buy it. On an order with several products, clicking an item opens that product page with the options you ordered already selected.[^gb-06]
- **A refused card is flagged.** If a bank refuses a saved card, Vault marks it Needs an update, and the Bot asks for the detail the bank refused before it reports the failure.[^gb-06]
- **You approve the purchase.** A purchase that needs your approval shows an approval card that settles to Approved, Declined, or Expired to match the answer you gave.[^gb-06]

## How do stores work with Grok Bot?

Grok Bot asks stores to allow its requests, which it says are signed with [Web Bot Auth](../glossary.md#web-bot-auth), and to add their product catalogs through its merchant portal. It claims that a catalog helps it show a store's products more frequently to shoppers.[^gb-07][^gb-08] Its merchant page does not say how payments work at these stores. More details are on [Which merchants block AI shopping agents?](../payments/merchants-and-outside-agents.md#how-can-merchants-let-grok-bot-browse-and-check-out).

## What do you control?

- You choose whether to link accounts, and the README says you can unlink or remove them from the Finance page on cursor.com.[^gb-02]
- After a bank or brokerage connector returns data, the Bot asks before sharing it anywhere else.[^gb-05]
- Grok Bot's approval system checks each action and shows an approval card with the operation and its inputs when one needs your OK. xAI recommends setting explicit boundaries for purchases and financial transfers.[^gb-04]

## Can Grok Bot connect to Coinbase?

This is a different connection from the read-only Finance integration above.

Yes. Coinbase lists Grok Bot as a supported app for its remote [MCP](../glossary.md#mcp), which lets an AI app work with your Coinbase account.[^cb-09] This is separate from the read-only Finance integration above: Coinbase says its connection covers trading, portfolio management and x402 payments.[^cb-09] See [Coinbase](../providers/coinbase.md#how-do-i-connect-coinbase-from-my-ai-app) for the steps in the other apps Coinbase lists.

- **How to add it.** Click Marketplace, search for Coinbase, click Add, and sign in with your Coinbase account if prompted.[^cb-09]
- **A Grok connection carries over.** If you already connected Coinbase in Grok, it should also appear in your Grok Bot account.[^cb-09]
- **How much it is used there.** In Coinbase's own chart, Grok Bot was the largest AI app by [notional trading volume](../glossary.md#notional-volume) on Coinbase for Agents, at 40.4%.[^cb-13] Coinbase's post says "for now". Dollar totals are unknown. Period: 11/09 - 11/15 (the video does not show a year; 2026 is inferred from the post date).[^cb-13] See [the table](../providers/coinbase.md#which-ai-apps-trade-the-most-on-coinbase).
- **Connectors are account-wide.** A connector added by one Bot is available to all of your Bots. Coinbase says to limit access by selecting a dedicated portfolio on its approval screen.[^cb-09]

## A prepaid card for AI agents in Japan

On 2026-12-08 Smartbank launched the [OneBank AI Card](onebank-ai-card.md), a virtual Visa prepaid card for AI agents in Japan. As of that day, Smartbank says its own internal tests confirmed the card works with Muse, Grok Bot and Instinct.[^ob-01] The customer loads up to ¥100,000 and can set caps per purchase, per day and per month.[^ob-01][^ob-02]

## Unknown

- Which plans and countries can use the Finance integration. The posts and README do not say.
- Which banks and card issuers can be linked. xAI's pages do not list them.
- Whether Plaid's access token is held by xAI or by another party inside the connector. The sources do not say.
- Whether Grok Bot's own pages describe the Finance integration in the docs. The three Grok Bot docs pages read for this record do not have a Finance section.
- Who processes a payment made with a card saved in Vault, whether the Bot uses network tokens or virtual cards, and who is liable if a purchase goes wrong. The changelog does not say.
- Whether the Bot compares shipping or stock across stores when it shops. The changelog does not say that. Under the 2026-11-06 heading, the 0.79.2 notes say it rechecks the shipping and total you already approved before placing an order.

All pages: [Personal money agents](README.md).

## Sources

[^gb-01]: [Grok Bot on X: "Grok Bot now connects to your finances" (with follow-up post)](../sources/gb-01.md). Grok Bot (@bot on X), official, retrieved 2026-11-18.
[^gb-02]: [Finance plugin README (cursor/plugins, third_party/finance)](../sources/gb-02.md). cursor/plugins (GitHub), official, retrieved 2026-11-18.
[^gb-05]: [Grok Bot changelog](../sources/gb-05.md). xAI, official, retrieved 2026-11-18.
[^gb-06]: [Grok Bot changelog](../sources/gb-06.md). xAI, official, retrieved 2026-11-30.
[^sp-04]: [Ernie Tedeschi on X: "The agentic story on the eve of the 2026 holiday season"](../sources/sp-04.md). Ernie Tedeschi (@ernietedeschi on X), Stripe's chief economist, personal account, third-party, retrieved 2026-11-22.
[^gb-03]: [Vault and secure sign-in (Grok Bot docs)](../sources/gb-03.md). xAI Docs, official, retrieved 2026-11-18.
[^gb-07]: [Let Grok Bot bring you customers (Grok Bot merchants)](../sources/gb-07.md). SpaceX Super Intelligence LLC, official, retrieved 2026-12-30.
[^gb-08]: [Grok Bot on X: "Want your store, products, or dev tool to work with Bot?"](../sources/gb-08.md). Grok Bot (@bot on X), official, retrieved 2026-12-30.
[^gb-04]: [Approvals, security, and privacy (Grok Bot docs)](../sources/gb-04.md). xAI Docs, official, retrieved 2026-11-18.
[^cb-09]: [Coinbase MCP - Coinbase Developer Documentation](../sources/cb-09.md). Coinbase Developer Platform, official, retrieved 2026-11-19.
[^cb-13]: [Coinbase on X: "Which AI agent is the most popular on Coinbase?" (with video chart)](../sources/cb-13.md). Coinbase (@coinbase on X), official, retrieved 2026-11-21.
[^ob-01]: [ワンバンク、日本初のAIエージェント専用 プリペイドカード「AIカード」を提供開始 (OneBank launches "AI Card", a prepaid card for AI agents)](../sources/ob-01.md). Smartbank, official, retrieved 2026-12-15.
[^ob-02]: [AIに買い物を頼むときに使える「AIカード」が登場しました (OneBank notice: the AI Card)](../sources/ob-02.md). OneBank (Smartbank), official, retrieved 2026-12-15.

---

<!-- footer: generated by afr footer; do not edit -->
[Suggest a correction](https://github.com/edyavno/eds-agentic-finance-rails/issues/new?title=Correction%3A%20personal-money%2Fgrok-bot.md&body=Page%3A%20personal-money%2Fgrok-bot.md%0A%0AWhat%20is%20wrong%3A%0A%0AWhat%20is%20right%3A%0A%0ASource%20link%20%28official%20page%20preferred%29%3A%0A) (opens a GitHub issue)
