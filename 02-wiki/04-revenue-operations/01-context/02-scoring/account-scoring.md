---
status: emergent
scope: company
description: "How well an account fits, on a scale you can compare"
last-reviewed: 2026-11-26
tags: [revops]
related: []
---

# Account scoring

<!-- ground-default: observed: 2026-11-26 | status: active | trust: trusted | weight: 0.75 | source: https://www.get-cato.com/software-gare-appalto · 05-projects/complete-your-brain/history.md -->

**How well an account fits Cato, from 0 to 100, read from outside: the country, the sector, the size, who its customers are, a bid role on LinkedIn, its record of public awards and its hiring for the bid office.** The weights are our reading, built on 2026-11-26 from Cato's public customers, its demo form and the three competitors' plans, and re-derived once 30 deals have closed, won and lost.

## The rows

<!-- source: https://www.aziende.it/sapi-med-s-p-a · https://www.get-cato.com/gare-sanita · https://www.randstad.it/offerte-lavoro/tecnico-ufficio-gare-edilizia_roma_5a2ab701-4e6f-4115-8562-94486124c49f/ | weight: 0.75 -->
[HYPOTHESIS] The row Cato's competitors do not read is the account's own record of awards in the ANAC register of public contracts: it shows from outside how many tenders a company wins, so it carries the most points. Funding or momentum is deleted, since Cato's customers are privately held suppliers that raise no rounds.

| # | Row | Sweet spot | Adjacent | Zero |
|---|---|---|---|---|
| 1 | Geography | Headquarters and tenders in Italy, **10** | Bids in Spain, **5** | Elsewhere, **0** |
| 2 | Industry | Medical devices and supplies, **10** | Construction, facility, cleaning, catering, IT, office supplies, energy, welfare, **5** | No public buyer in the sector, **0** |
| 3 | Size | 10 to 400 employees, **20** | 5 to 9, or 401 to 1,000, **10** | Under 5 or above 1,000, **0** |
| 4 | Their customers | Hospitals, health authorities, municipalities or schools named as clients, **10** | Public and private clients mixed, **5** | Private clients only, **0** |
| 5 | The role that opens the door | A head of the bid office or bid manager on LinkedIn, in the role for less than a year, **10** | Present for longer, **5** | No bid role visible, **0** |
| 6 | Record of public awards | 20 or more awards in the ANAC register in the last 24 months, **30** | 5 to 19, **15** | Fewer than 5, **0** |
| 7 | Hiring into the bid office | Two or more bid roles open, "addetto ufficio gare", "tender specialist", **10** | One role open, **5** | None, **0** |

Scored end to end on 2026-11-26: Sapimed, a medical device maker of about 20 people with 77 awards from 2024-01 to 2026-08 and a Tender Manager, scores 85, high fit; MOVI, a medical distributor of about 355 people serving 600 hospitals, scores 50 with its awards and its bid role unread, a provisional score until the ANAC record is read; a facility company of 200 people with 30 awards and no bid role visible would score 75; a cosmetics maker of 50 people selling to pharmacies would score 30, low fit.

## Where each row is read

| Row | Read from |
|---|---|
| Geography | The headquarters on the company register or the LinkedIn company page |
| Industry | The ATECO code on the company register, then the products on the site |
| Size | The LinkedIn headcount, checked against the employees on the company register |
| Their customers | The references on the site, and the contracting authorities of its awards in the ANAC register |
| The role that opens the door | A LinkedIn search of the company for "ufficio gare", "tender manager", "bid manager" |
| Record of public awards | The ANAC open data on public contracts, searched by the company's tax code |
| Hiring into the bid office | InfoJobs, Indeed and LinkedIn Jobs, searched for the company and "ufficio gare" |

## The bands

| Band | Score | Meaning |
|---|---|---|
| **High fit** | 80 and above | strong on the rows that matter, work it now |
| **Medium fit** | 55 to 79 | one or two rows sharp, the rest thin |
| **Low fit** | under 55 | misses the profile, nurture |

## When a row is unread

1. **A missing observable scores 0 and the score is provisional**: a field the list left empty, a site that did not answer.
2. **An account whose size cannot be read is not scored** until it is read.
3. **A killed account is not scored**, [[01-foundations/02-audience/01-icp/exclusion-rules.md]].
4. **A provisional score is labelled as one.** A score computed from a batch with gaps is overwritten by one computed on verified data, and the record says which one it holds.

## Related documents

- [[01-foundations/02-audience/01-icp/icp.md]], the criteria each row is drawn from
- [[01-foundations/02-audience/01-icp/exclusion-rules.md]], the gate that runs before the score
- [[02-wiki/04-revenue-operations/01-context/02-scoring/account-tiering.md]], the tier the band feeds
- [[02-wiki/02-demand-generation/01-context/02-signals/signal-taxonomy.md]], the technographic tell of row 6

<!-- CTA -->
---

## Want the weights derived from your deals?

The weights above are our reading of what predicts a fit. Your closed-won and closed-lost deals show which rows separate the accounts you win from the ones you lose.

gaja runs that comparison on your pipeline, row by row, and sets the weights from it. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
