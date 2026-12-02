---
status: emergent
scope: company
description: "Learnings and rejected patches for scout"
last-reviewed: 2026-11-22
tags: [skills, memory, learning]
related: []
---

# scout, memory

Third leg of the skill folder. Read at stop 0 of every run, written only on one of the three triggers: an operator correction, a STOP record, or a lesson the skill did not carry before. A run that produces none of them writes nothing.

## Tool ledger

Which tool answered which kind of page, and what failed to render. Read at stop 0 and written at stop 5, so a run does not rediscover it.

| Date | Variant | Page kind | Tool that answered | Failed renders |
|---|---|---|---|---|
| 2026-11-26 | company | site pages, FAQ answers in the page JSON | curl of the page source: the whole site at no scraper cost, FAQ answers read from the embedded JSON | Notion careers page: MISSION, TRACTION, TEAM blocks collapsed |
| 2026-11-26 | company | LinkedIn company page, Trust Center | Firecrawl scrape: LinkedIn answered as a data-provider record, not the live page | none |
| 2026-11-26 | company | founders' LinkedIn IDs | Firecrawl `fullenrich` people/match, 2 credits | none |
| 2026-11-26 | competitors | competitor sites, pricing pages, third-party comparisons | Exa fetch, Exa search; Firecrawl once for Capterra | fareappalti.ai/prezzi and edicta.io/prezzi not found; Telemat home counters blank in the fetch |
| 2026-11-26 | audience | sector pages, customers' company records, job ads | curl and Exa search | careers page partial |
| 2026-11-26 | audience-deep | Reddit threads, forum threads | Exa search and Firecrawl search excerpts only | Firecrawl scrape refused Reddit 3 times, Exa fetch 2 times, Playwright busy |
| 2026-11-26 | narrative | Meta Ad Library, exact phrase of the domain | Playwright: 58 entries, 24 creatives | LinkedIn Ad Library 403 Cloudflare in Playwright |
| 2026-11-26 | voice | LinkedIn Ad Library | Chrome: keyword search, 11 ads; the accountOwner filter returned another company with the same name | none |
| 2026-11-26 | voice | stylesheets and logo | curl of the CSS, Firecrawl branding as a cross-check | none |

## Learnings

_(empty)_

## Rejected patches

_(empty)_

## STOP records

_(empty)_
