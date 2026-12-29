---
type: analysis
title: "Can ChatGPT, Grok or Claude buy things for me?"
summary: Sometimes, and always with an approval step. ChatGPT's dots, Grok Bot and Claude Duet can pay a merchant, while Finances in ChatGPT and Claude Personal Finance only read your accounts.
page_status: current
last_verified: '2026-12-11'
---

# Can ChatGPT, Grok or Claude buy things for me?

Context: [shopping and merchant payments](../glossary.md#shopping-and-merchant-payments)

Sometimes, and always with an approval step. OpenAI's dots can pay a merchant through ChatGPT Wallet for eligible US ChatGPT Plus and Pro users,[^oa-01][^oa-02][^oa-10] Grok Bot can shop from product cards and pay with Stripe Link or X Money after you approve,[^gb-05][^gb-06] and Claude Duet can pay with a one-time card after you approve in your Link app.[^cl-03] Finances in ChatGPT and Claude Personal Finance only read your accounts and cannot pay.[^oa-05][^cl-01]

This page is about paying a merchant. It is not about trading, which is covered on [which brokers let AI agents trade](../comparisons/launch-brokers.md).

## Which AI agents can pay a merchant?

Each row stands on its own. "Unknown" means no cited source confirms the value.

| Agent | Can it pay a merchant? | How it pays | What you approve | Who can use it | Sources |
|---|---|---|---|---|---|
| [ChatGPT dots with ChatGPT Wallet](../payments/chatgpt-wallet.md) | Yes, at a merchant's normal checkout | A [network token](../glossary.md#network-token) from the card network, so the agent and merchant do not see your real card number | You review the items, total and card, then approve each purchase with a biometric check such as Face ID. The terms also allow granting ChatGPT authority to approve purchases in advance | In dots, for ChatGPT Plus and Pro users in the US since 2026-12-02 (first rolled out from 2026-11-13 to US Pro users aged 18 or older), with eligible US-issued American Express, Chase, Mastercard and Visa cards. Not available in Chat, Work or standalone Codex threads | [^oa-01][^oa-02][^oa-03][^oa-04][^oa-10] |
| [Grok Bot](../personal-money/grok-bot.md) | Yes | Stripe Link or X Money; the Bot pays with your default payment method first | A card shows the amount to Allow or Deny, and a purchase that needs approval shows an approval card | Plans and countries: unknown | [^gb-05][^gb-06][^gb-03] |
| [Claude Duet](../personal-money/claude-duet.md) | Yes | A one-time card from a wallet like Link from Stripe, limited to that merchant and amount | You see the item and the total and approve in your Link app. Paying cannot be covered by a "don't ask me again" rule | Research preview in Pro, Max and Ultra plans, starting in the US, through a waitlist | [^cl-03][^cl-04] |
| [Meta Muse](../personal-money/meta-muse.md) | Yes | Link by Stripe, which issues a one-time card number for each purchase, or a saved credit card. In the UK, "Onelink built by Stripe" or Shop Pay | Meta says Muse always asks for your approval before completing a purchase | Link for US consumers; the UK checkout options were announced on 2026-11-24 | [^mm-01][^sp-01][^mm-04] |
| [Tasks in Gemini](../personal-money/gemini-tasks.md) | Yes, with a Google Pay integration | Google Pay, using [AP2](../glossary.md#ap2) | You can set a hard spending cap, and Gemini is designed to ask for confirmation or pre-approval before clicking "Buy" | Rolling out free in the US, Japan, Korea, Canada, Australia and India; countries for Google Pay checkout beyond the US are unknown | [^gg-04] |
| [Finances in ChatGPT](../personal-money/chatgpt-finances.md) | No. It cannot move money, pay bills or make trades | Not applicable | Not applicable | Available in the US on web, iOS and Android | [^oa-05][^oa-06] |
| [Claude Personal Finance](../personal-money/claude-personal-finance.md) | No. It reads balances and transactions and is read-only | Not applicable | Not applicable | In beta on Pro, Max and Ultra plans in the US only | [^cl-01] |

## Can ChatGPT buy things for me?

Yes, through OpenAI's dots and ChatGPT Wallet, for eligible US ChatGPT Plus and Pro users.[^oa-01][^oa-02][^oa-10] A dot is an always-on OpenAI agent with its own cloud computer, and it can also buy with a card you saved on a merchant's website, after you approve.[^oa-07] Wallet is not available in Chat, Work or standalone Codex threads.[^oa-02] Shopify says its agentic checkout is now available for ChatGPT, and whether those purchases use Wallet is unknown.[^sh-01] Finances in ChatGPT is separate: it reads your accounts and cannot move money, pay bills or trade.[^oa-05]

## Can Grok buy things for me?

Yes. Grok Bot shows a card with the amount to Allow or Deny, and Link then completes the payment. From version 0.70.2 (2026-10-11) it can also pay with X Money or Stripe Link.[^gb-05] Shopping results appear as product cards, and Buy now starts an order you approve.[^gb-06] Who processes a payment made with a card saved in Vault, and who is liable if a purchase goes wrong, are unknown.

## Can Claude buy things for me?

Claude Duet can. It first opened as a research preview with a waitlist, and since 2026-12-10 it is out of research preview for Pro, Max, Ultra and Team subscribers, except in the EEA, the UK and Switzerland.[^cl-07] Anthropic says it is built to check with you before a purchase but won't always ask first, for example when it runs a task you've scheduled.[^cl-07] It pays with a one-time card limited to that merchant and amount, and trading securities and moving money between your accounts stay off-limits even with your approval.[^cl-03][^cl-04] Claude Personal Finance, a separate product, reads your bank accounts through Plaid and cannot pay, and it is not available in Duet.[^cl-01]

## Can an agent buy from any website?

No. The merchant still decides whether to accept the agent. eBay bans buy-for-me agents without its prior express permission, United bans the use of AI agents to make, change or service a ticket or to buy any product, Booking.com bars automated assistants without its prior express written permission, and Target allows only agents on its Approved Agents list.[^eb-01][^ua-01][^bk-01][^tg-01] See [Which merchants block AI shopping agents?](../payments/merchants-and-outside-agents.md)

## What is still unknown?

- Plans and countries for Grok Bot's shopping.
- Who processes a Grok Bot payment made with a card saved in Vault, and who is liable if a purchase goes wrong.
- Whether ChatGPT Wallet runs on Visa Intelligent Commerce or Mastercard Agent Pay. OpenAI says it built Wallet with American Express, Mastercard and Visa but does not say.[^oa-01]
- Whether purchases through Shopify's agentic checkout for ChatGPT use ChatGPT Wallet.[^sh-01]
- Which countries Google Pay checkout in Tasks in Gemini covers beyond the US.[^gg-04]

## Frequently asked questions

### Which AI agents can pay for things?

OpenAI's dots, Grok Bot, Claude Duet, Meta Muse and Tasks in Gemini can pay a merchant, each after you approve.[^oa-01][^gb-05][^cl-03][^mm-01][^gg-04] Finances in ChatGPT and Claude Personal Finance cannot.[^oa-05][^cl-01]

### Does the agent see my real card number?

Not in the cited cases. ChatGPT Wallet gives the merchant a network token instead of your card number.[^oa-01] Claude Duet uses a one-time card, and Anthropic says your real card number is not shared with Duet or the merchant.[^cl-03] Link by Stripe issues Muse a one-time card number for each purchase.[^mm-01]

### Who is responsible for a purchase an agent makes?

Meta says you are responsible for all transactions Muse makes on your behalf.[^mm-01] OpenAI says you keep your card's rewards and dispute protections with ChatGPT Wallet.[^oa-01] For other agents, liability is unknown on the cited pages.

### Can I let an agent buy without approving each purchase?

Sometimes. OpenAI's terms allow granting ChatGPT authority to approve purchases in advance.[^oa-03] Grok Bot's Vault lists a default payment method that the Bot pays with first.[^gb-03] Claude Duet never allows "don't ask me again" for paying or sending money.[^cl-03]

## Sources

[^oa-01]: [Introducing ChatGPT Wallet](../sources/oa-01.md). OpenAI, official, retrieved 2026-11-15.
[^oa-02]: [Making purchases with ChatGPT Wallet](../sources/oa-02.md). OpenAI Help Center, official, retrieved 2026-11-19.
[^oa-10]: [Bringing dots to more people in ChatGPT](../sources/oa-10.md). OpenAI, official, retrieved 2026-12-04.
[^gb-05]: [Grok Bot changelog](../sources/gb-05.md). xAI, official, retrieved 2026-11-18.
[^gb-06]: [Grok Bot changelog](../sources/gb-06.md). xAI, official, retrieved 2026-11-30.
[^cl-03]: [Claude Duet safety, privacy and security](../sources/cl-03.md). Anthropic, official, retrieved 2026-11-18.
[^oa-05]: [Finances in ChatGPT (OpenAI Help Center)](../sources/oa-05.md). OpenAI, official, retrieved 2026-11-18.
[^cl-01]: [Use Personal Finance in Claude (Claude Help Center)](../sources/cl-01.md). Anthropic, official, retrieved 2026-11-18.
[^oa-03]: [ChatGPT Wallet terms](../sources/oa-03.md). OpenAI, official, retrieved 2026-11-15.
[^oa-04]: [Accept payments - OpenAI Commerce](../sources/oa-04.md). OpenAI Developers, official, retrieved 2026-11-15.
[^gb-03]: [Vault and secure sign-in (Grok Bot docs)](../sources/gb-03.md). xAI Docs, official, retrieved 2026-11-18.
[^cl-04]: [Introducing Claude Duet](../sources/cl-04.md). Anthropic, official, retrieved 2026-11-18.
[^mm-01]: [How Muse works with payments (Meta Help Center)](../sources/mm-01.md). Meta, official, retrieved 2026-11-18.
[^sp-01]: [Stripe helps Meta Muse shop with Link](../sources/sp-01.md). Stripe, official, retrieved 2026-11-18.
[^mm-04]: [Introducing Muse in the UK: A Personal AI Agent You Control](../sources/mm-04.md). Meta (Newsroom), official, retrieved 2026-12-02.
[^gg-04]: [Put Gemini to work for you](../sources/gg-04.md). Google, official, retrieved 2026-11-27.
[^oa-06]: [A new personal finance experience in ChatGPT (OpenAI)](../sources/oa-06.md). OpenAI, official, retrieved 2026-11-18.
[^oa-07]: [Dots privacy, security, and safety FAQs (OpenAI Help Center)](../sources/oa-07.md). OpenAI, official, retrieved 2026-11-18.
[^sh-01]: [Manage agentic checkout for ChatGPT](../sources/sh-01.md). Shopify, official, retrieved 2026-11-30.
[^cl-07]: [Claude Duet is out of research preview](../sources/cl-07.md). Anthropic (Claude changelog), official, retrieved 2026-12-11.
[^eb-01]: [User Agreement - eBay](../sources/eb-01.md). eBay, official, retrieved 2026-11-15.
[^ua-01]: [Contract of Carriage Document - United Airlines](../sources/ua-01.md). United Airlines, official, retrieved 2026-11-15.
[^bk-01]: [Booking.com: Terms and Conditions (Customer terms of service)](../sources/bk-01.md). Booking.com, official, retrieved 2026-11-18.
[^tg-01]: [Terms & Conditions : Target](../sources/tg-01.md). Target, official, retrieved 2026-11-18.

---

<!-- footer: generated by afr footer; do not edit -->
[Suggest a correction](https://github.com/edyavno/eds-agentic-finance-rails/issues/new?title=Correction%3A%20analyses%2Fcan-chatgpt-grok-or-claude-buy-things-for-me.md&body=Page%3A%20analyses%2Fcan-chatgpt-grok-or-claude-buy-things-for-me.md%0A%0AWhat%20is%20wrong%3A%0A%0AWhat%20is%20right%3A%0A%0ASource%20link%20%28official%20page%20preferred%29%3A%0A) (opens a GitHub issue)
