---
type: payment
id: paymove
title: paymove
summary: 'A Polish payments company whose AI agents can browse a catalog and pay with BLIK. Since 26 November 2026 it also sells inside AI chats; the customer approves each payment in their banking app.'
page_status: current
last_verified: '2026-12-07'
kind: payment-mcp
operator: paymove
agent_can: Browse a merchant catalog and pay with BLIK on the user's behalf, after the user confirms each payment in their banking app
user_controls: Each BLIK payment is a fresh transaction confirmed with a code from the customer's banking app. The docs say the agent never pays automatically, without a person taking part in that transaction. Amount limits configured in the Agent Panel are not enforced on BLIK payments today. Paymove's launch post says the payment code never reaches the AI model and the customer approves every payment in their banking app
mcp_server: 'yes'
endpoint: https://ai.paymove.io/mcp
availability: BLIK payments in Poland. A marketing page lists ChatGPT, Claude and Grok from November 2026; whether each of those apps is live is unknown. The x402 prepaid-balance mode is switched off. Paymove's 1 December post says it operates internationally but names no countries, banks or AI assistants
field_sources:
  operator:
  - pv-01
  endpoint:
  - pv-03
  agent_can:
  - pv-01
  user_controls:
  - pv-01
  - pv-03
  mcp_server:
  - pv-01
  availability:
  - pv-01
  - pv-02
  - pv-03
---

# paymove

Context: [shopping and merchant payments](../glossary.md#shopping-and-merchant-payments)

paymove is a payments company in Poland. Its AI Payments docs describe agents that can browse a merchant catalog and pay with [BLIK](../glossary.md#blik) on the user's behalf.[^pv-01]

## How an agent connects

- Text agents connect as large language models through an [MCP](../glossary.md#mcp) server, with tools to browse the catalog, make a BLIK payment and see transaction history. The docs also describe a voice-agent path.[^pv-01]
- paymove's launch post tells users to add an external tool at `https://ai.paymove.io/mcp` in their assistant's settings and to sign in to the Paymove Wallet on paymove's website. It says you never type a key or a password into the chat.[^pv-03] The AI Payments docs cited above do not give the address.[^pv-01]

## What did paymove launch on 26 November 2026?

paymove says it launched Paymove Agentic Commerce on 26 November 2026: selling and taking payments inside a conversation with an AI assistant.[^pv-03] In its demo, an AI assistant found an offer and prepared a purchase, a real payment went through in production, and the customer approved it in their banking app.[^pv-03]

- **How the customer pays.** The assistant shows the amount and the merchant. Payment runs through a saved one-click method first. If that is not set up, the assistant opens the paymove payment window in the chat. If the chat cannot show the window, the customer gets a link to a payment page.[^pv-03]
- **What the AI model sees.** paymove says payment codes never go into the conversation with the AI model, and that the customer approves every payment in their banking app.[^pv-03]
- **What it costs a business.** paymove says EUR 0 to start, EUR 0 per month and 1.29% per transaction, "a base rate that goes down as your business grows", and that payments through an AI assistant use the same rates as regular online payments.[^pv-03]
- **Reach.** paymove says its AI Catalog already lists more than 2,000 places in more than 50 cities, such as tickets, attractions, parking and services. That is paymove's own count.[^pv-03]

These are paymove's own claims. The post does not say which banks or countries support the bank-app approval, which AI assistants work today, or whether the live payment in the demo used [BLIK](../glossary.md#blik), so all three are unknown.[^pv-03] It says paymove operates internationally, and its page footer says Paymove Sp. z o.o. is a small payment institution on the register kept by Poland's financial supervision authority (KNF).[^pv-03]

## Who approves what

- Each payment is a fresh BLIK transaction, confirmed with a code from the customer's banking app. The docs say the agent never pays automatically, without a person taking part in that transaction.[^pv-01]
- paymove's launch post says the customer approves every payment in their banking app. See [the launch](#what-did-paymove-launch-on-26-november-2026).[^pv-03]
- Amount limits (guardrails) configured in the Agent Panel are not enforced on BLIK payments today. The docs say no integration checks those limits before starting a payment, and that safety currently comes only from the person confirming each BLIK payment in the banking app.[^pv-01]

## The x402 mode, which is off

A separate wallet-balance mechanism can make automatic [x402](../glossary.md#x402) payments without BLIK confirmation. The docs say that mechanism is switched off for now.[^pv-01] See [x402](x402.md).

## Who can use it

BLIK is a Polish payment method, so this is for payments in Poland. A paymove marketing page lists ChatGPT, Claude and Grok under a heading that they are available from November 2026. That is paymove's own marketing claim; whether each of those apps is actually live is unknown.[^pv-02]

Fees for businesses are in the launch post above. Fees for customers are unknown.[^pv-03]

## Related

- [Payments](README.md)
- [Agent payments](../rails/agent-payments.md)
- [x402](x402.md)

## Sources

[^pv-01]: [AI Payments](../sources/pv-01.md). paymove, official, retrieved 2026-11-27.
[^pv-03]: [Paymove Agentic Commerce launch: what we showed on 26 November 2026](../sources/pv-03.md). Paymove, official, retrieved 2026-12-07.
[^pv-02]: [paymove for agents](../sources/pv-02.md). paymove, official, retrieved 2026-11-27.

---

<!-- footer: generated by afr footer; do not edit -->
[Suggest a correction](https://github.com/edyavno/eds-agentic-finance-rails/issues/new?title=Correction%3A%20payments%2Fpaymove.md&body=Page%3A%20payments%2Fpaymove.md%0A%0AWhat%20is%20wrong%3A%0A%0AWhat%20is%20right%3A%0A%0ASource%20link%20%28official%20page%20preferred%29%3A%0A) (opens a GitHub issue)
