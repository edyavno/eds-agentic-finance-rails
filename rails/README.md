---
type: rail
title: Rails
summary: The building blocks under agent access to money - how agents connect, authenticate, pay, prove who they are, and carry a user's mandate.
page_status: current
last_verified: '2026-11-20'
---

# Rails

Context: [shopping and merchant payments](../glossary.md#shopping-and-merchant-payments), [investing and brokerage](../glossary.md#investing-and-brokerage), and [reading account data only, no money moving](../glossary.md#reading-account-data-only-no-money-moving)

"Rails" here means the shared plumbing that agent access runs on, separate from any single provider.

| Rail | What it covers |
|---|---|
| [Remote MCP with OAuth](remote-mcp-oauth.md) | Hosted MCP servers, OAuth discovery metadata, client registration |
| [Local MCP servers and CLIs](local-mcp-and-cli.md) | Servers and CLIs you run yourself with API keys |
| [Agent payments](agent-payments.md) | Shopping and merchant payments: card-network programs, payment tokens, HTTP 402. One page per program in [Payments](../payments/README.md) |
| [Agent identity](agent-identity.md) | Signing agent traffic so sites can tell which agent is calling |
| [Mandates and data access](mandates-and-data-access.md) | Two topics: signed proof for agent payments, and rules on sharing (usually read-only) financial account data |
| [Institutional markets](institutional-markets.md) | Investing and brokerage between firms, with a human approving the final terms |

These pages are starter overviews and will get more detail as we add sources. Each claim is cited.

## How do the layers of agentic payments fit together?

In its September 2026 Monthly Report, the Deutsche Bundesbank describes [agentic payments](../glossary.md#agentic-payments) as working mostly at the stages before [settlement](../glossary.md#settlement). It says settlement itself is affected only indirectly. Several approaches are still competing, and it is uncertain which standards will prevail.[^bb-01] The Bundesbank says its Chart 5.2 gives an overview of these layers, their protocols and the players involved.[^bb-01]

| Layer | What it does, according to the Bundesbank | Protocols named by the Bundesbank |
|---|---|---|
| Decision-making | With autonomous agents, choosing what to buy and deciding on payment become part of the technical process. The agent's software setup determines what the agent can do.[^bb-01] | No payment-specific standards exist yet, the Bundesbank says.[^bb-01] |
| Communication | Connects agents to other participants and systems, and turns decisions into actual payment processes. Agents can use only the payment methods this layer makes available.[^bb-01] | [MCP](../glossary.md#mcp) and [A2A](../glossary.md#a2a) are emerging as key standards. A2A is for cases involving several agents.[^bb-01] |
| Authorization | Defines who grants a [mandate](../glossary.md#mandates) to which agent and under what conditions, and how that mandate can be recorded for software to read, checked and withdrawn.[^bb-01] | [AP2](../payments/ap2.md) already holds a particularly prominent position. [Visa's Trusted Agent Protocol (TAP)](../glossary.md#trusted-agent-protocol-tap) and [Mastercard Agent Pay](../payments/mastercard-agent-pay.md) are trying to establish themselves as trusted alternatives.[^bb-01] |
| Transaction execution | Turns the mandate into a payment instruction.[^bb-01] | [ACP](../payments/agentic-commerce-protocol.md) and [UCP](../payments/ap2.md#where-it-fits) have become de facto standards here, meaning they are widely used in practice. [x402](../payments/x402.md) offers an alternative built exclusively on [DLT](../glossary.md#dlt).[^bb-01] |
| Identity | Makes sure each agent can be uniquely identified, so what it does can be attributed to it. The aim is for an agent to prove its identity to a payment service provider without a person stepping in.[^bb-01] | TAP, Agent Pay and AP2 are emerging as ways to verify AI agents' identities.[^bb-01] |
| Settlement | Will remain largely independent. Agentic payments are more likely to add to existing settlement systems than to replace them.[^bb-01] | x402 already supports settlement on new DLT-based systems, such as [stablecoins](../glossary.md#stablecoin).[^bb-01] |

The Bundesbank's discussion of authorization begins by describing an authentication layer, which sets the operating framework for agents. Authorization depends closely on identity, because mandates can only be issued to agents that can be uniquely verified.[^bb-01]

## Related pages

- [Approval models](../approval-models/README.md): who or what says yes before an agent's order reaches the market.
- [Trading](../trading.md): which brokers let AI agents trade, with every provider's key fields.
- [Payments](../payments/README.md) and [Personal money agents](../personal-money/README.md): the programs that run on these rails.
- [Glossary](../glossary.md): short definitions of terms such as [MCP](../glossary.md#mcp), [OAuth](../glossary.md#oauth) and [mandates](../glossary.md#mandates).

## Sources

[^bb-01]: [Agentic payments: when payments learn to think](../sources/bb-01.md). Deutsche Bundesbank, official, retrieved 2026-11-29.

---

<!-- footer: generated by afr footer; do not edit -->
[Suggest a correction](https://github.com/edyavno/eds-agentic-finance-rails/issues/new?title=Correction%3A%20rails%2FREADME.md&body=Page%3A%20rails%2FREADME.md%0A%0AWhat%20is%20wrong%3A%0A%0AWhat%20is%20right%3A%0A%0ASource%20link%20%28official%20page%20preferred%29%3A%0A) (opens a GitHub issue)
