---
type: personal-money
id: openai-dots
title: OpenAI dots
summary: OpenAI's dots are always-on agents with their own cloud computer, now on ChatGPT Plus, Pro and Business plans worldwide. They can buy with a card saved on a merchant site, or with ChatGPT Wallet, after approval. Whether a dot can read your Finances data is unknown.
page_status: current
last_verified: '2026-12-04'
kind: personal-agent
operator: OpenAI
agent_can: Work as an always-on agent on its own cloud computer, using plugins to connect to apps. A dot can buy with a card you saved on a merchant's website, with your approval, which may be given in advance when it specifically covers the purchase
user_controls: Dots start with built-in rules for which actions need approval each time, which can be approved in advance and which need none. Custom Rules let you allow, require approval for, or block specific actions, and auto-review checks actions that could affect your accounts. Sensitive tasks such as changing a password stay with you, and you can pause a dot at any time
mcp_server: unknown
endpoint: unknown
availability: Since 2026-12-02, available globally on ChatGPT Plus, Pro, Business Standard and Business Premium plans, including the EEA, the UK and Switzerland, and on by default in Enterprise workspaces. First announced 2026-09-29 for Pro and Business Premium; Enterprise, Edu and Healthcare workspaces got it by default from 2026-11-18 unless an admin opted out
field_sources:
  operator:
  - oa-08
  agent_can:
  - oa-07
  - oa-08
  user_controls:
  - oa-07
  - oa-08
  - oa-09
  availability:
  - oa-10
  - oa-08
  - oa-09
---

# OpenAI dots

Context: [shopping and merchant payments](../glossary.md#shopping-and-merchant-payments)

This page is about a dot paying a merchant, not about reading Finances in ChatGPT.

A dot is an always-on OpenAI agent with its own cloud computer. Since 2 December 2026 dots come with ChatGPT Plus, Pro and Business plans worldwide.[^oa-10] A dot can buy with a card saved on a merchant's website after you approve the purchase. OpenAI's pages do not say whether a dot can read your Finances data.[^oa-07][^oa-08]

## What can a dot do with money?

- **Buy with a saved card.** A dot can make purchases using a card you have saved on a merchant's website. These purchases require your approval, which may be given in advance when it specifically covers the purchase.[^oa-07] A dot can also pay merchants through [ChatGPT Wallet](../payments/chatgpt-wallet.md).[^oa-01] OpenAI says you review and approve every purchase, and that Wallet is available to ChatGPT Plus and Pro users in the US.[^oa-10]
- **Use plugins.** Plugin permissions are shared across dots, ChatGPT, ChatGPT Work and Codex, and a dot can use your existing connections within the permissions you granted.[^oa-07]
- **Sign in without exposing passwords.** For supported sign-ins, a dot pauses while you enter credentials in a secure form that sends them directly to the browser environment, without exposing them to the model.[^oa-07]

## What do you control?

- Dots start with built-in rules for when to act independently and when to ask for approval. Custom Rules let you allow specific actions, require approval or block them. Built-in safety requirements always apply.[^oa-08]
- Dots use auto-review to check actions that could affect your accounts or share information against your instructions, Custom Rules and safety requirements. Certain sensitive tasks, such as changing a password, always stay with you.[^oa-08]
- For some actions you can set rules for what your dot can share, purchase or access, and you can pause it at any time.[^oa-09]

## Availability

On 2026-12-02 OpenAI said dots are coming to ChatGPT Plus worldwide and expanding to the European Economic Area (EEA), the UK and Switzerland. Dots are now available globally on Plus, Pro, Business Standard and Business Premium plans, across all ChatGPT Business seat types, and are on by default in Enterprise workspaces.[^oa-10] This replaces the earlier limits below.

OpenAI announced dots on 2026-09-29, rolling out to Pro and Business Premium users in eligible markets.[^oa-08] At launch, the setup guide said Pro access was for users aged 18 and over outside the EEA, Switzerland and the UK. Enterprise, Edu and Healthcare workspaces had an admin preview from 2026-11-04 to 2026-11-18 and get dots by default from 2026-11-18 unless an admin opts out.[^oa-09]

## Which shops have opened checkout to dots?

Korean marketplace Gmarket says it set up its website so dots can shop there. A dot can search and compare products, prices and delivery terms. After the customer logs in, it fills the cart, compares the customer's coupons and shows the final amount. When the customer asks to buy, it proceeds through payment with the saved delivery address and payment method. Gmarket says it lets in only pre-approved AI agents, within an agreed scope.[^gm-01] More on this topic: [Which merchants block AI shopping agents?](../payments/merchants-and-outside-agents.md#can-merchants-let-agents-check-out)

## Unknown

- **Whether a dot can read Finances data.** [Finances in ChatGPT](chatgpt-finances.md) connects accounts through Plaid. The dots announcement, setup guide and privacy FAQ do not mention Finances or Plaid, and Plaid's posts do not list dots, so the wiki says unknown.
- Whether a dot can pay from a bank account or a wallet other than a saved merchant card or ChatGPT Wallet.
- Whether dots have an MCP server or other developer access.
- Whether the 18-and-over age limit from the setup guide still applies after the December expansion. The announcement does not say.
- Which other merchants, besides Gmarket, have said they let dots check out.

Cloudflare Radar's Black Friday / Cyber Monday 2026 Spotlight, when read at about 1:17 PM ET (America/New_York) on 27 November 2026, showed requests from dots to cart, payment and purchase pages at +148% in the last 7 days versus the 1–7 October baseline. The figures are updated hourly.[^ra-01]

All pages: [Personal money agents](README.md).

## Sources

[^oa-10]: [Bringing dots to more people in ChatGPT](../sources/oa-10.md). OpenAI, official, retrieved 2026-12-04.
[^oa-07]: [Dots privacy, security, and safety FAQs (OpenAI Help Center)](../sources/oa-07.md). OpenAI, official, retrieved 2026-11-18.
[^oa-08]: [Introducing dots (OpenAI)](../sources/oa-08.md). OpenAI, official, retrieved 2026-11-18.
[^oa-01]: [Introducing ChatGPT Wallet](../sources/oa-01.md). OpenAI, official, retrieved 2026-11-15.
[^oa-09]: [Getting started with your dot (OpenAI Help Center)](../sources/oa-09.md). OpenAI, official, retrieved 2026-11-18.
[^gm-01]: [“쇼핑비서로 더 편하게” G마켓, 챗GPT 기반 AI에이전트 ‘Dots’ 쇼핑 서비스 제공 (Gmarket offers shopping with ChatGPT-based AI agent Dots)](../sources/gm-01.md). Shinsegae Group Newsroom (Gmarket), official, retrieved 2026-12-04.
[^ra-01]: [Personal agents are shopping this holiday season](../sources/ra-01.md). Cloudflare, official, retrieved 2026-11-27.

---

<!-- footer: generated by afr footer; do not edit -->
[Suggest a correction](https://github.com/edyavno/eds-agentic-finance-rails/issues/new?title=Correction%3A%20personal-money%2Fopenai-dots.md&body=Page%3A%20personal-money%2Fopenai-dots.md%0A%0AWhat%20is%20wrong%3A%0A%0AWhat%20is%20right%3A%0A%0ASource%20link%20%28official%20page%20preferred%29%3A%0A) (opens a GitHub issue)
