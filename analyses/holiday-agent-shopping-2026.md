---
type: analysis
title: "Personal-agent shopping over the 2026 Thanksgiving weekend"
summary: "Cloudflare Radar, Forter, Accertify and Adobe measured holiday shopping differently over 26–29 November 2026. This page puts their figures side by side, with a per-agent request timeline, allowed versus blocked requests, and which agents can pay. Vendor figures are labeled as actuals or forecasts."
page_status: current
last_verified: '2026-11-30'
---

# Personal-agent shopping over the 2026 Thanksgiving weekend

Context: [shopping and merchant payments](../glossary.md#shopping-and-merchant-payments)

Over the 2026 Thanksgiving weekend, several companies published figures about personal agents shopping for people. They do not measure the same thing, and some of the figures are forecasts rather than actuals. The numbers on this page were read at about 12:13 AM ET (America/New_York) on 30 November 2026, from each publisher's own page or official data feed. Where a source did not show a figure, this page says unknown.

Coverage is limited. Cloudflare Radar's hourly series in the official feed ends at 10:00 PM ET on Sunday, 29 November 2026; later Sunday-evening hours are unknown.[^ra-02] Forter's public daily API series ends on Saturday, 28 November 2026; Sunday is unknown in that feed.[^ft-03] Adobe's spending table left Saturday and Sunday blank.[^ad-01]

## How did requests from each agent change from Thanksgiving to Sunday?

Cloudflare Radar's Black Friday / Cyber Monday 2026 Spotlight, through its official data feed, reports personal-agent requests on Cloudflare's network. These are actuals from that feed, which was generated at 11:30 PM ET on 29 November 2026. They are request counts, not orders or spend.[^ra-02]

The daily figures are multiples of the average day of all personal-agent requests, for all activity, over 1–7 October 2026. They are not multiples of each agent's own early-October baseline. "Shopping" here means requests to cart, payment and purchase pages combined; a further split of those page types is unknown. Each row is a UTC day, which starts at 7:00 PM ET the evening before. Thanksgiving in this table is the UTC day 2026-11-26; Black Friday is 2026-11-27; Saturday is 2026-11-28; Sunday is 2026-11-29.[^ra-02]

The United States was 75.28% of global all-personal-agent traffic in that feed. Of personal-agent traffic in the United States, Muse was 69.63%, dots 19.74%, Gemini Tasks 4.06%, and Other 6.57%. Claude Duet and Instinct appear in the feed's agent list, but their traffic series are unknown. "Other" groups Cloudsurf, DuckAssistbot, and ZipchatBot.[^ra-02]

All-activity requests, as multiples of the average day of all personal-agent all-activity requests over 1–7 October 2026:

| UTC day | All | Muse | dots | Gemini Tasks | Other |
|---|---:|---:|---:|---:|---:|
| Thanksgiving 2026-11-26 | 2.947 | 2.102 | 0.6455 | 0.08146 | 0.1182 |
| Black Friday 2026-11-27 | 3.197 | 2.323 | 0.6558 | 0.09028 | 0.1286 |
| Saturday 2026-11-28 | 2.955 | 2.201 | 0.5502 | 0.08722 | 0.1173 |
| Sunday 2026-11-29 | 2.936 | 2.168 | 0.5663 | 0.08371 | 0.1185 |

Requests to cart, payment and purchase pages, in the same units:

| UTC day | All | Muse | dots | Gemini Tasks | Other |
|---|---:|---:|---:|---:|---:|
| Thanksgiving 2026-11-26 | 0.01319 | 0.009245 | 0.002911 | 0.0003084 | 0.0007278 |
| Black Friday 2026-11-27 | 0.01431 | 0.01184 | 0.001579 | 0.0003022 | 0.0005921 |
| Saturday 2026-11-28 | 0.01013 | 0.007987 | 0.001326 | 0.0001665 | 0.0006538 |
| Sunday 2026-11-29 | 0.009813 | 0.00742 | 0.001536 | 0.0002097 | 0.0006476 |

In the last 7 days versus 1–7 October, the feed's change in those shopping requests was All personal agents 526.4, Muse 925.0, dots 129.7, Gemini Tasks 605.9, and Other 208.8. Personal-agent share of requests was 0.05176% in the last 7 days, against a baseline of 0.01892%.[^ra-02]

The hourly series in the same feed ends at 10:00 PM ET on Sunday, 29 November 2026. Hours after that are unknown.[^ra-02]

## How many personal-agent requests were allowed or blocked?

In the same official feed, 98.3% of personal-agent requests were allowed, against a baseline of 96.62%. 1.702% were blocked or challenged, against a baseline of 3.379%. The change versus the baseline was 1.676 percentage points up for allowed, and 1.676 percentage points down for blocked (allowed change_pct 1.735; blocked change_pct -49.62). These are actuals from the feed. The feed does not say that a blocked or challenged request was malicious. How the Radar page itself rounded these figures on this reading is unknown.[^ra-02]

## Do the holiday reports measure the same thing?

No. The table below puts four publisher readouts side by side. Forter, Accertify and Adobe figures are each vendor-reported. Adobe's U.S. online spend figures are not specifically about agents. The four should not be added together or read as one series.

| Publisher | What it measures | Actual or forecast | Selected figures, as read at about 12:13 AM ET on 30 November 2026 | Coverage limits |
|---|---|---|---|---|
| Cloudflare Radar[^ra-02] | Personal-agent requests on Cloudflare's network | Actuals from the official feed | Last-7-day personal-agent share 0.05176%, against a 0.01892% baseline; United States 75.28% of global all-personal-agent traffic; shopping-request changes versus 1–7 October of 526.4 (all), 925.0 (Muse), 129.7 (dots), 605.9 (Gemini Tasks) and 208.8 (Other) | Hourly series ends at 10:00 PM ET on Sunday, 29 November 2026 |
| Forter[^ft-02][^ft-03] | Orders and spend Forter identified as placed by AI agents on its merchant network | Vendor-reported actuals | Agentic orders so far this Cyber Week (26–30 November 2026) 116× a year earlier; average agentic order $220 against $98 for direct purchases; 15.6× the first week of the latest 90 days (31 August–28 November 2026); 20% of agentic orders checked out through a commerce protocol in the week of 16 November 2026; last 7 days (22–28 November) share of agentic orders: Muse 53%, Grok 19%, ChatGPT 18%, Instinct 6%, ChatGPT Agent 2% and Google 2% | The public daily API window covers 22–28 November 2026; Sunday, 29 November, is unknown in that API |
| Accertify[^ac-01] | Agent-facilitated transactions and agentic average order value among Accertify clients on Black Friday | Vendor-reported actuals, from an early analysis of 27 November client activity | 55% of merchants experienced agent-facilitated transactions, but it appeared in well under 1% of all purchases; Muse accounted for approximately 70% of detected agentic orders; agentic average order value $209 | Findings reflect Accertify client activity and are not intended to represent total retail ecommerce sales. No Saturday or Sunday Accertify readout is in the sources cited here |
| Adobe[^ad-01][^ad-02] | U.S. online spend (not specifically agent shopping), and AI-driven traffic to U.S. retail sites | Mix of actuals and forecasts | Spending table: Thanksgiving 7.1 and Black Friday 13.1 (billions, actuals); Saturday and Sunday blank. The holiday report: Black Friday U.S. online spend $13.1 billion, actual; Cyber Monday $15.1 billion, forecast. AI-driven traffic: Thanksgiving growth accelerated to 163% year over year, worded as an actual; overall year-over-year growth projected to reach 130%, a season-long forecast | Saturday and Sunday spend were blank. A Black Friday, Saturday, or Sunday AI-traffic actual on the Adobe pages cited here is unknown |

## Which agents can pay, and who approves?

The traffic and order figures above do not, by themselves, say whether an agent can complete a payment or who has to approve it. The table below is from the official product pages already cited on this wiki, not from the holiday traffic reports.

| Agent | Can it pay a merchant? | Who approves? |
|---|---|---|
| [Meta Muse](../personal-money/meta-muse.md) | Yes. It can buy online with [Link](../payments/link-wallet-for-agents.md) or a saved card, and can shop Walmart, Gopuff, and JD Sports in the UK, with your approval | Muse always asks for your approval before completing a purchase. On Walmart, you also set a spending limit in your [Agent Profile](../glossary.md#agent-profile)[^mm-01][^wm-02][^gp-01][^jd-01] |
| [OpenAI dots](../personal-money/openai-dots.md) | Yes. A dot can buy with a card you saved on a merchant's website | The purchase needs your approval, which may be given in advance when that approval specifically covers the purchase[^oa-08][^oa-07] |
| [Grok Bot](../personal-money/grok-bot.md) | Yes. It can pay at checkout with Stripe Link or [X Money](../personal-money/x-money.md) | A Link purchase shows the amount to Allow or Deny. Every X Money action that moves money needs its own approval[^gb-05][^gb-01] |
| [Instinct](../personal-money/instinct.md) | Stripe says [Link's agent wallet](../payments/link-wallet-for-agents.md) helps power Instinct's payments | A purchase-by-purchase approval step for Instinct itself is not described in the Instinct sources cited here, so it is unknown. Plaid says Instinct asks for approval before next steps such as drafting a dispute[^sp-01][^pb-09] |
| [Tasks in Gemini](../personal-money/gemini-tasks.md) | Yes. It can shop and check out with Google Pay, and Google says it uses the [Agent Payments Protocol (AP2)](../glossary.md#ap2) | You can set a hard spending cap. Gemini is designed to ask for confirmation or pre-approval before clicking Buy, unless you set a routine action to Always allow. The countries where checkout works, beyond the United States, are unknown[^gg-04] |
| [Claude Duet](../personal-money/claude-duet.md) | Yes. It pays with a one-time card from a wallet such as Link | You approve the purchase in your Link app. Paying or sending money cannot be covered by a don't-ask-again rule[^cl-03] |
| [ChatGPT Wallet](../payments/chatgpt-wallet.md) | Yes. After you approve, the card network supplies a one-purchase payment token | You review the items, total and card, then approve each purchase with a biometric check. The terms also allow granting ChatGPT authority to approve purchases in advance[^oa-01][^oa-03] |

Radar's "Other" group (Cloudsurf, DuckAssistbot, and ZipchatBot) has no pages on this wiki. Whether those agents can pay a merchant, and who approves, is unknown.

## Unknown

- How the Cloudflare Radar page itself rounded these figures on this reading.
- Request series for Claude Duet and Instinct in the Radar feed.
- A split of Radar shopping requests into separate cart, payment, and purchase series.
- Radar hourly figures after 10:00 PM ET on Sunday, 29 November 2026.
- Forter's daily API figures for Sunday, 29 November 2026, and an hourly Forter order series for the weekend.
- Adobe Saturday and Sunday U.S. online spend, and Adobe AI-traffic actuals for Black Friday, Saturday, or Sunday.
- Whether Cloudsurf, DuckAssistbot, or ZipchatBot can pay a merchant, and who approves.
- A purchase-by-purchase approval step for Instinct itself, beyond what Stripe and Plaid say on the pages cited above.

## Related

- [Merchants and outside agents](../payments/merchants-and-outside-agents.md#what-do-holiday-traffic-reports-say-about-personal-agents)
- [Agent identity](../rails/agent-identity.md)
- [Analyses](README.md)

## Sources

[^ra-02]: [Cloudflare Radar BFCM 2026 official data feed](../sources/ra-02.md). Cloudflare, official, retrieved 2026-11-30.
[^ft-03]: [Forter Intelligence API: AI agent commerce, 7-day window](../sources/ft-03.md). Forter, official, retrieved 2026-11-30.
[^ad-01]: [Adobe Digital Insights: spending on key dates, 2026](../sources/ad-01.md). Adobe, official, retrieved 2026-11-30.
[^ft-02]: [Agentic BFCM: how AI agents shop Black Friday & Cyber Monday 2026](../sources/ft-02.md). Forter, official, retrieved 2026-11-30.
[^ac-01]: [Accertify Black Friday Data Shows Dollar Volume Up 24.3% as Agentic Commerce Emerges](../sources/ac-01.md). Accertify, official, retrieved 2026-11-30.
[^ad-02]: [Adobe Digital Insights 2026 holiday shopping report](../sources/ad-02.md). Adobe, official, retrieved 2026-11-30.
[^mm-01]: [How Muse works with payments (Meta Help Center)](../sources/mm-01.md). Meta, official, retrieved 2026-11-18.
[^wm-02]: [Making It Possible for Agents to Shop on Behalf of Customers](../sources/wm-02.md). Walmart, official, retrieved 2026-11-25.
[^gp-01]: [Now Muse Can Do the Grocery Run, With Gopuff Delivering in Minutes](../sources/gp-01.md). Gopuff, official, retrieved 2026-11-25.
[^jd-01]: [JD partners with Meta as it launches Muse in UK](../sources/jd-01.md). JD Sports Fashion plc, official, retrieved 2026-11-25.
[^oa-08]: [Introducing dots (OpenAI)](../sources/oa-08.md). OpenAI, official, retrieved 2026-11-18.
[^oa-07]: [Dots privacy, security, and safety FAQs (OpenAI Help Center)](../sources/oa-07.md). OpenAI, official, retrieved 2026-11-18.
[^gb-05]: [Grok Bot changelog](../sources/gb-05.md). xAI, official, retrieved 2026-11-18.
[^gb-01]: [Grok Bot on X: "Grok Bot now connects to your finances" (with follow-up post)](../sources/gb-01.md). Grok Bot (@bot on X), official, retrieved 2026-11-18.
[^sp-01]: [Stripe helps Meta Muse shop with Link](../sources/sp-01.md). Stripe, official, retrieved 2026-11-18.
[^pb-09]: [Instinct gets the full financial picture with Plaid](../sources/pb-09.md). Plaid, official, retrieved 2026-11-18.
[^gg-04]: [Put Gemini to work for you](../sources/gg-04.md). Google, official, retrieved 2026-11-27.
[^cl-03]: [Claude Duet safety, privacy and security](../sources/cl-03.md). Anthropic, official, retrieved 2026-11-18.
[^oa-01]: [Introducing ChatGPT Wallet](../sources/oa-01.md). OpenAI, official, retrieved 2026-11-15.
[^oa-03]: [ChatGPT Wallet terms](../sources/oa-03.md). OpenAI, official, retrieved 2026-11-15.

---

<!-- footer: generated by afr footer; do not edit -->
[Suggest a correction](https://github.com/edyavno/eds-agentic-finance-rails/issues/new?title=Correction%3A%20analyses%2Fholiday-agent-shopping-2026.md&body=Page%3A%20analyses%2Fholiday-agent-shopping-2026.md%0A%0AWhat%20is%20wrong%3A%0A%0AWhat%20is%20right%3A%0A%0ASource%20link%20%28official%20page%20preferred%29%3A%0A) (opens a GitHub issue)
