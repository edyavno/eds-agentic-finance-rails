---
type: payment
id: gocardless
title: GoCardless agentic payments
summary: 'A GoCardless-hosted MCP server lets a business''s AI agent set up a Direct Debit mandate or take a one-off bank payment. A secure form opens in the chat, and the agent does not get the payer''s bank details. It is in early access for UK merchants, built in the FCA AI Live Testing programme.'
page_status: current
last_verified: '2026-12-09'
kind: payment-mcp
operator: GoCardless
agent_can: Set up a Direct Debit mandate or take a one-off bank payment on a payer's behalf, through a GoCardless-hosted MCP server
user_controls: A secure GoCardless form opens in the chat for the payer's account details. The agent does not get those details, only status updates such as payer confirmed. Customers remain in control, with final approval. Recurring Pay by Bank, GoCardless says, lets payers set limits or revoke permissions at any time
mcp_server: 'yes'
endpoint: unknown
availability: Early access for UK merchants taking payments in GBP. Speak to the GoCardless team to get it enabled. Built under the FCA's AI Live Testing programme. On 2026-12-08 GoCardless said helloBill is the first business to build it into its own consumer service, for UK household bills
field_sources:
  operator:
  - gc-01
  agent_can:
  - gc-02
  user_controls:
  - gc-01
  - gc-02
  - gc-03
  mcp_server:
  - gc-01
  - gc-02
  availability:
  - gc-01
  - gc-02
  - gc-04
---

# GoCardless agentic payments

Context: sending cash or paying a bill

GoCardless, a UK payments company, hosts an [MCP](../glossary.md#mcp) server that lets a business's AI agent set up a [Direct Debit](../glossary.md#direct-debit) mandate or take a one-off bank payment on a payer's behalf.[^gc-02] The rails it names are Direct Debit and [open banking](../glossary.md#open-banking).[^gc-01]

## How an agent connects

- Behind the product is a GoCardless-hosted MCP server.[^gc-02]
- GoCardless says there are two different MCPs. The GoCardless MCP is for merchants, so they can manage their own GoCardless account with an AI assistant. The commerce MCP is for payers, so they can choose and pay inside a chat.[^gc-01]
- The address of the commerce MCP is not in the pages cited here, so it is unknown.
- The merchant builds and runs the agent. It can run on a large language model such as Claude or ChatGPT, as long as the chat platform supports MCP.[^gc-01]

## Who approves what

- When the payer needs to enter an account number, name or address, a secure GoCardless form opens in the chat. The agent only gets status updates, such as "payer confirmed", rather than handling the payer's data.[^gc-02]
- GoCardless says customers remain in control of payments, with final approval.[^gc-01]
- Its Trussell post says certain forms such as Recurring Pay by Bank allow payers to set limits or revoke permissions at any time.[^gc-03]

## The Trussell payment and the FCA programme

GoCardless says it was selected for the Financial Conduct Authority's Live AI Testing Programme.[^gc-01] See [Banks and outside agents](../personal-money/banks-and-outside-agents.md) and the FCA's own [agentic AI pages](../rails/mandates-and-data-access.md#what-have-a-regulator-and-two-banks-said-about-agent-authority).

In a post last edited September 2026, GoCardless says that, working alongside that programme, it completed what it calls the UK's first agentic [account-to-account](../glossary.md#account-to-account-payment) payment: a donor set up a recurring gift to Trussell, an anti-poverty charity, through conversation with an AI agent.[^gc-03] That "first" claim is GoCardless's own.

## Can a consumer app use it to pay bills?

Yes, in one case so far. On 2026-12-08 GoCardless announced a partnership with helloBill, a British AI company building a service that helps people research providers, manage household bills and pay them. GoCardless says helloBill is the first business to build its agent payments directly into its own platform.[^gc-04]

- **How a payment works.** The customer asks helloBill's assistant, Bill, to pay a household bill. Bill brings the payment steps into the conversation and asks for the customer's authorisation before any payment. The customer then approves the payment in their own bank, through GoCardless's [Pay by Bank](../glossary.md#pay-by-bank), which moves money directly from one bank account to another.[^gc-04]
- **What it covers.** Bill starts with household energy and will later extend to broadband and other household services. GoCardless says that over time, with permission, Bill will monitor bills, spot possible errors and deal with suppliers for the user.[^gc-04]
- **The connection.** GoCardless says its agentic payments use [MCP](../glossary.md#mcp), and that customers keep control through payment approval and authentication with their bank.[^gc-04]

The date customers can use it and any fees are unknown.

## Who can use it

The product is in early access for UK merchants taking payments in GBP. GoCardless says to speak to its team to get it enabled on an account. A merchant needs a GoCardless account that takes BACS Direct Debit or Pay by Bank, a chat that can display the checkout, and the merchant's own agent backend.[^gc-01]

Fees are not in the pages cited here, so they are unknown.

## Related

- [Payments](README.md)
- [Agent payments](../rails/agent-payments.md)
- [Banks and outside agents](../personal-money/banks-and-outside-agents.md)

## Sources

[^gc-02]: [What we learned building the UK’s first agentic bank payment](../sources/gc-02.md). GoCardless, official, retrieved 2026-11-27.
[^gc-01]: [Take payments through AI agents](../sources/gc-01.md). GoCardless, official, retrieved 2026-11-27.
[^gc-03]: [How we collected the UK’s first agentic account-to-account payment with Trussell](../sources/gc-03.md). GoCardless, official, retrieved 2026-11-27.
[^gc-04]: [GoCardless brings agentic payments to UK household bills in partnership with AI startup helloBill](../sources/gc-04.md). GoCardless, official, retrieved 2026-12-09.

---

<!-- footer: generated by afr footer; do not edit -->
[Suggest a correction](https://github.com/edyavno/eds-agentic-finance-rails/issues/new?title=Correction%3A%20payments%2Fgocardless.md&body=Page%3A%20payments%2Fgocardless.md%0A%0AWhat%20is%20wrong%3A%0A%0AWhat%20is%20right%3A%0A%0ASource%20link%20%28official%20page%20preferred%29%3A%0A) (opens a GitHub issue)
