---
type: analysis
title: "Personal-agent shopping over the 2026 Thanksgiving weekend"
summary: "Over Thanksgiving weekend 2026, Cloudflare Radar measured personal-agent requests, while Forter, Accertify and Adobe published vendor-reported figures that are not one series. This page compares those actuals and forecasts, with a per-agent timeline, allowed versus blocked requests, and who can pay."
page_status: current
last_verified: '2026-11-30'
---

# Personal-agent shopping over the 2026 Thanksgiving weekend

Context: [shopping and merchant payments](../glossary.md#shopping-and-merchant-payments)

Over Thanksgiving weekend 2026, Cloudflare Radar measured personal-agent requests on its network. In the official feed, generated at 11:30 PM ET on 29 November 2026 and read at about 12:13 AM ET (America/New_York) on 30 November 2026, the change in requests to cart, payment and purchase pages in the last 7 days versus 1–7 October was 526.4 for all personal agents and 925.0 for Muse.[^ra-02] Forter, Accertify and Adobe published vendor-reported order, spend or traffic figures that are not the same series; some Adobe figures are forecasts.[^ft-02][^ft-03][^ac-01][^ad-01][^ad-02] Where a source did not show a figure, this page says unknown.

Coverage is limited. Radar's hourly series ends at 10:00 PM ET on Sunday, 29 November 2026.[^ra-02] Forter's public daily API, in the reading at about 12:13 AM ET, ended on Saturday, 28 November 2026.[^ft-03] A later reading at about 11:17 AM ET the same day includes Sunday, 29 November 2026.[^ft-04] Adobe's spending table left Saturday and Sunday blank.[^ad-01]

## Why doesn't Cloudflare Radar list Grok or Grok Bot?

Neither Grok nor Grok Bot is listed separately on Cloudflare Radar's holiday charts. The page names Muse, dots and Gemini Tasks, plus an "Other" group of Cloudsurf, DuckAssistbot and ZipchatBot.[^ra-02][^ra-03] It says "Personal agents appear here once they sign their requests with Web Bot Auth."[^ra-03] Cloudflare's bots directory lists Grok Bot as signing with Web Bot Auth, user agent GrokAgent, and does not list a separate Grok entry.[^ra-04] Cloudflare does not say why either name is absent, so the reason is unknown. Whether their requests are counted in "All personal agents" is also unknown.

Other sources treat the two names differently. Forter's public page, vendor-reported actuals, labels a series "Grok (xAI)" and puts it at 19% of agentic orders over 22–28 November 2026.[^ft-02][^ft-03] The same Forter API names that segment GROK_BOT and does not publish separate Grok and Grok Bot series, so whether those labels are the same agent is unknown. In that 12:13 AM ET reading, GROK_BOT's share of agentic orders was 19.28% on Thanksgiving, 18.04% on Black Friday, and 18.38% on Saturday, and its 7-day average order was $323.4.[^ft-03] A later reading of the same API at about 11:17 AM ET on 30 November 2026, covering 23–29 November, puts Sunday at 18.39%.[^ft-04] Coinbase, measuring trading rather than shopping, lists Grok Bot and Grok as two series: 40.4% and 16.4% of notional trading volume by LLM client, 11/09–11/15.[^cb-13] Stripe's chief economist says Link's agent wallet powers payments for agents including Grok.[^sp-04]


## How much did AI agents shop over Thanksgiving weekend 2026?

Cloudflare Radar reports personal-agent requests, not orders or spend. These are actuals from the official feed.[^ra-02]

In the last 7 days versus 1–7 October, the feed's change in requests to cart, payment and purchase pages was All personal agents 526.4, Muse 925.0, dots 129.7, Gemini Tasks 605.9, and Other 208.8. Personal-agent share of requests was 0.05176% in the last 7 days, against a baseline of 0.01892%.[^ra-02]

<figure class="afr-cheatsheet-visual" id="chart-radar-shopping-change">
<svg role="img" viewBox="0 0 360 176" xmlns="http://www.w3.org/2000/svg" aria-labelledby="chart-radar-shopping-change-title chart-radar-shopping-change-desc">
  <title id="chart-radar-shopping-change-title">Shopping-page request change, last 7 days</title>
  <desc id="chart-radar-shopping-change-desc">Horizontal bars of the Cloudflare Radar official feed change in requests to cart, payment and purchase pages in the last 7 days versus 1–7 October 2026: All personal agents 526.4, Muse 925.0, dots 129.7, Gemini Tasks 605.9, and Other 208.8.</desc>
  <rect width="360" height="176" fill="var(--light)"/>
  <text x="8" y="16" fill="var(--dark)" font-size="13" font-family="system-ui, -apple-system, sans-serif" font-weight="600">Shopping-page request change, last 7 days</text>
  <line x1="118" y1="144" x2="306" y2="144" stroke="var(--lightgray)" stroke-width="1"/>
  <line x1="118.0" y1="28" x2="118.0" y2="144" stroke="var(--lightgray)" stroke-width="1"/>
  <text x="118.0" y="156" text-anchor="middle" fill="var(--gray)" font-size="10" font-family="system-ui, -apple-system, sans-serif">0</text>
  <line x1="155.6" y1="28" x2="155.6" y2="144" stroke="var(--lightgray)" stroke-width="1"/>
  <text x="155.6" y="156" text-anchor="middle" fill="var(--gray)" font-size="10" font-family="system-ui, -apple-system, sans-serif">200</text>
  <line x1="193.2" y1="28" x2="193.2" y2="144" stroke="var(--lightgray)" stroke-width="1"/>
  <text x="193.2" y="156" text-anchor="middle" fill="var(--gray)" font-size="10" font-family="system-ui, -apple-system, sans-serif">400</text>
  <line x1="230.8" y1="28" x2="230.8" y2="144" stroke="var(--lightgray)" stroke-width="1"/>
  <text x="230.8" y="156" text-anchor="middle" fill="var(--gray)" font-size="10" font-family="system-ui, -apple-system, sans-serif">600</text>
  <line x1="268.4" y1="28" x2="268.4" y2="144" stroke="var(--lightgray)" stroke-width="1"/>
  <text x="268.4" y="156" text-anchor="middle" fill="var(--gray)" font-size="10" font-family="system-ui, -apple-system, sans-serif">800</text>
  <line x1="306.0" y1="28" x2="306.0" y2="144" stroke="var(--lightgray)" stroke-width="1"/>
  <text x="306.0" y="156" text-anchor="middle" fill="var(--gray)" font-size="10" font-family="system-ui, -apple-system, sans-serif">1000</text>
  <text x="212.0" y="170" text-anchor="middle" fill="var(--gray)" font-size="10" font-family="system-ui, -apple-system, sans-serif">Feed change versus 1–7 October</text>
  <text x="112" y="41" text-anchor="end" fill="var(--dark)" font-size="11" font-family="system-ui, -apple-system, sans-serif">All</text>
  <rect x="118" y="28" width="98.96" height="16" rx="3" fill="var(--secondary)"/>
  <text x="220.96" y="40" text-anchor="start" fill="var(--dark)" font-size="11" font-family="system-ui, -apple-system, sans-serif" font-weight="600">526.4</text>
  <text x="112" y="65" text-anchor="end" fill="var(--dark)" font-size="11" font-family="system-ui, -apple-system, sans-serif">Muse</text>
  <rect x="118" y="52" width="173.90" height="16" rx="3" fill="var(--tertiary)"/>
  <text x="295.90" y="64" text-anchor="start" fill="var(--dark)" font-size="11" font-family="system-ui, -apple-system, sans-serif" font-weight="600">925.0</text>
  <text x="112" y="89" text-anchor="end" fill="var(--dark)" font-size="11" font-family="system-ui, -apple-system, sans-serif">dots</text>
  <rect x="118" y="76" width="24.38" height="16" rx="3" fill="color-mix(in srgb, var(--secondary) 55%, var(--light))"/>
  <text x="146.38" y="88" text-anchor="start" fill="var(--dark)" font-size="11" font-family="system-ui, -apple-system, sans-serif" font-weight="600">129.7</text>
  <text x="112" y="113" text-anchor="end" fill="var(--dark)" font-size="11" font-family="system-ui, -apple-system, sans-serif">Gemini Tasks</text>
  <rect x="118" y="100" width="113.91" height="16" rx="3" fill="color-mix(in srgb, var(--tertiary) 55%, var(--light))"/>
  <text x="235.91" y="112" text-anchor="start" fill="var(--dark)" font-size="11" font-family="system-ui, -apple-system, sans-serif" font-weight="600">605.9</text>
  <text x="112" y="137" text-anchor="end" fill="var(--dark)" font-size="11" font-family="system-ui, -apple-system, sans-serif">Other</text>
  <rect x="118" y="124" width="39.25" height="16" rx="3" fill="var(--darkgray)"/>
  <text x="161.25" y="136" text-anchor="start" fill="var(--dark)" font-size="11" font-family="system-ui, -apple-system, sans-serif" font-weight="600">208.8</text>
</svg>
<figcaption>Cloudflare Radar official data feed, generated at 11:30 PM ET on 29 November 2026 and read at about 12:13 AM ET (America/New_York) on 30 November 2026. Actuals. Requests, not orders or spend.</figcaption>
</figure>
<p class="afr-chart-note" role="note"><strong>Note.</strong> Neither Grok nor Grok Bot is listed separately on this chart. Cloudflare's directory shows Grok Bot signs requests with Web Bot Auth; why either name is missing is unknown. <a href="#why-doesnt-cloudflare-radar-list-grok-or-grok-bot">Why this chart has no Grok or Grok Bot</a></p>


<details class="afr-cheatsheet-sources">
<summary>Data for this chart</summary>
<ul>
<li>All personal agents 526.4</li>
<li>Muse 925.0</li>
<li>dots 129.7</li>
<li>Gemini Tasks 605.9</li>
<li>Other 208.8</li>
</ul>
</details>

"Shopping" here means requests to those three page types combined. A further split is unknown.[^ra-02]

## How did requests from each agent change from Thanksgiving to Sunday?

The daily figures are multiples of one shared baseline: the average day of all personal-agent all-activity requests over 1–7 October 2026. They are not multiples of each agent's own early-October baseline. Each day is a UTC day, which starts at 7:00 PM ET the evening before.[^ra-02]

<figure class="afr-cheatsheet-visual" id="chart-radar-all-activity">
<svg role="img" viewBox="0 0 360 461" xmlns="http://www.w3.org/2000/svg" aria-labelledby="chart-radar-all-activity-title chart-radar-all-activity-desc">
  <title id="chart-radar-all-activity-title">All-activity requests over the weekend</title>
  <desc id="chart-radar-all-activity-desc">Horizontal bars of Cloudflare Radar all-activity request multiples for All, Muse, dots, Gemini Tasks, and Other, for Thanksgiving, Black Friday, Saturday, and Sunday. Units are multiples of the average day of all personal-agent all-activity requests over 1–7 October 2026. Thanksgiving All 2.947, Muse 2.102, dots 0.6455, Gemini Tasks 0.08146, Other 0.1182. Black Friday All 3.197, Muse 2.323, dots 0.6558, Gemini Tasks 0.09028, Other 0.1286. Saturday All 2.955, Muse 2.201, dots 0.5502, Gemini Tasks 0.08722, Other 0.1173. Sunday All 2.936, Muse 2.168, dots 0.5663, Gemini Tasks 0.08371, Other 0.1185.</desc>
  <rect width="360" height="461" fill="var(--light)"/>
  <text x="8" y="16" fill="var(--dark)" font-size="13" font-family="system-ui, -apple-system, sans-serif" font-weight="600">All-activity requests over the weekend</text>
  <line x1="108" y1="429" x2="312" y2="429" stroke="var(--lightgray)" stroke-width="1"/>
  <line x1="108.0" y1="28" x2="108.0" y2="429" stroke="var(--lightgray)" stroke-width="1"/>
  <text x="108.0" y="441" text-anchor="middle" fill="var(--gray)" font-size="10" font-family="system-ui, -apple-system, sans-serif">0</text>
  <line x1="312.0" y1="28" x2="312.0" y2="429" stroke="var(--lightgray)" stroke-width="1"/>
  <text x="312.0" y="441" text-anchor="middle" fill="var(--gray)" font-size="10" font-family="system-ui, -apple-system, sans-serif">3.197</text>
  <text x="210.0" y="455" text-anchor="middle" fill="var(--gray)" font-size="10" font-family="system-ui, -apple-system, sans-serif">Multiples of the 1–7 October average day</text>
  <text x="8" y="39" fill="var(--dark)" font-size="12" font-family="system-ui, -apple-system, sans-serif" font-weight="600">All</text>
  <text x="102" y="54" text-anchor="end" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif">Thanksgiving</text>
  <rect x="108" y="44" width="188.05" height="12" rx="2" fill="var(--secondary)"/>
  <text x="300.05" y="54" text-anchor="start" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif" font-weight="600">2.947</text>
  <text x="102" y="69" text-anchor="end" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif">Black Friday</text>
  <rect x="108" y="59" width="204.00" height="12" rx="2" fill="var(--tertiary)"/>
  <text x="308.00" y="69" text-anchor="end" fill="var(--light)" font-size="10" font-family="system-ui, -apple-system, sans-serif" font-weight="600">3.197</text>
  <text x="102" y="84" text-anchor="end" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif">Saturday</text>
  <rect x="108" y="74" width="188.56" height="12" rx="2" fill="color-mix(in srgb, var(--secondary) 55%, var(--light))"/>
  <text x="300.56" y="84" text-anchor="start" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif" font-weight="600">2.955</text>
  <text x="102" y="99" text-anchor="end" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif">Sunday</text>
  <rect x="108" y="89" width="187.35" height="12" rx="2" fill="color-mix(in srgb, var(--tertiary) 55%, var(--light))"/>
  <text x="299.35" y="99" text-anchor="start" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif" font-weight="600">2.936</text>
  <text x="8" y="120" fill="var(--dark)" font-size="12" font-family="system-ui, -apple-system, sans-serif" font-weight="600">Muse</text>
  <text x="102" y="135" text-anchor="end" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif">Thanksgiving</text>
  <rect x="108" y="125" width="134.13" height="12" rx="2" fill="var(--secondary)"/>
  <text x="246.13" y="135" text-anchor="start" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif" font-weight="600">2.102</text>
  <text x="102" y="150" text-anchor="end" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif">Black Friday</text>
  <rect x="108" y="140" width="148.23" height="12" rx="2" fill="var(--tertiary)"/>
  <text x="260.23" y="150" text-anchor="start" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif" font-weight="600">2.323</text>
  <text x="102" y="165" text-anchor="end" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif">Saturday</text>
  <rect x="108" y="155" width="140.45" height="12" rx="2" fill="color-mix(in srgb, var(--secondary) 55%, var(--light))"/>
  <text x="252.45" y="165" text-anchor="start" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif" font-weight="600">2.201</text>
  <text x="102" y="180" text-anchor="end" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif">Sunday</text>
  <rect x="108" y="170" width="138.34" height="12" rx="2" fill="color-mix(in srgb, var(--tertiary) 55%, var(--light))"/>
  <text x="250.34" y="180" text-anchor="start" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif" font-weight="600">2.168</text>
  <text x="8" y="201" fill="var(--dark)" font-size="12" font-family="system-ui, -apple-system, sans-serif" font-weight="600">dots</text>
  <text x="102" y="216" text-anchor="end" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif">Thanksgiving</text>
  <rect x="108" y="206" width="41.19" height="12" rx="2" fill="var(--secondary)"/>
  <text x="153.19" y="216" text-anchor="start" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif" font-weight="600">0.6455</text>
  <text x="102" y="231" text-anchor="end" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif">Black Friday</text>
  <rect x="108" y="221" width="41.85" height="12" rx="2" fill="var(--tertiary)"/>
  <text x="153.85" y="231" text-anchor="start" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif" font-weight="600">0.6558</text>
  <text x="102" y="246" text-anchor="end" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif">Saturday</text>
  <rect x="108" y="236" width="35.11" height="12" rx="2" fill="color-mix(in srgb, var(--secondary) 55%, var(--light))"/>
  <text x="147.11" y="246" text-anchor="start" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif" font-weight="600">0.5502</text>
  <text x="102" y="261" text-anchor="end" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif">Sunday</text>
  <rect x="108" y="251" width="36.14" height="12" rx="2" fill="color-mix(in srgb, var(--tertiary) 55%, var(--light))"/>
  <text x="148.14" y="261" text-anchor="start" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif" font-weight="600">0.5663</text>
  <text x="8" y="282" fill="var(--dark)" font-size="12" font-family="system-ui, -apple-system, sans-serif" font-weight="600">Gemini Tasks</text>
  <text x="102" y="297" text-anchor="end" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif">Thanksgiving</text>
  <rect x="108" y="287" width="5.20" height="12" rx="2" fill="var(--secondary)"/>
  <text x="117.20" y="297" text-anchor="start" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif" font-weight="600">0.08146</text>
  <text x="102" y="312" text-anchor="end" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif">Black Friday</text>
  <rect x="108" y="302" width="5.76" height="12" rx="2" fill="var(--tertiary)"/>
  <text x="117.76" y="312" text-anchor="start" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif" font-weight="600">0.09028</text>
  <text x="102" y="327" text-anchor="end" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif">Saturday</text>
  <rect x="108" y="317" width="5.57" height="12" rx="2" fill="color-mix(in srgb, var(--secondary) 55%, var(--light))"/>
  <text x="117.57" y="327" text-anchor="start" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif" font-weight="600">0.08722</text>
  <text x="102" y="342" text-anchor="end" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif">Sunday</text>
  <rect x="108" y="332" width="5.34" height="12" rx="2" fill="color-mix(in srgb, var(--tertiary) 55%, var(--light))"/>
  <text x="117.34" y="342" text-anchor="start" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif" font-weight="600">0.08371</text>
  <text x="8" y="363" fill="var(--dark)" font-size="12" font-family="system-ui, -apple-system, sans-serif" font-weight="600">Other</text>
  <text x="102" y="378" text-anchor="end" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif">Thanksgiving</text>
  <rect x="108" y="368" width="7.54" height="12" rx="2" fill="var(--secondary)"/>
  <text x="119.54" y="378" text-anchor="start" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif" font-weight="600">0.1182</text>
  <text x="102" y="393" text-anchor="end" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif">Black Friday</text>
  <rect x="108" y="383" width="8.21" height="12" rx="2" fill="var(--tertiary)"/>
  <text x="120.21" y="393" text-anchor="start" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif" font-weight="600">0.1286</text>
  <text x="102" y="408" text-anchor="end" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif">Saturday</text>
  <rect x="108" y="398" width="7.48" height="12" rx="2" fill="color-mix(in srgb, var(--secondary) 55%, var(--light))"/>
  <text x="119.48" y="408" text-anchor="start" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif" font-weight="600">0.1173</text>
  <text x="102" y="423" text-anchor="end" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif">Sunday</text>
  <rect x="108" y="413" width="7.56" height="12" rx="2" fill="color-mix(in srgb, var(--tertiary) 55%, var(--light))"/>
  <text x="119.56" y="423" text-anchor="start" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif" font-weight="600">0.1185</text>
</svg>
<figcaption>Cloudflare Radar official data feed, generated at 11:30 PM ET on 29 November 2026 and read at about 12:13 AM ET (America/New_York) on 30 November 2026. Actuals. Requests, not orders or spend.</figcaption>
</figure>
<p class="afr-chart-note" role="note"><strong>Note.</strong> Neither Grok nor Grok Bot is listed separately on this chart. Cloudflare's directory shows Grok Bot signs requests with Web Bot Auth; why either name is missing is unknown. <a href="#why-doesnt-cloudflare-radar-list-grok-or-grok-bot">Why this chart has no Grok or Grok Bot</a></p>


<details class="afr-cheatsheet-sources">
<summary>Data for this chart</summary>
<ul>
<li>Thanksgiving (UTC 2026-11-26): All 2.947, Muse 2.102, dots 0.6455, Gemini Tasks 0.08146, Other 0.1182</li>
<li>Black Friday (UTC 2026-11-27): All 3.197, Muse 2.323, dots 0.6558, Gemini Tasks 0.09028, Other 0.1286</li>
<li>Saturday (UTC 2026-11-28): All 2.955, Muse 2.201, dots 0.5502, Gemini Tasks 0.08722, Other 0.1173</li>
<li>Sunday (UTC 2026-11-29): All 2.936, Muse 2.168, dots 0.5663, Gemini Tasks 0.08371, Other 0.1185</li>
</ul>
</details>

<figure class="afr-cheatsheet-visual" id="chart-radar-shopping">
<svg role="img" viewBox="0 0 360 461" xmlns="http://www.w3.org/2000/svg" aria-labelledby="chart-radar-shopping-title chart-radar-shopping-desc">
  <title id="chart-radar-shopping-title">Cart, payment and purchase-page requests</title>
  <desc id="chart-radar-shopping-desc">Horizontal bars of Cloudflare Radar shopping-page request multiples for All, Muse, dots, Gemini Tasks, and Other, for Thanksgiving through Sunday, in the same units as the all-activity chart. Thanksgiving All 0.01319, Muse 0.009245, dots 0.002911, Gemini Tasks 0.0003084, Other 0.0007278. Black Friday All 0.01431, Muse 0.01184, dots 0.001579, Gemini Tasks 0.0003022, Other 0.0005921. Saturday All 0.01013, Muse 0.007987, dots 0.001326, Gemini Tasks 0.0001665, Other 0.0006538. Sunday All 0.009813, Muse 0.00742, dots 0.001536, Gemini Tasks 0.0002097, Other 0.0006476.</desc>
  <rect width="360" height="461" fill="var(--light)"/>
  <text x="8" y="16" fill="var(--dark)" font-size="13" font-family="system-ui, -apple-system, sans-serif" font-weight="600">Cart, payment and purchase-page requests</text>
  <line x1="108" y1="429" x2="312" y2="429" stroke="var(--lightgray)" stroke-width="1"/>
  <line x1="108.0" y1="28" x2="108.0" y2="429" stroke="var(--lightgray)" stroke-width="1"/>
  <text x="108.0" y="441" text-anchor="middle" fill="var(--gray)" font-size="10" font-family="system-ui, -apple-system, sans-serif">0</text>
  <line x1="159.0" y1="28" x2="159.0" y2="429" stroke="var(--lightgray)" stroke-width="1"/>
  <text x="159.0" y="441" text-anchor="middle" fill="var(--gray)" font-size="10" font-family="system-ui, -apple-system, sans-serif">0.004</text>
  <line x1="210.0" y1="28" x2="210.0" y2="429" stroke="var(--lightgray)" stroke-width="1"/>
  <text x="210.0" y="441" text-anchor="middle" fill="var(--gray)" font-size="10" font-family="system-ui, -apple-system, sans-serif">0.008</text>
  <line x1="261.0" y1="28" x2="261.0" y2="429" stroke="var(--lightgray)" stroke-width="1"/>
  <text x="261.0" y="441" text-anchor="middle" fill="var(--gray)" font-size="10" font-family="system-ui, -apple-system, sans-serif">0.012</text>
  <line x1="312.0" y1="28" x2="312.0" y2="429" stroke="var(--lightgray)" stroke-width="1"/>
  <text x="312.0" y="441" text-anchor="middle" fill="var(--gray)" font-size="10" font-family="system-ui, -apple-system, sans-serif">0.016</text>
  <text x="210.0" y="455" text-anchor="middle" fill="var(--gray)" font-size="10" font-family="system-ui, -apple-system, sans-serif">Multiples of the 1–7 October average day</text>
  <text x="8" y="39" fill="var(--dark)" font-size="12" font-family="system-ui, -apple-system, sans-serif" font-weight="600">All</text>
  <text x="102" y="54" text-anchor="end" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif">Thanksgiving</text>
  <rect x="108" y="44" width="168.17" height="12" rx="2" fill="var(--secondary)"/>
  <text x="280.17" y="54" text-anchor="start" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif" font-weight="600">0.01319</text>
  <text x="102" y="69" text-anchor="end" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif">Black Friday</text>
  <rect x="108" y="59" width="182.45" height="12" rx="2" fill="var(--tertiary)"/>
  <text x="294.45" y="69" text-anchor="start" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif" font-weight="600">0.01431</text>
  <text x="102" y="84" text-anchor="end" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif">Saturday</text>
  <rect x="108" y="74" width="129.16" height="12" rx="2" fill="color-mix(in srgb, var(--secondary) 55%, var(--light))"/>
  <text x="241.16" y="84" text-anchor="start" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif" font-weight="600">0.01013</text>
  <text x="102" y="99" text-anchor="end" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif">Sunday</text>
  <rect x="108" y="89" width="125.12" height="12" rx="2" fill="color-mix(in srgb, var(--tertiary) 55%, var(--light))"/>
  <text x="237.12" y="99" text-anchor="start" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif" font-weight="600">0.009813</text>
  <text x="8" y="120" fill="var(--dark)" font-size="12" font-family="system-ui, -apple-system, sans-serif" font-weight="600">Muse</text>
  <text x="102" y="135" text-anchor="end" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif">Thanksgiving</text>
  <rect x="108" y="125" width="117.87" height="12" rx="2" fill="var(--secondary)"/>
  <text x="229.87" y="135" text-anchor="start" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif" font-weight="600">0.009245</text>
  <text x="102" y="150" text-anchor="end" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif">Black Friday</text>
  <rect x="108" y="140" width="150.96" height="12" rx="2" fill="var(--tertiary)"/>
  <text x="262.96" y="150" text-anchor="start" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif" font-weight="600">0.01184</text>
  <text x="102" y="165" text-anchor="end" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif">Saturday</text>
  <rect x="108" y="155" width="101.83" height="12" rx="2" fill="color-mix(in srgb, var(--secondary) 55%, var(--light))"/>
  <text x="213.83" y="165" text-anchor="start" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif" font-weight="600">0.007987</text>
  <text x="102" y="180" text-anchor="end" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif">Sunday</text>
  <rect x="108" y="170" width="94.61" height="12" rx="2" fill="color-mix(in srgb, var(--tertiary) 55%, var(--light))"/>
  <text x="206.61" y="180" text-anchor="start" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif" font-weight="600">0.00742</text>
  <text x="8" y="201" fill="var(--dark)" font-size="12" font-family="system-ui, -apple-system, sans-serif" font-weight="600">dots</text>
  <text x="102" y="216" text-anchor="end" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif">Thanksgiving</text>
  <rect x="108" y="206" width="37.12" height="12" rx="2" fill="var(--secondary)"/>
  <text x="149.12" y="216" text-anchor="start" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif" font-weight="600">0.002911</text>
  <text x="102" y="231" text-anchor="end" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif">Black Friday</text>
  <rect x="108" y="221" width="20.13" height="12" rx="2" fill="var(--tertiary)"/>
  <text x="132.13" y="231" text-anchor="start" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif" font-weight="600">0.001579</text>
  <text x="102" y="246" text-anchor="end" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif">Saturday</text>
  <rect x="108" y="236" width="16.91" height="12" rx="2" fill="color-mix(in srgb, var(--secondary) 55%, var(--light))"/>
  <text x="128.91" y="246" text-anchor="start" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif" font-weight="600">0.001326</text>
  <text x="102" y="261" text-anchor="end" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif">Sunday</text>
  <rect x="108" y="251" width="19.58" height="12" rx="2" fill="color-mix(in srgb, var(--tertiary) 55%, var(--light))"/>
  <text x="131.58" y="261" text-anchor="start" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif" font-weight="600">0.001536</text>
  <text x="8" y="282" fill="var(--dark)" font-size="12" font-family="system-ui, -apple-system, sans-serif" font-weight="600">Gemini Tasks</text>
  <text x="102" y="297" text-anchor="end" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif">Thanksgiving</text>
  <rect x="108" y="287" width="3.93" height="12" rx="2" fill="var(--secondary)"/>
  <text x="115.93" y="297" text-anchor="start" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif" font-weight="600">0.0003084</text>
  <text x="102" y="312" text-anchor="end" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif">Black Friday</text>
  <rect x="108" y="302" width="3.85" height="12" rx="2" fill="var(--tertiary)"/>
  <text x="115.85" y="312" text-anchor="start" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif" font-weight="600">0.0003022</text>
  <text x="102" y="327" text-anchor="end" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif">Saturday</text>
  <rect x="108" y="317" width="2.12" height="12" rx="2" fill="color-mix(in srgb, var(--secondary) 55%, var(--light))"/>
  <text x="114.12" y="327" text-anchor="start" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif" font-weight="600">0.0001665</text>
  <text x="102" y="342" text-anchor="end" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif">Sunday</text>
  <rect x="108" y="332" width="2.67" height="12" rx="2" fill="color-mix(in srgb, var(--tertiary) 55%, var(--light))"/>
  <text x="114.67" y="342" text-anchor="start" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif" font-weight="600">0.0002097</text>
  <text x="8" y="363" fill="var(--dark)" font-size="12" font-family="system-ui, -apple-system, sans-serif" font-weight="600">Other</text>
  <text x="102" y="378" text-anchor="end" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif">Thanksgiving</text>
  <rect x="108" y="368" width="9.28" height="12" rx="2" fill="var(--secondary)"/>
  <text x="121.28" y="378" text-anchor="start" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif" font-weight="600">0.0007278</text>
  <text x="102" y="393" text-anchor="end" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif">Black Friday</text>
  <rect x="108" y="383" width="7.55" height="12" rx="2" fill="var(--tertiary)"/>
  <text x="119.55" y="393" text-anchor="start" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif" font-weight="600">0.0005921</text>
  <text x="102" y="408" text-anchor="end" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif">Saturday</text>
  <rect x="108" y="398" width="8.34" height="12" rx="2" fill="color-mix(in srgb, var(--secondary) 55%, var(--light))"/>
  <text x="120.34" y="408" text-anchor="start" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif" font-weight="600">0.0006538</text>
  <text x="102" y="423" text-anchor="end" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif">Sunday</text>
  <rect x="108" y="413" width="8.26" height="12" rx="2" fill="color-mix(in srgb, var(--tertiary) 55%, var(--light))"/>
  <text x="120.26" y="423" text-anchor="start" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif" font-weight="600">0.0006476</text>
</svg>
<figcaption>Cloudflare Radar official data feed, generated at 11:30 PM ET on 29 November 2026 and read at about 12:13 AM ET (America/New_York) on 30 November 2026. Actuals. Requests, not orders or spend.</figcaption>
</figure>
<p class="afr-chart-note" role="note"><strong>Note.</strong> Neither Grok nor Grok Bot is listed separately on this chart. Cloudflare's directory shows Grok Bot signs requests with Web Bot Auth; why either name is missing is unknown. <a href="#why-doesnt-cloudflare-radar-list-grok-or-grok-bot">Why this chart has no Grok or Grok Bot</a></p>


<details class="afr-cheatsheet-sources">
<summary>Data for this chart</summary>
<ul>
<li>Thanksgiving (UTC 2026-11-26): All 0.01319, Muse 0.009245, dots 0.002911, Gemini Tasks 0.0003084, Other 0.0007278</li>
<li>Black Friday (UTC 2026-11-27): All 0.01431, Muse 0.01184, dots 0.001579, Gemini Tasks 0.0003022, Other 0.0005921</li>
<li>Saturday (UTC 2026-11-28): All 0.01013, Muse 0.007987, dots 0.001326, Gemini Tasks 0.0001665, Other 0.0006538</li>
<li>Sunday (UTC 2026-11-29): All 0.009813, Muse 0.00742, dots 0.001536, Gemini Tasks 0.0002097, Other 0.0006476</li>
</ul>
</details>

The United States was 75.28% of global all-personal-agent traffic in that feed. That is a different base from the agent mix inside the United States, where Muse was 69.63%, dots 19.74%, Gemini Tasks 4.06%, and Other 6.57%. Claude Duet and Instinct appear in the feed's agent list, but their traffic series are unknown. "Other" groups Cloudsurf, DuckAssistbot, and ZipchatBot.[^ra-02]

<figure class="afr-cheatsheet-visual" id="chart-radar-us-share">
<svg role="img" viewBox="0 0 360 80" xmlns="http://www.w3.org/2000/svg" aria-labelledby="chart-radar-us-share-title chart-radar-us-share-desc">
  <title id="chart-radar-us-share-title">US share of global personal-agent traffic</title>
  <desc id="chart-radar-us-share-desc">In the Cloudflare Radar official feed, the United States was 75.28 percent of global all-personal-agent traffic.</desc>
  <rect width="360" height="80" fill="var(--light)"/>
  <text x="8" y="16" fill="var(--dark)" font-size="13" font-family="system-ui, -apple-system, sans-serif" font-weight="600">US share of global personal-agent traffic</text>
  <line x1="118" y1="48" x2="306" y2="48" stroke="var(--lightgray)" stroke-width="1"/>
  <line x1="118.0" y1="28" x2="118.0" y2="48" stroke="var(--lightgray)" stroke-width="1"/>
  <text x="118.0" y="60" text-anchor="middle" fill="var(--gray)" font-size="10" font-family="system-ui, -apple-system, sans-serif">0</text>
  <line x1="155.6" y1="28" x2="155.6" y2="48" stroke="var(--lightgray)" stroke-width="1"/>
  <text x="155.6" y="60" text-anchor="middle" fill="var(--gray)" font-size="10" font-family="system-ui, -apple-system, sans-serif">20</text>
  <line x1="193.2" y1="28" x2="193.2" y2="48" stroke="var(--lightgray)" stroke-width="1"/>
  <text x="193.2" y="60" text-anchor="middle" fill="var(--gray)" font-size="10" font-family="system-ui, -apple-system, sans-serif">40</text>
  <line x1="230.8" y1="28" x2="230.8" y2="48" stroke="var(--lightgray)" stroke-width="1"/>
  <text x="230.8" y="60" text-anchor="middle" fill="var(--gray)" font-size="10" font-family="system-ui, -apple-system, sans-serif">60</text>
  <line x1="268.4" y1="28" x2="268.4" y2="48" stroke="var(--lightgray)" stroke-width="1"/>
  <text x="268.4" y="60" text-anchor="middle" fill="var(--gray)" font-size="10" font-family="system-ui, -apple-system, sans-serif">80</text>
  <line x1="306.0" y1="28" x2="306.0" y2="48" stroke="var(--lightgray)" stroke-width="1"/>
  <text x="306.0" y="60" text-anchor="middle" fill="var(--gray)" font-size="10" font-family="system-ui, -apple-system, sans-serif">100</text>
  <text x="212.0" y="74" text-anchor="middle" fill="var(--gray)" font-size="10" font-family="system-ui, -apple-system, sans-serif">Share of global all-personal-agent traffic, percent</text>
  <text x="112" y="41" text-anchor="end" fill="var(--dark)" font-size="11" font-family="system-ui, -apple-system, sans-serif">United States</text>
  <rect x="118" y="28" width="141.53" height="16" rx="3" fill="var(--secondary)"/>
  <text x="263.53" y="40" text-anchor="start" fill="var(--dark)" font-size="11" font-family="system-ui, -apple-system, sans-serif" font-weight="600">75.28%</text>
</svg>
<figcaption>Cloudflare Radar official data feed, generated at 11:30 PM ET on 29 November 2026 and read at about 12:13 AM ET (America/New_York) on 30 November 2026. Actuals. Requests, not orders or spend.</figcaption>
</figure>

<details class="afr-cheatsheet-sources">
<summary>Data for this chart</summary>
<ul>
<li>United States: 75.28% of global all-personal-agent traffic</li>
</ul>
</details>

<figure class="afr-cheatsheet-visual" id="chart-radar-us-mix">
<svg role="img" viewBox="0 0 360 200" xmlns="http://www.w3.org/2000/svg" aria-labelledby="chart-radar-us-mix-title chart-radar-us-mix-desc">
  <title id="chart-radar-us-mix-title">Agent mix inside the United States</title>
  <desc id="chart-radar-us-mix-desc">Of personal-agent traffic in the United States, in the Cloudflare Radar official feed, Muse was 69.63 percent, dots 19.74 percent, Gemini Tasks 4.06 percent, and Other 6.57 percent. Claude Duet and Instinct series are unknown.</desc>
  <rect width="360" height="200" fill="var(--light)"/>
  <text x="8" y="16" fill="var(--dark)" font-size="13" font-family="system-ui, -apple-system, sans-serif" font-weight="600">Agent mix inside the United States</text>
  <line x1="118" y1="168" x2="306" y2="168" stroke="var(--lightgray)" stroke-width="1"/>
  <line x1="118.0" y1="28" x2="118.0" y2="168" stroke="var(--lightgray)" stroke-width="1"/>
  <text x="118.0" y="180" text-anchor="middle" fill="var(--gray)" font-size="10" font-family="system-ui, -apple-system, sans-serif">0</text>
  <line x1="165.0" y1="28" x2="165.0" y2="168" stroke="var(--lightgray)" stroke-width="1"/>
  <text x="165.0" y="180" text-anchor="middle" fill="var(--gray)" font-size="10" font-family="system-ui, -apple-system, sans-serif">20</text>
  <line x1="212.0" y1="28" x2="212.0" y2="168" stroke="var(--lightgray)" stroke-width="1"/>
  <text x="212.0" y="180" text-anchor="middle" fill="var(--gray)" font-size="10" font-family="system-ui, -apple-system, sans-serif">40</text>
  <line x1="259.0" y1="28" x2="259.0" y2="168" stroke="var(--lightgray)" stroke-width="1"/>
  <text x="259.0" y="180" text-anchor="middle" fill="var(--gray)" font-size="10" font-family="system-ui, -apple-system, sans-serif">60</text>
  <line x1="306.0" y1="28" x2="306.0" y2="168" stroke="var(--lightgray)" stroke-width="1"/>
  <text x="306.0" y="180" text-anchor="middle" fill="var(--gray)" font-size="10" font-family="system-ui, -apple-system, sans-serif">80</text>
  <text x="212.0" y="194" text-anchor="middle" fill="var(--gray)" font-size="10" font-family="system-ui, -apple-system, sans-serif">Share of US personal-agent traffic, percent</text>
  <text x="112" y="41" text-anchor="end" fill="var(--dark)" font-size="11" font-family="system-ui, -apple-system, sans-serif">Muse</text>
  <rect x="118" y="28" width="163.63" height="16" rx="3" fill="var(--secondary)"/>
  <text x="285.63" y="40" text-anchor="start" fill="var(--dark)" font-size="11" font-family="system-ui, -apple-system, sans-serif" font-weight="600">69.63%</text>
  <text x="112" y="65" text-anchor="end" fill="var(--dark)" font-size="11" font-family="system-ui, -apple-system, sans-serif">dots</text>
  <rect x="118" y="52" width="46.39" height="16" rx="3" fill="var(--tertiary)"/>
  <text x="168.39" y="64" text-anchor="start" fill="var(--dark)" font-size="11" font-family="system-ui, -apple-system, sans-serif" font-weight="600">19.74%</text>
  <text x="112" y="89" text-anchor="end" fill="var(--dark)" font-size="11" font-family="system-ui, -apple-system, sans-serif">Gemini Tasks</text>
  <rect x="118" y="76" width="9.54" height="16" rx="3" fill="color-mix(in srgb, var(--secondary) 55%, var(--light))"/>
  <text x="131.54" y="88" text-anchor="start" fill="var(--dark)" font-size="11" font-family="system-ui, -apple-system, sans-serif" font-weight="600">4.06%</text>
  <text x="112" y="113" text-anchor="end" fill="var(--dark)" font-size="11" font-family="system-ui, -apple-system, sans-serif">Other</text>
  <rect x="118" y="100" width="15.44" height="16" rx="3" fill="color-mix(in srgb, var(--tertiary) 55%, var(--light))"/>
  <text x="137.44" y="112" text-anchor="start" fill="var(--dark)" font-size="11" font-family="system-ui, -apple-system, sans-serif" font-weight="600">6.57%</text>
  <text x="112" y="137" text-anchor="end" fill="var(--dark)" font-size="11" font-family="system-ui, -apple-system, sans-serif">Claude Duet</text>
  <rect x="118" y="124" width="188" height="16" rx="3" fill="none" stroke="var(--lightgray)" stroke-width="1" stroke-dasharray="3 2"/>
  <text x="124" y="136" fill="var(--gray)" font-size="11" font-family="system-ui, -apple-system, sans-serif">unknown</text>
  <text x="112" y="161" text-anchor="end" fill="var(--dark)" font-size="11" font-family="system-ui, -apple-system, sans-serif">Instinct</text>
  <rect x="118" y="148" width="188" height="16" rx="3" fill="none" stroke="var(--lightgray)" stroke-width="1" stroke-dasharray="3 2"/>
  <text x="124" y="160" fill="var(--gray)" font-size="11" font-family="system-ui, -apple-system, sans-serif">unknown</text>
</svg>
<figcaption>Cloudflare Radar official data feed, generated at 11:30 PM ET on 29 November 2026 and read at about 12:13 AM ET (America/New_York) on 30 November 2026. Actuals. Requests, not orders or spend.</figcaption>
</figure>
<p class="afr-chart-note" role="note"><strong>Note.</strong> Neither Grok nor Grok Bot is listed separately on this chart. Cloudflare's directory shows Grok Bot signs requests with Web Bot Auth; why either name is missing is unknown. <a href="#why-doesnt-cloudflare-radar-list-grok-or-grok-bot">Why this chart has no Grok or Grok Bot</a></p>


<details class="afr-cheatsheet-sources">
<summary>Data for this chart</summary>
<ul>
<li>Muse 69.63%</li>
<li>dots 19.74%</li>
<li>Gemini Tasks 4.06%</li>
<li>Other 6.57%</li>
<li>Claude Duet: unknown (not in the feed series)</li>
<li>Instinct: unknown (not in the feed series)</li>
</ul>
</details>

The hourly series ends at 10:00 PM ET on Sunday, 29 November 2026. Later Sunday-evening hours are unknown.[^ra-02]

## How many personal-agent requests were allowed or blocked?

In the same official feed, 98.3% of personal-agent requests were allowed, against a baseline of 96.62%. 1.702% were blocked or challenged, against a baseline of 3.379%. These are actuals. The feed does not say that a blocked or challenged request was malicious. How the Radar page itself rounded these figures on this reading is unknown.[^ra-02]

<figure class="afr-cheatsheet-visual" id="chart-radar-allowed">
<svg role="img" viewBox="0 0 360 111" xmlns="http://www.w3.org/2000/svg" aria-labelledby="chart-radar-allowed-title chart-radar-allowed-desc">
  <title id="chart-radar-allowed-title">Personal-agent requests allowed</title>
  <desc id="chart-radar-allowed-desc">In the Cloudflare Radar official feed, 98.3 percent of personal-agent requests were allowed, against a baseline of 96.62 percent.</desc>
  <rect width="360" height="111" fill="var(--light)"/>
  <text x="8" y="16" fill="var(--dark)" font-size="13" font-family="system-ui, -apple-system, sans-serif" font-weight="600">Personal-agent requests allowed</text>
  <line x1="126" y1="79" x2="312" y2="79" stroke="var(--lightgray)" stroke-width="1"/>
  <line x1="126.0" y1="28" x2="126.0" y2="79" stroke="var(--lightgray)" stroke-width="1"/>
  <text x="126.0" y="91" text-anchor="middle" fill="var(--gray)" font-size="10" font-family="system-ui, -apple-system, sans-serif">0</text>
  <line x1="163.2" y1="28" x2="163.2" y2="79" stroke="var(--lightgray)" stroke-width="1"/>
  <text x="163.2" y="91" text-anchor="middle" fill="var(--gray)" font-size="10" font-family="system-ui, -apple-system, sans-serif">20</text>
  <line x1="200.4" y1="28" x2="200.4" y2="79" stroke="var(--lightgray)" stroke-width="1"/>
  <text x="200.4" y="91" text-anchor="middle" fill="var(--gray)" font-size="10" font-family="system-ui, -apple-system, sans-serif">40</text>
  <line x1="237.6" y1="28" x2="237.6" y2="79" stroke="var(--lightgray)" stroke-width="1"/>
  <text x="237.6" y="91" text-anchor="middle" fill="var(--gray)" font-size="10" font-family="system-ui, -apple-system, sans-serif">60</text>
  <line x1="274.8" y1="28" x2="274.8" y2="79" stroke="var(--lightgray)" stroke-width="1"/>
  <text x="274.8" y="91" text-anchor="middle" fill="var(--gray)" font-size="10" font-family="system-ui, -apple-system, sans-serif">80</text>
  <line x1="312.0" y1="28" x2="312.0" y2="79" stroke="var(--lightgray)" stroke-width="1"/>
  <text x="312.0" y="91" text-anchor="middle" fill="var(--gray)" font-size="10" font-family="system-ui, -apple-system, sans-serif">100</text>
  <text x="219.0" y="105" text-anchor="middle" fill="var(--gray)" font-size="10" font-family="system-ui, -apple-system, sans-serif">Percent of personal-agent requests</text>
  <text x="8" y="39" fill="var(--dark)" font-size="12" font-family="system-ui, -apple-system, sans-serif" font-weight="600">Allowed</text>
  <text x="120" y="55" text-anchor="end" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif">This reading</text>
  <rect x="126" y="44" width="182.84" height="14" rx="2" fill="var(--secondary)"/>
  <text x="304.84" y="56" text-anchor="end" fill="var(--light)" font-size="10" font-family="system-ui, -apple-system, sans-serif" font-weight="600">98.3%</text>
  <text x="120" y="72" text-anchor="end" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif">1–7 Oct baseline</text>
  <rect x="126" y="61" width="179.71" height="14" rx="2" fill="var(--tertiary)"/>
  <text x="301.71" y="73" text-anchor="end" fill="var(--light)" font-size="10" font-family="system-ui, -apple-system, sans-serif" font-weight="600">96.62%</text>
</svg>
<figcaption>Cloudflare Radar official data feed, generated at 11:30 PM ET on 29 November 2026 and read at about 12:13 AM ET (America/New_York) on 30 November 2026. Actuals. Requests, not orders or spend.</figcaption>
</figure>

<details class="afr-cheatsheet-sources">
<summary>Data for this chart</summary>
<ul>
<li>Allowed this reading: 98.3%</li>
<li>Allowed baseline (1–7 October): 96.62%</li>
</ul>
</details>

<figure class="afr-cheatsheet-visual" id="chart-radar-blocked">
<svg role="img" viewBox="0 0 360 111" xmlns="http://www.w3.org/2000/svg" aria-labelledby="chart-radar-blocked-title chart-radar-blocked-desc">
  <title id="chart-radar-blocked-title">Blocked or challenged requests</title>
  <desc id="chart-radar-blocked-desc">In the Cloudflare Radar official feed, 1.702 percent of personal-agent requests were blocked or challenged, against a baseline of 3.379 percent. The feed does not say that a blocked or challenged request was malicious.</desc>
  <rect width="360" height="111" fill="var(--light)"/>
  <text x="8" y="16" fill="var(--dark)" font-size="13" font-family="system-ui, -apple-system, sans-serif" font-weight="600">Blocked or challenged requests</text>
  <line x1="126" y1="79" x2="312" y2="79" stroke="var(--lightgray)" stroke-width="1"/>
  <line x1="126.0" y1="28" x2="126.0" y2="79" stroke="var(--lightgray)" stroke-width="1"/>
  <text x="126.0" y="91" text-anchor="middle" fill="var(--gray)" font-size="10" font-family="system-ui, -apple-system, sans-serif">0</text>
  <line x1="163.2" y1="28" x2="163.2" y2="79" stroke="var(--lightgray)" stroke-width="1"/>
  <text x="163.2" y="91" text-anchor="middle" fill="var(--gray)" font-size="10" font-family="system-ui, -apple-system, sans-serif">1</text>
  <line x1="200.4" y1="28" x2="200.4" y2="79" stroke="var(--lightgray)" stroke-width="1"/>
  <text x="200.4" y="91" text-anchor="middle" fill="var(--gray)" font-size="10" font-family="system-ui, -apple-system, sans-serif">2</text>
  <line x1="237.6" y1="28" x2="237.6" y2="79" stroke="var(--lightgray)" stroke-width="1"/>
  <text x="237.6" y="91" text-anchor="middle" fill="var(--gray)" font-size="10" font-family="system-ui, -apple-system, sans-serif">3</text>
  <line x1="274.8" y1="28" x2="274.8" y2="79" stroke="var(--lightgray)" stroke-width="1"/>
  <text x="274.8" y="91" text-anchor="middle" fill="var(--gray)" font-size="10" font-family="system-ui, -apple-system, sans-serif">4</text>
  <line x1="312.0" y1="28" x2="312.0" y2="79" stroke="var(--lightgray)" stroke-width="1"/>
  <text x="312.0" y="91" text-anchor="middle" fill="var(--gray)" font-size="10" font-family="system-ui, -apple-system, sans-serif">5</text>
  <text x="219.0" y="105" text-anchor="middle" fill="var(--gray)" font-size="10" font-family="system-ui, -apple-system, sans-serif">Percent of personal-agent requests</text>
  <text x="8" y="39" fill="var(--dark)" font-size="12" font-family="system-ui, -apple-system, sans-serif" font-weight="600">Blocked or challenged</text>
  <text x="120" y="55" text-anchor="end" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif">This reading</text>
  <rect x="126" y="44" width="63.31" height="14" rx="2" fill="var(--secondary)"/>
  <text x="193.31" y="56" text-anchor="start" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif" font-weight="600">1.702%</text>
  <text x="120" y="72" text-anchor="end" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif">1–7 Oct baseline</text>
  <rect x="126" y="61" width="125.70" height="14" rx="2" fill="var(--tertiary)"/>
  <text x="255.70" y="73" text-anchor="start" fill="var(--dark)" font-size="10" font-family="system-ui, -apple-system, sans-serif" font-weight="600">3.379%</text>
</svg>
<figcaption>Cloudflare Radar official data feed, generated at 11:30 PM ET on 29 November 2026 and read at about 12:13 AM ET (America/New_York) on 30 November 2026. Actuals. Requests, not orders or spend.</figcaption>
</figure>

<details class="afr-cheatsheet-sources">
<summary>Data for this chart</summary>
<ul>
<li>Blocked or challenged this reading: 1.702%</li>
<li>Blocked or challenged baseline (1–7 October): 3.379%</li>
</ul>
</details>

## Do the holiday reports measure the same thing?

No. Forter, Accertify and Adobe figures are each vendor-reported. Adobe's U.S. online spend figures are not specifically about agents. The four should not be added together or read as one series. The figures below were read at about 12:13 AM ET on 30 November 2026.

**Cloudflare Radar.** Personal-agent requests on Cloudflare's network. Actuals from the official feed. Last-7-day personal-agent share 0.05176%, against a 0.01892% baseline. The United States was 75.28% of global all-personal-agent traffic. Shopping-request changes versus 1–7 October were 526.4 (all), 925.0 (Muse), 129.7 (dots), 605.9 (Gemini Tasks) and 208.8 (Other). The hourly series ends at 10:00 PM ET on Sunday, 29 November 2026.[^ra-02]

**Forter.** Orders and spend Forter identified as placed by AI agents on its merchant network. Vendor-reported actuals. Agentic orders so far this Cyber Week (26–30 November 2026) were 116× a year earlier. The average agentic order was $220, against $98 for direct purchases. That was 15.6× the first week of the latest 90 days (31 August–28 November 2026). 20% of agentic orders checked out through a commerce protocol in the week of 16 November 2026. Over the last 7 days (22–28 November), the share of agentic orders was Muse 53%, Grok 19%, ChatGPT 18%, Instinct 6%, ChatGPT Agent 2% and Google 2%. The public daily API window in that 12:13 AM ET reading covers 22–28 November 2026; Sunday, 29 November, is unknown in that API.[^ft-02][^ft-03] Forter's public page labels the series Grok (xAI); the API segment is GROK_BOT. In that same reading, GROK_BOT's share of agentic orders was 19.28% on Thanksgiving, 18.04% on Black Friday, and 18.38% on Saturday, and its 7-day average order was $323.4.[^ft-03] A later reading at about 11:17 AM ET on 30 November 2026, covering 23–29 November, puts Sunday at 18.39%.[^ft-04]

<figure class="afr-cheatsheet-visual" id="chart-forter-mix">
<svg role="img" viewBox="0 0 360 200" xmlns="http://www.w3.org/2000/svg" aria-labelledby="chart-forter-mix-title chart-forter-mix-desc">
  <title id="chart-forter-mix-title">Forter share of agentic orders, 22–28 Nov</title>
  <desc id="chart-forter-mix-desc">Forter vendor-reported actuals for share of agentic orders over the last 7 days, 22–28 November 2026, as shown at about 12:13 AM ET on 30 November 2026: Muse 53 percent, Grok 19 percent, ChatGPT 18 percent, Instinct 6 percent, ChatGPT Agent 2 percent, and Google 2 percent.</desc>
  <rect width="360" height="200" fill="var(--light)"/>
  <text x="8" y="16" fill="var(--dark)" font-size="13" font-family="system-ui, -apple-system, sans-serif" font-weight="600">Forter share of agentic orders, 22–28 Nov</text>
  <line x1="118" y1="168" x2="306" y2="168" stroke="var(--lightgray)" stroke-width="1"/>
  <line x1="118.0" y1="28" x2="118.0" y2="168" stroke="var(--lightgray)" stroke-width="1"/>
  <text x="118.0" y="180" text-anchor="middle" fill="var(--gray)" font-size="10" font-family="system-ui, -apple-system, sans-serif">0</text>
  <line x1="180.66666666666666" y1="28" x2="180.66666666666666" y2="168" stroke="var(--lightgray)" stroke-width="1"/>
  <text x="180.66666666666666" y="180" text-anchor="middle" fill="var(--gray)" font-size="10" font-family="system-ui, -apple-system, sans-serif">20</text>
  <line x1="243.33333333333331" y1="28" x2="243.33333333333331" y2="168" stroke="var(--lightgray)" stroke-width="1"/>
  <text x="243.33333333333331" y="180" text-anchor="middle" fill="var(--gray)" font-size="10" font-family="system-ui, -apple-system, sans-serif">40</text>
  <line x1="306.0" y1="28" x2="306.0" y2="168" stroke="var(--lightgray)" stroke-width="1"/>
  <text x="306.0" y="180" text-anchor="middle" fill="var(--gray)" font-size="10" font-family="system-ui, -apple-system, sans-serif">60</text>
  <text x="212.0" y="194" text-anchor="middle" fill="var(--gray)" font-size="10" font-family="system-ui, -apple-system, sans-serif">Share of agentic orders, percent</text>
  <text x="112" y="41" text-anchor="end" fill="var(--dark)" font-size="11" font-family="system-ui, -apple-system, sans-serif">Muse</text>
  <rect x="118" y="28" width="166.07" height="16" rx="3" fill="var(--secondary)"/>
  <text x="288.07" y="40" text-anchor="start" fill="var(--dark)" font-size="11" font-family="system-ui, -apple-system, sans-serif" font-weight="600">53%</text>
  <text x="112" y="65" text-anchor="end" fill="var(--dark)" font-size="11" font-family="system-ui, -apple-system, sans-serif">Grok</text>
  <rect x="118" y="52" width="59.53" height="16" rx="3" fill="var(--tertiary)"/>
  <text x="181.53" y="64" text-anchor="start" fill="var(--dark)" font-size="11" font-family="system-ui, -apple-system, sans-serif" font-weight="600">19%</text>
  <text x="112" y="89" text-anchor="end" fill="var(--dark)" font-size="11" font-family="system-ui, -apple-system, sans-serif">ChatGPT</text>
  <rect x="118" y="76" width="56.40" height="16" rx="3" fill="color-mix(in srgb, var(--secondary) 55%, var(--light))"/>
  <text x="178.40" y="88" text-anchor="start" fill="var(--dark)" font-size="11" font-family="system-ui, -apple-system, sans-serif" font-weight="600">18%</text>
  <text x="112" y="113" text-anchor="end" fill="var(--dark)" font-size="11" font-family="system-ui, -apple-system, sans-serif">Instinct</text>
  <rect x="118" y="100" width="18.80" height="16" rx="3" fill="color-mix(in srgb, var(--tertiary) 55%, var(--light))"/>
  <text x="140.80" y="112" text-anchor="start" fill="var(--dark)" font-size="11" font-family="system-ui, -apple-system, sans-serif" font-weight="600">6%</text>
  <text x="112" y="137" text-anchor="end" fill="var(--dark)" font-size="11" font-family="system-ui, -apple-system, sans-serif">ChatGPT Agent</text>
  <rect x="118" y="124" width="6.27" height="16" rx="3" fill="var(--darkgray)"/>
  <text x="128.27" y="136" text-anchor="start" fill="var(--dark)" font-size="11" font-family="system-ui, -apple-system, sans-serif" font-weight="600">2%</text>
  <text x="112" y="161" text-anchor="end" fill="var(--dark)" font-size="11" font-family="system-ui, -apple-system, sans-serif">Google</text>
  <rect x="118" y="148" width="6.27" height="16" rx="3" fill="color-mix(in srgb, var(--dark) 50%, var(--light))"/>
  <text x="128.27" y="160" text-anchor="start" fill="var(--dark)" font-size="11" font-family="system-ui, -apple-system, sans-serif" font-weight="600">2%</text>
</svg>
<figcaption>Forter Agentic BFCM page, vendor-reported actuals, read at about 12:13 AM ET (America/New_York) on 30 November 2026. Last 7 days are 22–28 November 2026. Sunday is unknown in Forter's public daily API.</figcaption>
</figure>

<details class="afr-cheatsheet-sources">
<summary>Data for this chart</summary>
<ul>
<li>Muse 53%</li>
<li>Grok 19%</li>
<li>ChatGPT 18%</li>
<li>Instinct 6%</li>
<li>ChatGPT Agent 2%</li>
<li>Google 2%</li>
</ul>
</details>

**Accertify.** Agent-facilitated transactions and agentic average order value among Accertify clients on Black Friday. Vendor-reported actuals, from an early analysis of 27 November client activity. 55% of merchants experienced agent-facilitated transactions, but it appeared in well under 1% of all purchases. Muse accounted for approximately 70% of detected agentic orders. Agentic average order value was $209. Findings reflect Accertify client activity and are not intended to represent total retail ecommerce sales. No Saturday or Sunday Accertify readout is in the sources cited here.[^ac-01]

**Adobe.** U.S. online spend (not specifically agent shopping), and AI-driven traffic to U.S. retail sites. Mix of actuals and forecasts. On the spending table, Thanksgiving was 7.1 and Black Friday was 13.1 (billions, actuals); Saturday and Sunday were blank. The holiday report states Black Friday U.S. online spend of $13.1 billion, an actual, and Cyber Monday of $15.1 billion, a forecast. AI-driven traffic: Thanksgiving growth accelerated to 163% year over year, worded as an actual; overall year-over-year growth is projected to reach 130%, a season-long forecast. A Black Friday, Saturday, or Sunday AI-traffic actual on the Adobe pages cited here is unknown.[^ad-01][^ad-02]

<figure class="afr-cheatsheet-visual" id="chart-adobe-spend">
<svg role="img" viewBox="0 0 360 176" xmlns="http://www.w3.org/2000/svg" aria-labelledby="chart-adobe-spend-title chart-adobe-spend-desc">
  <title id="chart-adobe-spend-title">Adobe: U.S. online spend on key dates</title>
  <desc id="chart-adobe-spend-desc">Adobe Digital Insights vendor-reported U.S. online spend in billions, as shown at about 12:13 AM ET on 30 November 2026: Thanksgiving 7.1, Black Friday 13.1, both actuals. Saturday, Sunday, and Cyber Monday were blank on the key-dates table, so those values are unknown. These figures are not specifically about agent shopping.</desc>
  <rect width="360" height="176" fill="var(--light)"/>
  <text x="8" y="16" fill="var(--dark)" font-size="13" font-family="system-ui, -apple-system, sans-serif" font-weight="600">Adobe: U.S. online spend on key dates</text>
  <line x1="118" y1="144" x2="306" y2="144" stroke="var(--lightgray)" stroke-width="1"/>
  <line x1="118.0" y1="28" x2="118.0" y2="144" stroke="var(--lightgray)" stroke-width="1"/>
  <text x="118.0" y="156" text-anchor="middle" fill="var(--gray)" font-size="10" font-family="system-ui, -apple-system, sans-serif">0</text>
  <line x1="180.66666666666666" y1="28" x2="180.66666666666666" y2="144" stroke="var(--lightgray)" stroke-width="1"/>
  <text x="180.66666666666666" y="156" text-anchor="middle" fill="var(--gray)" font-size="10" font-family="system-ui, -apple-system, sans-serif">5</text>
  <line x1="243.33333333333331" y1="28" x2="243.33333333333331" y2="144" stroke="var(--lightgray)" stroke-width="1"/>
  <text x="243.33333333333331" y="156" text-anchor="middle" fill="var(--gray)" font-size="10" font-family="system-ui, -apple-system, sans-serif">10</text>
  <line x1="306.0" y1="28" x2="306.0" y2="144" stroke="var(--lightgray)" stroke-width="1"/>
  <text x="306.0" y="156" text-anchor="middle" fill="var(--gray)" font-size="10" font-family="system-ui, -apple-system, sans-serif">15</text>
  <text x="212.0" y="170" text-anchor="middle" fill="var(--gray)" font-size="10" font-family="system-ui, -apple-system, sans-serif">U.S. online spend, billions</text>
  <text x="112" y="41" text-anchor="end" fill="var(--dark)" font-size="11" font-family="system-ui, -apple-system, sans-serif">Thanksgiving</text>
  <rect x="118" y="28" width="88.99" height="16" rx="3" fill="var(--secondary)"/>
  <text x="210.99" y="40" text-anchor="start" fill="var(--dark)" font-size="11" font-family="system-ui, -apple-system, sans-serif" font-weight="600">7.1</text>
  <text x="112" y="65" text-anchor="end" fill="var(--dark)" font-size="11" font-family="system-ui, -apple-system, sans-serif">Black Friday</text>
  <rect x="118" y="52" width="164.19" height="16" rx="3" fill="var(--tertiary)"/>
  <text x="286.19" y="64" text-anchor="start" fill="var(--dark)" font-size="11" font-family="system-ui, -apple-system, sans-serif" font-weight="600">13.1</text>
  <text x="112" y="89" text-anchor="end" fill="var(--dark)" font-size="11" font-family="system-ui, -apple-system, sans-serif">Saturday</text>
  <rect x="118" y="76" width="188" height="16" rx="3" fill="none" stroke="var(--lightgray)" stroke-width="1" stroke-dasharray="3 2"/>
  <text x="124" y="88" fill="var(--gray)" font-size="11" font-family="system-ui, -apple-system, sans-serif">unknown</text>
  <text x="112" y="113" text-anchor="end" fill="var(--dark)" font-size="11" font-family="system-ui, -apple-system, sans-serif">Sunday</text>
  <rect x="118" y="100" width="188" height="16" rx="3" fill="none" stroke="var(--lightgray)" stroke-width="1" stroke-dasharray="3 2"/>
  <text x="124" y="112" fill="var(--gray)" font-size="11" font-family="system-ui, -apple-system, sans-serif">unknown</text>
  <text x="112" y="137" text-anchor="end" fill="var(--dark)" font-size="11" font-family="system-ui, -apple-system, sans-serif">Cyber Monday</text>
  <rect x="118" y="124" width="188" height="16" rx="3" fill="none" stroke="var(--lightgray)" stroke-width="1" stroke-dasharray="3 2"/>
  <text x="124" y="136" fill="var(--gray)" font-size="11" font-family="system-ui, -apple-system, sans-serif">unknown</text>
</svg>
<figcaption>Adobe "Spending on key dates" table, vendor-reported, read at about 12:13 AM ET (America/New_York) on 30 November 2026. These figures are U.S. online spend, not specifically agent shopping. Saturday, Sunday, and Cyber Monday were blank on this table. The separate holiday report states a Cyber Monday forecast of $15.1 billion, which is not plotted here.</figcaption>
</figure>

<details class="afr-cheatsheet-sources">
<summary>Data for this chart</summary>
<ul>
<li>Thanksgiving: 7.1 (actual)</li>
<li>Black Friday: 13.1 (actual)</li>
<li>Saturday: unknown (blank on the table)</li>
<li>Sunday: unknown (blank on the table)</li>
<li>Cyber Monday: unknown on this table (the holiday report states a $15.1 billion forecast, not plotted)</li>
</ul>
</details>

**Stripe Link (third-party).** Stripe's chief economist, in a post on his personal X account that is not an official Stripe release, used Link data, which he calls "one slice of Stripe’s total agentic transactions". He says Black Friday, 27 November 2026, was the busiest agentic day so far, with volume up 36% and transaction count up 32% against the prior peak day, 25 November. Against the Friday before, spend rose 95% and purchases 71%. Dollar amounts are unknown.[^sp-05]

## Which agents can pay, and who approves?

The traffic and order figures above do not, by themselves, say whether an agent can complete a payment or who has to approve it. The cards below are from the official product pages already cited on this wiki, not from the holiday traffic reports.

<div class="afr-pay-list">
<div class="afr-pay-card">
<p class="afr-pay-name"><a href="../personal-money/meta-muse.md">Meta Muse</a></p>
<p><strong>Can it pay a merchant?</strong> Yes. It can buy online with <a href="../payments/link-wallet-for-agents.md">Link</a> or a saved card, and can shop Walmart, Gopuff, and JD Sports in the UK, with your approval.</p>
<p><strong>Who approves?</strong> Muse always asks for your approval before completing a purchase. On Walmart, you also set a spending limit in your <a href="../glossary.md#agent-profile">Agent Profile</a>.</p>
</div>
<div class="afr-pay-card">
<p class="afr-pay-name"><a href="../personal-money/openai-dots.md">OpenAI dots</a></p>
<p><strong>Can it pay a merchant?</strong> Yes. A dot can buy with a card you saved on a merchant's website.</p>
<p><strong>Who approves?</strong> The purchase needs your approval, which may be given in advance when that approval specifically covers the purchase.</p>
</div>
<div class="afr-pay-card">
<p class="afr-pay-name"><a href="../personal-money/grok-bot.md">Grok Bot</a></p>
<p><strong>Can it pay a merchant?</strong> Yes. It can pay at checkout with Stripe Link or <a href="../personal-money/x-money.md">X Money</a>.</p>
<p><strong>Who approves?</strong> A Link purchase shows the amount to Allow or Deny. Every X Money action that moves money needs its own approval.</p>
</div>
<div class="afr-pay-card">
<p class="afr-pay-name"><a href="../personal-money/instinct.md">Instinct</a></p>
<p><strong>Can it pay a merchant?</strong> Stripe says <a href="../payments/link-wallet-for-agents.md">Link's agent wallet</a> helps power Instinct's payments.</p>
<p><strong>Who approves?</strong> A purchase-by-purchase approval step for Instinct itself is not described in the Instinct sources cited here, so it is unknown. Plaid says Instinct asks for approval before next steps such as drafting a dispute.</p>
</div>
<div class="afr-pay-card">
<p class="afr-pay-name"><a href="../personal-money/gemini-tasks.md">Tasks in Gemini</a></p>
<p><strong>Can it pay a merchant?</strong> Yes. It can shop and check out with Google Pay, and Google says it uses the <a href="../glossary.md#ap2">Agent Payments Protocol (AP2)</a>.</p>
<p><strong>Who approves?</strong> You can set a hard spending cap. Gemini is designed to ask for confirmation or pre-approval before clicking Buy, unless you set a routine action to Always allow. The countries where checkout works, beyond the United States, are unknown.</p>
</div>
<div class="afr-pay-card">
<p class="afr-pay-name"><a href="../personal-money/claude-duet.md">Claude Duet</a></p>
<p><strong>Can it pay a merchant?</strong> Yes. It pays with a one-time card from a wallet such as Link.</p>
<p><strong>Who approves?</strong> You approve the purchase in your Link app. Paying or sending money cannot be covered by a don't-ask-again rule.</p>
</div>
<div class="afr-pay-card">
<p class="afr-pay-name"><a href="../payments/chatgpt-wallet.md">ChatGPT Wallet</a></p>
<p><strong>Can it pay a merchant?</strong> Yes. After you approve, the card network supplies a one-purchase payment token.</p>
<p><strong>Who approves?</strong> You review the items, total and card, then approve each purchase with a biometric check. The terms also allow granting ChatGPT authority to approve purchases in advance.</p>
</div>
</div>

Sources for the cards above: Muse,[^mm-01][^wm-02][^gp-01][^jd-01] dots,[^oa-08][^oa-07] Grok Bot,[^gb-05][^gb-01] Instinct,[^sp-01][^pb-09] Tasks in Gemini,[^gg-04] Claude Duet,[^cl-03] and ChatGPT Wallet.[^oa-01][^oa-03]

Radar's "Other" group (Cloudsurf, DuckAssistbot, and ZipchatBot) has no pages on this wiki. Whether those agents can pay a merchant, and who approves, is unknown.

## Frequently asked questions

### How much did AI agents shop over Thanksgiving weekend 2026?

They were not measured as one series. In Cloudflare Radar's official feed, generated at 11:30 PM ET on 29 November 2026 and read at about 12:13 AM ET (America/New_York) on 30 November 2026, the change in requests to cart, payment and purchase pages in the last 7 days versus 1–7 October was 526.4 for all personal agents and 925.0 for Muse. Those are request actuals, not orders or spend.[^ra-02] Forter, Accertify and Adobe published separate vendor-reported order, spend or traffic figures, some of which are forecasts, as shown on this page.[^ft-02][^ft-03][^ac-01][^ad-01][^ad-02]

### Do Cloudflare Radar, Forter, Accertify and Adobe measure the same thing?

No. The figures on this page were read at about 12:13 AM ET (America/New_York) on 30 November 2026. Cloudflare Radar measures personal-agent requests on its network.[^ra-02] Forter measures orders and spend it identified as placed by AI agents on its merchant network.[^ft-02][^ft-03] Accertify measures agent-facilitated transactions among its clients on Black Friday.[^ac-01] Adobe measures U.S. online spend, which is not specifically about agents, and AI-driven traffic to U.S. retail sites.[^ad-01][^ad-02] The four should not be added together or read as one series.

### How did personal-agent requests change from Thanksgiving to Sunday 2026?

In Cloudflare Radar's official feed, generated at 11:30 PM ET on 29 November 2026 and read at about 12:13 AM ET (America/New_York) on 30 November 2026, all-activity request multiples peaked on Black Friday at 3.197 for all personal agents, then were 2.955 on Saturday and 2.936 on Sunday. Shopping-page request multiples peaked on Black Friday at 0.01431 for all personal agents. The units are multiples of the average day of all personal-agent all-activity requests over 1–7 October 2026, not of each agent's own baseline.[^ra-02]

### How many personal-agent requests were allowed or blocked?

In the same Cloudflare Radar official feed, read at about 12:13 AM ET (America/New_York) on 30 November 2026, 98.3% of personal-agent requests were allowed, against a baseline of 96.62%. 1.702% were blocked or challenged, against a baseline of 3.379%. These are actuals. The feed does not say that a blocked or challenged request was malicious.[^ra-02]

### Which personal agents can pay a merchant, and who approves?

Traffic and order figures from Thanksgiving weekend 2026 do not answer this. Official product pages cited on this wiki, retrieved 15–27 November 2026, say Muse, dots, Grok Bot, Tasks in Gemini, Claude Duet, and ChatGPT Wallet can pay a merchant, each with its own approval step, as described above.[^mm-01][^wm-02][^gp-01][^jd-01][^oa-08][^oa-07][^gb-05][^gb-01][^gg-04][^cl-03][^oa-01][^oa-03] Stripe says Link's agent wallet helps power Instinct's payments; a purchase-by-purchase approval step for Instinct itself is unknown in the Instinct sources cited here.[^sp-01][^pb-09] Whether Cloudsurf, DuckAssistbot, or ZipchatBot can pay is unknown.

### Why doesn't Cloudflare Radar list Grok or Grok Bot?

Neither Grok nor Grok Bot is listed separately on Radar's holiday charts. The page says agents appear once they sign with Web Bot Auth, and Cloudflare's bots directory lists Grok Bot as signing that way, but Cloudflare does not say why either name is missing, so the reason is unknown.[^ra-03][^ra-04] Forter's public page, vendor-reported actuals, puts Grok at 19% of agentic orders over 22–28 November 2026; its API names that segment GROK_BOT.[^ft-02][^ft-03]

### What is still unknown from these holiday reports?

How the Cloudflare Radar page itself rounded these figures on the reading at about 12:13 AM ET (America/New_York) on 30 November 2026; request series for Claude Duet and Instinct in the Radar feed; a split of Radar shopping requests into separate cart, payment, and purchase series; Radar hourly figures after 10:00 PM ET on Sunday, 29 November 2026; an hourly Forter order series for the weekend (Sunday was unknown in the 12:13 AM ET Forter API reading; a later reading at about 11:17 AM ET includes it); Adobe Saturday and Sunday U.S. online spend, and Adobe AI-traffic actuals for Black Friday, Saturday, or Sunday; whether Cloudsurf, DuckAssistbot, or ZipchatBot can pay a merchant, and who approves; and a purchase-by-purchase approval step for Instinct itself, beyond what Stripe and Plaid say on the pages cited above.

## Unknown

- How the Cloudflare Radar page itself rounded these figures on this reading.
- Request series for Claude Duet and Instinct in the Radar feed.
- A split of Radar shopping requests into separate cart, payment, and purchase series.
- Radar hourly figures after 10:00 PM ET on Sunday, 29 November 2026.
- An hourly Forter order series for the weekend. Sunday, 29 November 2026, was unknown in the 12:13 AM ET Forter API reading; a later reading at about 11:17 AM ET includes it.[^ft-04]
- Adobe Saturday and Sunday U.S. online spend, and Adobe AI-traffic actuals for Black Friday, Saturday, or Sunday.
- Whether Cloudsurf, DuckAssistbot, or ZipchatBot can pay a merchant, and who approves.
- A purchase-by-purchase approval step for Instinct itself, beyond what Stripe and Plaid say on the pages cited above.
- Why Cloudflare Radar's holiday page lists neither Grok nor Grok Bot, and whether their requests are counted in "All personal agents".

## Related

- [Merchants and outside agents](../payments/merchants-and-outside-agents.md#what-do-holiday-traffic-reports-say-about-personal-agents)
- [Agent identity](../rails/agent-identity.md)
- [Analyses](README.md)

## Sources

[^ra-02]: [Cloudflare Radar BFCM 2026 official data feed](../sources/ra-02.md). Cloudflare, official, retrieved 2026-11-30.
[^ft-02]: [Agentic BFCM: how AI agents shop Black Friday & Cyber Monday 2026](../sources/ft-02.md). Forter, official, retrieved 2026-11-30.
[^ft-03]: [Forter Intelligence API: AI agent commerce, 7-day window](../sources/ft-03.md). Forter, official, retrieved 2026-11-30.
[^ac-01]: [Accertify Black Friday Data Shows Dollar Volume Up 24.3% as Agentic Commerce Emerges](../sources/ac-01.md). Accertify, official, retrieved 2026-11-30.
[^ad-01]: [Adobe Digital Insights: spending on key dates, 2026](../sources/ad-01.md). Adobe, official, retrieved 2026-11-30.
[^ad-02]: [Adobe Digital Insights 2026 holiday shopping report](../sources/ad-02.md). Adobe, official, retrieved 2026-11-30.
[^ft-04]: [Forter Intelligence API: AI agent commerce, 7-day window (30 November 2026, 11:17 AM ET reading)](../sources/ft-04.md). Forter, official, retrieved 2026-11-30.
[^ra-03]: [Cloudflare Radar BFCM 2026 page text: which personal agents appear](../sources/ra-03.md). Cloudflare, official, retrieved 2026-11-30.
[^ra-04]: [Cloudflare Radar Bots Directory: Grok Bot](../sources/ra-04.md). Cloudflare, official, retrieved 2026-11-30.
[^cb-13]: [Coinbase on X: "Which AI agent is the most popular on Coinbase?" (with video chart)](../sources/cb-13.md). Coinbase (@coinbase on X), official, retrieved 2026-11-21.
[^sp-04]: [Ernie Tedeschi on X: "The agentic story on the eve of the 2026 holiday season"](../sources/sp-04.md). Ernie Tedeschi (@ernietedeschi on X), Stripe's chief economist, personal account, third-party, retrieved 2026-11-22.
[^sp-05]: [Ernie Tedeschi on X: "Agentic data update: Black Friday was the busiest agentic day so far"](../sources/sp-05.md). Ernie Tedeschi (@ernietedeschi on X), Stripe's chief economist, personal account, third-party, retrieved 2026-11-30.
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
