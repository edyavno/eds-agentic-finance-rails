---
type: payment
title: China UnionPay APOP and KYA
summary: China UnionPay opened its agentic payment framework (APOP) to partners on 2026-12-21. Its KYA centre gives each AI agent a checkable identity, an authorization credential with limits, and a record of every step.
page_status: current
last_verified: '2026-12-25'
---

# China UnionPay APOP and KYA

Context: [shopping and merchant payments](../glossary.md#shopping-and-merchant-payments)

China UnionPay, China's card network, officially launched its agentic payment open cooperation plan on 2026-12-21.[^uy-01] The plan is built on its agentic payment open protocol framework, which UnionPay calls [APOP](../glossary.md#apop).[^uy-01] A third-party English summary describes the step as moving APOP from standard setting and single-project technical checks into commercial rollout.[^uy-03]

## What APOP opens up

UnionPay says it is opening its existing agentic payment service capabilities in two areas: payment services and commercial interconnection, including authorization management and transaction processing.[^uy-01]

## The six core services

UnionPay describes six core services as the safety base for agent payments:[^uy-01]

- **Agent identity.** A financial-grade identity service gives every agent a verifiable financial-grade identity.[^uy-01]
- **Commercial gateway.** A gateway service matches each instruction an agent sends to the right merchant service, so one standard connection is reused by many parties.[^uy-01]
- **Resource discovery.** Merchant and benefit services are turned into machine-readable resources an agent can find, compare and call.[^uy-01]
- **Intent records.** The user's structured transaction intent is stored and fixed, so the whole chain can be traced and reviewed later.[^uy-01]
- **User authorization.** The amount limit, allowed merchants and a time window are written into an authorization credential, and transactions outside them are blocked in real time.[^uy-01]
- **Network upgrade.** Agent transactions pass across the whole chain transparently, so issuers can see and control them.[^uy-01]

A third-party English summary lists the same six services, and says the network upgrades should let card issuers see and control agent-initiated transactions.[^uy-03]

## KYA: an identity for each agent

At the centre is [Know Your Agent](../glossary.md#know-your-agent-kya) (KYA), a financial-grade certification centre for agents. UnionPay describes it as giving every agent a trusted "ID card" that ties what the agent does to a natural person or an institution that can take responsibility.[^uy-02]

- **One identity, three elements.** An institution code, an AgentID and a digital certificate are bound together as one identity.[^uy-02]
- **Checked at registration.** Registration checks the agent's large-model filing, algorithm filing and ICP qualifications.[^uy-02] A third-party English summary says the same, and adds UnionPay's statement that this lets banks find the party responsible for each agent transaction, so agent vendors no longer need to build a separate identity check for every institution.[^uy-03]
- **Handling is online.** Institutions apply online for the institution code, the AgentID and the certificate; once the identity exists, they can connect payment capabilities such as UnionPay's AI Pay and contracted payments.[^uy-02] The interface documentation is marked as coming soon on the KYA page.[^uy-02]

## How authorization works

The KYA page describes an authorization loop built around what it calls an intent credential:[^uy-02]

- The user states a goal in natural language. It is transcribed into machine-readable elements: in the page's example, a goal, a single-transaction amount cap of 800 yuan, an allowed merchant category, a 2-hour validity window and extra constraints.[^uy-02]
- The user checks the elements and the wallet side confirms and signs them into a read-only intent credential. If elements are missing, the request goes back to the user; the agent does not fill them in.[^uy-02]
- Before each transaction, the payment is compared item by item against the credential, and anything outside it is blocked before it starts.[^uy-02]
- The credential is read-only once created. Any change, such as a higher amount, a longer window or a wider merchant range, means starting again with a new user signature.[^uy-02]

## Traceability and scoring

Every step of a transaction carries identifiers for the six parties involved (user, agent, merchant, wallet, UnionPay and the issuing bank), and the records are archived read-only and can be pulled up later per transaction or by AgentID. Behavior is anchored to both the institution and the AgentID, so a dispute can be located.[^uy-02]

The page also describes dynamic scoring for agents, from full access down to restricted scope and limits and finally a stop of payment capability, with upgrades when scores recover and restrictions when a warning is triggered.[^uy-02]

## What is still unknown

- Which issuers and merchants are live participants. No cited source names any.
- Fees.
- Whether the framework can be used for cross-border payments outside mainland China.
- Live usage so far. The 2026-12-21 release announces the opening of cooperation, not transaction volumes.

All programs: [Agentic payments](README.md).

## Sources

[^uy-01]: [中国银联正式启动智能体支付开放合作计划 (China UnionPay officially launches its agentic payment open cooperation plan)](../sources/uy-01.md). China UnionPay (中国银联), official, retrieved 2026-12-25.
[^uy-03]: [UnionPay opens its agentic payment framework to partners and starts a Know Your Agent registry](../sources/uy-03.md). China Fintech (chinafintech.com), third-party, retrieved 2026-12-25.
[^uy-02]: [让 AI 的每一次行动都能被识别、授权、追溯与查验 (KYA: making every AI action identifiable, authorizable, traceable and verifiable)](../sources/uy-02.md). China UnionPay (中国银联), official, retrieved 2026-12-25.

---

<!-- footer: generated by afr footer; do not edit -->
[Suggest a correction](https://github.com/edyavno/eds-agentic-finance-rails/issues/new?title=Correction%3A%20payments%2Funionpay-apop.md&body=Page%3A%20payments%2Funionpay-apop.md%0A%0AWhat%20is%20wrong%3A%0A%0AWhat%20is%20right%3A%0A%0ASource%20link%20%28official%20page%20preferred%29%3A%0A) (opens a GitHub issue)
