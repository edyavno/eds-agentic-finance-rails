# Log

Append-only record of ingests, queries filed back, lint passes and reviews. Newest at the bottom. Never edit or delete earlier entries; lint fails if the committed log is not a prefix of the current one.

Format: `## [YYYY-MM-DD] operation | subject`, then a few bullet points.

## [2026-11-12] ingest | source batch 1
- 103 source cards written to sources/ (summary, fingerprint, short verified quotes; no full copies).

## [2026-11-12] draft | launch broker pages
- Drafted providers/ pages for Robinhood, Coinbase, Webull, Interactive Brokers and Alpaca from batch 1. All page_status: draft.
- Alpaca endpoint updated from "unknown" to https://api.alpaca.markets/mcp based on Alpaca's agentic repo (al-03).

## [2026-11-12] lint | first pass
- Generated files rebuilt; lint run by the publisher. Results are reported to the maintainer, not stored here.

## [2026-11-12] draft | feedback discovery
- Documented the site address and the GET /feedback then POST JSON recipe in AGENTS.md, README.md, llms.txt and index.md.

## [2026-11-12] process | drop per-page review status
- Removed the per-page draft/reviewed/verified step. page_status is now current, stale or archived. last_verified and stale checks stay.

## [2026-11-13] edit | front-page wording
- Headline is now "Connect AI agents to money, safely". Subhead covers how brokers, banks and payment networks let AI agents trade, pay and manage money, and who approves what, starting with five brokers. Mirrored in README.md, index.md and llms.txt.
- Removed the leftover "Draft. Not yet reviewed." callout from the five launch provider pages. The sourcing sentence stays.

## [2026-11-13] ingest | advisor tools, Schwab RIABiz, Coinbase feedback docs
- Retrieved and ingested source cards bl-11, an-01, an-02, ni-01, ni-02, nv-01, wf-01, ws-01, bd-01 and cb-09 (summaries, fingerprints, short verified quotes; no full copies).
- Added the advisors/ section (README plus pages for Claude for Financial Advisors, Nitrogen and Wells Fargo AI Teammate). Front-page tab, schema type `advisor`, generated index, directory and llms.txt updated.
- Updated overview.md with the RIABiz Schwab report (retail / thinkorswim; RIAs not included). Noted that the article's Key Points box is labeled AI generated and that the Anthropic headline framing is opinion.
- Updated providers/coinbase.md with the official `coinbase_feedback_submit` tool from Coinbase MCP docs. Official docs do not document an HTTP path named `/feedback`.

## [2026-11-14] ingest | ERC-8004 on the Agent identity rail
- Retrieved and ingested official source card id-07 from https://eips.ethereum.org/EIPS/eip-8004 (summary, fingerprint, short verified quotes; no full copy).
- Added an ERC-8004 (Trustless Agents) row to rails/agent-identity.md, with status Draft as stated on the official page, and a short note under "Why it matters for finance" that the ERC says payments are orthogonal and gives x402 feedback examples.
- Eco registration figures were not added; the cited Dune dashboard was not opened and confirmed.

## [2026-11-14] ingest | remaining prepared source cards
- Folded previously uncited batch cards into existing pages with footnotes: blockers (bl-07, bl-09, bl-10), Coinbase docs index (cb-06), FINRA (id-05, id-06), PrimeXBT watchlist (np-02), prior-art directories as leads only (pa-01 through pa-10), Muse coverage (pb-03), Stripe MCP (pm-09), Public (pu-01, pu-03, pu-04, pu-07, pu-08, pu-09), Robinhood (rh-05, rh-06, rh-08, rh-11, rh-12), tastytrade (tt-02, tt-04), and Webull (wb-01, wb-04, wb-08).
- Prior-art cards are cited only in gaps.md as leads, not as evidence for provider fields. The pa-01 referral/affiliate links were not reused.
- Front-page coming-soon tabs were not changed.

## [2026-11-14] site | front page search and plain English
- Added a short, dated answer under the front-page headline, taken from the comparison and provider pages. The Coinbase approval line matches the comparison page (portfolios picked at sign-in, which can include the main account).
- Replaced the three coming-soon tabs with a line linking existing rails pages. Brokers and Advisor agents stay as tabs. Payments and personal money agents were not flipped to live.
- Front table now uses plain-English labels; endpoint URLs stay on provider and Build pages.
- Search setup: page summaries as meta descriptions, branded titles, one SITE_URL for canonicals (preview default; production build fails if unset), home og:url is /, sitemap drops /claude, /tags/ and /log, JSON-LD WebSite and Organization on home and Dataset on the directory, visible "No affiliate links" line. Preview stays noindex.
- Added the plain-English writing-style rule to AGENTS.md (style section and lint checklist) and the README. Other wiki pages were not rewritten in this round.

## [2026-11-14] edit | plain-English pass
- Rewrote overview.md (especially Public, tastytrade, Schwab, and PrimeXBT), and the Coinbase, Robinhood, Webull, Interactive Brokers, and Alpaca provider pages, following the AGENTS.md style rule. Light pass on rails/local-mcp-and-cli.md and rails/mandates-and-data-access.md.
- Facts, numbers, links, and footnote citations were kept. No new facts were added.


## [2026-11-14] edit | glossary and trim pass
- Added glossary.md with short, general definitions of recurring terms, and linked it from the overview, index, llms.txt, and the front page.
- Trimmed overview, the five launch-broker provider pages, rails/local-mcp-and-cli.md, rails/mandates-and-data-access.md, and the front-page short answer so first-use terms link to the glossary. Facts, numbers, links, and footnotes were kept.
- Added an AGENTS.md style rule: define terms in glossary.md and link them on first use, instead of writing long inline explanations.

## [2026-11-14] edit | Payments and Personal money agents sections
- Added payments/ (README plus visa-intelligent-commerce, mastercard-agent-pay, agentic-commerce-protocol, stripe, paypal, x402, ap2, robinhood-agentic-credit-card) and personal-money/ (README plus meta-muse, plaid, jpmorgan-smart-cash, banks-and-outside-agents). Built only from existing source cards pm-01 to pm-15, rh-09, rh-10, cb-01, pb-01 to pb-05, bl-01, bl-02 and bl-08. No new cards; prior-art cards were not used as evidence.
- New schema/program.schema.json for program records (operator, agent_can, user_controls, mcp_server, endpoint, availability, field_sources). Page types payment and personal-money added to page.schema.json. Generated data/programs.json and directory tables.
- Marked unknown where no source confirms a value: Mastercard MCP, endpoint and availability; Visa production MCP address; ACP and x402 user controls and MCP; AP2 MCP; Muse MCP and endpoint; JPMorgan Smart Cash controls, MCP and endpoint. JPMorgan Smart Cash rests on one news report (single-source warning).
- Glossary: agentic commerce, data aggregator, open banking, payment token, stablecoin, virtual card.
- Front-page Payments and Personal money agents tabs flipped live on the maintainer's instruction of 2026-11-14; "What we cover" overview added.

