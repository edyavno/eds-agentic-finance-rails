---
type: approval-model
title: Approval models
summary: The five ways brokers decide who approves an agent's order, from a walled-off account to no broker-side approval at all.
page_status: current
last_verified: '2026-12-25'
---

# Approval models

Context: [investing and brokerage](../glossary.md#investing-and-brokerage), and [shopping and merchant payments](../glossary.md#shopping-and-merchant-payments)

These models are about who approves a trade at a broker, before the order reaches the market. They are not the same as the approvals used when an agent pays a merchant or reads a bank account.

An approval model answers one question: **before an agent's order reaches the market, who or what has to say yes?** Providers often offer more than one, so provider pages list every model they document, default path first.

| Model | One line | Launch-broker examples |
|---|---|---|
| [Separate account](separate-account.md) | The agent trades only in an account you fund for it | Robinhood, Coinbase (optional) |
| [AI Partition](ai-partition.md) | A funded partition inside your account where an eligible AI may trade without per-order approval | Interactive Brokers Autonomous Trading |
| [Per-order confirm](per-order-confirm.md) | The agent prepares each order; you confirm it in the broker's app | Webull Cloud MCP, Robinhood with Trade approvals on |
| [Draft, then you submit](draft-then-submit.md) | The agent writes a non-binding instruction; you review and submit it | Interactive Brokers AI Integration |
| [None at the broker](none.md) | The broker executes what the agent sends; any approval lives in your client | Alpaca, Webull local OpenAPI MCP |

**Blocked is not an approval model.** A provider that refuses outside agents is marked blocked on its page instead. See the [overview](../overview.md#who-is-blocking-agents).

## Can a broker use more than one approval model?

Models stack. Robinhood puts the agent in a separate account and lets you add per-order approval on top.[^rh-04][^rh-01] Interactive Brokers starts every client on draft-then-submit and requires a track record there before the AI Partition opens.[^ib-06]

## Is the guardrail enforced by the broker or by your client?

The key builder question is whether the guardrail is enforced by the broker (server side) or by your agent or MCP client (client side). Client-side approval can be skipped by a different client or a prompt; broker-side approval cannot. Coinbase documents that one client previews and asks before ordering while another orders in one turn, against the same server.[^cb-01]

See the [approval model comparison](../comparisons/launch-brokers.md).

## Who says yes, and who enforces it?

The five launch brokers, placed by who has to say yes and whether the [broker or your client](#is-the-guardrail-enforced-by-the-broker-or-by-your-client) enforces that guardrail. A broker can appear in more than one cell when its models stack. See also the [approval model comparison](../comparisons/launch-brokers.md).

<figure class="afr-cheatsheet-visual afr-cheatsheet-visual--desktop">
<svg role="img" viewBox="0 0 800 560" xmlns="http://www.w3.org/2000/svg" aria-labelledby="am-d-title am-d-desc">
  <title id="am-d-title">Approval models spectrum for the five launch brokers</title>
  <desc id="am-d-desc">A two-axis chart. Across: who says yes, from you approve each order, to draft then you submit, to a funded partition or separate account, to no broker approval. Up: who enforces it, the broker or your client. Robinhood sits in a separate account and, when Trade approvals are on, also in you approve each order, both enforced by the broker. Interactive Brokers starts at draft then you submit and, for Autonomous Trading, uses a funded AI Partition, both enforced by the broker. Webull Cloud MCP is you approve each order, enforced by the broker. Webull local OpenAPI MCP and Alpaca are no broker approval, enforced by your client or server. Coinbase per-order approval depends on the client. Coinbase's dedicated portfolio is an optional separate account, enforced by the broker.</desc>
  <rect width="800" height="560" fill="var(--light)"/>
<text x="14" y="28" text-anchor="start" fill="var(--darkgray)" font-size="12" font-family="system-ui, -apple-system, sans-serif" font-weight="600">
  <tspan x="14" y="28">Who enforces it</tspan>
  </text>
<text x="185" y="30" text-anchor="middle" fill="var(--darkgray)" font-size="12" font-family="system-ui, -apple-system, sans-serif" font-weight="600">
  <tspan x="185" y="30">You approve</tspan>
  <tspan x="185" dy="15">each order</tspan>
  </text>
<text x="355" y="30" text-anchor="middle" fill="var(--darkgray)" font-size="12" font-family="system-ui, -apple-system, sans-serif" font-weight="600">
  <tspan x="355" y="30">Draft, then</tspan>
  <tspan x="355" dy="15">you submit</tspan>
  </text>
<text x="525" y="30" text-anchor="middle" fill="var(--darkgray)" font-size="12" font-family="system-ui, -apple-system, sans-serif" font-weight="600">
  <tspan x="525" y="30">Funded partition or</tspan>
  <tspan x="525" dy="15">separate account</tspan>
  </text>
<text x="695" y="30" text-anchor="middle" fill="var(--darkgray)" font-size="12" font-family="system-ui, -apple-system, sans-serif" font-weight="600">
  <tspan x="695" y="30">No broker</tspan>
  <tspan x="695" dy="15">approval</tspan>
  </text>
  <rect x="100" y="68" width="680" height="430" fill="none" stroke="var(--lightgray)" stroke-width="1"/>
  <line x1="270" y1="68" x2="270" y2="498" stroke="var(--lightgray)"/>
  <line x1="440" y1="68" x2="440" y2="498" stroke="var(--lightgray)"/>
  <line x1="610" y1="68" x2="610" y2="498" stroke="var(--lightgray)"/>
  <line x1="100" y1="300" x2="780" y2="300" stroke="var(--lightgray)"/>
<text x="16" y="180" text-anchor="start" fill="var(--dark)" font-size="13" font-family="system-ui, -apple-system, sans-serif" font-weight="600">
  <tspan x="16" y="180">Broker</tspan>
  </text>
<text x="16" y="390" text-anchor="start" fill="var(--dark)" font-size="13" font-family="system-ui, -apple-system, sans-serif" font-weight="600">
  <tspan x="16" y="390">Your</tspan>
  <tspan x="16" dy="16">client</tspan>
  </text>
<rect x="110" y="84" width="140" height="52" rx="9" fill="var(--highlight)" stroke="var(--secondary)" stroke-width="1.25"/><text x="180.0" y="105.6" text-anchor="middle" fill="var(--dark)" font-size="13" font-family="system-ui, -apple-system, sans-serif" font-weight="600">
  <tspan x="180.0" y="105.6">Webull Cloud MCP</tspan>
  </text>
<text x="180.0" y="125.19999999999999" text-anchor="middle" fill="var(--darkgray)" font-size="11" font-family="system-ui, -apple-system, sans-serif">
  <tspan x="180.0" y="125.19999999999999">confirm in the app</tspan>
  </text>
<rect x="110" y="146" width="140" height="72" rx="9" fill="var(--highlight)" stroke="var(--secondary)" stroke-width="1.25"/><text x="180.0" y="169.8" text-anchor="middle" fill="var(--dark)" font-size="13" font-family="system-ui, -apple-system, sans-serif" font-weight="600">
  <tspan x="180.0" y="169.8">Robinhood +</tspan>
  <tspan x="180.0" dy="16.2">Trade approvals</tspan>
  </text>
<text x="180.0" y="205.0" text-anchor="middle" fill="var(--darkgray)" font-size="11" font-family="system-ui, -apple-system, sans-serif">
  <tspan x="180.0" y="205.0">stacks with separate account</tspan>
  </text>
<rect x="280" y="130" width="140" height="64" rx="9" fill="var(--highlight)" stroke="var(--secondary)" stroke-width="1.25"/><text x="350.0" y="149.8" text-anchor="middle" fill="var(--dark)" font-size="13" font-family="system-ui, -apple-system, sans-serif" font-weight="600">
  <tspan x="350.0" y="149.8">Interactive Brokers</tspan>
  <tspan x="350.0" dy="16.2">AI Integration</tspan>
  </text>
<text x="350.0" y="185.0" text-anchor="middle" fill="var(--darkgray)" font-size="11" font-family="system-ui, -apple-system, sans-serif">
  <tspan x="350.0" y="185.0">default</tspan>
  </text>
<rect x="450" y="84" width="140" height="56" rx="9" fill="var(--highlight)" stroke="var(--secondary)" stroke-width="1.25"/><text x="520.0" y="107.6" text-anchor="middle" fill="var(--dark)" font-size="13" font-family="system-ui, -apple-system, sans-serif" font-weight="600">
  <tspan x="520.0" y="107.6">Robinhood</tspan>
  </text>
<text x="520.0" y="127.19999999999999" text-anchor="middle" fill="var(--darkgray)" font-size="11" font-family="system-ui, -apple-system, sans-serif">
  <tspan x="520.0" y="127.19999999999999">default · separate account</tspan>
  </text>
<rect x="450" y="152" width="140" height="56" rx="9" fill="var(--highlight)" stroke="var(--secondary)" stroke-width="1.25"/><text x="520.0" y="177.4" text-anchor="middle" fill="var(--dark)" font-size="13" font-family="system-ui, -apple-system, sans-serif" font-weight="600">
  <tspan x="520.0" y="177.4">Interactive Brokers</tspan>
  <tspan x="520.0" dy="16.2">AI Partition</tspan>
  </text>
<rect x="450" y="220" width="140" height="64" rx="9" fill="var(--light)" stroke="var(--secondary)" stroke-width="1.25" stroke-dasharray="5 4"/><text x="520.0" y="239.8" text-anchor="middle" fill="var(--dark)" font-size="13" font-family="system-ui, -apple-system, sans-serif" font-weight="600">
  <tspan x="520.0" y="239.8">Coinbase dedicated</tspan>
  <tspan x="520.0" dy="16.2">portfolio</tspan>
  </text>
<text x="520.0" y="275.0" text-anchor="middle" fill="var(--darkgray)" font-size="11" font-family="system-ui, -apple-system, sans-serif">
  <tspan x="520.0" y="275.0">optional · spot crypto only</tspan>
  </text>
  <circle cx="258" cy="182" r="9" fill="var(--light)" stroke="var(--secondary)" stroke-width="1.5"/>
<text x="258" y="186" text-anchor="middle" fill="var(--dark)" font-size="11" font-family="system-ui, -apple-system, sans-serif" font-weight="700">
  <tspan x="258" y="186">1</tspan>
  </text>
  <circle cx="598" cy="112" r="9" fill="var(--light)" stroke="var(--secondary)" stroke-width="1.5"/>
<text x="598" y="116" text-anchor="middle" fill="var(--dark)" font-size="11" font-family="system-ui, -apple-system, sans-serif" font-weight="700">
  <tspan x="598" y="116">1</tspan>
  </text>
  <circle cx="428" cy="162" r="9" fill="var(--light)" stroke="var(--secondary)" stroke-width="1.5"/>
<text x="428" y="166" text-anchor="middle" fill="var(--dark)" font-size="11" font-family="system-ui, -apple-system, sans-serif" font-weight="700">
  <tspan x="428" y="166">2</tspan>
  </text>
  <circle cx="598" cy="180" r="9" fill="var(--light)" stroke="var(--secondary)" stroke-width="1.5"/>
<text x="598" y="184" text-anchor="middle" fill="var(--dark)" font-size="11" font-family="system-ui, -apple-system, sans-serif" font-weight="700">
  <tspan x="598" y="184">2</tspan>
  </text>
<text x="695" y="190" text-anchor="middle" fill="var(--gray)" font-size="18" font-family="system-ui, -apple-system, sans-serif">
  <tspan x="695" y="190">—</tspan>
  </text>
<rect x="110" y="324" width="140" height="80" rx="9" fill="var(--highlight)" stroke="var(--secondary)" stroke-width="1.25"/><text x="180.0" y="353.0" text-anchor="middle" fill="var(--dark)" font-size="13" font-family="system-ui, -apple-system, sans-serif" font-weight="600">
  <tspan x="180.0" y="353.0">Coinbase per-order</tspan>
  </text>
<text x="180.0" y="372.6" text-anchor="middle" fill="var(--darkgray)" font-size="11" font-family="system-ui, -apple-system, sans-serif">
  <tspan x="180.0" y="372.6">depends on the client</tspan>
  <tspan x="180.0" dy="13.8">ChatGPT shows cards</tspan>
  </text>
<text x="355" y="400" text-anchor="middle" fill="var(--gray)" font-size="18" font-family="system-ui, -apple-system, sans-serif">
  <tspan x="355" y="400">—</tspan>
  </text>
<text x="525" y="400" text-anchor="middle" fill="var(--gray)" font-size="18" font-family="system-ui, -apple-system, sans-serif">
  <tspan x="525" y="400">—</tspan>
  </text>
<rect x="620" y="324" width="150" height="56" rx="9" fill="var(--highlight)" stroke="var(--secondary)" stroke-width="1.25"/><text x="695.0" y="347.6" text-anchor="middle" fill="var(--dark)" font-size="13" font-family="system-ui, -apple-system, sans-serif" font-weight="600">
  <tspan x="695.0" y="347.6">Alpaca</tspan>
  </text>
<text x="695.0" y="367.20000000000005" text-anchor="middle" fill="var(--darkgray)" font-size="11" font-family="system-ui, -apple-system, sans-serif">
  <tspan x="695.0" y="367.20000000000005">no broker-side approval</tspan>
  </text>
<rect x="620" y="392" width="150" height="64" rx="9" fill="var(--highlight)" stroke="var(--secondary)" stroke-width="1.25"/><text x="695.0" y="411.8" text-anchor="middle" fill="var(--dark)" font-size="13" font-family="system-ui, -apple-system, sans-serif" font-weight="600">
  <tspan x="695.0" y="411.8">Webull local</tspan>
  <tspan x="695.0" dy="16.2">OpenAPI MCP</tspan>
  </text>
<text x="695.0" y="447.0" text-anchor="middle" fill="var(--darkgray)" font-size="11" font-family="system-ui, -apple-system, sans-serif">
  <tspan x="695.0" y="447.0">your server enforces limits</tspan>
  </text>
  <circle cx="128" cy="538" r="9" fill="var(--light)" stroke="var(--secondary)" stroke-width="1.5"/>
<text x="128" y="542" text-anchor="middle" fill="var(--dark)" font-size="11" font-family="system-ui, -apple-system, sans-serif" font-weight="700">
  <tspan x="128" y="542">1</tspan>
  </text>
  <circle cx="150" cy="538" r="9" fill="var(--light)" stroke="var(--secondary)" stroke-width="1.5"/>
<text x="150" y="542" text-anchor="middle" fill="var(--dark)" font-size="11" font-family="system-ui, -apple-system, sans-serif" font-weight="700">
  <tspan x="150" y="542">2</tspan>
  </text>
<text x="166" y="542" text-anchor="start" fill="var(--darkgray)" font-size="12" font-family="system-ui, -apple-system, sans-serif">
  <tspan x="166" y="542">Models that stack (same number)</tspan>
  </text>
  <rect x="430" y="528" width="28" height="16" rx="4" fill="var(--light)" stroke="var(--secondary)" stroke-width="1.25" stroke-dasharray="4 3"/>
<text x="464" y="542" text-anchor="start" fill="var(--darkgray)" font-size="12" font-family="system-ui, -apple-system, sans-serif">
  <tspan x="464" y="542">Optional, not a default path</tspan>
  </text>
</svg>
<figcaption>Cards that share a stack number are models that stack. A dashed card is optional, not a default path. A dash means the wiki does not place a launch broker there.</figcaption>
</figure>

<figure class="afr-cheatsheet-visual afr-cheatsheet-visual--mobile">
<svg role="img" viewBox="0 0 360 1180" xmlns="http://www.w3.org/2000/svg" aria-labelledby="am-m-title am-m-desc">
  <title id="am-m-title">Approval models spectrum for the five launch brokers</title>
  <desc id="am-m-desc">A two-axis chart. Across: who says yes, from you approve each order, to draft then you submit, to a funded partition or separate account, to no broker approval. Up: who enforces it, the broker or your client. Robinhood sits in a separate account and, when Trade approvals are on, also in you approve each order, both enforced by the broker. Interactive Brokers starts at draft then you submit and, for Autonomous Trading, uses a funded AI Partition, both enforced by the broker. Webull Cloud MCP is you approve each order, enforced by the broker. Webull local OpenAPI MCP and Alpaca are no broker approval, enforced by your client or server. Coinbase per-order approval depends on the client. Coinbase's dedicated portfolio is an optional separate account, enforced by the broker.</desc>
  <rect width="360" height="1180" fill="var(--light)"/>
<text x="16" y="28" text-anchor="start" fill="var(--darkgray)" font-size="12" font-family="system-ui, -apple-system, sans-serif" font-weight="600">
  <tspan x="16" y="28">Who enforces it</tspan>
  </text>
  <rect x="12" y="44" width="336" height="28" rx="6" fill="var(--highlight)"/>
<text x="180" y="63" text-anchor="middle" fill="var(--dark)" font-size="13" font-family="system-ui, -apple-system, sans-serif" font-weight="600">
  <tspan x="180" y="63">Broker</tspan>
  </text>
<text x="16" y="96" text-anchor="start" fill="var(--darkgray)" font-size="12" font-family="system-ui, -apple-system, sans-serif" font-weight="600">
  <tspan x="16" y="96">You approve each order</tspan>
  </text>
<rect x="16" y="106" width="328" height="48" rx="9" fill="var(--highlight)" stroke="var(--secondary)" stroke-width="1.25"/><text x="180.0" y="125.6" text-anchor="middle" fill="var(--dark)" font-size="13" font-family="system-ui, -apple-system, sans-serif" font-weight="600">
  <tspan x="180.0" y="125.6">Webull Cloud MCP</tspan>
  </text>
<text x="180.0" y="145.2" text-anchor="middle" fill="var(--darkgray)" font-size="11" font-family="system-ui, -apple-system, sans-serif">
  <tspan x="180.0" y="145.2">confirm in the app</tspan>
  </text>
<rect x="16" y="162" width="328" height="56" rx="9" fill="var(--highlight)" stroke="var(--secondary)" stroke-width="1.25"/><text x="180.0" y="185.6" text-anchor="middle" fill="var(--dark)" font-size="13" font-family="system-ui, -apple-system, sans-serif" font-weight="600">
  <tspan x="180.0" y="185.6">Robinhood + Trade approvals</tspan>
  </text>
<text x="180.0" y="205.2" text-anchor="middle" fill="var(--darkgray)" font-size="11" font-family="system-ui, -apple-system, sans-serif">
  <tspan x="180.0" y="205.2">stacks with the separate account</tspan>
  </text>
<text x="16" y="244" text-anchor="start" fill="var(--darkgray)" font-size="12" font-family="system-ui, -apple-system, sans-serif" font-weight="600">
  <tspan x="16" y="244">Draft, then you submit</tspan>
  </text>
<rect x="16" y="254" width="328" height="56" rx="9" fill="var(--highlight)" stroke="var(--secondary)" stroke-width="1.25"/><text x="180.0" y="277.6" text-anchor="middle" fill="var(--dark)" font-size="13" font-family="system-ui, -apple-system, sans-serif" font-weight="600">
  <tspan x="180.0" y="277.6">Interactive Brokers AI Integration</tspan>
  </text>
<text x="180.0" y="297.20000000000005" text-anchor="middle" fill="var(--darkgray)" font-size="11" font-family="system-ui, -apple-system, sans-serif">
  <tspan x="180.0" y="297.20000000000005">default</tspan>
  </text>
<text x="16" y="356" text-anchor="start" fill="var(--darkgray)" font-size="12" font-family="system-ui, -apple-system, sans-serif" font-weight="600">
  <tspan x="16" y="356">Funded partition or separate account</tspan>
  </text>
<rect x="16" y="366" width="328" height="48" rx="9" fill="var(--highlight)" stroke="var(--secondary)" stroke-width="1.25"/><text x="180.0" y="385.6" text-anchor="middle" fill="var(--dark)" font-size="13" font-family="system-ui, -apple-system, sans-serif" font-weight="600">
  <tspan x="180.0" y="385.6">Robinhood</tspan>
  </text>
<text x="180.0" y="405.20000000000005" text-anchor="middle" fill="var(--darkgray)" font-size="11" font-family="system-ui, -apple-system, sans-serif">
  <tspan x="180.0" y="405.20000000000005">default · separate agentic account</tspan>
  </text>
<rect x="16" y="422" width="328" height="48" rx="9" fill="var(--highlight)" stroke="var(--secondary)" stroke-width="1.25"/><text x="180.0" y="451.2" text-anchor="middle" fill="var(--dark)" font-size="13" font-family="system-ui, -apple-system, sans-serif" font-weight="600">
  <tspan x="180.0" y="451.2">Interactive Brokers AI Partition</tspan>
  </text>
<rect x="16" y="478" width="328" height="56" rx="9" fill="var(--light)" stroke="var(--secondary)" stroke-width="1.25" stroke-dasharray="5 4"/><text x="180.0" y="501.6" text-anchor="middle" fill="var(--dark)" font-size="13" font-family="system-ui, -apple-system, sans-serif" font-weight="600">
  <tspan x="180.0" y="501.6">Coinbase dedicated portfolio</tspan>
  </text>
<text x="180.0" y="521.2" text-anchor="middle" fill="var(--darkgray)" font-size="11" font-family="system-ui, -apple-system, sans-serif">
  <tspan x="180.0" y="521.2">optional · spot crypto only</tspan>
  </text>
  <circle cx="32" cy="190" r="9" fill="var(--light)" stroke="var(--secondary)" stroke-width="1.5"/>
<text x="32" y="194" text-anchor="middle" fill="var(--dark)" font-size="11" font-family="system-ui, -apple-system, sans-serif" font-weight="700">
  <tspan x="32" y="194">1</tspan>
  </text>
  <circle cx="32" cy="282" r="9" fill="var(--light)" stroke="var(--secondary)" stroke-width="1.5"/>
<text x="32" y="286" text-anchor="middle" fill="var(--dark)" font-size="11" font-family="system-ui, -apple-system, sans-serif" font-weight="700">
  <tspan x="32" y="286">2</tspan>
  </text>
  <circle cx="32" cy="390" r="9" fill="var(--light)" stroke="var(--secondary)" stroke-width="1.5"/>
<text x="32" y="394" text-anchor="middle" fill="var(--dark)" font-size="11" font-family="system-ui, -apple-system, sans-serif" font-weight="700">
  <tspan x="32" y="394">1</tspan>
  </text>
  <circle cx="32" cy="446" r="9" fill="var(--light)" stroke="var(--secondary)" stroke-width="1.5"/>
<text x="32" y="450" text-anchor="middle" fill="var(--dark)" font-size="11" font-family="system-ui, -apple-system, sans-serif" font-weight="700">
  <tspan x="32" y="450">2</tspan>
  </text>
<text x="16" y="556" text-anchor="start" fill="var(--darkgray)" font-size="12" font-family="system-ui, -apple-system, sans-serif" font-weight="600">
  <tspan x="16" y="556">No broker approval</tspan>
  </text>
<text x="180" y="582" text-anchor="middle" fill="var(--gray)" font-size="18" font-family="system-ui, -apple-system, sans-serif">
  <tspan x="180" y="582">—</tspan>
  </text>
  <rect x="12" y="610" width="336" height="28" rx="6" fill="var(--highlight)"/>
<text x="180" y="629" text-anchor="middle" fill="var(--dark)" font-size="13" font-family="system-ui, -apple-system, sans-serif" font-weight="600">
  <tspan x="180" y="629">Your client</tspan>
  </text>
<text x="16" y="662" text-anchor="start" fill="var(--darkgray)" font-size="12" font-family="system-ui, -apple-system, sans-serif" font-weight="600">
  <tspan x="16" y="662">You approve each order</tspan>
  </text>
<rect x="16" y="672" width="328" height="64" rx="9" fill="var(--highlight)" stroke="var(--secondary)" stroke-width="1.25"/><text x="180.0" y="693.0" text-anchor="middle" fill="var(--dark)" font-size="13" font-family="system-ui, -apple-system, sans-serif" font-weight="600">
  <tspan x="180.0" y="693.0">Coinbase per-order</tspan>
  </text>
<text x="180.0" y="712.6" text-anchor="middle" fill="var(--darkgray)" font-size="11" font-family="system-ui, -apple-system, sans-serif">
  <tspan x="180.0" y="712.6">depends on the client</tspan>
  <tspan x="180.0" dy="13.8">ChatGPT shows confirmation cards</tspan>
  </text>
<text x="16" y="758" text-anchor="start" fill="var(--darkgray)" font-size="12" font-family="system-ui, -apple-system, sans-serif" font-weight="600">
  <tspan x="16" y="758">Draft, then you submit</tspan>
  </text>
<text x="180" y="784" text-anchor="middle" fill="var(--gray)" font-size="18" font-family="system-ui, -apple-system, sans-serif">
  <tspan x="180" y="784">—</tspan>
  </text>
<text x="16" y="814" text-anchor="start" fill="var(--darkgray)" font-size="12" font-family="system-ui, -apple-system, sans-serif" font-weight="600">
  <tspan x="16" y="814">Funded partition or separate account</tspan>
  </text>
<text x="180" y="840" text-anchor="middle" fill="var(--gray)" font-size="18" font-family="system-ui, -apple-system, sans-serif">
  <tspan x="180" y="840">—</tspan>
  </text>
<text x="16" y="870" text-anchor="start" fill="var(--darkgray)" font-size="12" font-family="system-ui, -apple-system, sans-serif" font-weight="600">
  <tspan x="16" y="870">No broker approval</tspan>
  </text>
<rect x="16" y="880" width="328" height="48" rx="9" fill="var(--highlight)" stroke="var(--secondary)" stroke-width="1.25"/><text x="180.0" y="899.6" text-anchor="middle" fill="var(--dark)" font-size="13" font-family="system-ui, -apple-system, sans-serif" font-weight="600">
  <tspan x="180.0" y="899.6">Alpaca</tspan>
  </text>
<text x="180.0" y="919.2" text-anchor="middle" fill="var(--darkgray)" font-size="11" font-family="system-ui, -apple-system, sans-serif">
  <tspan x="180.0" y="919.2">no broker-side approval</tspan>
  </text>
<rect x="16" y="936" width="328" height="56" rx="9" fill="var(--highlight)" stroke="var(--secondary)" stroke-width="1.25"/><text x="180.0" y="959.6" text-anchor="middle" fill="var(--dark)" font-size="13" font-family="system-ui, -apple-system, sans-serif" font-weight="600">
  <tspan x="180.0" y="959.6">Webull local OpenAPI MCP</tspan>
  </text>
<text x="180.0" y="979.2" text-anchor="middle" fill="var(--darkgray)" font-size="11" font-family="system-ui, -apple-system, sans-serif">
  <tspan x="180.0" y="979.2">your server enforces limits</tspan>
  </text>
  <line x1="16" y1="1016" x2="344" y2="1016" stroke="var(--lightgray)"/>
  <circle cx="32" cy="1048" r="9" fill="var(--light)" stroke="var(--secondary)" stroke-width="1.5"/>
<text x="32" y="1052" text-anchor="middle" fill="var(--dark)" font-size="11" font-family="system-ui, -apple-system, sans-serif" font-weight="700">
  <tspan x="32" y="1052">1</tspan>
  </text>
  <circle cx="54" cy="1048" r="9" fill="var(--light)" stroke="var(--secondary)" stroke-width="1.5"/>
<text x="54" y="1052" text-anchor="middle" fill="var(--dark)" font-size="11" font-family="system-ui, -apple-system, sans-serif" font-weight="700">
  <tspan x="54" y="1052">2</tspan>
  </text>
<text x="70" y="1052" text-anchor="start" fill="var(--darkgray)" font-size="12" font-family="system-ui, -apple-system, sans-serif">
  <tspan x="70" y="1052">Models that stack (same number)</tspan>
  </text>
  <rect x="24" y="1078" width="28" height="16" rx="4" fill="var(--light)" stroke="var(--secondary)" stroke-width="1.25" stroke-dasharray="4 3"/>
<text x="60" y="1091" text-anchor="start" fill="var(--darkgray)" font-size="12" font-family="system-ui, -apple-system, sans-serif">
  <tspan x="60" y="1091">Optional, not a default path</tspan>
  </text>
<text x="16" y="1130" text-anchor="start" fill="var(--gray)" font-size="11" font-family="system-ui, -apple-system, sans-serif">
  <tspan x="16" y="1130">A dash means the wiki does not place a launch broker there.</tspan>
  </text>
</svg>
<figcaption>Cards that share a stack number are models that stack. A dashed card is optional, not a default path. A dash means the wiki does not place a launch broker there.</figcaption>
</figure>

<details class="afr-cheatsheet-sources">
<summary>Sources and full table</summary>

| Who enforces | You approve each order | Draft, then you submit | Funded partition or separate account | No broker approval | Sources |
|---|---|---|---|---|---|
| Broker | [Webull](../providers/webull.md) Cloud MCP: you confirm each trade in the Webull app. [Robinhood](../providers/robinhood.md) with Trade approvals on, which stacks with the separate account. | [Interactive Brokers](../providers/interactive-brokers.md) AI Integration (default): you review and submit every instruction. A track record here is required before the AI Partition opens. | Robinhood (default): the agent trades in a separate agentic account, with Trade approvals off. Interactive Brokers Autonomous Trading: a funded [AI Partition](ai-partition.md). [Coinbase](../providers/coinbase.md) optional dedicated portfolio (spot crypto only); Coinbase also enforces limits on trade size, 24-hour volume and loss (auto-stop). Coinbase's default path is the portfolios you pick at sign-in, which can include the main account. | — | [^wb-07][^rh-04][^rh-01][^ib-01][^ib-07][^ib-06][^cb-03][^cb-07][^cb-10] |
| Your client | Coinbase: per-order approval depends on the client. The official ChatGPT plugin shows Coinbase confirmation cards. | — | — | [Alpaca](../providers/alpaca.md): no broker-side approval documented. Webull local OpenAPI MCP: direct orders with local limits enforced by your server. | [^cb-01][^cb-09][^al-05][^al-03][^wb-03] |

</details>

## Approvals when an agent shops

The chart above is about trades at a broker. Paying a merchant uses a different set of limits and approvals. Outside the broker chart, a shopper can also set limits and approvals in a merchant [Agent Profile](../glossary.md#agent-profile), as Walmart describes for its [Agent Gateway](../glossary.md#agent-gateway-walmart).[^wm-02] The UK's Financial Conduct Authority tells consumers to consider whether they want to consent to every transaction, set limits, or let decisions be made for them.[^fc-02] In [Tasks in Gemini](../personal-money/gemini-tasks.md), you can set a hard spending cap, and Gemini is designed to ask for confirmation or pre-approval before clicking "Buy," unless you set a routine action to "Always allow".[^gg-04] See [Meta Muse](../personal-money/meta-muse.md#where-can-muse-shop) and [Mandates and data access](../rails/mandates-and-data-access.md#what-have-a-regulator-and-two-banks-said-about-agent-authority). Deutsche Bundesbank's September 2026 Monthly Report says it may be necessary to calibrate an agent's mandate or level of autonomy based on the degree of human involvement, and that escalation mechanisms that trigger human review or intervention in the event of unusual constellations of data could likewise be needed.[^bb-01]

Two newer shopping examples put the approval outside the agent. With TrueLayer's Pay by Bank pilot, the customer's bank enforces the spending limit and the customer authorises in the bank app.[^tl-01] With AWS AgentCore checkout, every charge needs the buyer's approval of the exact items and total, kept as a signed record the agent can't change.[^aw-04]

Coinbase's Wallet MCP offers both styles for a crypto wallet. Connect your main wallet and you sign every transaction yourself through an approval link. Turn on a separate agent wallet instead and the agent can act on its own within a daily US-dollar limit you save, with no access to your main wallet.[^cb-15] See [Coinbase](../providers/coinbase.md#what-is-coinbase-wallet-mcp). Paymove, a payment company registered in Poland, says that when an AI assistant sells and takes payments in a chat, the customer approves every payment in their banking app and the payment code never goes into the chat.[^pv-03] These are Paymove's own claims, and which banks and countries support it is unknown. See [paymove](../payments/paymove.md#what-did-paymove-launch-on-26-november-2026). The UK's Financial Conduct Authority says agents should get consent before a payment, confirming key details such as the amount and payee, and lists letting an agent complete higher-risk transactions without active approval as an area for improvement.[^fc-04]

December examples show how far apart the approaches are:

- **A threshold instead of each purchase.** With a Link balance, the customer sets an amount for each agent. Below it the agent spends without asking; above it the customer approves in Link.[^sp-09] See [Link wallet for agents](../payments/link-wallet-for-agents.md#can-an-agent-spend-from-link-without-asking-each-time).
- **Approval in the bank.** helloBill's assistant asks before paying a household bill, and the customer approves each payment in their own bank through GoCardless.[^gc-04] See [GoCardless agentic payments](../payments/gocardless.md#can-a-consumer-app-use-it-to-pay-bills).
- **The card program's own rules.** Lithic, a company that runs card programs for other firms, says Visa checks each agent purchase against the limits set for it, and the card program can add its own rules.[^li-02] Lithic's blog says tokens and mandates record what an agent was told to do but do not stop it, so its rules decline purchases outside policy before they settle.[^li-01] These are Lithic's own claims. See [Visa Intelligent Commerce](../payments/visa-intelligent-commerce.md#who-says-they-work-with-it).
- **Asking before each purchase.** Meta says Muse, now also in the EU, asks before making a purchase and cannot see card details. In Germany it can pay with PayPal, where PayPal Buyer Protection covers eligible purchases if its conditions are met.[^mm-06][^mm-05] See [Meta Muse](../personal-money/meta-muse.md#how-does-muse-pay-for-things).
- **Not always asking first.** Anthropic says Claude Duet, out of research preview since 2026-12-10, is built to check before a purchase but won't always ask first, for example when it runs a scheduled task.[^cl-07] See [Claude Duet](../personal-money/claude-duet.md#what-do-you-control).
- **Spending limits per service.** With Stripe Provisioning in Claude Duet, the business approves paid services and can set a spending limit for each provider.[^sp-12] See [Stripe in Claude Duet](../payments/stripe.md#stripe-in-claude-duet).
- **Approval in the bank's own app.** LHV's assistant prepares a payment or an investment order, and the customer confirms each one in the LHV app or internet bank. Each proposal expires.[^lh-01] See [LHV AI](../personal-money/lhv.md).
- **A pre-approved amount for later.** With AWS's AgentCore payments, a shopper can pre-approve purchases up to a set amount so the merchant can charge later without asking again, with Stripe only at launch. AgentCore signs a record of what the shopper agreed to.[^aw-06] See [AgentCore payments](../payments/agentcore-payments.md#how-does-checkout-for-shopping-agents-work).
- **A prepaid balance and caps.** The OneBank AI Card, a virtual prepaid card for AI agents in Japan, lets the agent spend only what the customer loaded, up to ¥100,000, and the customer can set caps per purchase, per day and per month. Smartbank warns that at shops where the final amount is settled later, a payment can rarely go past the balance or a cap.[^ob-01][^ob-02] See [OneBank AI Card](../personal-money/onebank-ai-card.md).
- **Limits set at the bank.** Emirates NBD's Agentic Control Centre in the ENBD X app lets cardholders review and manage AI agents connected to their cards, set monthly spending and individual transaction limits, and monitor purchases made on their behalf.[^en-01] See [Banks and outside agents](../personal-money/banks-and-outside-agents.md#what-do-banks-offer-their-own-customers-for-ai-tools).
- **Confirming trades in the bank's app (news report).** Valor International reports that with Safra's Agentic Trader in Brazil, no order is executed automatically and every transaction must be confirmed on internet banking or in the mobile app.[^sf-01] See [Safra](../providers/safra.md).
- **Buying when a price hits.** Google says its new Gemini agent can monitor for deals and check out with Google Pay when a promo hits, and that you confirm important actions such as purchases with a quick voice or 1-tap approval. Purchase limits are unknown.[^gg-06] See [Tasks in Gemini](../personal-money/gemini-tasks.md#what-about-the-new-gemini-agent).
- **A one-time credential and approval of every payment.** Pine Labs says that with Staq Wallet in India the agent gets a one-time credential for the exact amount of each purchase, which expires in minutes, within a limit set for that agent, and the customer approves every payment in the app. It is on a waitlist.[^pl-01] See [Pine Labs Staq Wallet](../personal-money/pine-labs-staq-wallet.md).
- **Approvals within limits on Mastercard.** Prava says its API lets AI apps make Mastercard Agent Pay payments with every purchase approved by the user and kept within limits the user sets, including merchant, amount, frequency and duration.[^pr-01] See [Mastercard Agent Pay](../payments/mastercard-agent-pay.md#who-says-they-work-with-it).
- **A saved approval with a limit and an end date.** MoneyHash says its Agentic Consent lets a customer approve a purchase once, for now or for later, set the spending limit and how long the approval lasts, and every payment is checked against it. It is in early access for selected enterprise merchants.[^mh-01] See [Which merchants block AI shopping agents?](../payments/merchants-and-outside-agents.md#can-merchants-let-agents-check-out)
- **The agent builds the order, the merchant keeps checkout.** At Sweetgreen, the assistant builds the order and the customer signs in, applies rewards and pays in Sweetgreen's own app or site.[^sw-01][^qs-01] See [Which merchants block AI shopping agents?](../payments/merchants-and-outside-agents.md#can-merchants-let-agents-check-out)
- **An authorization credential with limits (China UnionPay).** Under UnionPay's APOP framework, the user's stated intent is transcribed into a read-only credential that the wallet side confirms and signs, carrying the amount cap, allowed merchants and a time window; every payment is compared against it before it starts, and anything outside it is blocked. Changing the credential needs a new user signature.[^uy-01][^uy-02] Details: [China UnionPay APOP](../payments/unionpay-apop.md#how-authorization-works).
- **A trading key that cannot move money (Parchment).** Parchment's agent key is granted by the wallet for 30 days by default, up to 365, and can open, close and cancel orders and set take-profit and stop-loss, but can never withdraw or deposit; renewing takes a new wallet signature.[^pc-01] See [Remote MCP with OAuth](../rails/remote-mcp-oauth.md#what-does-parchments-trading-mcp-server-do).

## Sources

[^rh-04]: [Trading with your agent - Robinhood](../sources/rh-04.md). Robinhood, official, retrieved 2026-12-07.
[^rh-01]: [Onboarding an external agent - Robinhood](../sources/rh-01.md). Robinhood, official, retrieved 2026-11-19.
[^ib-06]: [AI-Powered Portfolio Analysis & Trading Tools (IBKR AI Integrations)](../sources/ib-06.md). Interactive Brokers, official, retrieved 2026-11-12.
[^cb-01]: [Coinbase MCP - Coinbase Developer Documentation](../sources/cb-01.md). Coinbase Developer Platform, official, retrieved 2026-11-12.
[^wb-07]: [Webull Expands Cloud MCP to Enable AI-Powered Trading Without Coding or Installation](../sources/wb-07.md). Webull / PR Newswire, official, retrieved 2026-11-12.
[^ib-01]: [Interactive Brokers AI Hub](../sources/ib-01.md). Interactive Brokers, official, retrieved 2026-11-12.
[^ib-07]: [AI Instructions](../sources/ib-07.md). IBKR Guides, official, retrieved 2026-11-12.
[^cb-03]: [Coinbase for Agents setup skill (skill.md)](../sources/cb-03.md). Coinbase Developer Platform, official, retrieved 2026-11-12.
[^cb-07]: [Coinbase for Agents: Your AI Agent Can Now Trade and Pay with Coinbase](../sources/cb-07.md). Coinbase, official, retrieved 2026-11-12.
[^cb-10]: [Coinbase for Agents introduces new Agent Controls](../sources/cb-10.md). Coinbase, official, retrieved 2026-11-18.
[^cb-09]: [Coinbase MCP - Coinbase Developer Documentation](../sources/cb-09.md). Coinbase Developer Platform, official, retrieved 2026-11-19.
[^al-05]: [GitHub - alpacahq/cli: CLI for Trading API · GitHub](../sources/al-05.md). Alpaca (GitHub), official, retrieved 2026-11-12.
[^al-03]: [GitHub - alpacahq/agentic: Multi-platform plugin marketplace for Alpaca APIs · GitHub](../sources/al-03.md). Alpaca (GitHub), official, retrieved 2026-11-19.
[^wb-03]: [GitHub - webull-inc/webull-openapi-mcp: Webull OpenAPI MCP · GitHub](../sources/wb-03.md). Webull (GitHub), official, retrieved 2026-11-19.
[^wm-02]: [Making It Possible for Agents to Shop on Behalf of Customers](../sources/wm-02.md). Walmart, official, retrieved 2026-11-25.
[^fc-02]: [Using AI agents](../sources/fc-02.md). Financial Conduct Authority, official, retrieved 2026-11-25.
[^gg-04]: [Put Gemini to work for you](../sources/gg-04.md). Google, official, retrieved 2026-11-27.
[^bb-01]: [Agentic payments: when payments learn to think](../sources/bb-01.md). Deutsche Bundesbank, official, retrieved 2026-11-29.
[^tl-01]: [Papa Johns and TrueLayer complete UK’s first agentic Pay by Bank payment](../sources/tl-01.md). TrueLayer, official, retrieved 2026-11-30.
[^aw-04]: [Amazon Bedrock AgentCore payments now supports agentic e-commerce](../sources/aw-04.md). Amazon Web Services, official, retrieved 2026-11-30.
[^cb-15]: [Wallet MCP (Coinbase Developer Documentation)](../sources/cb-15.md). Coinbase Developer Platform, official, retrieved 2026-12-04.
[^pv-03]: [Paymove Agentic Commerce launch: what we showed on 26 November 2026](../sources/pv-03.md). Paymove, official, retrieved 2026-12-07.
[^fc-04]: [Personal AI agents: good practice and areas for improvement](../sources/fc-04.md). Financial Conduct Authority, official, retrieved 2026-12-04.
[^sp-09]: [Pay with a Link balance - Stripe Documentation](../sources/sp-09.md). Stripe Docs, official, retrieved 2026-12-09.
[^gc-04]: [GoCardless brings agentic payments to UK household bills in partnership with AI startup helloBill](../sources/gc-04.md). GoCardless, official, retrieved 2026-12-09.
[^li-02]: [Lithic Enables AI Agent Payments Powered by Visa Intelligent Commerce (Business Wire, via Yahoo Finance)](../sources/li-02.md). Lithic (Business Wire release, syndicated on Yahoo Finance), official, retrieved 2026-12-09.
[^li-01]: [Meet Lithic Strata: Layered Controls for Agent Payments](../sources/li-01.md). Lithic, official, retrieved 2026-12-09.
[^mm-06]: [Meet Muse, Your Personal AI Agent, Now in the EU](../sources/mm-06.md). Meta (Newsroom), official, retrieved 2026-12-09.
[^mm-05]: [Muse startet in Deutschland: der persönliche KI-Agent, den du steuerst](../sources/mm-05.md). Meta (German newsroom), official, retrieved 2026-12-09.
[^cl-07]: [Claude Duet is out of research preview](../sources/cl-07.md). Anthropic (Claude changelog), official, retrieved 2026-12-11.
[^sp-12]: [Launch and grow your business faster with Stripe in Claude Duet](../sources/sp-12.md). Stripe, official, retrieved 2026-12-11.
[^lh-01]: [LHV launches agentic payments and investing](../sources/lh-01.md). LHV, official, retrieved 2026-12-11.
[^aw-06]: [AgentCore payments now supports agentic commerce, with Stripe, PayPal and Amazon Pay](../sources/aw-06.md). Amazon Web Services (AWS Machine Learning Blog), official, retrieved 2026-12-11.
[^ob-01]: [ワンバンク、日本初のAIエージェント専用 プリペイドカード「AIカード」を提供開始 (OneBank launches "AI Card", a prepaid card for AI agents)](../sources/ob-01.md). Smartbank, official, retrieved 2026-12-15.
[^ob-02]: [AIに買い物を頼むときに使える「AIカード」が登場しました (OneBank notice: the AI Card)](../sources/ob-02.md). OneBank (Smartbank), official, retrieved 2026-12-15.
[^en-01]: [Emirates NBD becomes first bank in the region to launch agentic commerce capabilities and payment passkeys](../sources/en-01.md). Emirates NBD, official, retrieved 2026-12-15.
[^sf-01]: [Safra lets clients connect their AI agents to its trading platform](../sources/sf-01.md). Valor International, third-party, retrieved 2026-12-15.
[^gg-06]: [Meet the new Gemini agent, built to stay steps ahead](../sources/gg-06.md). Google (The Keyword), official, retrieved 2026-12-17.
[^pl-01]: [Introducing Pine Labs Staq Wallet: Let AI agents pay, while you stay in control](../sources/pl-01.md). Pine Labs, official, retrieved 2026-12-17.
[^pr-01]: [Prava Integrates Mastercard Agent Pay and Verifiable Intent to Enable Trusted, User-Authorized Payments With AI Agents](../sources/pr-01.md). Prava (via EIN Presswire), official, retrieved 2026-12-17.
[^mh-01]: [MoneyHash Launches a-stream, the Infrastructure Connecting Businesses to Every AI Agent](../sources/mh-01.md). MoneyHash (via Newswire.com), official, retrieved 2026-12-17.
[^sw-01]: [Order sweetgreen in ChatGPT, Claude, and Muse](../sources/sw-01.md). Sweetgreen, official, retrieved 2026-12-17.
[^qs-01]: [Sweetgreen customers can now order through Muse](../sources/qs-01.md). QSR Magazine, third-party, retrieved 2026-12-17.
[^uy-01]: [中国银联正式启动智能体支付开放合作计划 (China UnionPay officially launches its agentic payment open cooperation plan)](../sources/uy-01.md). China UnionPay (中国银联), official, retrieved 2026-12-25.
[^uy-02]: [让 AI 的每一次行动都能被识别、授权、追溯与查验 (KYA: making every AI action identifiable, authorizable, traceable and verifiable)](../sources/uy-02.md). China UnionPay (中国银联), official, retrieved 2026-12-25.
[^pc-01]: [MCP server for AI agents (Parchment developer docs)](../sources/pc-01.md). Parchment (docs.parchment.trade), official, retrieved 2026-12-25.

---

<!-- footer: generated by afr footer; do not edit -->
[Suggest a correction](https://github.com/edyavno/eds-agentic-finance-rails/issues/new?title=Correction%3A%20approval-models%2FREADME.md&body=Page%3A%20approval-models%2FREADME.md%0A%0AWhat%20is%20wrong%3A%0A%0AWhat%20is%20right%3A%0A%0ASource%20link%20%28official%20page%20preferred%29%3A%0A) (opens a GitHub issue)
