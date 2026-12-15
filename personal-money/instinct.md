---
type: personal-money
id: instinct
title: Instinct
summary: Instinct is a personal assistant that works in iMessage and WhatsApp. Plaid says it powers read-only account connections for US users, and Stripe says Link helps power its payments.
page_status: current
last_verified: '2026-12-15'
kind: personal-agent
operator: Instinct
agent_can: Read balances and transactions from accounts connected through Plaid, read-only, alongside connections such as email and calendar, to spot patterns and flag what needs attention. Stripe says Link's agent wallet helps power its payments
user_controls: You authenticate your accounts through Plaid when Instinct prompts you, and Plaid says Instinct asks for approval before taking next steps such as drafting a dispute
mcp_server: unknown
endpoint: unknown
availability: Plaid's post of 2026-11-18 says US consumers can connect accounts, with thousands of US users. CNBC describes Instinct as invitation-only
field_sources:
  operator:
  - pb-09
  agent_can:
  - pb-09
  - sp-01
  user_controls:
  - pb-09
  availability:
  - pb-09
  - bl-01
---

# Instinct

Context: [reading account data only, no money moving](../glossary.md#reading-account-data-only-no-money-moving), and [shopping and merchant payments](../glossary.md#shopping-and-merchant-payments)

Instinct is a personal assistant that works through iMessage and WhatsApp. Plaid says it powers read-only financial account connections for US users, and Stripe says Link's agent wallet helps power Instinct's payments.[^pb-09][^sp-01]

## How does it connect to your accounts?

- **Plaid.** Once you have an Instinct account, you can ask the assistant money questions in iMessage or WhatsApp. Instinct then prompts you to authenticate your accounts through Plaid for more personalized answers.[^pb-09] Plaid is a [data aggregator](../glossary.md#data-aggregator).
- **What it reads.** Plaid says Instinct reads balances and transactions to spot patterns, make recommendations and flag what needs attention, and can read accounts alongside connections like email and calendar.[^pb-09]
- **Read-only.** Plaid describes the connection as read-only.[^pb-09]

## What can it do with money?

The Plaid connection above is read-only. Paying a merchant is a separate job.

- Plaid gives examples: splitting grocery bills with a roommate, where Instinct finds the orders, works out who owes what and messages each roommate their share; and flagging a possible duplicate charge and offering to draft a dispute, with approval asked before any next step.[^pb-09]
- **Paying a merchant.** Stripe says its Link agent wallet helps power payments for Instinct. [Link wallet for agents](../payments/link-wallet-for-agents.md) explains how it works.[^sp-01] Stripe's chief economist, writing on a personal account on 2026-11-20, says Link's agent wallet powers payments for personal agents including Muse, Instinct, and Grok, and that daily spend on Link Agent Wallet was nearly 80-fold higher in mid-November than at the start of September, measured as a [seven-day rolling average](../glossary.md#seven-day-rolling-average). The figures are for Link agent spend as a whole, not for Instinct alone.[^sp-04] See [How much are agents spending?](../payments/link-wallet-for-agents.md#how-much-are-agents-spending).
- A CNBC report says JPMorgan blocks outside agents such as Muse and Instinct from account access. See [Banks and outside agents](banks-and-outside-agents.md).[^bl-01]

## A prepaid card for AI agents in Japan

On 2026-12-08 Smartbank launched the [OneBank AI Card](onebank-ai-card.md), a virtual Visa prepaid card for AI agents in Japan. As of that day, Smartbank says its own internal tests confirmed the card works with Muse, Grok Bot and Instinct.[^ob-01]

## Company-reported figures

Plaid says 35% of Instinct users connected a personal credit card within three weeks, and that Instinct is one of more than 800 AI-native startups building with Plaid. These are Plaid's figures.[^pb-09]

## Unknown

- Which accounts and institutions Instinct supports.
- Whether Instinct can move money from a bank account. Plaid describes read-only access, and no source describes bank transfers.
- How many people can use it. CNBC calls it invitation-only, while Plaid says thousands of US users.
- Whether it has an MCP server or other developer access.

All pages: [Personal money agents](README.md).

## Sources

[^pb-09]: [Instinct gets the full financial picture with Plaid](../sources/pb-09.md). Plaid, official, retrieved 2026-11-18.
[^sp-01]: [Stripe helps Meta Muse shop with Link](../sources/sp-01.md). Stripe, official, retrieved 2026-11-18.
[^sp-04]: [Ernie Tedeschi on X: "The agentic story on the eve of the 2026 holiday season"](../sources/sp-04.md). Ernie Tedeschi (@ernietedeschi on X), Stripe's chief economist, personal account, third-party, retrieved 2026-11-22.
[^bl-01]: [JPMorgan blocks outside AI agents like Muse, Instinct from account access](../sources/bl-01.md). CNBC, third-party, retrieved 2026-11-12.
[^ob-01]: [ワンバンク、日本初のAIエージェント専用 プリペイドカード「AIカード」を提供開始 (OneBank launches "AI Card", a prepaid card for AI agents)](../sources/ob-01.md). Smartbank, official, retrieved 2026-12-15.

---

<!-- footer: generated by afr footer; do not edit -->
[Suggest a correction](https://github.com/edyavno/eds-agentic-finance-rails/issues/new?title=Correction%3A%20personal-money%2Finstinct.md&body=Page%3A%20personal-money%2Finstinct.md%0A%0AWhat%20is%20wrong%3A%0A%0AWhat%20is%20right%3A%0A%0ASource%20link%20%28official%20page%20preferred%29%3A%0A) (opens a GitHub issue)
