---
type: personal-money
id: gemini-tasks
title: Tasks in Gemini
summary: 'Google''s Tasks in Gemini can shop and check out with Google Pay, using the Agent Payments Protocol. You can set a hard spending cap, and it is designed to ask before buying, unless you set a routine action to Always allow.'
page_status: current
last_verified: '2026-12-17'
kind: personal-agent
operator: Google
agent_can: Shop and check out using Google Pay, with digital tokens on supported Mastercard and Visa cards. American Express is coming soon. Receipts and tracking land in Google Wallet
user_controls: You can set a hard spending cap. Gemini is designed to ask for confirmation or pre-approval before clicking Buy. For a routine action you already trust, you can set that to Always allow. You can adjust task settings, disconnect apps, or delete chat history
mcp_server: unknown
endpoint: unknown
availability: Tasks in Gemini is rolling out free of charge in the US, Japan, Korea, Canada, Australia and India. A set of advanced features is starting in the US. The countries where checkout with Google Pay is available, beyond the US, are unknown
field_sources:
  operator:
  - gg-04
  agent_can:
  - gg-04
  user_controls:
  - gg-04
  availability:
  - gg-04
---

# Tasks in Gemini

Context: [shopping and merchant payments](../glossary.md#shopping-and-merchant-payments)

Tasks in Gemini is a mode in Google's Gemini app that can carry out tasks for you, including shopping. Google says Gemini now uses the [Agent Payments Protocol (AP2)](../glossary.md#ap2) to make purchases, and that it can check out with a Google Pay integration.[^gg-04]

This is separate from [Gemini with Google Wallet](gemini-google-wallet.md), which answers money questions from Wallet data and is read-only.

## What it can do with money

- In a 17 November 2026 blog post, Google describes checking out with the new Google Pay integration, and says Gemini now uses AP2 for purchases like that.[^gg-04]
- It says it is working with Mastercard and Visa to keep purchases secure with digital tokens on supported cards. American Express is coming soon.[^gg-04]
- When you shop with Gemini, the post says you still earn your card's points, cashback or purchase protections during checkout. Receipts and tracking info land in Google Wallet.[^gg-04]
- Universal Commerce Protocol (UCP) support is described as next, not as something already live.[^gg-04]

## Who approves what

- You can set a hard spending cap up front, and Gemini is designed to stay within your budget.[^gg-04]
- Gemini is designed to ask for your confirmation or pre-approval before clicking "Buy," and to ask clarifying questions if an instruction is ambiguous.[^gg-04]
- For a routine action you already trust, you can set that to "Always allow".[^gg-04]
- You can adjust task settings, disconnect Google and third-party apps, or delete chat history at any time.[^gg-04]

The default cap amount is not in the post, so it is unknown.

## Who can use it

Tasks in Gemini is rolling out free of charge in the US, Japan, Korea, Canada, Australia and India. Google also says it is rolling out a set of advanced features, starting in the US.[^gg-04]

You can try it by switching from Chat to Task in the Gemini app, by texting on Android or iOS, or by forwarding emails to gemini@google.com.[^gg-04]

The post does not say in which countries checkout with Google Pay is available. The checkout example is a US anecdote, and advanced features are described as starting in the US, so countries for checkout beyond the US are unknown.

On 2026-12-10 Google said it will keep expanding Universal Commerce Protocol checkout into more agentic experiences, "including Tasks in Gemini", without giving a date.[^gg-05] See [AP2](../payments/ap2.md#where-it-fits).

## What about the new Gemini agent?

On 2026-12-14 Google introduced the new Gemini agent, an "Agent" tab in the Gemini app that handles errands across Google apps and the web in one continuous conversation. Google says it is rolling out at no cost to eligible users in the US, Canada, Australia and South Korea, and expanding to more countries early next year.[^gg-06]

- **Buying when a price drops.** Google says you can have Gemini monitor for deals on any product and securely check out with Google Pay when a promo hits. A footnote in the post says Google Pay capabilities are only available in the U.S.[^gg-06]
- **Approval.** Google says you can confirm important actions, such as sending messages or completing purchases, with a quick voice or 1-tap approval.[^gg-06]
- **Universal Commerce Protocol (UCP).** Google says that on eligible products, checkout "will soon be powered by" UCP. It gives no date.[^gg-06] See [AP2](../payments/ap2.md#where-it-fits).
- **Tasks.** Google says that over time Chat and Tasks will come together in the Agent conversation too.[^gg-06]

The post does not give a purchase limit, name the eligible products, or say whether the Agent tab replaces Tasks in Gemini. Those are unknown.

## Unknown

The default spending-cap amount, which merchants accept these checkouts, and the countries where Google Pay checkout is available beyond the US. No cited source confirms them, so the wiki says unknown. Whether Tasks in Gemini has an official MCP server is also unknown. For the new Gemini agent, the purchase limits, the eligible products and the date for UCP checkout are unknown.

All pages: [Personal money agents](README.md). See also [AP2](../payments/ap2.md) and [Gemini with Google Wallet](gemini-google-wallet.md).

## Sources

[^gg-04]: [Put Gemini to work for you](../sources/gg-04.md). Google, official, retrieved 2026-11-27.
[^gg-05]: [UCP checkout expands across Google and more platforms](../sources/gg-05.md). Google (The Keyword), official, retrieved 2026-12-11.
[^gg-06]: [Meet the new Gemini agent, built to stay steps ahead](../sources/gg-06.md). Google (The Keyword), official, retrieved 2026-12-17.

---

<!-- footer: generated by afr footer; do not edit -->
[Suggest a correction](https://github.com/edyavno/eds-agentic-finance-rails/issues/new?title=Correction%3A%20personal-money%2Fgemini-tasks.md&body=Page%3A%20personal-money%2Fgemini-tasks.md%0A%0AWhat%20is%20wrong%3A%0A%0AWhat%20is%20right%3A%0A%0ASource%20link%20%28official%20page%20preferred%29%3A%0A) (opens a GitHub issue)