## [2026-11-15] edit | front page reorganization and wiki navigation pass
- Front page cut to a short version of the README (hero, What we cover, Start here, For AI agents, footer). The "No affiliate links / not investment advice" line moved from the hero to the footer.
- Moved, not removed: the Trading short answer and its broker list now open directory.md (generated, with footnotes from the comparisons rows: rh-01, rh-04, cb-03, cb-07, wb-07, wb-03, ib-01, ib-07, ib-06, al-05, al-03, al-01, plus each provider's first status source). Front-page stats and "What changed" moved to a generated changelog/README.md. The approval-model cards are on approval-models/README.md, now linked from the directory and rails/README.md.
- Generated record tables (what an agent can do, what you control, official MCP, last verified) added to payments/README.md and personal-money/README.md between records markers.
- Glossary: approval model, human in the loop, rails. README style section now matches the AGENTS.md glossary rule. AGENTS.md lists the new generated files.
- No last_verified dates were bumped; no facts or source cards changed.

## [2026-11-15] edit | approved organization pass: Trading page, FAQ, answer-first openings
- directory.md renamed to "Trading" in titles, nav and link text; the /directory URL is unchanged. It now covers brokers only. The payments, personal-money and advisor tables were removed from it; their operator and availability columns moved into the generated records tables on payments/README.md and personal-money/README.md, so no field was lost. Advisor summaries, last_verified and page status remain on advisors/README.md and each advisor page.
- New faq.md (six Q&As). Every answer is footnoted from cards already cited on existing pages (al-01, al-02, al-03, al-05, cb-01, cb-03, cb-07, ib-01, ib-06, ib-07, rh-01, rh-04, rh-09, wb-02, wb-03, wb-07, pm-01, pm-05, pm-06, pm-08, bl-01, bl-02, bl-08, an-02, ni-01, wf-01). Unknowns kept as unknown (paper options for Robinhood, Coinbase and IBKR; Webull Cloud MCP sandbox; Wells Fargo AI Teammate trading). last_verified set to 2026-11-12, the earliest underlying check.
- Answer-first openings added to rails/agent-identity.md, rails/agent-payments.md, rails/mandates-and-data-access.md, build/human-in-the-loop.md and the three advisors pages, using footnotes already defined on each page. last_verified not bumped.
- "Starting with five brokers." dropped from the README lede. README, overview.md and the generated index and llms.txt link the FAQ.
- No facts or source cards changed.
- Public copy: dropped the phrase "No affiliate links." and its variants from the README, payments/README.md, personal-money/README.md, gaps.md, changelog/2026-11-14.md and the front-page footer, on the maintainer's request of 2026-11-15. The footer now reads "Not investment advice." The no-affiliate-links rule for contributors in AGENTS.md and the lint check are unchanged.

## [2026-11-15] edit | AGENTS.md is now a reader's guide
- AGENTS.md now covers reading only: where to start (llms.txt, index.md, data/*.json), how source cards and footnotes work, citing the page and the card, saying "unknown", checking page_status and last_verified, and how to send corrections or /feedback notes.
- Removed an internal maintenance file. The analyses section page, README, gaps.md, index.md and llms.txt descriptions updated to match.
- No facts, footnotes, source cards or last_verified dates changed.

## [2026-11-15] edit | feedback instructions for agents
- AGENTS.md gained a "Giving feedback" section (#giving-feedback) with the fields, limits and replies of /feedback, and a line that the endpoint records the sender's IP address with each note. README and llms.txt now point there with one line.
- No facts, footnotes, source cards or last_verified dates changed.

## [2026-11-15] edit | agent notes pointer kept to agent files
- The pointer for agent notes now appears only in llms.txt, llms-full.txt and the AGENTS.md reader's guide. README, index.md, the front page and the site footer no longer mention it. README's "Corrections and feedback" heading is now "Corrections".
- No facts, footnotes, source cards or last_verified dates changed.

## [2026-11-15] edit | public wording pass
- AGENTS.md and README.md now give the site address https://agenticfinancerails.com.
- Changelog entries, gaps.md and three source cards (pa-01, pa-08, np-02) lost process notes; source card Notes now read "This card is a pointer, not a copy. Archive link: unknown."
- This log stays in the repo but is no longer published on the site. index.md no longer links it.
- No facts, footnotes or last_verified dates changed.

## [2026-11-15] edit | log wording
- Reworded four earlier entries in this log so they no longer mention private notes, an old site address or an internal file name. A one-time, recorded exception to the append-only rule covered this change.
- No facts, footnotes, source cards or last_verified dates changed.

## [2026-11-15] release | public launch
- The site is now public at https://agenticfinancerails.com. www.agenticfinancerails.com, edsagenticfinancerails.com, edsagenticfinancerails.wiki and edsagenticfinancerails.xyz redirect there.
- No facts, footnotes, source cards or last_verified dates changed.

## [2026-11-15] edit | overview wording for Public
- overview.md now introduces Public as "Not yet profiled here" instead of roadmap wording.
- No facts, footnotes, source cards or last_verified dates changed.

## [2026-11-15] edit | provider history wording
- The 2026-11-12 history line on the robinhood, coinbase, webull, interactive-brokers and alpaca pages now reads "First version of this page."
- No facts, footnotes, source cards or last_verified dates changed.

## [2026-11-15] edit | source-set wording
- Provider pages: "not yet in the source batch" now reads "not yet reviewed here", and the callout's "no source in the current batch" now reads "no source we cite".
- rails/README.md, gaps.md, rails/remote-mcp-oauth.md, rails/agent-identity.md and approval-models/ai-partition.md now say "our sources" instead of the batch. The 2026-11-12 changelog no longer names the batch.
- No facts, footnotes, source cards or last_verified dates changed.

## [2026-11-15] edit | headline
- The headline is now "How AI agents connect to money". Updated in README.md, the generated index and llms.txt, the front page, the document title and the share-card text.
- No facts, footnotes, source cards or last_verified dates changed.

## [2026-11-15] ingest | ChatGPT Wallet, Rain Agent Vaults, AgentBank, Nous, merchant agent rules
- Retrieved and ingested source cards oa-01 to oa-04 (OpenAI), eb-01 (eBay), ua-01 and ua-02 (United Airlines), rn-01 and rn-02 (Rain), ag-01 to ag-03 (AgentBank) and ns-01 to ns-03 (Nous). All official; summaries, fingerprints, short verified quotes; no full copies.
- New pages: payments/chatgpt-wallet.md, payments/rain-agent-vaults.md, payments/agentbank.md, payments/merchants-and-outside-agents.md, personal-money/nous.md.
- Edited: payments/README.md, payments/mastercard-agent-pay.md, payments/visa-intelligent-commerce.md, personal-money/README.md, rails/agent-identity.md, faq.md, gaps.md, glossary.md (network token, Web Bot Auth), changelog/2026-11-15.md. No existing facts or footnotes removed.
- Unknown: Nous's own FCA status (no official source opened confirms it), whether ChatGPT Wallet runs on Visa Intelligent Commerce or Mastercard Agent Pay, MCP servers for ChatGPT Wallet, Rain and Nous, and AgentBank availability.

## [2026-11-17] query | AP2 vs ACP vs x402 comparison
- New analysis: analyses/ap2-vs-acp-vs-x402.md (comparison table, criteria, method, one section per protocol, how to choose, FAQ). Cites existing cards only: pm-04, pm-07, pm-08, pm-12, pm-13, pm-14, pm-15, cb-01, ag-01. The ACP, AP2 and x402 pages were re-read on 2026-11-17 and still match the cards.
- Edited: analyses/README.md (lists the page), README.md (analyses row), rails/agent-payments.md and payments/README.md (links), glossary.md (A2A, facilitator, merchant of record), changelog/2026-11-17.md. No existing facts or footnotes removed.
- Unknown: fees for each protocol, what the person approves under ACP and x402, production AP2 support, and whether ACP is combined with AP2 or x402 in production.

## [2026-11-17] edit | headings, openings, descriptions, Updated label
- Provider pages: H2s are now questions (e.g. "Can an AI agent trade at Alpaca?", "What is still unknown about Alpaca?", "What changed on this page?"); each opens with a direct answer; the source-card/unknown callout moved to the end of the unknown section. Rails and approval-model pages: H2s reworded as questions.
- Openers rewritten on faq, comparisons/launch-brokers, advisors/README, build/connect-an-mcp-client and gaps; the generated Trading page drops its "This page answers..." line and the dateline under the short answer.
- Summaries (meta descriptions) brought to 120-160 characters on 15 pages. AGENTS.md now says last_verified is shown as "Updated". changelog/2026-11-17.md extended.
- No facts, footnotes, source cards or last_verified dates changed.

## [2026-11-18] ingest | Coinbase Agent Controls, Public order gate, Agentic Ready, Agent Pay flight, Agent Detection, Gemini, Starling, Wealth.com, Target and Booking.com terms
- Retrieved and ingested source cards cb-10 (Coinbase Agent Controls blog, reader fetch), pu-10 and pu-11 (Public MCP server v0.11.0 release and pull request 19), pm-16 (Visa Agentic Ready), pm-17 (Mastercard live flight purchase, reader fetch), pb-06 (Plaid Agent Detection), gg-01 and gg-02 (Google blog and Gemini Apps Help), pb-08 (Plaid post on Gemini and Wallet), st-01 (Starling), wc-01 (Wealth.com), tg-01 (Target Terms & Conditions) and bk-01 (Booking.com Customer terms). cb-09 was re-retrieved (same URL as the Coinbase MCP docs): new fingerprint and summary, original feedback facts kept. All official; summaries, fingerprints, short verified quotes; no full copies.
- New pages: personal-money/gemini-google-wallet.md, personal-money/starling-assistant.md, advisors/wealth-com.md, changelog/2026-11-18.md.
- Edited: providers/coinbase.md (limits and the Coinbase-enforced Agent Controls, ChatGPT plugin confirmation cards), comparisons/launch-brokers.md, approval-models/per-order-confirm.md and separate-account.md, overview.md, rails/local-mcp-and-cli.md and agent-identity.md, payments/visa-intelligent-commerce.md, stripe.md, paypal.md, mastercard-agent-pay.md and merchants-and-outside-agents.md, personal-money/README.md, plaid.md and banks-and-outside-agents.md, advisors/README.md, gaps.md, glossary.md (Agent Detection, Agentic Ready, Elicitation, Verifiable Intent). No existing facts or footnotes removed.
- Not ingested: the OpenAI commerce page change (no ACP mention), which Edward deferred to the next pass, and Wirex Navoka, which he declined.
- Unknown: whether Public's hosted server has the 0.11.0 order gate; whether Coinbase auto-stop cancels open orders and when product permissions ship; the airline, date and volume of the Mastercard flight purchase; the exact date of Wealth.com's November update; Starling payment limits.
- Notes: the Target terms page states "LAST UPDATED: September 10, 2026" and the Booking.com page states "Updated August 25, 2025", so both revision dates are recorded on their cards. Business Insider's list of agent bans was used as a pointer only and is not cited.

## [2026-11-18] edit | section pages for providers, sources and comparisons

- Added providers/README.md, sources/README.md and comparisons/README.md. The left-hand menu links each folder to its own page, and these three folders had none, so /providers, /sources and /comparisons returned 404. providers/ and sources/ carry a generated listing.
- Edited: overview.md and AGENTS.md (link the new pages), changelog/2026-11-18.md (one bullet).

## [2026-11-18] ingest | personal agents: Grok Bot, X Money, Claude Personal Finance and Duet, ChatGPT Finances, OpenAI dots, Instinct, Perplexity Personal CFO, Link wallet, Plaid connection steps
- Retrieved and ingested 43 source cards. Grok Bot: gb-01 (X posts), gb-02 (Finance plugin README), gb-03 (Vault), gb-04 (approvals), gb-05 (changelog). X Money: xm-01 (plugin README), xm-02 (Cross River release), xm-03 (overview), xm-04 (FAQ), xm-05 (licenses), xm-06 (CFPB prepaid agreements database), xm-07 (NY DFS bulletin, reader fetch), xm-08 (@XMoney launch post). Plaid: pb-09 (Instinct), pb-10 (Claude), pb-11 (ChatGPT), pb-12 and pb-13 (Perplexity), pb-14 to pb-19 (Link, OAuth, Data Transparency Messaging, products, Items, Transactions docs), pb-20 (Plaid Portal), pb-21 (consumer help, reader fetch), pb-22 (August 2026 product updates). Anthropic: cl-01 to cl-04. OpenAI: oa-05 to oa-09 (reader fetches). Meta: mm-01 and mm-02 (help pages, reader fetch), mm-03 (launch post). Stripe: sp-01 to sp-03. JPMorganChase: jp-01. Official unless the card says third-party (Cross River, CFPB and NY DFS are third-party for X Money). Summaries, fingerprints, short verified quotes; no full copies. For reader fetches of pages that would not load directly, the fingerprint covers the retained text (mm-01, mm-02, oa-08, pb-21 hold excerpts).
- New pages: personal-money/grok-bot.md, x-money.md, claude-personal-finance.md, claude-duet.md, chatgpt-finances.md, openai-dots.md, instinct.md, perplexity-personal-cfo.md; payments/link-wallet-for-agents.md.
- Edited: personal-money/README.md (a row for each new agent in the page list and, from page headers, the comparison table), meta-muse.md (how Muse pays, what you control), plaid.md (how a connection works, Plaid Portal, which assistants use Plaid, company-reported figures, MCP for Data Partners), banks-and-outside-agents.md and rails/mandates-and-data-access.md (JPMorgan and Plaid agreement; Data Transparency Messaging), payments/README.md, stripe.md and chatgpt-wallet.md (links), gaps.md (Muse item narrowed, four items added), glossary.md (Data Transparency Messaging, Item, Passkey, Plaid Link, Plaid Portal, Stored-value account), changelog/2026-11-18.md. No existing facts or footnotes removed; the line that said Instinct and dots had no pages was replaced.
- Not ingested: the CFPB 1033 / OIRA article (declined), Copilot, Alexa+ and Apple (no primary sources), and third-party explainers on X Money and Grok Bot (leads only; one unverified claim about Grok Bot linking X Money was deliberately not published).
- Unknown: whether OpenAI dots can read Finances data; whether Muse can pay from a bank account or pay bills; the price in the JPMorgan and Plaid agreement; Perplexity's own description of Personal CFO (its page could not be fetched, so Plaid is cited); the launch date of Claude Duet; X Money agent limits and whether agents other than Grok Bot can connect; which institutions each assistant supports.
- Notes: Meta's help pages and OpenAI's pages load only through a reader. The Grok Bot Finance plugin README carries a general caution that third-party connectors are not built or maintained by xAI, which the Grok Bot page repeats. The Grok Bot changelog (gb-05) is a running page, so its fingerprint will change as entries are added.

## [2026-11-18] remove | Advisor agents section

- Removed the Advisor agents section to keep the wiki focused on end-user agents: advisors/README.md and the four advisor pages, nine source cards (an-01, an-02, ni-01, ni-02, nv-01, wc-01, wf-01, ws-01, bd-01), the advisor type from the page schema, and the advisor links, entries and FAQ answer on README, index, llms.txt, overview, directory, faq and gaps. Older changelog and log entries stay, with their advisor links turned into plain text.
- /advisors, /advisors/ and the four advisor page addresses now redirect to /overview. Source card bl-11 (Schwab) stays. The Interactive Brokers line on advisor-managed accounts is unchanged.

## [2026-11-19] ingest | Chase block on agents shopping with a card number; Chase cards in ChatGPT Wallet
- Retrieved and ingested source cards bl-12 (Wall Street Journal report by AnnaMaria Andriotis, Ben Glickman and Gina Heeb, syndicated on Mint, reader fetch) and bl-13 (PYMNTS summary of the same report, reader fetch), both third-party. Re-read oa-02 (OpenAI Help Center, Making purchases with ChatGPT Wallet, reader fetch): the page now has a Chase section and a primary-cardholder rule, so the card's date, fingerprint, summary and quotes were updated. Its older quote on Chat, Work and Codex threads is kept; the availability quote now includes the primary-cardholder sentence.
- New pages: changelog/2026-11-19.md.
- Edited: personal-money/banks-and-outside-agents.md (Chase card block, other banks' cards, Link, ChatGPT Wallet and Chase side by side), payments/link-wallet-for-agents.md (Chase cards and merchant cost), payments/merchants-and-outside-agents.md (merchants on agent virtual cards), payments/chatgpt-wallet.md (steps to add a Chase card), glossary.md (Agentic token).
- Not ingested: the Kinexys and Hyundai Card agent-to-agent FX test (declined).
- Unknown: whether Chase's card block applies to agents that use ChatGPT Wallet; how much more the Link virtual card costs merchants; whether Visa or Mastercard have responded. The WSJ attributes the Chase block and the slow adoption of agentic tokens to people familiar with the matter, not to the bank.
- Notes: the PYMNTS article repeats the Journal's reporting and adds its own earlier coverage; only the points the Journal report carries were used.

## [2026-11-19] ingest | Coinbase docs: how to connect from each supported AI app
- Re-read source card cb-09 (Coinbase MCP docs, direct fetch): the card's date, fingerprint and summary were updated in place, and its existing text and quotes are kept. The page now lists ten supported apps with a setup tab for each, a Disconnect note, and limits on the CLI API key.
- Edited: providers/coinbase.md (new section on connecting from each app; revoke path and CLI key scope added to the guardrails table; changelog line), personal-money/grok-bot.md (how to add Coinbase in Grok Bot, account-wide connectors), glossary.md (Connector), changelog/2026-11-19.md.
- Unknown: plan, country and workspace availability for most of the ten apps; whether the Grok, Perplexity Computer, Claude Code and Codex CLI tabs show a portfolio approval screen is not stated in those tabs. Hermes and Supertake are named as the doc names them, with no description added.

## [2026-11-19] ingest | Public, Scalable Capital and Kraken provider pages; connecting from each AI app at Robinhood, Webull, Alpaca, Stripe and AgentBank
- Retrieved and ingested 17 new source cards, all official: pu-12 to pu-16 (Public connector guides for ChatGPT and Codex, Grok, Meta Muse and Perplexity; API guides index), sc-01 to sc-03 (Scalable Capital Help Center: connecting, what the assistant can do, order approval), kr-01 to kr-03 (Kraken MCP server docs, kraken-cli docs, kraken-cli GitHub repository), ag-04 to ag-08 (AgentBank docs: connect your agent, ChatGPT, Claude, account revocation, thresholds) and pm-18 (Stripe MCP docs, Markdown version, which carries the per-app setup tabs). Re-read and updated in place, keeping existing text and quotes: rh-01, rh-04, rh-06, rh-09, rh-10, pu-01, pu-02, pu-09, pm-09, ag-01, wb-01, wb-02, wb-03, wb-08, al-01, al-02, al-03, al-09. Only "None recorded yet." placeholder quotes were replaced.
- New pages: providers/public.md, providers/scalable-capital.md, providers/kraken.md.
- Edited: providers/robinhood.md, webull.md and alpaca.md (connecting from each app; Alpaca order types and local server defaults), payments/stripe.md (public preview, 14-day sessions, key deadline, Dashboard approval, revoking, connecting from each app), payments/agentbank.md (revoking, thresholds, connecting from each app), overview.md (Public now links its page; Scalable Capital and Kraken added), approval-models/per-order-confirm.md (Scalable Capital, Kraken) and separate-account.md (Public), providers/README.md (wording for brokers and exchanges beyond the five launch brokers), glossary.md (Agent skill, Dead man's switch), gaps.md (Alpaca order types closed; Public and Scalable Capital added to open items), changelog/2026-11-19.md. Publisher: the Trading page's short answer gained Public, Scalable Capital and Kraken lines and now says "providers here" rather than "launch brokers".
- Robinhood's Trade approvals article no longer says the setting is still rolling out; the earlier wording is kept as a dated statement rather than removed.
- Unknown: whether Public's hosted server confirms each order or enforces limits; Public and Scalable Capital order types for MCP orders; Scalable Capital paper trading, limits, per-assistant revoke and how its order confirmation reaches you; where Kraken's dead man's switch timer runs; AgentBank threshold amounts; Stripe Treasury caps and MCP country availability; Webull Cloud read-only mode and hard limits.
- Notes: Kraken's asset counts were left out because its CLI docs and GitHub README give different numbers (79 versus 170+ xStocks, 11 versus 12 forex pairs).

## [2026-11-19] ingest | Mastercard: developer MCP server, Agent Pay for Machines, Open Finance US
- Retrieved and ingested 6 new source cards, all official: pm-19 (Mastercard Developers Agent Toolkit page, Markdown version fingerprinted), pm-20 (Agent Toolkit SDK page and FAQ), pm-21 (GitHub README of Mastercard/developers-agent-toolkit), pm-22 (Mastercard press release of 2025-09-10, reader fetch), pm-23 (Mastercard Agent Pay for Machines page of 2026-10-20, reader fetch) and pm-24 (Open Finance US developer documentation home, Markdown version fingerprinted).
- Edited: payments/mastercard-agent-pay.md (new sections: does Mastercard have an MCP server, Agent Pay for Machines, Open Finance US; Unknown line reworded; mcp_server for Agent Pay left unknown), gaps.md (Mastercard MCP item answered for documentation only; Agent Pay for Machines and Open Finance US items added), rails/agent-payments.md (two table rows), payments/x402.md (Mastercard builds on x402), changelog/2026-11-19.md.
- Unknown: whether Agent Pay has an MCP server; Agent Pay for Machines price, countries, how to join Early Access and whether a public developer page exists; whether an AI agent can use Open Finance US on a consumer's behalf; what Agent Sign-Up and Insight Tokens (named in the 2025-09-10 release) involve.
- Notes: the toolkit tools are described as retrieving documentation and API details; no cited page uses the words "read-only", so the wiki does not either. Server and package version numbers were left out because they change.

## [2026-11-20] ingest | Citi and Chase terms, Singapore Know Your Agent, AgentCore payments, Lightspark, BNY and Microsoft, and six more
- Retrieved and ingested 23 new source cards: ma-01 (Monetary Authority of Singapore keynote), aw-01, aw-02 and aw-03 (AWS Marketplace agentic payments, AWS blog, AgentCore developer guide), ls-01 and ls-02 (Lightspark release and docs), an-01 and an-02 (Mastercard and Ant International), ax-01 (AXS), cb-11 and cb-12 (Coinbase Advisor page and Coinbase System Update), pm-25 and pm-26 (Visa Europe release and corrected global release), nt-01 (NETS), sd-01 and sd-02 (Sardine), rp-01 (Replit), tc-01 (TechCrunch on bank terms), ci-01 (Citi online user agreement), jp-02 (Chase Digital Services Agreement), bn-01 (BNY), mi-01 and mi-02 (Microsoft).
- Created: payments/agentcore-payments.md, payments/lightspark-agent-accounts.md, rails/institutional-markets.md, changelog/2026-11-20.md.
- Edited: glossary.md (six new entries), gaps.md, overview.md, payments/README.md, rails/README.md, personal-money/README.md, personal-money/banks-and-outside-agents.md, rails/agent-payments.md, rails/agent-identity.md, rails/mandates-and-data-access.md, payments/x402.md, payments/ap2.md, payments/mastercard-agent-pay.md, payments/visa-intelligent-commerce.md, payments/paypal.md, payments/stripe.md, payments/link-wallet-for-agents.md, payments/merchants-and-outside-agents.md, providers/coinbase.md, approval-models/draft-then-submit.md, approval-models/per-order-confirm.md.
- Visa's corrected release (pm-26, 2026-11-19) replaced the 2026-11-17 release (pm-16) as the citation on the PayPal, Stripe and overview pages. pm-16 stays cited on the Visa page.
- Unknown: the exact days Citi's and Chase's terms changed; Bank of America, Citizens and PNC wording; the Know Your Agent protocol text, date and participants; AgentCore payments Regions and pricing; Lightspark price, consumer countries and MCP address; the coffee purchase date, amount, merchant and country; whether Visa's European participants are in the global 140; AXS consumer launch date; BNY trade tenor, size, price and date.
- Notes: Mastercard says Agent Pay for Machines was introduced in June, while its product page is dated 2026-10-20; the wiki states both without reconciling them.

## [2026-11-21] edit | starter prompts and front-page Try a starter prompt
- Reorganized build/starter-prompts.md: retitled Starter prompts; research prompts then prompts for coding agents, with a jump link and session preambles; question-style headings; full https://agenticfinancerails.com URLs in every prompt. The four earlier coding prompts are kept as rewritten research or coding prompts. No facts or footnotes were removed.
- Front page "Start here" row: added Try a starter prompt, linking to /build/starter-prompts. Text prompt lines wrap; the stock copy button stays visible on touch. llms.txt "Start here" now lists the page. AGENTS.md and README link it. URL unchanged.
- Added changelog/2026-11-21.md.
- overview.md: What changed 'latest' link now points at changelog/2026-11-21.md.

## [2026-11-21] ingest | Coinbase's chart of which AI apps trade the most
- Retrieved and ingested 1 new source card: cb-13 (Coinbase's X post of 2026-11-21 with a 15-second video chart). Post text confirmed from X's public embed data; the video figures come from a viewer's description and were not checked against the video file.
- Edited: providers/coinbase.md (new table, shares by AI app for 11/09 - 11/15), personal-money/grok-bot.md (one cited line), glossary.md (LLM client, Notional volume), changelog/2026-11-21.md.
- Unknown: dollar totals; the year on the chart (2026 inferred from the post date); what "Custom CLI", "Muse" and "Other" cover; earlier weeks.

## [2026-11-21] edit | cb-13 cites Coinbase's official video
- Updated sources/cb-13.md so the chart title, footnote and shares cite the official 15-second video attached to Coinbase's X post. The post text is still confirmed from X's public embed data.
- Reformatted the Coinbase "Which AI apps trade the most" section and the matching Grok Bot line: a rank table of shares, with period, source and unknowns in a short table or note. No facts or footnotes were removed.

## [2026-11-21] edit | visual cheatsheets for approval models, payments, personal money, and x402
- Added cited cheatsheets: a two-axis approval-model spectrum on approval-models/README.md (linked from comparisons/launch-brokers.md); a payments control matrix on payments/README.md (15 programs, four named controls; Merchants topic excluded; "three kinds" typo corrected to four); a read / pay / move grid on personal-money/README.md (14 tools; Banks topic excluded); an x402 request-flow sequence on payments/x402.md (linked from analyses/ap2-vs-acp-vs-x402.md).
- Each cheatsheet is a sourced markdown table. The spectrum and x402 flow also have an inline SVG with title and desc (hidden below 800px so phones use the table). Unknown stays unknown. No facts or footnotes were removed. Front page unchanged.

## [2026-11-22] edit | cheatsheet diagrams for preview (tables folded under details)
- Redesigned the four cheatsheets as diagrams after Edward's preview note that some were just large tables. Payments is a 15×4 filled/hollow/diamond matrix. Personal money is a three-lane chip diagram (read only, pays with approval, moves money) plus an Other group, with connection marks. Approval spectrum and x402 were restyled, and Coinbase's optional dedicated portfolio is now a dashed card. Each diagram has a desktop SVG and a stacked mobile SVG (diagrams are no longer hidden below 800px). Sourced tables and footnotes are kept, inside a collapsed "Sources and full table" details block.
- Front page unchanged. No facts or footnotes were removed. Preview only; no production deploy and no push in this entry's scope.
## [2026-11-22] edit | approval spectrum: stack marks instead of crossing arrows
- Replaced the crossing arrows on the approval-models diagram with numbered stack marks in the gutters, so no connector runs across a card or label. Placements, facts, footnotes and the sourced table are unchanged. The other three cheatsheet diagrams were not edited. Preview only; no production deploy and no push in this entry's scope.

## [2026-11-22] edit | plain language instead of "YAML header" on public pages
- Reworded reader-facing "YAML header" on the payments, personal money, approval models and trading (directory) pages into plain language. Facts, footnotes and data links were kept. Repo docs, schemas and changelog history were left alone. Preview only; no production deploy and no push in this entry's scope.

## [2026-11-22] edit | payments records table folded after the controls diagram
- Moved "What can an agent do with each program?" on payments/README.md to sit after the controls diagram, and folded the seven-column record table into a closed "Full details for every program" details block. The heading, intro, data/programs.json link, facts and footnotes were kept. Preview only; no production deploy and no push in this entry's scope.
## [2026-11-22] ingest | Stripe chief economist's Link agent-spend figures
- Retrieved and ingested 1 new source card: sp-04, a 2026-11-20 X post and article by Ernie Tedeschi, Stripe's chief economist, on his personal account (not an official Stripe release). Post text confirmed from X's public embed data. The article text and the labeled figures on the two attached charts were read from the article and those charts.
- Edited: payments/link-wallet-for-agents.md (new "How much are agents spending?" table), personal-money/grok-bot.md, personal-money/instinct.md and personal-money/meta-muse.md (one cited line each, aggregate Link spend only), glossary.md (seven-day rolling average), changelog/2026-11-22.md. overview.md: What changed 'latest' link now points at changelog/2026-11-22.md.
- Unknown: dollar amounts and user counts; exact dates for the article's "last month" in which spend doubled. The charts date the category series through November 19, 2026, the retail inset as November 13–19, 2026, and the repeat-purchase chart as data through November 15, 2026 for customers whose first purchase was approved by October 15.
## [2026-11-22] edit | Link spend category bar, purchase-flow diagram, and phone table wrap
- Added a category-split bar and a person-to-agent-to-Link-to-merchant purchase diagram to payments/link-wallet-for-agents.md. The bar uses the labeled mid-November shares from sp-04 (they add to 99%; the remaining 1% is unexplained). The diagram uses only purchase-path facts already cited on that page. On a phone, the Field/Details spend table wraps instead of scrolling sideways. No facts or footnotes were removed.
## [2026-11-22] edit | Trading URL, broker diagram, breadcrumbs, and personal-money table fold
- Renamed the Trading page from directory.md (/directory) to trading.md (/trading). Old /directory and /directory/ addresses redirect to /trading. Internal links now point at trading.md.
- The Trading heading "Broker fields" is now "Compare every broker" (the old #broker-fields address still works). A diagram groups the eight brokers by who approves an order; the full table is folded under "Sources and full table".
- On personal-money/README.md, the "What can an agent do with each tool?" table now sits under the three-lane diagram and is folded under "Full details for every tool". The heading anchor is unchanged.
- Folder index pages no longer repeat the section name in the breadcrumb trail (Home > Payments, not Home > Payments > Payments). Child pages are unchanged. No facts or footnotes were removed.
## [2026-11-23] ingest | Visa CLI, Klarna in Adyen Agentic, Stripe Treasury and Issuing for agents, PayPal Agent Ready, pay.sh, CR/Affirm framework, Barr, Webull AU
- Retrieved and ingested 13 source cards: pm-27 and pm-28 (Visa CLI introduction and status docs), pm-29 (Klarna and Adyen announcement), cr-01 and cr-02 (Affirm and Consumer Reports case-study PDF and GitHub repo), fr-01 (Federal Reserve Governor Barr speech), pm-30 and pm-31 (Stripe Treasury-for-agents blog and Issuing for agents docs), pm-32 (PayPal Agent Ready overview), pm-33 (pay.sh), so-01 (Solana Foundation Pay.sh announcement; webfetch after a direct fetch returned 429), wb-11 (webull-openapi-mcp 1.2.8). Official unless a card says otherwise. Summaries, fingerprints, short verified quotes; no full copies.
- New page: payments/visa-cli.md (program page).
- Edited: payments/README.md (Visa CLI row and Klarna in Adyen Agentic checkout), payments/visa-intelligent-commerce.md (related link), payments/stripe.md (Treasury and Issuing for agents), payments/paypal.md (Agent Ready), payments/x402.md (pay.sh and Visa CLI HTTP 402), payments/chatgpt-wallet.md (Adyen-Klarna is separate from Wallet), rails/agent-identity.md, rails/agent-payments.md, rails/mandates-and-data-access.md (Barr), personal-money/README.md (Payment Choice Framework), personal-money/banks-and-outside-agents.md (Barr), providers/webull.md (AU region on local OpenAPI MCP), glossary.md (Consumer Finance AI Standard, OUSD, payment handler, Tempo, Trusted Agent Protocol, Visa Agent Directory), gaps.md, changelog/2026-11-23.md, overview.md (latest changelog link). No existing facts or footnotes were removed. The front page was not edited by hand.
- Not ingested: Agentcard and Lightspark Connector, left on the 2026-11-23 candidate list.
- Unknown: Visa CLI invitation terms, fees, default limits, exact MCP path, and whether live HTTP 402 payments use the x402 protocol; Klarna payment-handler specification URL and the AI platforms; the text of Webull's AU-specific disclaimer; Stripe Issuing for agents remains in private preview.
## [2026-11-23] ingest | Aave official MCP server
- Retrieved and ingested 7 source cards: aa-01 (Aave MCP docs), aa-02 (getting started), aa-03 (mcp.aave.com/llms.txt), aa-04 (safety), aa-05 (tools), aa-06 (GitHub aave/skills), aa-07 (@aave/mcp on npm; webfetch after a direct fetch returned 403). Official. Summaries, fingerprints, short verified quotes; no full copies. The package and plugin were not installed, and no client was connected to the server.
- New page: payments/aave-mcp.md (program page).
- Edited: payments/README.md (Aave MCP row and a person-approves line), rails/agent-payments.md, glossary.md (EIP-712), gaps.md, changelog/2026-11-23.md. No existing facts or footnotes were removed. The front page was not edited by hand.
- Unknown: fees, numeric rate limits, audits of the MCP server, and usage numbers.
## [2026-11-25] ingest | Walmart Agent Gateway, Cashfree Wallet, FCA, PayPal Agentic VC, Google AI Mode, Akamai TAP, Muse connectors
- Retrieved and ingested 12 source cards: wm-01 (Walmart newsroom, Muse live via Agent Gateway), wm-02 (Walmart Agent Gateway announcement, 2026-10-21), cf-01 (Cashfree Wallet consumer page), cf-02 (AgentPay MCP overview), cf-03 (AgentPay MCP integration guide), fc-01 (FCA firm page), fc-02 (FCA consumer page), pm-34 (PayPal Agentic Commerce Merchant Virtual Card Terms PDF), gg-03 (Google Search AI Mode and Wallet blog), ak-01 (Akamai Visa TAP blog; webfetch after a direct fetch returned 403), gp-01 (Gopuff Muse newsroom; webfetch after a direct fetch returned 403), jd-01 (JD Sports UK Muse launch). Official. Summaries, fingerprints, short verified quotes; no full copies. The linked FCA DRCF joint statement PDF was not opened.
- New page: payments/cashfree-wallet.md (program page).
- Edited: personal-money/meta-muse.md (Walmart, Gopuff, JD Sports), payments/README.md (Cashfree row and a person-approves line), payments/merchants-and-outside-agents.md, payments/paypal.md, payments/visa-intelligent-commerce.md, personal-money/gemini-google-wallet.md, personal-money/README.md, personal-money/banks-and-outside-agents.md, rails/agent-payments.md, rails/mandates-and-data-access.md, rails/agent-identity.md, approval-models/README.md (short prose note only; the broker chart was not edited), glossary.md (Agent Gateway, Agent Profile, Agentic VC, BBPS), gaps.md, changelog/2026-11-25.md, overview.md (latest link). No existing facts or footnotes were removed. The front page was not edited by hand.
- Not ingested: Town, Digital Garage x402 membership, Webull 1.2.9, and the Reply/Nexi demo, left off this ingest as instructed.
- Unknown: Walmart other agents and default spending-limit figures; Cashfree fees, launch date, licence and numeric limits; which PayPal agent services trigger an Agentic VC; countries for Google AI Mode Wallet; Akamai claims are from Akamai's own blog, not a Visa source.

## [2026-11-27] ingest | Tasks in Gemini, Cloudflare Radar and Forter BFCM, paymove, GoCardless, LianLian XCard, x402 Lightning
- Retrieved and ingested 10 source cards: gg-04 (Google Tasks in Gemini blog, 2026-11-17), ra-01 (Cloudflare Radar BFCM 2026 Spotlight; webfetch of the rendered page after a direct fetch returned a JavaScript shell; figures as shown at about 1:17 PM ET), pv-01 (paymove AI Payments docs), pv-02 (paymove agents marketing page), gc-01 (GoCardless agentic payments product page), gc-02 (GoCardless engineering learnings post), gc-03 (GoCardless Trussell post), ll-01 (Lianlian DigiTech XCard press release on PR Newswire, 2026-11-25), xf-01 (x402 Foundation Lightning Bitcoin scheme spec), ft-01 (Forter Agentic BFCM page; figures as shown at about 1:16 PM ET). Official. Summaries, fingerprints, short verified quotes; no full copies.
- New pages: personal-money/gemini-tasks.md, payments/paymove.md, payments/gocardless.md (program pages).
- Edited: personal-money/gemini-google-wallet.md (pointer to Tasks; Wallet remains read-only), personal-money/README.md, personal-money/meta-muse.md, personal-money/openai-dots.md, personal-money/banks-and-outside-agents.md, payments/ap2.md, payments/x402.md, payments/visa-intelligent-commerce.md, payments/README.md, payments/merchants-and-outside-agents.md, rails/agent-payments.md, rails/agent-identity.md, approval-models/README.md (short prose note only; the broker chart was not edited), glossary.md (AP2, Account-to-account payment, BLIK, BOLT11, Direct Debit, Lightning, Tasks in Gemini), gaps.md, changelog/2026-11-27.md, overview.md (latest link). No existing facts or footnotes were removed. The front page was not edited by hand.
- Not ingested: FinRegLab and Debia, left off this ingest as instructed.
- Unknown: Tasks in Gemini default caps, merchants and checkout countries; paymove fees, MCP endpoint and whether listed apps are live; GoCardless fees, MCP endpoint and general availability; LianLian countries and fees (Visa Connect is the press release's claim); Radar and Forter figures change, and Forter's are vendor-reported; the x402 Lightning scheme does not describe a person approving a payment.

## [2026-11-29] edit | Context labels for shopping, brokerage, and read-only account data

- Added a top-of-page context line to content pages, three glossary entries that define the jobs, and short cues where a page switches from one job to another. Reworded the front-page Trading line so it is about placing trades, not reading accounts. Did not move pages or change the rest of the front page. No existing facts or footnotes were removed.

## [2026-11-29] ingest | Deutsche Bundesbank Monthly Report on agentic payments

- Retrieved and ingested 1 official source card: bb-01 (Deutsche Bundesbank Monthly Report article "Agentic payments: when payments learn to think", published 2026-09-21; webfetch of the English publications page). Summary, fingerprint, short verified quotes; no full copy.
- Edited: glossary.md (a sentence under Agentic commerce and a new Agentic payments entry), gaps.md (liability for agent payments), rails/mandates-and-data-access.md (authorisation layer), approval-models/README.md (Approvals when an agent shops; the broker chart was not edited), changelog/2026-11-29.md. No existing facts or footnotes were removed. The front page was not edited.

## [2026-11-30] analysis | Personal-agent shopping over the 2026 Thanksgiving weekend
- New analysis page analyses/holiday-agent-shopping-2026.md, from the 26–29 November 2026 figures recorded in the holiday snapshot files (final reading at about 12:13 AM ET on 30 November 2026). Four sections: per-agent Radar daily multiples versus the 1–7 October baseline, with the United States at 75.28% of global traffic; allowed 98.3% versus blocked 1.702%, with baselines; Cloudflare requests, Forter orders and spend, Accertify, and Adobe side by side, each labeled actual or forecast and with coverage limits; and a table of which agents can pay and who approves, cited from existing official product pages.
- New source cards: ra-02 (Cloudflare Radar official data feed), ft-02 (Forter Agentic BFCM page), ft-03 (Forter 7-day API), ad-01 (Adobe key-dates table), ad-02 (Adobe holiday report), ac-01 (Accertify Black Friday analysis).
- Edited: analyses/README.md (index link), changelog/2026-11-30.md, overview.md (latest link). No existing facts or footnotes were removed. The front page was not edited by hand.
- Not used: Salesforce's 21% / $75.8 billion predictions, Signifyd projections, and HUMAN 2025 data, as instructed.

## [2026-11-30] edit | Holiday agent shopping analysis, charts and readability
- Rewrote analyses/holiday-agent-shopping-2026.md for readability, conciseness, and answer-engine results: an answer-first lede, question-style headings, a short FAQ, and nine build-time SVG charts in place of the data tables. The pay-and-approve section is compact cards. Every existing fact and footnote was kept; unit and allowed-versus-blocked change detail was moved into the ra-02 footnote. No figure wording changed.
- Edited: changelog/2026-11-30.md. Local publisher CSS was added for the pay cards only and was not pushed. The front page was not edited.

## [2026-11-30] edit | Why Cloudflare Radar's holiday list has no Grok
- Checked Cloudflare's own data only: the BFCM 2026 feed and page text name Muse, dots, Gemini Tasks and an Other group (Cloudsurf, DuckAssistbot, ZipchatBot); Grok, xAI and GrokAgent do not appear. The page says agents appear once they sign with Web Bot Auth, and Cloudflare's bots directory lists Grok Bot as Web Bot Auth signed. Cloudflare gives no reason for the absence, so it is recorded as unknown.
- New source cards: ra-03 (Radar BFCM page text), ra-04 (Radar Bots Directory, Grok Bot). Official.
- Edited: analyses/holiday-agent-shopping-2026.md (note section, FAQ item, unknown item; cites ra-02, ra-03, ra-04, ft-02, ft-03, cb-13, sp-04), changelog/2026-11-30.md. Page figures were not changed to the later feed reading. No existing facts or footnotes were removed.

## [2026-11-30] ingest | TrueLayer Pay by Bank, AgentCore checkout, Stripe Link Black Friday, Shopify agentic checkout
- Retrieved and ingested 6 source cards: tl-01 (TrueLayer and Papa Johns announcement, 2026-11-27), fc-03 (FCA Supercharged Sandbox page), aw-04 (AWS What's New, AgentCore payments for agentic e-commerce, 2026-11-29), aw-05 (AgentCore payments concepts), sp-05 (Ernie Tedeschi X Article, 2026-11-28; third-party, personal account), sh-01 (Shopify changelog, 2026-11-23). Summaries, fingerprints, short verified quotes; snapshots in the private sources folder.
- New page: payments/truelayer.md.
- Edited: payments/agentcore-payments.md, payments/stripe.md, payments/paypal.md, payments/link-wallet-for-agents.md, payments/merchants-and-outside-agents.md, payments/chatgpt-wallet.md, payments/README.md, rails/mandates-and-data-access.md, rails/agent-payments.md, approval-models/README.md (short prose note only; the broker chart was not edited), glossary.md (Pay by Bank, Variable recurring payments (VRP)), analyses/holiday-agent-shopping-2026.md (sp-05), changelog/2026-11-30.md. No existing facts or footnotes were removed. The front page was not edited.
- Unknown: TrueLayer live date beyond the pilot, other banks and fees; AgentCore checkout prices; Shopify's protocol and eligibility rules; Stripe Link dollar totals and user counts.

## [2026-11-30] edit | Grok and Grok Bot notes on the holiday Radar charts
- Moved and tightened the explanation of why Cloudflare Radar lists neither Grok nor Grok Bot, and placed a short note under each per-agent Radar chart, linking to that section. Cloudflare still does not say why either name is missing, so that remains unknown.
- Added Forter vendor-reported actuals already in the 12:13 AM ET ft-03 reading: the API segment is GROK_BOT (the public page says Grok (xAI)); daily shares of agentic orders 19.28% Thanksgiving, 18.04% Black Friday, 18.38% Saturday; 7-day average order $323.4. New source card ft-04 is a later reading of the same API at about 11:17 AM ET on 30 November 2026 (window 23–29 November), with Sunday at 18.39%. Existing 12:13 AM ET page figures were not replaced.
- Official xAI, Grok, and Grok Bot posts and the Grok Bot changelog were checked for holiday-weekend volume; none published a Grok or Grok Bot volume figure. Accertify names only Muse. Stripe Link, Visa, Mastercard, PayPal, Shopify, Adobe, and Cloudflare published no separate Grok and Grok Bot holiday shopping volumes.
- Edited: analyses/holiday-agent-shopping-2026.md, changelog/2026-11-30.md. Local publisher CSS was added for the chart notes only and was not pushed. No existing facts or footnotes were removed. The front page was not edited.

## [2026-11-30] edit | Move Grok results up and shorten the Radar explanation
- On analyses/holiday-agent-shopping-2026.md, moved Forter GROK_BOT daily shares (and the related Coinbase trading figures and Stripe Link line) to a new section at the top, before the Cloudflare Radar charts. Cut the "Why doesn't Cloudflare Radar list Grok or Grok Bot?" section to one short paragraph: Radar does not list either name separately, the directory shows Grok Bot signs with Web Bot Auth, and the reason is unknown. Shortened the per-chart notes and the matching FAQ answer. No figures were added or changed. No existing facts or footnotes were removed. The front page was not edited.
- Edited: changelog/2026-11-30.md.
## [2026-11-30] edit | Reorder holiday analysis: Forter first, fewer Radar charts
- On analyses/holiday-agent-shopping-2026.md, removed the "What did other sources report for Grok and Grok Bot?" section. Folded Forter GROK_BOT daily shares and the 19% mix into the Forter section, and Stripe Link's Grok line (sp-04) into the Link section. Kept Coinbase cb-13 as one clearly labeled line in the Forter section: trading, not holiday shopping.
- New section order after the summary: Forter, Adobe, Accertify, Stripe Link, then a labeled Cloudflare Radar data section with the short why-Grok paragraph immediately after the intro, then Radar charts, then pay/approve cards and the FAQ.
- Added build-time SVG charts from figures already on the cited cards: Forter GROK_BOT daily shares, Adobe AI-driven traffic (actual vs season-long forecast), and Stripe Link Black Friday versus the prior Friday. Skipped an Accertify chart: the card has too few comparable numbers for an honest chart (55% of merchants and well under 1% of purchases are different units; only Muse is named in the mix; only one order-value figure).
- Kept three Radar charts: shopping-page change by agent, U.S. agent mix, and a combined allowed-versus-blocked chart. Removed the all-activity, shopping-page daily, U.S. share, and separate allowed and blocked charts. Every cited Radar figure remains in the prose or a data list. Chart notes remain under the per-agent Radar charts. The #why-doesnt-cloudflare-radar-list-grok-or-grok-bot anchor is unchanged.
- Updated the answer-first summary and the FAQ. Existing 12:13 AM ET figures were not replaced. The +49% shoppers figure from already-cited sp-05 was added in prose to match the new Link chart.
- Edited: analyses/holiday-agent-shopping-2026.md, changelog/2026-11-30.md. No existing facts or footnotes were removed. The front page was not edited.
## [2026-11-30] edit | Shorter Forter section on the holiday analysis
- Tightened the Forter section of analyses/holiday-agent-shopping-2026.md to the headline findings: Cyber Week agentic orders 116× a year earlier, average agentic order $220 against $98 direct, Grok 19% of agentic orders over 22–28 November behind Muse at 53%, and GROK_BOT daily shares plus its $323.4 7-day average order, pointed at the existing charts. Kept both Forter charts. Moved the 15.6×, 20% protocol, API-window, and Grok versus GROK_BOT label notes into the chart data lists. Kept Coinbase cb-13 as one clearly labeled trading line after the charts.
- No figures were added or changed. The summary and FAQ already led with the Forter headlines and were left consistent. The front page was not edited.
- Edited: analyses/holiday-agent-shopping-2026.md, changelog/2026-11-30.md.
## [2026-11-30] edit | Plainer Forter Grok Bot labels on the holiday analysis
- On analyses/holiday-agent-shopping-2026.md, replaced the Forter sentence "Daily shares for the API's GROK_BOT segment, and its 7-day average order of $323.4, are in the chart below." with "Grok Bot's daily shares and its 7-day average order of $323.40 are in the chart below." The daily chart title, description, caption, and the 7-day average-order data-list line now say Grok Bot. The exact feed name GROK_BOT remains only in the chart data-list note that Forter's public page labels the series Grok (xAI) and does not publish separate Grok and Grok Bot series. No figures were added or changed. The front page was not edited.
- Edited: analyses/holiday-agent-shopping-2026.md, changelog/2026-11-30.md.
## [2026-11-30] edit | Drop the separate Grok Bot chart on the holiday analysis
- On analyses/holiday-agent-shopping-2026.md, removed chart-forter-grok-daily and replaced the pointer sentence with one line: Grok Bot held 18% to 19% of agentic orders each day from Thanksgiving through Sunday, with a 7-day average order of $323.40. The daily shares (19.28%, 18.04%, 18.38%, 18.39%), reading times, and the GROK_BOT feed-name note moved into the Forter mix chart's data list. No figures were added or changed. The front page was not edited.
- Edited: analyses/holiday-agent-shopping-2026.md, changelog/2026-11-30.md.
## [2026-11-30] edit | Holiday analysis highlights and a final sweep
- On analyses/holiday-agent-shopping-2026.md, removed the visible phrase "with Grok at 19% of agentic orders over 22–28 November" from the summary, lede, Forter section, and FAQ. The 19% mix figure remains in the Forter mix chart and its data list. Added a five-item weekend highlights block at the top (Forter, Adobe, Accertify, Stripe Link, Cloudflare Radar). Renamed the Cloudflare heading to a question. Tightened Forter, Adobe and Link prose so the highlights are not fully repeated. No figures were added or changed. The front page was not edited.
- Updated the unpublished LinkedIn draft in the handoff folder so it follows the same Forter-first order. It was not sent.
- Edited: analyses/holiday-agent-shopping-2026.md, changelog/2026-11-30.md.
## [2026-11-30] edit | Percent-change labels and agent-shopping totals
- On analyses/holiday-agent-shopping-2026.md, labeled Cloudflare Radar timeline.change_pct figures as percent changes versus 1–7 October (up 526.4% for all personal agents, up 925.0% for Muse, and the same for dots, Gemini Tasks and Other) in the highlights, Cloudflare section, shopping-change chart (title, axis, bar labels, caption, data list), FAQ and JSON-LD. Added a short sentence that the combined all-personal-agents rate is lower than Muse's because slower-growing agents pull the combined rate down, and that personal agents were still a tiny share of all requests (0.05176%), so large percentage jumps start from a small base. Daily Radar multiples are now written with a × unit; allowed/blocked and U.S. mix charts already used percents and now show % on axis ticks too. Every chart title or axis states its unit.
- Added one short line, also as a FAQ item, that no source published total counts or dollar totals for agent shopping, and that the only totals on the page cover all online shopping, such as Adobe's $7.1 billion and $13.1 billion U.S. online spend figures.
- Checked the rest of the public site: /analyses, overview, changelog, and index/llms do not repeat the unlabeled 526.4 / 925.0 figures. payments/merchants-and-outside-agents.md already labels an earlier Radar reading as +535% / +919%. The unpublished LinkedIn draft was updated to say up 526.4% and up 925.0%, and to note that no source published a total for agent shopping. It was not sent.
- No figures were added or changed. The front page was not edited.
- Edited: analyses/holiday-agent-shopping-2026.md, changelog/2026-11-30.md.
## [2026-11-30] ingest | Shopify Black Friday figures on the holiday analysis
- Retrieved and ingested 3 source cards: sh-02 (Tobi Lütke official X post, $7.6 billion in Shopify merchant sales on Black Friday), sh-03 (Harley Finkelstein official X post of the same $7.6 billion total), sh-04 (PPC Land, third-party coverage of Finkelstein on CNBC's Squawk Box saying sales through AI shopping agents were up about 3.3× year over year, with no dollar base). Official X posts and third-party interview coverage. Summaries, fingerprints, short verified quotes; no full copies.
- On analyses/holiday-agent-shopping-2026.md, added a short Shopify section after Stripe Link and before Cloudflare Radar, a highlights bullet for the 3.3× figure, and Shopify's $7.6 billion as an all-shopping total in the totals line. The FAQ and unknown list were updated. The 3.3× Black Friday agent-sales figure is distinguished from Shopify's earlier Q3 3.3× orders-from-AI-channels figure. A Shopifreaks/Retailgentic ~5.7× AI-referred traffic figure was not added, to keep the section short. No existing figures were changed. The front page was not edited.
- The unpublished LinkedIn draft was updated with one Shopify line and clearer Adobe spend wording. It was not sent.
- Edited: analyses/holiday-agent-shopping-2026.md, changelog/2026-11-30.md.
## [2026-11-30] edit | readability and search pass on the holiday analysis
- On analyses/holiday-agent-shopping-2026.md, shortened the title and summary so the unique title is 59 characters and the meta description is 154 characters, both covering Thanksgiving and Black Friday 2026 AI agent shopping. Replaced jargon such as vendor-reported actuals, public daily API, and official feed with plain wording in visible text, captions, and chart descriptions. Split a few long sentences. Tightened FAQ answers so they stay self-contained, mostly in one or two sentences, with the same facts and footnotes. Linked Web Bot Auth to the glossary on first use. Section order and charts were not changed. No figures were added or replaced. The front page was not edited.
- Also updated the analyses index link text to the new title.
- Edited: analyses/holiday-agent-shopping-2026.md, analyses/README.md, changelog/2026-11-30.md.
## [2026-11-30] edit | holiday analysis description and published date
- Replaced the summary on analyses/holiday-agent-shopping-2026.md with: "What Forter, Adobe, Accertify, Stripe, Shopify and Cloudflare reported about AI agent shopping over Thanksgiving and Black Friday 2026." (135 characters). Added published: 2026-11-30 for Article JSON-LD datePublished. Existing figures were not replaced. The front page was not edited.
- Allowed a published date on ordinary wiki pages in schema/page.schema.json.
- Edited: analyses/holiday-agent-shopping-2026.md, schema/page.schema.json, changelog/2026-11-30.md.

## [2026-11-30] ingest | Grok Bot shopping checkout
- Retrieved and ingested 1 source card: gb-06, the official Grok Bot changelog at https://grok.com/product/bot/changelog (https://x.ai/changelog/bot redirects there), retrieved 2026-11-30. Official running changelog. Summary, fingerprint, short verified quotes; no full copies.
- On personal-money/grok-bot.md, added a short "How does shopping checkout work?" section covering product cards and Buy now (v0.78.1, 2026-10-27), promo codes and Deal Watcher (1.1.0 notes under the 2026-11-18 heading), Buy now on iPhone and Android and a Vault Needs an update flag for a refused saved card (v1.3.0, 2026-11-24), and the approval card. last_verified set to 2026-11-30. The front page was not edited.
- No 2026-11-27 changelog entry exists; that date was not used. Unknown on the page: who processes a saved-card payment, network tokens or virtual cards, and liability; the changelog also does not say the Bot compares shipping or stock across stores.
- Edited: personal-money/grok-bot.md, sources/gb-06.md, changelog/2026-11-30.md.

## [2026-12-01] edit | SEO/AEO citation-check fixes
- Edward approved three fixes from the 2026-12-01 AI-search citation check (t286u). No new sources. The front page was not edited. last_verified dates were left in place because official pages were not re-read.
- On analyses/ap2-vs-acp-vs-x402.md, replaced the teaser summary with a 155-character direct-answer description, and added a FAQ "What is the difference between AP2, ACP and x402?" that restates the existing cited lead. The on-page lead was already a direct answer and was not rewritten.
- On rails/agent-payments.md, added a cited section "How do Visa and Mastercard agent payments compare?" from existing pm-01, pm-05 and pm-06 facts already on this page and on payments/README.md. Strengthened the lede and summary to use "agent payments" and "agentic payments" (glossary link on first use). Title remains "Agent payments".
- Retitled payments/README.md from "Payments" to "Agentic payments" (title, H1) and updated the summary and lede so "agent payments" and "agentic payments" appear naturally. Linked the lede to the rail page and the glossary.
- Publisher: /readme stays built from the repo README (file unchanged) but is unlisted, omitted from the sitemap, and canonicalized to /. No noindex (that would fail check_production_output). Article JSON-LD is not emitted on /readme.
- Edited: analyses/ap2-vs-acp-vs-x402.md, rails/agent-payments.md, payments/README.md, changelog/2026-12-01.md, overview.md (latest changelog link).

## [2026-12-02] ingest | Holiday-weekend final reports, Mastercard and Krungthai Bank, Muse in the UK, Consumers International
- Edward picked the sources from the 2026-12-02 candidate list (t288u): the three yes items plus HUMAN Security, Adobe and Consumers International. Tedeschi's X Article was read in full and added; it does not confirm the roughly $20 million Link order figure, so the Quartz and New York Times second-hand report was not used. Coupang's own notice could not be read (coupang.com returned access denied), so Coupang was skipped. Wix, the x402 releases and the Apple item were skipped.
- New cards: pm-35 (Mastercard and Krungthai Bank, 2026-12-01), mm-04 (Meta, Muse in the UK, 2026-11-24), ft-05 (Forter, 2026-12-01), hu-01 (HUMAN Security, 2026-12-01), ad-03 (Adobe, 2026-12-01), cn-01 and cn-02 (Consumers International news release and report, 2026-11-25), sp-06 (Stripe's chief economist on X, 2026-12-01). Existing cards ft-01 to ft-04 and ad-01 and ad-02 were kept and still back the earlier figures.
- Edited: analyses/holiday-agent-shopping-2026.md, payments/link-wallet-for-agents.md, payments/mastercard-agent-pay.md, payments/merchants-and-outside-agents.md, personal-money/meta-muse.md, rails/agent-payments.md, rails/agent-identity.md, rails/mandates-and-data-access.md, glossary.md (Mandates, Duty of loyalty, PromptPay, Request to Pay), gaps.md, overview.md (latest changelog link), changelog/2026-12-02.md. The front page was not edited by hand; generated listings refreshed.
- Unknown and left so: dollar totals or order counts for agent shopping over the holiday weekend; the Krungthai go-live date, approval step, limits and fees; whether Onelink is the same wallet as Link; whether anyone has adopted the proposed duty of loyalty.

## [2026-12-03] query | Direct answers: which brokers let AI agents trade, which agents can buy, Visa vs Mastercard
- Edward approved writing the top three pages of the broad-question plan. No new sources; every fact comes from existing cards, and values no card confirms say unknown. The front page was not edited.
- comparisons/launch-brokers.md retitled "Which brokers let AI agents trade, and who approves each order?" with a direct-answer lead, one table for eight brokers (approval, enforcement, paper or sandbox for agents), the earlier read-scope table, a short note on tastytrade and Schwab, and a question-and-answer block. All earlier facts and footnotes are kept in the new table.
- New analyses/can-chatgpt-grok-or-claude-buy-things-for-me.md and analyses/visa-vs-mastercard-agent-payments.md. rails/agent-payments.md keeps its Visa and Mastercard section and links to the new page.
- faq.md: "five launch brokers" corrected to eight brokers, Kraken and Public paper-trading answers added, pointers to the new pages.
- Edited: comparisons/README.md, analyses/README.md, providers/README.md, personal-money/README.md, overview.md (latest changelog link), changelog/2026-12-03.md.
- Unknown and left so: paper trading for Coinbase, Interactive Brokers, Robinhood, Scalable Capital and Webull's Cloud MCP; Grok Bot shopping plans and countries; Visa and Mastercard fees and production coverage; whether ChatGPT Wallet runs on either program.

## [2026-12-03] edit | Grok Bot on the overview and wiki cross-reference audit
- Edward asked to add Grok Bot to the overview personal money list and to lint the whole wiki so pages are cross-referenced correctly (t296u). No new sources. The front page was not edited.
- overview.md: added a Grok Bot line in the same style as Meta Muse, with facts already cited on personal-money/grok-bot.md and personal-money/README.md (source cards gb-01 and gb-05). Linked Robinhood, Coinbase, Webull, Interactive Brokers and Alpaca in "Who has official agent access" (they were named but unlinked). Mentioned analyses in "How to read this wiki". last_verified set to 2026-12-03 because cited claims were added.
- Section README tables already listed every page in their folders. Existing lint found no orphans, uncited source cards, or broken internal links or anchors. Overview payment and personal-money lists stay samplers, except for the Grok Bot addition.
- Added related-page links only: payments/README.md and the Visa and Mastercard program pages now point to analyses/visa-vs-mastercard-agent-payments.md; personal-money/README.md and payments/merchants-and-outside-agents.md now point to the holiday shopping analysis; personal-money/README.md Related also points to the ChatGPT/Grok/Claude buying analysis (already linked from the diagram intro).
- Left for later, not changed: expanding the overview samplers; adding later payment programs (Aave MCP, Cashfree, GoCardless, paymove, TrueLayer, Visa CLI) and Tasks in Gemini to section diagrams; linking the new analyses from every individual tool page; first-use glossary links (too many ordinary uses of words such as Rails and Sources).
- Publisher: warning-level section-index lint, with a test, so a page left out of its section README is flagged. Orphan and uncited-source warnings already existed.
- Edited: overview.md, payments/README.md, personal-money/README.md, payments/visa-intelligent-commerce.md, payments/mastercard-agent-pay.md, payments/merchants-and-outside-agents.md, changelog/2026-12-03.md.

## [2026-12-04] ingest | Friday ingestion: regulators, dots expansion, Coinbase Wallet MCP and more
- Edward picked every item on the Friday list: all yes items, all maybe items and the Korea news item. Each source was read in full on 2026-12-04.
- New source cards: nd-01 (New York DFS request for information), fc-04 (FCA good and poor practice for personal AI agents), rg-01 (Senator Gallego's letter), oa-10 (OpenAI, dots on Plus), gm-01 (Gmarket release, Korean), cb-14 and cb-15 (Coinbase Wallet MCP blog and docs), tk-01 (Tasklet), ea-01 (EBA Innovation Trends Factsheet 2026), sk-01 (arXiv preprint, not peer reviewed), pu-17 (Public's X post) and pu-18 (Public 24/5 help page), kb-01 (Financial News report, machine-translated; KB Kookmin Bank's own release not found).
- Corrected out-of-date availability: personal-money/openai-dots.md and personal-money/README.md no longer say Pro only outside the EEA, UK and Switzerland; payments/chatgpt-wallet.md and the ChatGPT/Grok/Claude buying analysis now say Plus and Pro in the US. Earlier facts were kept as history.
- Edited: rails/mandates-and-data-access.md, rails/agent-identity.md, rails/agent-payments.md, rails/remote-mcp-oauth.md, approval-models/README.md, analyses/ap2-vs-acp-vs-x402.md, analyses/can-chatgpt-grok-or-claude-buy-things-for-me.md, payments/merchants-and-outside-agents.md, payments/link-wallet-for-agents.md, payments/chatgpt-wallet.md, personal-money/openai-dots.md, personal-money/README.md, providers/coinbase.md, providers/public.md, glossary.md (24/5 trading, Account information service, Payment initiation service, Preprint, Request for information, Self-custody wallet), gaps.md, overview.md (latest changelog link), changelog/2026-12-04.md.
- Public: only what the post and the help page say. Which agents, assets and order types 24/5 agent trading covers is unknown.
## [2026-12-06] edit | x402 history note: HTTP 402, who introduced x402 and the Foundation, and retries in the spec
- Added a short history subsection to payments/x402.md, cited from primary sources retrieved on 2026-12-06.
- New source cards: rf-01 (RFC 2068 section 10.4.3), rf-02 (RFC 9110 section 15.5.3), md-01 (MDN 402 Payment Required), cb-16 (Coinbase introducing x402, 6 May 2025), lf-01 (Linux Foundation launching the x402 Foundation, 2 April 2026), lf-02 (Linux Foundation operational launch, 14 July 2026). Re-retrieved pm-15 (x402 specification v2); fingerprint unchanged; added short quotes.
- Edited: payments/x402.md, glossary.md (HTTP 402 Payment Required), overview.md (latest changelog link), changelog/2026-12-06.md.

## [2026-12-07] ingest | Monday ingestion: Robinhood analyst ratings, paymove in AI chats, TermiX notice, Coinbase spot and derivatives chart, Korean card companies
- Edward picked items 1, 2, 3, 4 and 7 from the Monday list. Each source was read in full on 2026-12-07.
- New source cards: rh-14 (Robinhood's X post, 4 December, with the video's disclosure screen read from the video), pv-03 (paymove launch post), tx-01 and tx-02 (TermiX's own X posts, 6 December), cb-17 (Coinbase Developer Platform's X post with the spot and derivatives chart, read from the image), et-01 (Electronic Times, Korea, English edition, news report). Re-retrieved rh-04 (Robinhood support article); one short quote swapped for the new analyst ratings tool line.
- paymove already had a page (payments/paymove.md); it was updated rather than a new page created. The endpoint, previously unknown, is now given from paymove's own post.
- TermiX: one bullet only, from TermiX's own posts; loss and wallet counts quoted by other accounts on X are not used, because TermiX's posts do not state them.
- Coinbase chart: the image prints no values, so the page gives above or below average only.
- Korean card companies: everything attributed to the news report, including the 400,000 monthly users.
- Edited: providers/robinhood.md, providers/coinbase.md, payments/paymove.md, payments/merchants-and-outside-agents.md, approval-models/README.md, rails/mandates-and-data-access.md, rails/local-mcp-and-cli.md, rails/agent-payments.md, gaps.md, glossary.md (derivatives, seed phrase, spot trading), overview.md (latest changelog link), changelog/2026-12-07.md.

## [2026-12-09] ingest | Wednesday ingestion: Stripe agentic tokens and Link balance, Muse in the EU, RBA, Lithic Strata, helloBill, AllUnity, WAG, Stripe WebMCP, JPMorgan report
- Edward picked all ten items on the Wednesday list. Each source was read on 2026-12-09.
- New source cards: sp-07 (Stripe docs, agentic tokens), sp-08 (Dan Hill's X post introducing Vault for agents, personal account), sp-09 (Stripe docs, Link balance and approval policies), sp-10 (Stripe engineering post on WebMCP, 22 September 2026), sp-11 (Stripe docs, WebMCP), mm-05 (Meta, German post) and mm-06 (Meta, EU post), rb-01 and rb-02 (Reserve Bank of Australia paper section and media release), li-01 (Lithic blog) and li-02 (Lithic's Business Wire release, read in the Yahoo Finance copy), gc-04 (GoCardless and helloBill), au-01 (AllUnity), cl-05 (Anthropic, Workload Authorization Grant) and cl-06 (IETF Datatracker page for the draft), bl-14 (The Information, paywalled, read through an archive snapshot; summary only, no quotes).
- JPMorgan and Chase: every claim is attributed to The Information's report, which cites one unnamed source; JPMorgan declined to comment. The gaps item on Chase's card block and ChatGPT Wallet stays open, with what the report says added.
- Edited: payments/stripe.md, payments/link-wallet-for-agents.md, payments/chatgpt-wallet.md, payments/merchants-and-outside-agents.md, payments/visa-intelligent-commerce.md, payments/gocardless.md, payments/README.md, personal-money/meta-muse.md, personal-money/banks-and-outside-agents.md, personal-money/README.md, rails/agent-payments.md, rails/mandates-and-data-access.md, rails/agent-identity.md, rails/local-mcp-and-cli.md, approval-models/README.md, gaps.md, glossary.md (e-money token, issuer processor, WebMCP, Workload Authorization Grant), overview.md (latest changelog link), changelog/2026-12-09.md.

## [2026-12-11] ingest | Friday ingestion: Claude Duet out of research preview and Stripe in Duet, LHV AI, Wells Fargo AI agent terms, AgentCore checkout, Google UCP, Cross River and Skyfire, ESMA, Solana MPP vs x402, SukuPay, Waters and Pettersen
- Edward picked all ten items on the Friday list. Each source was read on 2026-12-11.
- New source cards: cl-07 (Anthropic changelog, Duet out of research preview), sp-12 (Stripe blog, Stripe in Claude Duet), lh-01 (LHV news release, new prefix), wf-01 (Wells Fargo Online Access Agreement, new prefix), wf-02 (Wells Fargo summary of changes), bl-15 (Reuters via Kitco), aw-06 (AWS blog, agentic commerce), gg-05 (Google blog, UCP checkout), xr-01 (Cross River release, new prefix), es-01 (ESMA, new prefix), so-02 (Solana developer docs, read through a web fetch tool because a direct request returned 429), su-01 (SukuPay press release, new prefix), hf-01 (House Financial Services Committee Democrats, new prefix).
- Reuters, Cross River and SukuPay claims are attributed to their sources. Solana's MPP comparison is Solana's own description, not MPP's specification.
- New pages: personal-money/lhv.md, personal-money/sukupay.md, changelog/2026-12-11.md.
- Edited: personal-money/claude-duet.md, personal-money/README.md, personal-money/banks-and-outside-agents.md, personal-money/gemini-tasks.md, payments/stripe.md, payments/agentcore-payments.md, payments/merchants-and-outside-agents.md, payments/ap2.md, payments/paypal.md, payments/x402.md, analyses/can-chatgpt-grok-or-claude-buy-things-for-me.md, approval-models/README.md, rails/mandates-and-data-access.md, rails/local-mcp-and-cli.md, rails/agent-payments.md, rails/agent-identity.md, gaps.md, glossary.md (MPP), overview.md (latest changelog link).

## [2026-12-15] ingest | Monday 2026-12-14 ingestion: OneBank AI Card, Up MCP, FINRA 2027 AI section, MONEI agent checkout, x402 clearing scheme, Safra Agentic Trader, Emirates NBD agent controls, Starling agentic payments
- Edward picked all eight items on the Monday list. Each source was read on 2026-12-15.
- New source cards: ob-01 (Smartbank press release, new prefix), ob-02 (OneBank notice), up-01 (Up press release, new prefix), up-02 (Up blog), id-08 (FINRA 2027 AI section), id-09 (FINRA news release), mn-01 (MONEI blog, new prefix), xf-02 (x402 pull request #4619 and merged spec), sf-01 (Valor International, new prefix), en-01 (Emirates NBD media centre, new prefix), st-02 (The Paypers).
- Valor International, The Paypers and Safra claims are attributed to their sources. Emirates NBD is cited from its own media centre release, not the state news agency.
- New pages: personal-money/onebank-ai-card.md, providers/safra.md, changelog/2026-12-14.md.
- Edited: personal-money/README.md, personal-money/grok-bot.md, personal-money/meta-muse.md, personal-money/instinct.md, personal-money/starling-assistant.md, personal-money/banks-and-outside-agents.md, rails/agent-payments.md, rails/local-mcp-and-cli.md, rails/mandates-and-data-access.md, approval-models/README.md, payments/merchants-and-outside-agents.md, payments/ap2.md, payments/x402.md, gaps.md, glossary.md (Bizum), overview.md.

---

<!-- footer: generated by afr footer; do not edit -->
[Suggest a correction](https://github.com/edyavno/eds-agentic-finance-rails/issues/new?title=Correction%3A%20log.md&body=Page%3A%20log.md%0A%0AWhat%20is%20wrong%3A%0A%0AWhat%20is%20right%3A%0A%0ASource%20link%20%28official%20page%20preferred%29%3A%0A) (opens a GitHub issue)

## [2026-12-15] edit | Search fixes from the 2026-12-15 citation check: broker MCP and paper trading answer, Visa Intelligent Commerce title, merchants that block agents
- New analyses/brokers-mcp-and-paper-trading.md, "Which brokers have an MCP server, and which let an AI agent paper trade?", built only from cards already cited on the site. Linked from comparisons/launch-brokers.md and analyses/README.md.
- payments/visa-intelligent-commerce.md: title and H1 "Visa Intelligent Commerce: how AI agents pay with Visa", new summary, and a link in the opening paragraph to analyses/visa-vs-mastercard-agent-payments.md. Every fact and footnote kept. last_verified not bumped.
- payments/merchants-and-outside-agents.md: new section "Which merchants do news reports say block AI shopping agents?" with dated lists from CNBC (2026-11-27, mb-01) and Business Insider (2026-11-12, mb-02). New source cards mb-01 and mb-02.
- Added changelog/2026-12-15.md; overview.md latest changelog link moved to 2026-12-15.
- Unknown and left so: paper trading for agents at Coinbase, Interactive Brokers, Robinhood, Scalable Capital, Webull Cloud MCP, tastytrade, Schwab and Safra.

## [2026-12-15] edit | Alpaca Trading API plugin in the Grok Build Marketplace
- New source card sources/al-06.md: Alpaca blog "Live Trading Available On Grok Build: Your Alpaca Account in One Window" (Chiranjeev Shah, 2026-12-15), official, retrieved 2026-12-15.
- providers/alpaca.md: added the Grok Build Marketplace listing (Grok Build is the new name of Cursor, per Alpaca), the two hosted servers alpaca-trading-paper and alpaca-trading, OAuth sign-in with no API keys to paste, and market data depending on account entitlements. Auth field and the hosted install row now say Grok Build, formerly Cursor, with the blog's install steps. Guardrails table adds Alpaca's advice to verify account and order details before authorizing live transactions and to check which MCP server answered, since paper and live replies look alike. Added the separate Alpaca Broker API plugin for broker partners. last_verified 2026-12-15; page changelog line added. Every earlier fact and footnote kept.
- analyses/brokers-mcp-and-paper-trading.md: one sentence on the Alpaca bullet about the Grok Build Marketplace listing and the two servers, cited to al-06.
- changelog/2026-12-15.md: bullet added; summary and sources line updated.
- On preview only; production and push wait for Edward's OK.
## [2026-12-17] ingest | Dec 16 candidates: Gemini agent, Pine Labs Staq Wallet, Perplexity UK, Public Pro, Prava, MoneyHash, BTG Pactual, Sweetgreen, OpenAI website blocking
- Edward picked all eight items on the 2026-12-16 candidates list, and added the Bloomberg interview with OpenAI's Glen Coates (2026-12-16). Item 9 (Covington) was not picked.
- New source cards (14): gg-06 (Google blog), pl-01 (Pine Labs blog), pb-23 (Plaid blog), pu-19 (Public press release, PR Newswire), pr-01 (Prava press release, EIN Presswire), mh-01 (MoneyHash press release, Newswire.com), bt-01 (Exame), bt-02 (TI Inside), bt-03 (Valor Econômico, first paragraph only), sw-01 (Sweetgreen page), qs-01 (QSR Magazine), py-01 (PYMNTS, 2026-12-04), bg-01 (Bloomberg via Deccan Chronicle) and py-02 (PYMNTS, 2026-12-16). No BTG page was found, so BTG is cited to news reports and its own terms are unknown.
- New page: personal-money/pine-labs-staq-wallet.md. Edited: personal-money/{README, gemini-tasks, perplexity-personal-cfo, meta-muse, banks-and-outside-agents}, providers/public, analyses/brokers-mcp-and-paper-trading, payments/{ap2, mastercard-agent-pay, merchants-and-outside-agents}, rails/{agent-payments, agent-identity, local-mcp-and-cli, mandates-and-data-access}, approval-models/README, glossary (new term UPI), plus generated files. Every earlier fact and footnote kept.
- The McKinsey estimate in the Bloomberg text is not used. OpenAI's blocking-rate claim is labelled as OpenAI's own claim as reported; rates and method are unknown. Shopify talks are labelled as talks only.
- Added changelog/2026-12-17.md; overview.md latest changelog link moved to 2026-12-17.
## [2026-12-23] ingest | OpenRouter agent credit purchases over the Machine Payments Protocol
- Edward approved this one item on 2026-12-23 ("Yes", to the evaluation of Stripe's 2026-12-22 X post). No other Friday, Monday or Wednesday candidates were ingested.
- New source card: sources/or-01.md (OpenRouter guide "Agent Credit Purchases", official, retrieved 2026-12-23). Stripe's X post was read but has no card; its wording is quoted and attributed in the text.
- Edited: payments/stripe.md (new section OpenRouter credit purchases over MPP), payments/link-wallet-for-agents.md (new section on the Link CLI payment), rails/agent-payments.md (one row). Every earlier fact and footnote kept.
- Stripe's word "instantly" is labelled as Stripe's wording; OpenRouter says 202 Accepted means accepted, not that the credits are ready.
- Added changelog/2026-12-23.md; overview.md latest changelog link moved to 2026-12-23.
- Preview only; production and push wait for Edward's OK.
## [2026-12-23] ingest | Cite Stripe's X post on OpenRouter credit purchases
- New source card: sources/sp-13.md (Stripe's X post of 2026-12-22). Stripe's quoted wording on payments/stripe.md and the mention of that post on payments/link-wallet-for-agents.md now cite sp-13.
## [2026-12-25] ingest | Dec 25 batch: SmartBank AI Card usage, UnionPay APOP and KYA, Parchment MCP, agentic-commerce.sh state report, brokerage AI report
- Retrieved and ingested 9 source cards: ob-03 (SmartBank partner-program release, official), uy-01 (China UnionPay release of 2026-12-21, official), uy-02 (UnionPay KYA page, official), uy-03 (China Fintech English summary, third-party), pc-01 and pc-02 (Parchment docs, official), pc-03 (SuiWire, third-party), as-01 (agentic-commerce.sh interim report, third-party) and em-01 (Emergent, third-party). Summaries, fingerprints, short verified quotes; no full copies.
- New page: payments/unionpay-apop.md.
- Edited: personal-money/onebank-ai-card.md, payments/merchants-and-outside-agents.md, payments/README.md, payments/paypal.md, rails/agent-payments.md, rails/agent-identity.md, rails/remote-mcp-oauth.md, approval-models/README.md, gaps.md, providers/README.md, providers/robinhood.md, providers/webull.md. No existing facts or footnotes removed.
- Notes: em-01 is a secondary report of a paywalled article and does not link it; the fourth brokerage it names is not reproduced on the wiki, and no per-broker split is published. as-01 is a third-party interim report by a Shopware cofounder; its PayPal investor disclosure is stated wherever its PayPal findings are cited. UnionPay's authorization credential is described in the release's own terms only.
- Unknown: UnionPay live participants, fees and availability outside mainland China; Parchment geographic restrictions; the OneBank first-two-weeks transaction count, yen volume and decline rate.
## [2026-12-26] ingest | Aries (RAM Financial LLC) official MCP server
- Edward asked to ingest Aries, verify, and deploy to preview first.
- Retrieved and saved 11 source cards: ar-01 (MCP server page), ar-02 (MCP tools), ar-03 (approval prompts guide), ar-04 (MCP servers for trading guide), ar-05 (paper trading API guide), ar-06 (OAuth2 guide), ar-07 (disclosures), ar-08 (pricing) and ar-09 (terms), all official Aries pages, plus ar-11 (Finance.dev welcome page, official) and ar-10 (FINRA BrokerCheck record for RAM Financial LLC, CRD 330235, third-party for Aries). Retrieved 2026-12-26. Summaries, fingerprints, short verified quotes; no full copies.
- New page: providers/aries.md.
- Edited: analyses/brokers-mcp-and-paper-trading.md, comparisons/launch-brokers.md, comparisons/README.md, faq.md, rails/remote-mcp-oauth.md, approval-models/none.md, gaps.md, overview.md, providers/README.md. The count of brokers with an official MCP server went from eight to nine. No existing facts or footnotes removed.
- Notes: Aries's homepage says the AI "asks before it trades" and "Nothing is placed until you say so"; the wiki follows Aries's docs, which say the order tools' request is a prompted action, not an enforced approval, and depends on the client. The docs header calls Aries "Aries Financial Inc."; the disclosures name RAM Financial LLC, doing business as Aries, a wholly owned subsidiary of Aries Financial, Inc.
- Unknown: MCP launch date, limits on agent orders, notifications, whether the MCP consent screen lets users leave out trading permission, server-side revocation of an MCP connection, MCP-specific rate limits.
- Added changelog/2026-12-26.md; overview.md latest changelog link moved to 2026-12-26.
- Preview only; production and push wait for Edward's OK.
## [2026-12-28] ingest | Monday 2026-12-28 ingestion: JPAIF Personal AI Agenda 2026, JCB and Google Cloud Japan MOU, Meta Muse in Japan, BBVA contract terms, Amazon talks
- Edward picked candidates 1–5 on the 2026-12-28 candidates list ("Ingest and ship candidates 1–5").
- Retrieved and ingested 10 source cards, all retrieved 2026-12-28: jc-01 (JCB press release on PR TIMES, official), jc-02 (Fintech Observer, third-party), ja-01 (JPAIF Personal AI Agenda 2026 landing page), ja-02 (the full report PDF; short quotes taken from the extracted PDF text), ja-03 (JPAIF release republished by ASCII STARTUP), ja-04 (TECHNO-EDGE, third-party), mm-07 (Meta Newsroom Japan, official), bv-01 (El Español, third-party), bv-02 (Crypto Briefing, third-party) and am-01 (The Next Web, third-party). Summaries, fingerprints, short verified quotes; no full copies.
- Item 2: JPAIF, which describes itself as an industry-academia-government forum, published Personal AI Agenda 2026 on 2026-12-25 with draft proposals to the Japanese government; these are non-binding policy proposals, not law and not agreed with the government. New sections on loss allocation (the AI provider bears losses beyond the delegated scope in principle; a seller that failed to check the scope shares responsibility), recording and verifying the scope of delegation, and tiered confirmation, in rails/mandates-and-data-access.md, rails/agent-payments.md and payments/merchants-and-outside-agents.md.
- Item 1: JCB and Google Cloud Japan. JCB's own release is exploratory — the companies will consider possible collaboration, and the specific activities and timing are undecided — so the MOU is not treated as adopting or launching AP2, and no provider or program field changes. Added to payments/ap2.md and payments/README.md, citing jc-01 and jc-02.
- Item 3: Meta Muse Japan. Meta's Japanese newsroom announced on 2026-12-23 that Muse has been available in Japan since 2026-10-23 and that seven new domestic connectors will proceed in stages; they are not described as already live. New section in personal-money/meta-muse.md, citing mm-07. Checkout and permission details unknown.
- Item 4: BBVA Spain. Added to personal-money/banks-and-outside-agents.md and rails/mandates-and-data-access.md on the Contrato Multicanal update effective 2027-02-24, citing bv-01 and bv-02. Every claim is attributed to El Español or Crypto Briefing; no public BBVA notice is published online, so none is linked. The reported exception for channels expressly enabled by BBVA applies to handing credentials to third parties, including AI agents.
- Item 5: Amazon. Added to payments/merchants-and-outside-agents.md: unconfirmed talks with OpenAI and Meta about connecting their agents to Amazon's store, as summarized by The Next Web from Financial Times reporting; no deal announced; citing am-01.
- No existing facts or footnotes removed.
- Added changelog/2026-12-28.md; overview.md latest changelog link moved to 2026-12-28.
- Unknown: which of the seven Japanese Muse connectors are live, and their checkout and permission details; whether the JCB MOU leads to anything specific; the text of BBVA's own notice; whether any Amazon deal follows.
## [2026-12-28] ingest | Coinbase agent controls and Local Agent Wallet
- Edward picked the seven recommended Coinbase items on 2026-12-28.
- Retrieved and saved four official Coinbase source cards: cb-18 (changelog, 2026-12-17 entry), cb-19 (Coinbase MCP), cb-20 (Let Your Agent Pay) and cb-21 (Wallet MCP).
- Edited providers/coinbase.md, payments/x402.md, rails/local-mcp-and-cli.md and glossary.md. No existing facts or footnotes removed. The product permissions entry remains marked coming soon.
- Extended changelog/2026-12-28.md.
- Preview only; production and push wait for Edward's OK.
## [2026-12-28] ingest | Amazon announcement on Instinct and Alexa for Shopping
- Edward approved adding Amazon's own announcement on 2026-12-28, for preview.
- Retrieved and saved one official source card: am-02 (Amazon, published 2026-12-21).
- Edited payments/merchants-and-outside-agents.md: added Amazon's account of the Instinct partnership, citing am-02. Retained am-01 and all existing facts and footnotes. The Meta and OpenAI talks remain an unconfirmed report from The Next Web, summarizing Financial Times reporting.
- Note: am-01 describes the opening of Amazon's store to Instinct as 2026-12-22; Amazon's 2026-12-21 announcement says the experience started that day. The new text follows Amazon.
- Unknown: fees and terms of the partnership; what data the two assistants share.
- Extended changelog/2026-12-28.md.
- Preview only; production and push wait for Edward's OK.

## [2026-12-30] ingest | Korea FSC AI agent pilot, UK FCA consumer research, Everli grocery plans
- Edward selected all three items from the 2026-12-30 candidates list and approved shipping them to production.
- Retrieved and saved three official source cards: fs-01 (Korea FSC, published 2026-12-30), fc-05 (UK FCA, published 2026-12-29) and ev-01 (Everli via GlobeNewswire, published 2026-12-29).
- Edited rails/agent-identity.md, rails/mandates-and-data-access.md, personal-money/banks-and-outside-agents.md, rails/agent-payments.md, personal-money/README.md, payments/merchants-and-outside-agents.md and payments/README.md. payments/README.md was used because the former directory.md page no longer exists. Added five glossary terms. Retained all existing facts and footnotes.
- Everli's announcement is labeled as the company's plans, in development and not live.
- Unknown: FSC participating companies, transaction limit amounts, exact start dates and standards text; Everli launch date, protocol order, payment method and enforcement of limits.
- Added changelog/2026-12-30.md; overview.md latest changelog link moved to 2026-12-30.

## [2026-12-29] query | AI-search citation fixes
- Edward approved the three suggested fixes from the 2026-12-29 AI-search citation check, for preview.
- Retitled payments/merchants-and-outside-agents.md to "Which merchants block AI shopping agents?" and analyses/visa-vs-mastercard-agent-payments.md to "Visa Intelligent Commerce vs Mastercard Agent Pay". URLs unchanged. Updated links that used the old titles.
- Added analyses/ai-agent-card-spending-limit.md, "How do I give an AI agent a card with a spending limit?", using only existing source cards rh-09, sp-02 and sp-09. No new sources.
- Added changelog/2026-12-29.md.
- Preview only; production and push wait for Edward's OK.

## [2026-12-30] ingest | Grok Bot merchant program
- Edward approved researching how Grok Bot's merchant program works and adding it, for preview.
- Saved three official source cards: gb-07 (Grok Bot merchant page), gb-08 (Grok Bot's X post of 2026-12-30) and gb-09 (Grok Bot Vault documentation on checkout payments).
- Edited payments/merchants-and-outside-agents.md, rails/agent-identity.md and personal-money/grok-bot.md. Added CDN to the glossary. Retained all existing facts and footnotes.
- Unknown: catalog format, merchant cost, countries served, further eligibility rules, launch date and program-specific payment method.
- Extended changelog/2026-12-30.md.
- Preview only; production and push wait for Edward's OK.

## [2026-12-31] query | Bundesbank agentic payment layers
- Edward approved adding a short section on the layers of agentic payments, for preview.
- Added "How do the layers of agentic payments fit together?" to rails/README.md, using only existing source card bb-01. Added DLT and settlement to the glossary. Retained all existing facts and footnotes.
- Unknown: which standards will prevail. The text does not describe the visual contents of the Bundesbank's Chart 5.2.
- Added changelog/2026-12-31.md; overview.md latest changelog link moved to 2026-12-31.
- Preview only; production and push wait for Edward's OK.

## [2027-01-01] ingest | Bank of Jamaica, NYC DCWP and Enterprise Onchain
- Edward picked all three items on the Fri 2027-01-01 ingestion candidates list.
- Saved private snapshots under sources/2027-01-01/ with MANIFEST.tsv.
- Added source cards bj-01 (Bank of Jamaica speech posted by the BIS), ny-01 (NYC DCWP call for proposals) and eo-01 (Enterprise Onchain, third-party estimate).
- Edited rails/mandates-and-data-access.md, rails/agent-identity.md, payments/merchants-and-outside-agents.md and payments/x402.md. Retained all existing facts and footnotes.
- Unknown: the consultation publication date in the Bank of Jamaica speech; the exact December 2026 publication day of the NYC call, any later report date and whether rulemaking follows; the Enterprise Onchain publication date and whether its method was independently reviewed.
- Added changelog/2027-01-01.md.
