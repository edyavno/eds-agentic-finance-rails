---
type: payment
id: ap2
title: AP2 (Agent Payments Protocol)
summary: 'An open protocol that records what a user authorized an agent to buy as signed mandates: a Checkout Mandate for the merchant, a Payment Mandate for payment.'
page_status: current
last_verified: '2026-12-17'
kind: mandate-protocol
operator: Google (reference code on GitHub)
agent_can: 'Carry signed proof of what the user authorized: a Checkout Mandate shared with the merchant and a Payment Mandate shared with the credential provider, the card networks and the payment processor'
user_controls: Open mandates hold the user's limits, such as budget and allowed payment methods, before a cart is final. Closed mandates authorize one finalized checkout and amount
mcp_server: unknown
endpoint: null
availability: Open protocol, available as an extension for A2A and Universal Commerce Protocol. Samples in Python, Go and Android
field_sources:
  operator:
  - pm-12
  agent_can:
  - pm-13
  user_controls:
  - pm-13
  endpoint:
  - pm-13
  availability:
  - pm-13
  - pm-12
---

# AP2 (Agent Payments Protocol)

Context: [shopping and merchant payments](../glossary.md#shopping-and-merchant-payments)

AP2 is an open protocol for agent payments. It is built so a merchant can trust that an agent's request reflects what the user actually wants.[^pm-13] It uses [mandates](../glossary.md#mandates).

## Mandates

AP2 uses signed digital credentials. There are two main mandates, each in two stages:[^pm-13]

- **Checkout Mandate**, shared with the merchant. *Open:* the user's limits and goals before a cart is final. *Closed:* approval of one finalized checkout.
- **Payment Mandate**, shared with the credential provider, the card networks and the merchant's payment processor. *Open:* limits such as budget and allowed payment methods. *Closed:* approval of one amount for a finalized checkout.

The mandates chain together into an audit trail, whether or not the person is present at checkout.[^pm-13]

## Where it fits

- AP2 is available as an extension for the open Agent2Agent (A2A) protocol and for Universal Commerce Protocol. Its docs call it an open extension for A2A and [MCP](../glossary.md#mcp).[^pm-13]
- Google's GitHub repo has reference code and sample scenarios in Python, Go and Android. The samples use Google's Agent Development Kit, but AP2 does not require it.[^pm-12]
- AXS, a Singapore bill payment network, says its agentic bill payment solution is designed around four standards and frameworks, including AP2. AXS describes AP2 as providing a framework for secure, verifiable payment authorisation.[^ax-01] See [Agent payments](../rails/agent-payments.md#can-an-agent-pay-bills).
- Google says [Tasks in Gemini](../personal-money/gemini-tasks.md) now uses AP2 to make purchases, with digital tokens on supported Mastercard and Visa cards, and American Express coming soon.[^gg-04]
- On 2026-12-10 Google said checkout through Universal Commerce Protocol (UCP), which it co-developed as an open standard, already works in the Gemini app, AI Mode and Search, and is rolling out to general availability in US YouTube Ads with Google Pay. Shopify is extending it to all eligible merchants in the US, Canada and Australia, Stripe merchants can onboard, and PayPal and WooCommerce will follow "in the near future". Google says it will expand to Tasks in Gemini over time, with no date.[^gg-05] Ad checkout is shopping by a person, not an agent.
- On 2026-12-07 MONEI, a payment provider, said its checkout is live inside Universal Commerce Protocol (UCP) checkouts through the MONEI UCP payment handler. For Visa and Mastercard cards, the agent platform sends the card to MONEI and gets a single-use token tied to one checkout, capped at one amount and valid for 15 minutes. For [Bizum](../glossary.md#bizum), the buyer approves the purchase in their banking app.[^mn-01]
- On 2026-12-14 Google said that, on eligible products, checkout in its new Gemini agent "will soon be powered by" UCP. It gave no date.[^gg-06] See [Tasks in Gemini](../personal-money/gemini-tasks.md#what-about-the-new-gemini-agent).
- AP2 is a protocol, not a hosted service, so there is no endpoint.
- On 2026-12-22 JCB, a Japanese payment network, announced that it and Google Cloud Japan signed an exploratory memorandum of understanding (MOU) on agentic AI and agentic commerce: JCB says the two companies will consider possible collaboration.[^jc-01]
- JCB names three areas to explore: digital customer touchpoints in its member apps, technical proofs of concept on Google Cloud toward safe payments when an agent takes part in a transaction, and wider use of JCB cards through Google Wallet.[^jc-01]
- JCB says the specific activities and timing are still to be decided through the two companies' discussions; the release does not say the MOU adopts or launches AP2.[^jc-01]
- The same release notes that in October 2025 JCB announced it had joined the work on AP2.[^jc-01]

More context: [Mandates and data access](../rails/mandates-and-data-access.md). All programs: [Payments](README.md).

## Unknown

Which wallets besides Gemini, and which merchants, support AP2 in production. Google says Tasks in Gemini uses AP2 with Mastercard and Visa tokens; how widely that is accepted is unknown.

## Sources

[^pm-13]: [AP2 - Agent Payments Protocol Documentation](../sources/pm-13.md). AP2 Protocol, official, retrieved 2026-11-12.
[^pm-12]: [GitHub - google-agentic-commerce/AP2: Building a Secure and Interoperable Future for AI-Driven Payments. · GitHub](../sources/pm-12.md). Google (GitHub), official, retrieved 2026-11-12.
[^ax-01]: [AXS Pioneers Agentic Bill Payments in South-East Asia, Opening Its Bill Payment Network to AI-Powered Partners](../sources/ax-01.md). AXS, official, retrieved 2026-11-20.
[^gg-04]: [Put Gemini to work for you](../sources/gg-04.md). Google, official, retrieved 2026-11-27.
[^gg-05]: [UCP checkout expands across Google and more platforms](../sources/gg-05.md). Google (The Keyword), official, retrieved 2026-12-11.
[^mn-01]: [MONEI Checkout Is Now Ready for AI Shoppers](../sources/mn-01.md). MONEI, official, retrieved 2026-12-15.
[^gg-06]: [Meet the new Gemini agent, built to stay steps ahead](../sources/gg-06.md). Google (The Keyword), official, retrieved 2026-12-17.
[^jc-01]: [JCB、Google Cloudと Agentic AI／Agentic Commerce 領域における協業検討に関する基本合意書（MOU）を締結](../sources/jc-01.md). JCB (PR TIMES), official, retrieved 2026-12-28.

---

<!-- footer: generated by afr footer; do not edit -->
[Suggest a correction](https://github.com/edyavno/eds-agentic-finance-rails/issues/new?title=Correction%3A%20payments%2Fap2.md&body=Page%3A%20payments%2Fap2.md%0A%0AWhat%20is%20wrong%3A%0A%0AWhat%20is%20right%3A%0A%0ASource%20link%20%28official%20page%20preferred%29%3A%0A) (opens a GitHub issue)
