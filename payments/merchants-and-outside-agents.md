---
type: payment
title: "Which merchants block AI shopping agents?"
summary: Some merchants forbid AI agents from buying. eBay, United and Booking.com ban them without permission, while Target and Gmarket let in only agents they have approved.
page_status: current
last_verified: '2026-12-25'
---

# Which merchants block AI shopping agents?

Context: [shopping and merchant payments](../glossary.md#shopping-and-merchant-payments)

An agent that can pay still needs the merchant to accept it. Some merchants now forbid AI agents in their terms. Each line below comes from the merchant's own terms or help pages.

## The short version

- **eBay** bans buy-for-me agents and LLM-driven bots unless eBay gives prior express permission.[^eb-01]
- **United Airlines** bans the use of AI agents to make, change or service a ticket, or to buy any product, and restricts agents through travel agencies and aggregators too.[^ua-01][^ua-02]
- **Target** allows only agents on its Approved Agents list, currently its own AI Shopping Assistant, OAI, Google and Microsoft, and prohibits all other agentic commerce tools.[^tg-01]
- **Booking.com** bars automated assistants, including AI-powered assistants, from its platform without its prior express written permission, and does not authorize them to make bookings.[^bk-01]
- **Walmart** runs its own [Agent Gateway](../glossary.md#agent-gateway-walmart). From 2026-11-24, Meta's [Muse](../personal-money/meta-muse.md) can shop Walmart through it, under an [Agent Profile](../glossary.md#agent-profile) the shopper sets in their Walmart account, including a spending limit and purchase approvals.[^wm-01][^wm-02]
- **Gmarket**, a Korean marketplace, lets OpenAI's [dots](../personal-money/openai-dots.md) shop and pay on its site, and allows only pre-approved AI agents, within an agreed scope.[^gm-01]
- In South Korea, a news report says nine card companies met on 2 December about card payments made through AI agent services, including Pickle, and agreed no countermeasures. See [below](#what-do-card-companies-in-korea-say-about-agent-card-payments).[^et-01]
- Payment programs are trying to make agents easier to accept. OpenAI warns that some sites may block agent purchases by accident, and asks merchants to recognize signed agent requests with [Web Bot Auth](../glossary.md#web-bot-auth).[^oa-01]
- Sardine, a fraud-prevention company, says merchants decline legitimate agent purchases because agents look like bots, and proposes Know Your Human to fix it. These are Sardine's own claims.[^sd-01] See [Sardine below](#what-does-sardine-say-about-agent-checkouts).
- Holiday-traffic reports from Cloudflare Radar and Forter describe how much personal-agent shopping they are seeing. The figures change, and Forter's are its own vendor-reported numbers. See [holiday traffic](#what-do-holiday-traffic-reports-say-about-personal-agents).

## Merchant by merchant

- **eBay.** Its User Agreement says users may not use "any robot, spider, scraper" or other automated means to access eBay, "including, without limitation buy-for-me agents, LLM-driven bots, or any end-to-end flow that attempts to place orders without human review", except with eBay's prior express permission. The current version took effect on 2026-06-28 for existing users. The previous amendment took effect on 2026-02-20.[^eb-01]
- **United Airlines.** Its Contract of Carriage, revised 2026-11-11, lists "The use of AI Agents to make, modify or service a Ticket, and/or to purchase any service or product" among prohibited practices.[^ua-01] Its definition of an AI agent covers assistants, AI-enabled browsers and standalone agents, whether or not a person supervises or approves what the agent does, including agents reached through a travel agency's tools.[^ua-01] United's help page says:
  - AI research and planning is fine if the tool does not access united.com or the United app.[^ua-02]
  - Agent bookings made before 2026-11-11 will not be canceled.[^ua-02]
  - Assistive technology for customers with disabilities is not affected.[^ua-02]
  - Travel agencies can use their own AI tools only with United's permission, and United does not work with any third-party AI agents yet.[^ua-02]

- **Target.** Its Terms & Conditions, which the page marks as last updated 2026-09-10, have an "Agentic Commerce and Delegated Access" section. It applies when you expressly authorize an AI agent to act in your Target account without continuous human oversight. Only agents that Target provides, or that you approve and Target authorizes, may interact with the site; Target calls them Approved Agents. The current list is Target's AI Shopping Assistant, OAI, Google and Microsoft, and Target may change it at any time. All other agentic commerce tools are "unauthorized, expressly prohibited".[^tg-01]
  - An Approved Agent may sign in, create or change carts, place orders and start returns, subject to limits you approve. Actions within those permissions are treated as authorized by you, and you are responsible for reviewing the agent's activity.[^tg-01]
  - Target can suspend or revoke a third-party agent's access, for example for suspected fraud, misuse or security concerns, and you can revoke access in your Target profile settings.[^tg-01]
- **Booking.com.** Its Customer terms of service, which the page marks as updated 2025-08-25, bar anyone from accessing or scraping the platform with robots or other automated means, "or automated assistants", including AI-powered assistants that work through your browser, without Booking.com's prior, express written permission. Booking.com says it does not authorize automated assistants to make bookings or reservations. It also says it will block anyone it suspects of using automated assistants, including AI-powered assistants, without express permission.[^bk-01]
- **Walmart.** From 2026-11-24, [Muse](../personal-money/meta-muse.md) can shop Walmart through the [Walmart Agent Gateway](../glossary.md#agent-gateway-walmart). The shopper sets up an [Agent Profile](../glossary.md#agent-profile) in their Walmart account, including a spending limit, and can approve purchases and check which purchases the agent made. Checkout uses a card saved in the Walmart account. Walmart's 2026-10-21 announcement said customers must approve agent purchases by default, that Walmart may require additional approvals even within the spending limit, that an Agent Profile can be deleted at any time, and that agents do not receive payment-card information. Which other agents can use the Gateway, and the default spending-limit figures, are unknown.[^wm-01][^wm-02]
- **Gmarket.** In a 3 December 2026 press release (in Korean), Gmarket says it set up its website so OpenAI's dots can carry out shopping tasks there. After the customer logs in, a dot can fill the cart, compare the customer's coupons and show the final amount, and when the customer asks to buy it proceeds through payment with the saved delivery address and payment method. Gmarket says it allows pre-approved AI agents to access the site within an agreed scope, and can limit excessive access requests that could affect the service.[^gm-01] Which other agents are approved, and the terms of that scope, are unknown.

## Which merchants do news reports say block AI shopping agents?

Two news reports list merchants that block or restrict AI shopping agents. Each line says what the report said, on the date it was published. The merchants' own terms, where the wiki has them, are in [Merchant by merchant](#merchant-by-merchant) above.

**CNBC, 27 November 2026.**[^mb-01]

- **Amazon, eBay, United Airlines and Kohl's.** CNBC says these companies "limit what actions agents can take or block them outright". It does not describe Kohl's limits in detail.
- **Amazon.** CNBC says Amazon "has responded the most aggressively to agents by walling off its site entirely". It says Amazon prevented Elon Musk's Grok Bot from placing orders the month before, and blocked Meta's Muse from shopping on its platform in September.
- **Coach and Gap.** CNBC says these retailers "allow AI bots to browse but not check out".
- **Target.** CNBC says others such as Target sometimes "block shopping agents by accident", citing an August audit by the agent security company Billions Network. This is about accidental blocks, not a ban.

CNBC also says some major retailers, such as Walmart and Sephora, have opened their sites to agents.

**Business Insider, 12 November 2026.**[^mb-02] Business Insider lists companies that "have banned or restricted AI agents":

- **Amazon.** Its Conditions of Use say it "may limit, including by technical measures" the access AI agents have to the site. Business Insider says the conditions do not explicitly ban all AI agents.
- **Booking.com.** It does not allow automated assistants to make bookings or reservations without express permission, and says it will block anyone it suspects of using AI-powered assistants.
- **eBay.** It updated its user agreement to prohibit automated access without its permission, naming "buy-for-me agents" and "LLM-driven bots".
- **Resy**, a restaurant booking platform. It supports discovery and booking with ChatGPT and Claude, but can block AI activity outside those approved services.
- **Target.** Its terms prohibit AI shopping agents unless explicitly authorized. The approved list includes "Target's AI Shopping Assistant, OAI, Google and Microsoft".
- **United Airlines.** Its policy says unauthorized AI agents are not permitted to search, book, buy or manage trips on its platforms.
- **Yelp.** It does not allow non-human traffic without express permission. It has a paid data-licensing program for approved integrations, including one that lets ChatGPT users make reservations.

**Bloomberg, 16 December 2026.**[^bg-01][^py-02] Bloomberg interviewed Glen Coates, OpenAI's head of app platform. This is OpenAI's account of its own agents, as reported by Bloomberg.

- OpenAI says it cut bot-blocking rates "more than in half" over a couple of weeks in November across the top 1,000 websites. The actual rates and the method are unknown.[^bg-01]
- Coates said OpenAI is working on ways to tell websites that a visiting AI agent is authorized by an authentic ChatGPT user for "legitimate use cases" like shopping.[^bg-01]
- Coates said OpenAI has been in talks with Shopify to introduce "human-in-the-loop" approvals that "attest that the user gave their explicit consent to move through something like a checkout." The report describes talks, not a launch.[^bg-01]

**The Next Web, 26 December 2026.** The Next Web summarized Financial Times reporting, based on people familiar with the matter, about Amazon and outside AI agents. The account below follows The Next Web's summary of that reporting.[^am-01]

- The Next Web reported that Amazon is in talks with Meta and OpenAI about connecting their AI agents to its store, that Amazon blocks both companies' agents today, and that no deal has been announced. The talks are unconfirmed.[^am-01]
- It says the talks are moving slowly: Amazon's executives are wary of sharing data with Meta and of paying it a commission, and Amazon wants a fair fee for the value of its data.[^am-01]
- It says Meta declined to comment and OpenAI did not respond, and that Amazon told the paper agents should be open about what they do and that stores should be able to refuse them.[^am-01]

See [Agent identity](../rails/agent-identity.md#how-do-merchants-tell-a-persons-agent-from-a-bot).

These reports are snapshots. A merchant's current rules are on its own terms or help pages, and rules may have changed since these dates.

## What does Amazon say about Instinct?

**Amazon, 21 December 2026.** Starting that day, [Instinct](../personal-money/instinct.md) users in the U.S. can ask Instinct for shopping help in iMessage and RCS messages and get product recommendations from Amazon's store through Alexa for Shopping.[^am-02] Users don't need to set anything up, log in to Amazon or link an Amazon account to get these recommendations.[^am-02]

To buy, customers follow a link from that conversation to Alexa for Shopping on Amazon's website or app. There they can research products and prices and complete the purchase while logged in to their Amazon account.[^am-02] Amazon says the two assistants talk to each other directly, using Amazon's Shopping [Model Context Protocol (MCP)](../glossary.md#mcp).[^am-02] The fees and terms of the partnership are unknown.

## What is Everli building for AI grocery agents?

On 29 December 2026, Everli announced that it is developing autonomous grocery shopping for AI agents. This is the company's announcement of plans that are still in development and not live.[^ev-01]

Everli describes itself as an e-grocery technology and fulfillment platform in Italy. It says it is building technology that would let a customer's personal AI agent, such as Anthropic's Claude, OpenAI's ChatGPT, Google's Gemini or Meta's Muse, do the weekly grocery shop: build the list, compare products, prices and offers across retailers, choose a delivery slot and place the order within the budget and rules the customer sets.[^ev-01]

- **Store.** Everli intends to make its catalog across retailers readable and usable by AI agents, including products, prices, promotions, availability and delivery slots, so an agent can build and change a basket and complete the order for the customer.[^ev-01]
- **Protocols.** Everli plans to support [Anthropic's Model Context Protocol (MCP)](../glossary.md#mcp), Google's [Universal Commerce Protocol (UCP)](../glossary.md#ucp) and [Agent Payments Protocol (AP2)](../glossary.md#ap2), and the [Agentic Commerce Protocol (ACP)](../glossary.md#acp) developed by OpenAI and Stripe. Everli says this would let agents connect without custom integrations and pay securely within limits the customer sets. These are Everli's claims about a planned service.[^ev-01]
- **Delivery.** Everli says its network of independent shoppers picks orders in stores, handles substitutions and delivers them, with delivery available within about two hours.[^ev-01]
- **Retailers' own stores.** Everli says it will offer the same capability through its [white-label](../glossary.md#white-label) services, which build and run grocery retailers' own branded websites and apps.[^ev-01]

Everli says its marketplace already includes Italian grocery chains such as Esselunga, Lidl, Conad, Carrefour and Coop.[^ev-01] It says naming other companies' agents and protocols does not imply a partnership or endorsement, apart from its membership in Anthropic's Claude Partner Network, which it says it announced on 28 December 2026.[^ev-01]

Everli expects to share more details, including when the first pilots with retail partners will begin, in the coming months. The launch date, which protocol will be supported first, the payment method, how customer limits will be enforced, and whether the customer approves each order are unknown.[^ev-01]

## How can merchants let Grok Bot browse and check out?

Grok Bot has a page inviting stores and owners of products and developer tools to let it browse their sites and add their product catalogs. On 2026-12-30 its official X account said that this would help Grok Bot bring customers to them; this is Grok Bot's own claim.[^gb-08] Grok Bot says people ask it to find, recommend and buy products, and that it browses and shops in a web browser.[^gb-07]

- **Recognizing Grok Bot.** Grok Bot says it signs its web requests with Web Bot Auth. It tells merchants to look for the `Signature-Agent` value `https://cursorusercontent.com` and to check each signature against the public keys at [Grok Bot's key directory](https://cursorusercontent.com/.well-known/http-message-signatures-directory). It asks merchants to allow verified requests in their [CDN](../glossary.md#cdn) or bot manager, including on account and checkout pages. It advises against identifying it by the User-Agent, the browser description sent with a request, because that value looks like ordinary Chrome and changes.[^gb-07]
- **Which requests are signed.** Grok Bot says it signs page loads and the data requests that a page makes. It says images, scripts and loads inside embedded frames are not signed. One signature can cover several requests to the same site until it expires.[^gb-07]
- **Catalog.** An employee signs in to the [merchant portal](https://portal.merchants.x.ai/accounts) with a work email on the store's domain and claims the site. If the merchant sells products online, it can add its product catalog. Grok Bot says a catalog helps it show those products more frequently.[^gb-07]
- **Checkout.** Grok Bot claims that it goes through the merchant's checkout seamlessly and securely. The merchant page does not say which payment method it uses. Grok Bot's general documentation says it can fill in a saved card at checkout and that users can connect wallets such as Link, X Money or Shop Pay.[^gb-07][^gb-09]

Grok Bot writes these instructions in the present tense, but its page does not give a launch date. The catalog format, the cost to merchants, the countries served, any other eligibility rules and how merchants can remove their catalog are unknown. It is also unknown whether this changes Amazon's reported blocking of Grok Bot.[^gb-07] See [Grok Bot](../personal-money/grok-bot.md#how-do-stores-work-with-grok-bot).

## What is New York City asking about AI shopping agents?

In December 2026, the New York City Department of Consumer and Worker Protection (DCWP) asked for proposals for a workshop on the consumer protection implications of [genAI](../glossary.md#genai) "agentic shoppers": AI-powered tools that can help consumers research, compare and get recommendations, and in some cases complete purchases for them.[^ny-01] The workshop is set for February 19, 2027, presentation proposals are due January 8, 2027, and written comments are due March 16, 2027.[^ny-01] See [Mandates and data access](../rails/mandates-and-data-access.md#what-is-new-york-city-asking-about-ai-shopping-agents) for the details.

## Why merchants say they restrict agents

- United says agents with account access could expose personal information or make bookings, account changes or use of miles without the customer's approval. It wants standard integrations with privacy, security, authorization and accountability protections first.[^ua-02]
- United also says an agent that checks a passenger in automatically could violate FAA and DOT rules, because check-in requires a person to confirm that bags hold no banned substances.[^ua-02]
- eBay's agreement gives no reason in the cited text.[^eb-01] The cited Booking.com terms give none for their agent rule either.[^bk-01]
- Target's terms give no reason for limiting agents to a list. They say Target may restrict an agent's access for suspected fraud, misuse, policy violations or security concerns, and that it is not responsible for third-party agents' conduct.[^tg-01]

## What does a Japanese forum propose about sellers, losses and agent identity?

Japan Personal AI Forum (JPAIF), which describes itself as a forum bringing industry, academia and government together, published a white paper on 2026-12-25 with draft proposals to the Japanese government on purchases made through AI agents.[^ja-03]
The proposals are non-binding policy proposals: they are drafts under discussion, not law and not an agreement with the government.[^ja-01]

- **Loss allocation.** JPAIF proposes that orders within the delegated [mandate](../glossary.md#mandates) stay with the person, that losses from orders beyond the mandate are borne in principle by the AI provider, and that a seller that could have checked the delegated scope but did not bears a proportionate share of the loss.[^ja-01]
- Its reasoning: a person has no way to see what the AI does inside, and only the business side is in a position to technically stop the agent going beyond the scope.[^ja-04]
- **A worked example.** In the report's example, a person asks for one returnable item within 10,000 yen including shipping, and the AI picks an item priced at 9,800 yen.[^ja-04] Shipping of 800 yen added just before the order is finalized brings the total to 10,600 yen; the AI does not detect this and completes the order, and the report asks whether the contract is valid and who bears the loss.[^ja-04]
- JPAIF asks ministries including the Digital Agency, the Consumer Affairs Agency and the Ministry of Economy, Trade and Industry to publish how current law treats such typical cases, as a case collection and Q&A, and also to clarify how far a term that makes the user responsible for everything the AI does would reach.[^ja-04]
- **Agent identity and acceptance.** JPAIF proposes that an agent show its identity and delegated authority in a form the other side can verify.[^ja-04] It also proposes that sellers who restrict or reject agents state their conditions and reasons transparently, rather than excluding agents that show a verified identity across the board.[^ja-02]
- **Hidden instructions.** JPAIF proposes treating the planting of invisible instruction text in product pages to bend an agent's judgement as an unfair practice that should not be allowed.[^ja-04]

These are proposals to the government, not rules any merchant follows today. Whether any Japanese merchant or agent provider acts on them is unknown.

## What do merchants say about agent virtual cards?

When an agent pays through Stripe's [Link wallet](link-wallet-for-agents.md) with a one-time [virtual card](../glossary.md#virtual-card), the merchant is paid by that card, not by the shopper's own. The Wall Street Journal reported on 2026-11-13, citing people familiar with the matter, that merchants are complaining to Visa and Mastercard that the virtual card costs more on average to accept, because it is classified as a commercial card rather than a consumer card. It also reported that the temporary cards have made returns harder to process, according to some merchant executives.[^bl-12][^bl-13] These are third-party reports. How large the extra cost is, and whether Visa or Mastercard have responded, is unknown.

PayPal's Agentic Commerce Merchant Virtual Card Terms, last updated 2026-11-23, describe what happens when a buyer pays with PayPal through an agent commerce service and PayPal settles to the merchant with a one-time virtual card (an [Agentic VC](../glossary.md#agentic-vc)). The merchant is responsible for the card-processor fees on that card, must refund to the same Agentic VC, and must show the buyer's payment method as "PayPal". These payments are not eligible under PayPal's Seller Protection program; disputes go through the card network's chargeback process. Which agent services trigger an Agentic VC is not listed in the terms, so it is unknown.[^pm-34] See [PayPal](paypal.md#agentic-vc-merchant-virtual-card-terms).

## What does Smartbank report about agent card payments in Japan?

Smartbank, issuer of the [OneBank AI Card](../personal-money/onebank-ai-card.md), published usage from the card's first two weeks, from launch on 2026-12-08 to 2026-12-21: several hundred payments.[^ob-03]

By transaction count, Smartbank's own 12-category classification of payees puts daily necessities and household goods at about 18%, food and dining at about 13%, and general e-commerce and hobby purchases at about 11% each, with movie and event tickets and travel payments such as hotels and bullet-train fares besides.[^ob-03]

Smartbank says many payments completed, and names five live challenges for AI agent payments: merchant fraud controls that flag AI payments as bot activity or treat payment wallets' overseas one-time card numbers as suspicious; authentication such as 3-D Secure that an AI alone cannot complete; no way to tell the AI why a payment was declined; statements that may show the payment service's name instead of the merchant's, with more than half of payments going through payment wallets; and charges finalized at shipment that delay balance updates and notifications.[^ob-03]

From 2026-12-22 Smartbank is recruiting partner companies — AI agent developers and online merchants — for small joint experiments. The content, timing and form of anything it may offer are undecided.[^ob-03]

## What does Sardine say about agent checkouts?

Sardine's blog and product page describe how it says merchants can tell a person's shopping agent from a malicious bot. Everything in this section is Sardine's own claim about its own product. The wiki found no independent test of it.[^sd-01][^sd-02]

- **The problem, per Sardine.** Sardine says shopping agents often convert poorly because merchants mistake them for malicious bots and decline the order. It says an agent usually shops through a cloud browser in a data center, so the merchant sees a data center IP address and a headless browser.[^sd-01] Sardine names [Instinct](../personal-money/instinct.md), [Muse by Meta](../personal-money/meta-muse.md) and [Dots by OpenAI](../personal-money/openai-dots.md) as personal shopping agents that are gaining traction.[^sd-01]
- **What Know Your Human does, per Sardine.** [Know Your Human](../glossary.md#know-your-human-kyh) (KYH) binds the customer's own device to the agent's session.[^sd-01]
- **The flow, per Sardine.** The merchant sends the customer a secure, short-lived link by SMS or email. The customer opens it on their phone, and a page with Sardine's device and behavior SDK captures signals including device ID, fingerprint and IP address, then shows a one-time code. The customer enters the code in the shopping agent's window, the agent submits it at checkout, and the merchant validates it.[^sd-01] Sardine's product page says a link expires 5 minutes after it is created.[^sd-02]
- **What the agent passes.** Sardine says the agent passes a few extra HTTP headers to the merchant, which uses Sardine to retrieve the customer's device and IP signals.[^sd-02] Sardine says KYH is complementary to agentic commerce protocols.[^sd-02]
- **Disputes, per Sardine.** Sardine says Visa's Compelling Evidence 3.0 (CE 3.0) needs at least two matching data elements across the disputed purchase and two qualifying earlier undisputed transactions, and that at least one must be a device ID, fingerprint or IP address match.[^sd-01] It says KYH records those signals against the agent's session and can satisfy the device factor under Mastercard's First-Party Trust program.[^sd-01]
- **Sardine's own caution.** Its product page says Visa CE 3.0 and Mastercard First-Party Trust have their own eligibility and evidence requirements, and that collecting a signal alone does not guarantee a successful dispute response.[^sd-02]
- **Scope.** Sardine's page says its proposal describes possible extensions to email, phone, KYC and identity verification data.[^sd-02]

No merchant or agent is named in these two pages as using KYH today, so that is unknown.

## What do holiday-traffic reports say about personal agents?

Cloudflare Radar's Black Friday / Cyber Monday 2026 Spotlight, updated hourly, showed the following when it was read at about 1:17 PM ET (America/New_York) on 27 November 2026: personal-agent share of requests was up from 0.02% in the 1–7 October baseline to 0.05% in the last 7 days; 98.39% of personal-agent requests were allowed and 1.61% were blocked; requests from personal agents to cart, payment and purchase pages, in the last 7 days versus that baseline, were shown as all personal agents +535%, Muse +919%, dots +148% and Gemini Tasks +784%; and the United States was 75.4% of global all-personal-agent traffic.[^ra-01]

Forter's own Agentic BFCM page, retrieved at about 1:16 PM ET the same day, reported figures from Forter's merchant network: agentic orders so far that Cyber Week (26–27 November 2026) were 107 times a year earlier; the average agentic order this peak season was $220 against $105 for direct purchases; and in the week of 16 November 2026, 20% of agentic orders on its network checked out through a commerce protocol. These are Forter's vendor-reported figures, not an independent measurement, and the page says they are refreshed.[^ft-01]

The two reports measure different things (requests on Cloudflare's network, and orders Forter identified on its merchant network) and should not be read as the same series.

On 2026-12-01 Forter published its final Cyber Week write-up. It says most agentic checkout on its network happened on a store's own pages rather than through a commerce protocol, so most agent orders arrived looking like bots, and that a blanket bot rule would have turned away many loyal customers by blocking their agents. It says agents such as Muse, Grok and Instinct work through the product page and checkout forms, so they need nothing from the retailer, while protocol agents such as ChatGPT's checkout and Google can only buy where a store supports their protocol.[^ft-05] HUMAN Security, which counts requests rather than orders, makes a similar point: it says a blanket rule for AI agents treats very different agents the same way, and that Grok sent 4.5% of agent requests but placed 17% of agent orders.[^hu-01] These are the vendors' own figures.

## Can merchants let agents check out?

Some platforms now let merchants choose to sell through agents.

- **Shopify.** Since 2026-11-23, Shopify's agentic checkout, formerly called direct checkout, lets AI agents buy a store's products for shoppers through its Shopify checkout, now including ChatGPT. For eligible stores it is on by default when Manage for me or Automatically enable new channels is on, and existing opt-outs still apply. Merchants can turn it off in ChatGPT settings in Agentic Storefronts.[^sh-01] Which protocol it uses and which stores are eligible are unknown.
- **Gmarket.** On 2026-12-03 Gmarket said it lets OpenAI's dots check out on its site with the customer's saved address and payment method, when the customer asks. It admits only pre-approved agents.[^gm-01]
- **paymove.** Since 2026-11-26, paymove, a payment company registered in Poland, says businesses can sell and take payments inside an AI assistant's chat. It says the customer approves every payment in their banking app, the payment code never goes into the chat, and a business pays EUR 0 a month and 1.29% per transaction. Which banks, countries and assistants work is unknown. See [paymove](paymove.md#what-did-paymove-launch-on-26-november-2026).[^pv-03]
- **Stripe Checkout.** Stripe says all its Checkout pages expose [WebMCP](../glossary.md#webmcp) tools, so browser agents can check out without working out the page, and that merchants get this without changing their integration. In Stripe's own tests agents used 42% fewer tokens and finished 39% faster. See [Stripe](stripe.md#checkout-pages-that-agents-can-use-webmcp).[^sp-10][^sp-11]
- **Meta Muse in Germany.** Meta says it works with trivago, idealo, SIXT, GetYourGuide, MediaMarktSaturn, Flix, Kleinanzeigen, ahead and Le Petit Chef so that Muse can find its way around their websites from its German launch on 2026-12-07, and that shoppers can pay with PayPal across Germany. See [Meta Muse](../personal-money/meta-muse.md#is-muse-available-in-the-eu).[^mm-05]
- **AWS.** Since 2026-11-29, AgentCore payments lets developers add checkout to shopping agents through Stripe, PayPal and Amazon Pay, with merchants staying the merchant of record. See [AgentCore payments](agentcore-payments.md).[^aw-04]
- **AWS checkout, December update.** On 2026-12-09 AWS said the shopper approves the exact cart in a hosted step, must approve again if it changes, and can pre-approve an amount for a later charge (Stripe only at launch). AgentCore signs a record of what was agreed.[^aw-06] See [AgentCore payments](agentcore-payments.md#how-does-checkout-for-shopping-agents-work).
- **Google UCP checkout.** Google said on 2026-12-10 that Shopify is extending checkout on Google through the Universal Commerce Protocol (UCP) to all eligible merchants in the US, Canada and Australia, that merchants using Stripe, BigCommerce and Salesforce can onboard, and that PayPal and WooCommerce will follow "in the near future". Retailers remain the [merchant of record](../glossary.md#merchant-of-record).[^gg-05] See [AP2](ap2.md#where-it-fits).
- **MONEI.** On 2026-12-07 MONEI, a payment provider, said AI agents can now open a MONEI checkout, read the order and pay by card or [Bizum](../glossary.md#bizum) for shoppers. Every MONEI hosted payment page and payment modal now offers payment tools to agents by default through [WebMCP](../glossary.md#webmcp). MONEI also has a payment handler for UCP checkouts: for Visa and Mastercard cards, the agent platform gets a single-use token tied to one checkout, capped at one amount and valid for 15 minutes; for Bizum, the agent sends the buyer's phone number and the buyer approves the purchase in their banking app. MONEI says every Bizum payment is confirmed in the customer's banking app. Pricing and how many merchants use it are unknown.[^mn-01] See [AP2](ap2.md#where-it-fits).
- **MoneyHash a-stream.** On 2026-12-14 MoneyHash, a payment orchestration company, said it launched a-stream, a layer that lets AI agents read a business's catalog, check out and pay on a customer's behalf. Its Agentic Consent lets a customer approve a purchase once, for now or for later, and set the spending limit and how long the approval lasts; MoneyHash says every payment is checked against it and card details never reach the agent. It is available now with limited early-access spots for selected enterprise merchants, and connections to public AI agents roll out with pilot partners. Pricing and the pilot partners are unknown.[^mh-01]
- **Sweetgreen.** The US restaurant chain lets customers build an order in an AI assistant, but checkout stays with Sweetgreen. PYMNTS says Sweetgreen launched ordering in ChatGPT and Claude on 18 November, and that checkout stays with Sweetgreen by design, according to its chief technology officer.[^py-01] QSR Magazine reported on 15 December that Muse, Meta's personal AI agent, was added too. Each order arrives as a link to Sweetgreen's online ordering, where the customer reviews the bag, applies loyalty rewards and checks out with saved payment methods.[^qs-01] Sweetgreen's own page says the bag waits in the Sweetgreen app or at order.sweetgreen.com, where the customer signs in, applies rewards and pays.[^sw-01] See [Meta Muse](../personal-money/meta-muse.md#where-can-muse-shop).
- **UCP checkout profiles, measured (third-party).** A third-party interim report dated 2026-12-25, written by a cofounder of Shopware, checked 147 stores from the German and US top-30 merchant lists.[^as-01]
  - A UCP profile could be read at 11 stores, and 10 of those offer checkout through UCP; all 10 list Google Pay, and 4 list Shop Pay.[^as-01]
  - Seven of those 10 accept PayPal in their own store, but none lists PayPal in its UCP profile, so an agent may see fewer payment options than the customer does in the store.[^as-01]
  - No profile came back from the other 136 stores, which may reflect a block, an error or a different address. The testers did not order or pay for anything, so the report measures profile availability, not sales.[^as-01]
  - The report discloses that PayPal is an investor in Shopware, which readers may want to weigh when reading its PayPal findings.[^as-01]

## What do card companies in Korea say about agent card payments?

A news report from Korea's Electronic Times, published 2026-12-03, says the Credit Finance Association met nine card companies on 2 December about card payments made through AI agent services, including an agent called Pickle.[^et-01] Everything in this section is that report's account. It is not a primary source, and the wiki found no statement from the association or from Pickle.[^et-01]

- The report says Pickle is an AI agent that makes reservations, manages schedules and shops for users. It reportedly "recorded 400,000 monthly users just one month after its launch". The wiki has no other source for that number.[^et-01]
- The report says participants discussed the chance of payment errors, consumer protection and who bears responsibility for payments. The meeting produced no concrete countermeasures, such as banning card payments through agent services.[^et-01]
- An industry official is quoted saying the card industry can decide its course of action "once financial authorities issue guidelines".[^et-01]
- The report says card payments made through agent services conflict with the principle, under the Specialized Credit Finance Business Act, that cardholders must make payments themselves. It says merchants cannot tell whether a person or an AI made a card payment.[^et-01]
- The report says Pickle enters a password provided by the user to complete a payment, which it says makes it hard to conclude that the cardholder's identity was verified.[^et-01]
- The report also says e-commerce platforms such as Coupang and Musinsa have moved to block access by AI agents. The wiki has no other source for those moves.[^et-01]

Any guidance from Korean financial authorities, any action by the card companies, and Pickle's own account are unknown.

## Related

- [Banks and outside agents](../personal-money/banks-and-outside-agents.md): the same question for bank accounts.
- [Agent identity](../rails/agent-identity.md): how a merchant can tell which agent is calling.
- [Personal-agent shopping, Thanksgiving and Black Friday 2026](../analyses/holiday-agent-shopping-2026.md): published holiday-weekend figures for personal agents at checkout.
- All programs: [Payments](README.md).

## Unknown

How these merchants detect agents, whether eBay, United or Booking.com grant permission to any agent today, how Target and Gmarket decide which agents to approve, and which other large merchants have similar rules. No cited source confirms it, so the wiki says unknown.

## Sources

[^eb-01]: [User Agreement - eBay](../sources/eb-01.md). eBay, official, retrieved 2026-11-15.
[^ua-01]: [Contract of Carriage Document - United Airlines](../sources/ua-01.md). United Airlines, official, retrieved 2026-11-15.
[^ua-02]: [Unauthorized third-party AI agents or assistants - United Airlines](../sources/ua-02.md). United Airlines, official, retrieved 2026-11-15.
[^tg-01]: [Terms & Conditions : Target](../sources/tg-01.md). Target, official, retrieved 2026-11-18.
[^bk-01]: [Booking.com: Terms and Conditions (Customer terms of service)](../sources/bk-01.md). Booking.com, official, retrieved 2026-11-18.
[^wm-01]: [Walmart’s Black Friday Deals Continue. Meta’s Muse Can Now Shop Them, Too.](../sources/wm-01.md). Walmart, official, retrieved 2026-11-25.
[^wm-02]: [Making It Possible for Agents to Shop on Behalf of Customers](../sources/wm-02.md). Walmart, official, retrieved 2026-11-25.
[^gm-01]: [“쇼핑비서로 더 편하게” G마켓, 챗GPT 기반 AI에이전트 ‘Dots’ 쇼핑 서비스 제공 (Gmarket offers shopping with ChatGPT-based AI agent Dots)](../sources/gm-01.md). Shinsegae Group Newsroom (Gmarket), official, retrieved 2026-12-04.
[^et-01]: [Exclusive: Card firms struggle to address AI Pickle payment security concerns](../sources/et-01.md). Electronic Times (Korea), English edition, third-party, retrieved 2026-12-07.
[^oa-01]: [Introducing ChatGPT Wallet](../sources/oa-01.md). OpenAI, official, retrieved 2026-11-15.
[^sd-01]: [Know Your Human (KYH): Fraud prevention for agentic commerce](../sources/sd-01.md). Sardine, official, retrieved 2026-11-20.
[^mb-01]: [AI shopping agents are having a moment, but Amazon and a growing number of sites threaten to stunt their growth](../sources/mb-01.md). CNBC, third-party, retrieved 2026-12-15.
[^mb-02]: [Not so fast, bot: Companies are banning AI agents. Here's the list.](../sources/mb-02.md). Business Insider, third-party, retrieved 2026-12-15.
[^bg-01]: [OpenAI Says Fewer Websites Are Blocking ChatGPT AI Agents (Bloomberg, as published by Deccan Chronicle)](../sources/bg-01.md). Bloomberg (via Deccan Chronicle), third-party, retrieved 2026-12-17.
[^py-02]: [OpenAI Gets More Websites to Permit AI Agent Access](../sources/py-02.md). PYMNTS, third-party, retrieved 2026-12-17.
[^am-01]: [Amazon is in talks with Meta and OpenAI about connecting their AI agents to its store](../sources/am-01.md). The Next Web, third-party, retrieved 2026-12-28.
[^am-02]: [Amazon and Instinct partner to make agentic shopping easier](../sources/am-02.md). Amazon, official, retrieved 2026-12-28.
[^ev-01]: [Everli Is Building Autonomous Grocery Shopping for the Age of AI Agents](../sources/ev-01.md). Everli (via GlobeNewswire), official, retrieved 2026-12-30.
[^gb-08]: [Grok Bot on X: "Want your store, products, or dev tool to work with Bot?"](../sources/gb-08.md). Grok Bot (@bot on X), official, retrieved 2026-12-30.
[^gb-07]: [Let Grok Bot bring you customers (Grok Bot merchants)](../sources/gb-07.md). SpaceX Super Intelligence LLC, official, retrieved 2026-12-30.
[^gb-09]: [Vault and secure sign-in (Grok Bot docs, 2026-12-30)](../sources/gb-09.md). SpaceXSI Docs, official, retrieved 2026-12-30.
[^ny-01]: [Call for Proposals on Agentic Shoppers](../sources/ny-01.md). New York City Department of Consumer and Worker Protection (DCWP), official, retrieved 2027-01-01.
[^ja-03]: [日本初「パーソナルAI白書2026」を一般社団法人Japan Personal AI Forumが公開 (JPAIF publishes Personal AI Agenda 2026)](../sources/ja-03.md). ASCII STARTUP (PR TIMES release by JPAIF), official, retrieved 2026-12-28.
[^ja-01]: [Personal AI Agenda 2026 (パーソナルAI白書2026): landing page](../sources/ja-01.md). Japan Personal AI Forum (JPAIF), official, retrieved 2026-12-28.
[^ja-04]: [「送料込み1万円以内」という指示にAIが送料別で購入したら、損失は誰が負担するのでしょうか？ (If the AI buys with shipping charged separately, who bears the loss?)](../sources/ja-04.md). TECHNO-EDGE, third-party, retrieved 2026-12-28.
[^ja-02]: [Personal AI Agenda 2026 (パーソナルAI白書2026) — full report PDF](../sources/ja-02.md). Japan Personal AI Forum (JPAIF), official, retrieved 2026-12-28.
[^bl-12]: [AI bots are using credit cards. Banks are racing to keep up. (The Wall Street Journal, via Mint)](../sources/bl-12.md). The Wall Street Journal (syndicated on Mint), third-party, retrieved 2026-11-19.
[^bl-13]: [JPMorgan Stops AI Agents From Using Customer Credit Cards (PYMNTS)](../sources/bl-13.md). PYMNTS, third-party, retrieved 2026-11-19.
[^pm-34]: [PayPal Agentic Commerce Merchant Virtual Card Terms](../sources/pm-34.md). PayPal, official, retrieved 2026-11-25.
[^ob-03]: [スマートバンク、国内のAIエージェント決済を後押しする共同実験パートナーを募集 (SmartBank Seeks Partners for Joint Experiments to Advance AI Agent Payments in Japan)](../sources/ob-03.md). SmartBank (Smartbank), official, retrieved 2026-12-25.
[^sd-02]: [Know Your Human (KYH) for Agentic Commerce - Sardine](../sources/sd-02.md). Sardine, official, retrieved 2026-11-20.
[^ra-01]: [Personal agents are shopping this holiday season](../sources/ra-01.md). Cloudflare, official, retrieved 2026-11-27.
[^ft-01]: [Agentic BFCM: how AI agents shop Black Friday & Cyber Monday 2026](../sources/ft-01.md). Forter, official, retrieved 2026-11-27.
[^ft-05]: [Cyber Week 2026: What AI Shopping Agents Did at Checkout](../sources/ft-05.md). Forter, official, retrieved 2026-12-02.
[^hu-01]: [How AI Agents Shopped on Black Friday and Cyber Monday](../sources/hu-01.md). HUMAN Security, official, retrieved 2026-12-02.
[^sh-01]: [Manage agentic checkout for ChatGPT](../sources/sh-01.md). Shopify, official, retrieved 2026-11-30.
[^pv-03]: [Paymove Agentic Commerce launch: what we showed on 26 November 2026](../sources/pv-03.md). Paymove, official, retrieved 2026-12-07.
[^sp-10]: [How Stripe is designing Checkout for AI agents](../sources/sp-10.md). Stripe (stripe.dev blog), official, retrieved 2026-12-09.
[^sp-11]: [Use WebMCP to complete Stripe payments in a browser - Stripe Documentation](../sources/sp-11.md). Stripe Docs, official, retrieved 2026-12-09.
[^mm-05]: [Muse startet in Deutschland: der persönliche KI-Agent, den du steuerst](../sources/mm-05.md). Meta (German newsroom), official, retrieved 2026-12-09.
[^aw-04]: [Amazon Bedrock AgentCore payments now supports agentic e-commerce](../sources/aw-04.md). Amazon Web Services, official, retrieved 2026-11-30.
[^aw-06]: [AgentCore payments now supports agentic commerce, with Stripe, PayPal and Amazon Pay](../sources/aw-06.md). Amazon Web Services (AWS Machine Learning Blog), official, retrieved 2026-12-11.
[^gg-05]: [UCP checkout expands across Google and more platforms](../sources/gg-05.md). Google (The Keyword), official, retrieved 2026-12-11.
[^mn-01]: [MONEI Checkout Is Now Ready for AI Shoppers](../sources/mn-01.md). MONEI, official, retrieved 2026-12-15.
[^mh-01]: [MoneyHash Launches a-stream, the Infrastructure Connecting Businesses to Every AI Agent](../sources/mh-01.md). MoneyHash (via Newswire.com), official, retrieved 2026-12-17.
[^py-01]: [Sweetgreen Turns a Lunch Prompt Into an Order](../sources/py-01.md). PYMNTS, third-party, retrieved 2026-12-17.
[^qs-01]: [Sweetgreen customers can now order through Muse](../sources/qs-01.md). QSR Magazine, third-party, retrieved 2026-12-17.
[^sw-01]: [Order sweetgreen in ChatGPT, Claude, and Muse](../sources/sw-01.md). Sweetgreen, official, retrieved 2026-12-17.
[^as-01]: [State of Agentic Commerce · December 2026 (interim report)](../sources/as-01.md). agentic-commerce.sh, third-party, retrieved 2026-12-25.

---

<!-- footer: generated by afr footer; do not edit -->
[Suggest a correction](https://github.com/edyavno/eds-agentic-finance-rails/issues/new?title=Correction%3A%20payments%2Fmerchants-and-outside-agents.md&body=Page%3A%20payments%2Fmerchants-and-outside-agents.md%0A%0AWhat%20is%20wrong%3A%0A%0AWhat%20is%20right%3A%0A%0ASource%20link%20%28official%20page%20preferred%29%3A%0A) (opens a GitHub issue)
