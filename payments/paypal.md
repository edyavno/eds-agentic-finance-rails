---
type: payment
id: paypal
title: PayPal
summary: PayPal offers an MCP server, run locally or hosted, and an agent toolkit that let AI agents use PayPal business APIs such as orders, invoices, subscriptions and disputes.
page_status: current
last_verified: '2026-12-25'
kind: payment-mcp
operator: PayPal
agent_can: Use PayPal APIs for orders, invoices, subscriptions, shipment tracking, transaction details and disputes
user_controls: 'Access uses the PayPal account''s own credentials: an access token for the local server, or client ID and secret for the hosted one. A sandbox is available for testing'
mcp_server: 'yes'
endpoint: https://mcp.paypal.com
availability: Local server (Node.js 18 or later) or hosted server. Sandbox address https://mcp.sandbox.paypal.com
field_sources:
  operator:
  - pm-10
  - pm-11
  agent_can:
  - pm-11
  user_controls:
  - pm-10
  mcp_server:
  - pm-10
  endpoint:
  - pm-10
  availability:
  - pm-10
---

# PayPal

Context: [shopping and merchant payments](../glossary.md#shopping-and-merchant-payments)

PayPal's agent tools are for businesses that use PayPal. They let an AI agent work with PayPal's APIs.[^pm-11]

## MCP server

- You can run the [MCP](../glossary.md#mcp) server yourself or use PayPal's hosted one.[^pm-10]
- The local server needs Node.js 18 or later and a PayPal access token, set for the [sandbox](../glossary.md#sandbox) or for production.[^pm-10]
- Hosted addresses: `https://mcp.paypal.com` for production and `https://mcp.sandbox.paypal.com` for the sandbox. The hosted server can use your PayPal client ID and secret.[^pm-10]

## Agent toolkit

- Pre-built functions for orders, invoices, subscriptions, shipment tracking, transaction details and disputes.[^pm-11]
- Works with Amazon Bedrock, CrewAI, LangChain, MCP, OpenAI's Agents SDK and Vercel's AI SDK, in TypeScript and Python.[^pm-11]

## Agent Ready

PayPal's Agent Ready docs, last updated 2026-10-13, describe a way for Braintree and PayPal merchants to accept payments from AI shopping assistants on ChatGPT, Google AI Mode and Gemini without a separate integration for each.[^pm-32]

PayPal supports two protocols along three paths:[^pm-32]

- [Agentic Commerce Protocol (ACP)](agentic-commerce-protocol.md) for ChatGPT and OpenAI, using delegated payment tokens through Braintree.
- Universal Commerce Protocol (UCP) with Braintree, for Google AI Mode and Gemini, using a Google Pay [payment handler](../glossary.md#payment-handler) through Braintree.
- UCP with PayPal, for the same Google surfaces, using a Google Pay payment handler through PayPal's Orders v2 API.

Merchants use their existing Braintree or PayPal merchant account. This is merchant acceptance of agent checkout, not a new way for a consumer's own agent to pay from a PayPal balance.

## Agentic VC (merchant virtual card terms)

PayPal's Agentic Commerce Merchant Virtual Card Terms, last updated 2026-11-23, apply to merchants with a PayPal business account when a buyer pays with PayPal through an artificial intelligence agent commerce service and PayPal settles to the merchant with a one-time virtual card (an [Agentic VC](../glossary.md#agentic-vc)).[^pm-34]

- The merchant is solely responsible for the costs of accepting the Agentic VC, as determined by the fees owed under the merchant's agreement with their card processor, which may differ from the fees for accepting PayPal Checkout or the buyer's own payment instrument.[^pm-34]
- Refunds, partial refunds and price adjustments must go back as a credit to the same Agentic VC, through the card processor that processed the original transaction, not as cash, check, store credit, or to another payment method.[^pm-34]
- The merchant must identify the payment method as "PayPal" anywhere the buyer's payment method is shown, including on order pages, order confirmations and receipts, and must not show the Agentic VC card number or card network to the buyer.[^pm-34]
- These payments are not eligible transactions under PayPal's Seller Protection program. Disputes are resolved through the card network's chargeback process.[^pm-34]

Which agent commerce services trigger an Agentic VC is determined by PayPal and is not listed in the terms, so it is unknown.

## Visa Agentic Ready

Visa lists PayPal among the initial participants in its [Agentic Ready](../glossary.md#agentic-ready) program for the acceptance ecosystem, announced 2026-11-17. Visa says PayPal is working to expand acceptance of Visa agentic tokens across its merchant network, so merchants can process agent-initiated tokenized payments through their existing PayPal integration.[^pm-26] Visa's release for Europe, dated 2026-11-18, also lists PayPal among its more than 85 initial acceptance participants there.[^pm-25] See [Visa Intelligent Commerce](visa-intelligent-commerce.md).

## AgentCore checkout

Since 2026-11-29, AWS's AgentCore payments can connect shopping agents to PayPal for checkout, with the buyer approving the exact items and total. See [AgentCore payments](agentcore-payments.md#how-does-checkout-for-shopping-agents-work).[^aw-04]

## UCP checkout on Google

Google said on 2026-12-10 that more businesses will begin onboarding to its Universal Commerce Protocol checkout through PayPal "in the near future". No date is given.[^gg-05] See [AP2](ap2.md#where-it-fits).

## UCP profiles and PayPal (third-party report)

A third-party interim report dated 2026-12-25, written by a cofounder of Shopware, checked 147 US and German stores for UCP checkout profiles. Among the ten stores where an agent could reach checkout through UCP, seven accept PayPal in their own store, but none lists PayPal in its UCP profile, so an agent may see fewer payment options than the customer does in the store.[^as-01]

The report discloses that PayPal is an investor in Shopware, which readers may want to weigh when reading its PayPal findings. It is a report about merchant profiles, not a PayPal statement, and the testers did not order or pay for anything.[^as-01]

## Unknown

Whether a consumer's own agent can pay with a PayPal account through these tools, and any per-action approval. Which agent commerce services trigger an Agentic VC is also unknown. No cited source confirms either, so the wiki says unknown.

Whether PayPal appears in any UCP checkout profile beyond the ten stores the third-party report checked is also unknown.

All programs: [Payments](README.md).

## Sources

[^pm-11]: [Agent toolkit quickstart guide - PayPal Developer](../sources/pm-11.md). PayPal Developer, official, retrieved 2026-11-12.
[^pm-10]: [MCP server quickstart guide - PayPal Developer](../sources/pm-10.md). PayPal Developer, official, retrieved 2026-11-12.
[^pm-32]: [Agent Ready overview - PayPal Developer](../sources/pm-32.md). PayPal Developer, official, retrieved 2026-11-23.
[^pm-34]: [PayPal Agentic Commerce Merchant Virtual Card Terms](../sources/pm-34.md). PayPal, official, retrieved 2026-11-25.
[^pm-26]: [CORRECTING and REPLACING Visa Expands Agentic Ready to Help Scale Trusted AI Commerce Globally](../sources/pm-26.md). Visa, official, retrieved 2026-11-20.
[^pm-25]: [Visa Expands Agentic Ready to Help Scale Trusted AI Commerce across Europe](../sources/pm-25.md). Visa (Visa UK newsroom), official, retrieved 2026-11-20.
[^aw-04]: [Amazon Bedrock AgentCore payments now supports agentic e-commerce](../sources/aw-04.md). Amazon Web Services, official, retrieved 2026-11-30.
[^gg-05]: [UCP checkout expands across Google and more platforms](../sources/gg-05.md). Google (The Keyword), official, retrieved 2026-12-11.
[^as-01]: [State of Agentic Commerce · December 2026 (interim report)](../sources/as-01.md). agentic-commerce.sh, third-party, retrieved 2026-12-25.

---

<!-- footer: generated by afr footer; do not edit -->
[Suggest a correction](https://github.com/edyavno/eds-agentic-finance-rails/issues/new?title=Correction%3A%20payments%2Fpaypal.md&body=Page%3A%20payments%2Fpaypal.md%0A%0AWhat%20is%20wrong%3A%0A%0AWhat%20is%20right%3A%0A%0ASource%20link%20%28official%20page%20preferred%29%3A%0A) (opens a GitHub issue)
