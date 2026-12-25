---
type: personal-money
id: onebank-ai-card
title: OneBank AI Card
summary: OneBank, a Japanese wallet app, offers a virtual Visa prepaid card just for AI agents. You load up to ¥100,000, can cap spending per purchase, day and month, and get a push alert on every payment. Smartbank says its tests confirmed it works with Muse, Grok Bot and Instinct.
page_status: current
last_verified: '2026-12-25'
kind: agent-card
operator: Smartbank (OneBank)
agent_can: Pay with a virtual Visa prepaid card that the customer registers with an AI agent, from a separate prepaid balance loaded in advance, up to ¥100,000
user_controls: The customer loads only the money the AI may spend and can set caps per purchase, per day and per month; a payment over a cap is not approved. The app sends a push notification after each payment. The card can be reissued from the app, which stops the old card; reissue is free 3 times a month, then ¥300 per card
mcp_server: unknown
endpoint: unknown
availability: Launched in Japan on 2026-12-08. Whether it is available outside Japan is unknown
field_sources:
  operator:
  - ob-01
  agent_can:
  - ob-01
  - ob-02
  user_controls:
  - ob-01
  - ob-02
  availability:
  - ob-01
---

# OneBank AI Card

Context: [shopping and merchant payments](../glossary.md#shopping-and-merchant-payments)

Smartbank, the company behind the OneBank wallet app in Japan, launched the OneBank AI Card on 2026-12-08. It is a virtual Visa prepaid card made for AI agents and kept apart from a person's usual credit cards. The customer loads money in advance, and the AI can spend only what is there.[^ob-01][^ob-02] It is a card the customer gives to an agent, not an agent itself.

## How does it work?

- **A separate balance.** The customer loads money for the AI into a separate prepaid balance, up to ¥100,000. Smartbank says this "AI-only account" is not a bank deposit account.[^ob-01][^ob-02]
- **Spending caps.** The customer can set caps per purchase, per day and per month. OneBank says a payment over a cap is not approved and the app sends a notification.[^ob-01][^ob-02]
- **An alert on every payment.** A push notification reaches the OneBank app after each payment, so the customer can see where and how much was spent, and notice a payment they don't recognise.[^ob-01][^ob-02]
- **Reissue.** The customer can reissue the card from the app right away. OneBank says the old card then stops working, which stops the card given to the AI. Reissue is free up to 3 times a month and ¥300 per card after that; OneBank says this may change.[^ob-01][^ob-02]
- **Registering it.** After issuing the card, the customer registers its details with the AI agent. For Muse, Smartbank says to choose Link or Shop Pay under Settings, then Wallet, and register the card there.[^ob-01]

## Which agents work with it?

As of 2026-12-08, Smartbank says its own internal tests confirmed the card works with Muse, Grok Bot and Instinct. It says other agents may be able to use it once they accept card details.[^ob-01] See [Meta Muse](meta-muse.md), [Grok Bot](grok-bot.md) and [Instinct](instinct.md).

Smartbank also offers optional prompts that tell the agent how often to check with the customer before buying. It says their effect depends on the agent, so they do not guarantee that the agent will ask.[^ob-01]

## Limits and caveats

- At shops where the final amount is settled later, a payment can rarely go past the balance or a set cap. Smartbank says the shortfall must then be paid in.[^ob-01]
- Some transactions can rarely go through while the card is paused.[^ob-01]
- The card may not work with some payees or AI agents. It is virtual only, and ATM withdrawals and some top-up features are not available for it.[^ob-01][^ob-02]
- Smartbank is considering, with no dates, letting agents check the balance and statements over [MCP](../glossary.md#mcp), issuing several cards for different agents, and showing which agent made each payment.[^ob-01]

## First two weeks: what the card paid for

Smartbank published usage of the card over roughly its first two weeks after launch, from 2026-12-08 to 2026-12-21: the card was used for several hundred payments.[^ob-03]

By number of transactions, Smartbank's own classification of payees into 12 categories puts daily necessities and household goods at about 18%, food and dining at about 13%, and general e-commerce sites and hobby-related purchases at about 11% each. It also saw movie and event tickets and travel payments such as hotel stays and bullet-train fares, which it reads as a customer delegating ticket search through purchase and booking to an agent.[^ob-03]

The exact transaction count, the yen volume and the share of payments declined are unknown.

## Five challenges Smartbank names for agent payments

Smartbank says many AI Card payments ran through to completion, and names five live challenges for AI agent payments:[^ob-03]

- Merchant fraud controls can flag AI-driven payments as bot activity, or treat the overseas one-time card numbers issued by payment wallets as suspicious, so the payment is declined.[^ob-03]
- When authentication such as 3-D Secure is required, an AI agent alone cannot complete the payment.[^ob-03]
- When a spending limit causes a decline, there is no way to tell the AI why.[^ob-03]
- More than half of the payments went through payment wallets, and statements may show the payment service's name instead of the merchant's, so it is hard to tell what was bought where or which AI paid.[^ob-03]
- With merchants that charge at the time of shipment, the balance does not drop right after purchase and notifications arrive late.[^ob-03]

From 2026-12-22 Smartbank is recruiting partner companies — AI agent developers and online merchants — for small joint experiments on these problems. The content, timing and form of anything it may offer are undecided.[^ob-03]

## Unknown

- Whether the card is available outside Japan.
- The exact transaction count and yen volume behind the first-two-weeks usage figures, and the share of payments declined.[^ob-03]
- Fees other than reissue.
- Whether the customer can use it without identity checks for every way of loading money. Smartbank says it can be used without identity checks, but some ways of loading money, such as from a bank account, need them.

All pages: [Personal money agents](README.md).

## Sources

[^ob-01]: [ワンバンク、日本初のAIエージェント専用 プリペイドカード「AIカード」を提供開始 (OneBank launches "AI Card", a prepaid card for AI agents)](../sources/ob-01.md). Smartbank, official, retrieved 2026-12-15.
[^ob-02]: [AIに買い物を頼むときに使える「AIカード」が登場しました (OneBank notice: the AI Card)](../sources/ob-02.md). OneBank (Smartbank), official, retrieved 2026-12-15.
[^ob-03]: [スマートバンク、国内のAIエージェント決済を後押しする共同実験パートナーを募集 (SmartBank Seeks Partners for Joint Experiments to Advance AI Agent Payments in Japan)](../sources/ob-03.md). SmartBank (Smartbank), official, retrieved 2026-12-25.

---

<!-- footer: generated by afr footer; do not edit -->
[Suggest a correction](https://github.com/edyavno/eds-agentic-finance-rails/issues/new?title=Correction%3A%20personal-money%2Fonebank-ai-card.md&body=Page%3A%20personal-money%2Fonebank-ai-card.md%0A%0AWhat%20is%20wrong%3A%0A%0AWhat%20is%20right%3A%0A%0ASource%20link%20%28official%20page%20preferred%29%3A%0A) (opens a GitHub issue)
