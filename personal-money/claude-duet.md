---
type: personal-money
id: claude-duet
title: Claude Duet
summary: Claude Duet is Anthropic's proactive agent app, out of research preview since 2026-12-10. It is built to ask before it pays, sends or deletes, though Anthropic says not always, for example on scheduled tasks. It pays with a one-time Link card, and cannot trade or move money between accounts.
page_status: current
last_verified: '2026-12-11'
kind: personal-agent
operator: Anthropic
agent_can: Work as a proactive agent with its own virtual machine and browser, across connected apps. For purchases it pays with a one-time card from a wallet like Link from Stripe, limited to that merchant and amount. Trading securities and banking actions such as moving money between accounts stay off-limits even with approval
user_controls: It shows the action, destination and content and waits for approval before sending a sensitive message, paying or deleting, with a separate automated check running alongside. Paying or sending money cannot be covered by a don't-ask-again rule. You approve a purchase in your Link app. Anthropic says it won't always ask first before important actions such as a purchase, for example when it runs a task you have scheduled
mcp_server: unknown
endpoint: unknown
availability: Out of research preview since 2026-12-10, with no waitlist, on iOS, Android, Mac and the web for Pro, Max, Ultra and Team subscribers, except in the EEA, the UK and Switzerland. On Team plans it turns on 2026-12-17. It first opened as a research preview for Pro, Max and Ultra users in the US, through a waitlist
field_sources:
  operator:
  - cl-04
  agent_can:
  - cl-03
  - cl-04
  user_controls:
  - cl-03
  - cl-07
  availability:
  - cl-04
  - cl-07
---

# Claude Duet

Context: [shopping and merchant payments](../glossary.md#shopping-and-merchant-payments)

Claude Duet is a proactive agent app from Anthropic. It left research preview on 2026-12-10.[^cl-07] It asks for your approval before it pays, sends a sensitive message or deletes anything, and it cannot trade securities or move money between your accounts.[^cl-03][^cl-04]

## What does it do with money?

- **Purchases.** Duet pays with a one-time card from a wallet like Link from Stripe, limited to that merchant and amount. You see the item and the total and approve the purchase in your Link app, and Anthropic says your real card number is not shared with Duet or the merchant.[^cl-03] See [Link wallet for agents](../payments/link-wallet-for-agents.md).
- **Off-limits actions.** Some actions stay off-limits even with your approval, such as trading securities, banking actions such as moving money between accounts, and accessing someone else's account.[^cl-03]
- **No Plaid account reading.** Claude's help article says Personal Finance, which reads bank accounts through Plaid, is not available in Duet.[^cl-01] See [Claude Personal Finance](claude-personal-finance.md).
- **For businesses on Stripe.** Stripe says that, in preview for businesses on Stripe, Duet can find, pay for and set up software services such as Vercel, Supabase, Neon and Squarespace through Stripe Provisioning, form a US company through Stripe Atlas, and prepare payouts, transfers and currency conversions in Stripe Treasury for the business to approve.[^sp-12] See [Stripe in Claude Duet](../payments/stripe.md#stripe-in-claude-duet).

## What do you control?

- **Approvals.** Before something like sending a potentially sensitive message, paying or deleting, Duet shows the action, the destination and the content, including every recipient, and waits for you to approve.[^cl-03]
- **A separate check.** An automated check built on the auto mode classifier from Claude Code runs alongside each action and assesses whether it matches your intent. It runs outside the model doing the work.[^cl-03]
- **No blanket approval for money.** Some steps are not covered by a "don't ask me again" rule however often you approve them, such as paying or sending money, deleting an order or creating an account. Routines that run while you are away have the same safeguards.[^cl-03]
- **Scheduled tasks.** Anthropic's 2026-12-10 changelog says Duet is built to check with you before important actions, like sending an email or making a purchase, "but it won't always ask first", for example when it runs a task you've scheduled.[^cl-07] Anthropic's safety article, cited above, says paying or sending money is never covered by a "don't ask me again" rule and that routines have the same safeguards.[^cl-03] How the two statements fit together for a scheduled purchase is unknown.
- **Sensitive data.** A separate classifier checks each outgoing message. Credentials, full card and bank account numbers and government ID numbers are never shared. Health or financial details are shared only if you explicitly approve.[^cl-03]
- **Credentials.** Duet never sees your passwords, browser cookies or the sign-in tokens for your connected apps.[^cl-03]

## Availability

Since 2026-12-10, Duet is out of research preview, with no waitlist. Anthropic says it is available on iOS, Android, Mac and the web to all Pro, Max, Ultra and Team subscribers, except in the EEA, the UK and Switzerland, where Anthropic says it is working to add support. On Team plans it turns on 2026-12-17, and owners can turn it on sooner or keep it off.[^cl-07]

Before that, Anthropic opened a research preview on iOS, Android and claude.ai. It is included in Pro, Max and Ultra plans, starts with users in the US, and is offered through a waitlist.[^cl-04] The launch article is not dated on its page, so the exact launch date is unknown here.

## Unknown

- The launch date, which neither Anthropic page shows.
- Whether Duet offers an MCP server or developer access.
- Which wallets other than Link it supports, since Anthropic says "a wallet like Link".
- Whether Duet can read any bank data. The help article rules out Personal Finance, but no source describes other bank connections.
- When Duet will reach the EEA, the UK and Switzerland.[^cl-07]
- Fees for Stripe Provisioning and its default spending limits, which Stripe's post does not give.[^sp-12]

All pages: [Personal money agents](README.md).

## Sources

[^cl-07]: [Claude Duet is out of research preview](../sources/cl-07.md). Anthropic (Claude changelog), official, retrieved 2026-12-11.
[^cl-03]: [Claude Duet safety, privacy and security](../sources/cl-03.md). Anthropic, official, retrieved 2026-11-18.
[^cl-04]: [Introducing Claude Duet](../sources/cl-04.md). Anthropic, official, retrieved 2026-11-18.
[^cl-01]: [Use Personal Finance in Claude (Claude Help Center)](../sources/cl-01.md). Anthropic, official, retrieved 2026-11-18.
[^sp-12]: [Launch and grow your business faster with Stripe in Claude Duet](../sources/sp-12.md). Stripe, official, retrieved 2026-12-11.

---

<!-- footer: generated by afr footer; do not edit -->
[Suggest a correction](https://github.com/edyavno/eds-agentic-finance-rails/issues/new?title=Correction%3A%20personal-money%2Fclaude-duet.md&body=Page%3A%20personal-money%2Fclaude-duet.md%0A%0AWhat%20is%20wrong%3A%0A%0AWhat%20is%20right%3A%0A%0ASource%20link%20%28official%20page%20preferred%29%3A%0A) (opens a GitHub issue)
