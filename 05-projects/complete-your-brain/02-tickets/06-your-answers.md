---
status: emergent
scope: company
description: "Ticket 6: the questions every other ticket left open"
last-reviewed: 2026-11-25
tags: [project, onboarding]
related: []
---

# Ticket 6, your-answers

What the public web, the documents, the CRM, the calls and the contacts could not answer, page by page, as questions the operator answers when they want to finish the brain. Every other ticket adds its questions here as it runs, so the list is ready whenever the operator is.

**For Claude.** A ticket that cannot fill a section writes its question here, under the page, the moment it finds the gap. When the operator opens this ticket, run [[.claude/skills/brain-fill/scripts/plan.py]] `--write` first: it lists every page still empty by the ticket that owns it, and a page it lists with no question below gets its questions now. Then ask, one question at a time, with AskUserQuestion.

## How a question is written

- **One fact per question, at most 18 words.**
- **The answer already written in it**, so "yes" is a full answer: "Is the maximum discount a seller can give without approval 15%?", never "What is your discount policy?"
- **The options**: yes, the correction the strategist thinks most likely, and the operator's own. Where the work is ours to offer, a help option worded as [[.claude/skills/brain-fill/prompts/strategist.md]] says.
- **The weakest first**: the questions on pages a skill reads before it runs, then the `[HYPOTHESIS]` sections, then the rest.
- **The answer goes into its page at once**, with the operator as its source, and the question is ticked.

## When the questions are answered

`brain-fill` runs [[.claude/skills/brain-fill/scripts/step-report.py]] `--step 6 --write`, the final report: the pages in the brain by area, with their links, what the prospecting skills can now run on, and the CTA of this ticket. Then one AskUserQuestion, the counts in the preview: run the prospecting chain on the brain now, or have the gaja team run it with you, the help option of [[.claude/skills/brain-fill/prompts/strategist.md]] with the service line of the CTA below.

## The questions

One section per page, in the order above. Each line: `- [ ] {the question}`, ticked `- [x] {the question}: {the answer}` once answered.

### [[02-wiki/02-demand-generation/01-context/04-content/pillars.md]]

- [ ] Are unread tenders, AI that does the tender work, and your people and customers your three subjects?

### [[02-wiki/01-product-marketing/01-context/03-brand/brand-guidelines.md]]

- [ ] Is #0C213E your one navy, over the #09192F and #041931 the site also uses?

### [[01-foundations/04-narrative/uvp.md]]

- [ ] Is "Gare d'appalto senza stress" the line you want buyers to repeat?

### [[01-foundations/03-offer/differentiators.md]]

- [ ] Is "up to three times the tenders with the same team" measured across your customers?

### [[01-foundations/04-narrative/positioning.md]]

- [ ] Could "la piattaforma AI per le gare d'appalto" replace "La prima AI per gare d'appalto"?

### [[02-wiki/02-demand-generation/01-context/01-motion/entry-wedges.md]]

- [ ] Would you hand a prospect its unbid tenders of last quarter before a demo?

### [[02-wiki/01-product-marketing/01-context/02-personas/head-of-bid-office/profile.md]]

- [ ] Is the head of the bid office, Tender Manager or Bid Manager, the person who brings Cato in?

### [[02-wiki/01-product-marketing/01-context/02-personas/owner/profile.md]]

- [ ] Below 50 employees, does the owner sign Cato, and above it the commercial director?

### [[02-wiki/01-product-marketing/01-context/02-personas/bid-specialist/profile.md]]

- [ ] Is the bid specialist, who fills the forms and uploads, the person using Cato every day?

### [[01-foundations/02-audience/01-icp/icp.md]]

- [ ] Are healthcare suppliers still more than half of your customers, as 50 of 70 in May?
- [ ] Do you have paying customers in Spain, and any yet in France or Brazil?

### [[01-foundations/02-audience/02-segments/02-public-works-contractors.md]]

- [ ] Can you name construction customers, and are they 20 to 250 employees?

### [[01-foundations/02-audience/01-icp/exclusion-rules.md]]

- [ ] Below three tenders a year handled alone, do you decline the account?

### [[02-wiki/03-sales-enablement/01-context/04-commercial/pricing.md]]

- [ ] Is the price set by tenders a year and users, on a 12-month minimum?

### [[01-foundations/01-identity/identity.md]]

- [ ] Is 300 companies, from your post of 2026-11-16, the customer count to use?

<!-- CTA -->
---

## Want your brain put to work?

The brain now holds what the prospecting skills read before they run. gaja runs them with your team: the lists, the qualification, the research on each account and the first messages, on your own brain. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
