# iGaming PM / PO Job Post Trends

Checked: 2026-12-20. Sample: 14 iGaming Product Manager / Product Owner postings.
Only items that appear in 2 or more posts are listed. The number in brackets is how many posts mention it.

## Sources

- [Cosmolot – Product Manager Casino and CMS](https://freehire.me/jobs/product-manager-casino-and-cms-cosmolot-obqwfrkq)
- [Videoslots – Product Owner](https://freehire.me/jobs/product-owner-videoslots-db7kfdpa)
- [Wiztech Group – Product Manager, Online Casino](https://freehire.me/jobs/product-manager-online-casino-wiztech-group-lwsucgt7)
- [TechUnit – Product Owner / Delivery Manager](https://freehire.me/jobs/product-owner-delivery-manager-igaming-platform-techunit-eqzq42pw)
- [Senior Product Owner – iGaming Platform](https://freehire.me/jobs/senior-product-owner-igaming-platform-ai-first-187771-kwgkexfs)
- [High 5 Games – Technical Product Manager](https://himalayas.app/companies/high-5-games/jobs/technical-product-manager-high-5-casino-igaming-b2c-b2b)
- [Growe Talents – Product Manager (iGaming)](https://freehire.me/jobs/product-manager-igaming-growe-talents-3wsbz6l6)
- [Fidel Partners – Casino Product Manager](https://freehire.me/jobs/casino-product-manager-fidel-partners-su7wpgfv)
- [TrueGroup – Junior Product Manager](https://freehire.me/jobs/junior-product-manager-truegroup-nyafrnzk)
- [King Group – Junior Product Manager](https://freehire.me/jobs/junoir-product-manager-king-group-oe7mpkns)
- [RISK – Junior Product Manager (iGaming)](https://www.hubmub.com/jobs/518629/junior-product-manager-igaming)
- [RecruitFirst – Junior Product Manager (Gaming)](https://freehire.me/jobs/junior-product-manager-gaming-recruitfirst-e6aou6j2)
- [Gamingtec – Junior Product Manager](https://gamingtec.com/careers/jun-product-mgr)
- [ArtiGaming – Product Manager (iGaming, Casino)](https://artigaming.net/product-manager/)

## What you will do

1. Write requirements, user stories and acceptance criteria (9)
2. Track product metrics: LTV, ARPU, conversion, Reg2FTD, AvgDep (6)
3. Own the backlog and prioritize features (6)
4. Work with dev, QA and design (6)
5. Form hypotheses and run A/B tests (4)
6. Research the market and competitors (4)
7. Coordinate testing, UAT and releases (3)

## Soft skills

1. Communication and stakeholder management (4)
2. Analytical thinking (3)
3. Ownership and initiative (3)
4. Problem-solving (3)
5. Prioritization when requirements change (2)
6. English, B1 or higher (2)

## Experience required

- Most posts ask for 1–3+ years of iGaming PM experience.
- Exception: King Group (Junior PM) accepts 6+ months as Junior PM, BA, Project Manager or a related role, in any field.

## What the job looks like day to day

- Collect problems and requests from CRM, payments, support, casino ops and other teams
- Turn them into clear tasks with rules that developers and QA can follow
- Decide what the team builds first and explain why
- Check product numbers (deposits, conversion, retention) and spot what changed
- Test ideas with A/B tests before rolling them out to all players
- Answer the team's questions during the sprint
- Check finished work and decide whether it is ready to release
- Report progress and results to managers and stakeholders

## Project: Chargebacks

### Problem

Some players file a chargeback with their bank instead of asking support for a refund. Each chargeback costs the casino a fee and the disputed amount, and too many put its payment providers at risk.

### Impact on company image

Players who go through a chargeback, or who think their refund was unfair, often take it public:

- Bad reviews on review sites (Trustpilot and similar)
- Complaints on casino forums and complaint sites (AskGamblers, Casino.guru and similar)
- Posts and comments on social media

New players read these before depositing. The more negative reviews and open complaints there are, the fewer people trust the casino. That means fewer sign-ups and first deposits, and higher costs to win players over.

### How to measure it

- Average rating on review sites, month by month
- Number of new public complaints per month that mention refunds or chargebacks
- Share of those complaints that the casino answered and resolved

### Data and users

- **Data:** chargeback counts and reasons, which I'm asking the payments team for. Public reviews and complaints, which anyone can read.
- **Users:** players who mention a chargeback or their bank in support chat.

All numbers in this repo are anonymized. No player data and no company name.

### Market analysis: public data

Yes, this can be analyzed with public data. There's enough to compare the casino with the market.

| What | What public sources say | Source |
|---|---|---|
| Chargeback rate | iGaming: about 2–4% of transactions. E-commerce: about 0.5–1% | [FinRate](https://thefinrate.com/?p=85038), [Blask](https://blask.com/blog/?p=2958) |
| Friendly fraud | About 60–70% of iGaming chargebacks: the player disputes a real deposit after losing | [FinRate](https://thefinrate.com/?p=85038), [Blask](https://blask.com/blog/?p=2958) |
| Cost | About $207 all-in for a $100 chargeback (fees, refund, staff time) | [FinRate](https://thefinrate.com/?p=85038) |
| Card network limits | Visa: "excessive" at 1.5% (since April 2026). Mastercard: 1.5% with 100+ chargebacks a month | [Chargeflow](https://www.chargeflow.io/blog/chargeback-thresholds) |
| Reason codes | "Service not rendered" about 15–25%, "credit not processed" about 10–20% | [Blask](https://blask.com/blog/?p=2958) |
| Public complaints | Delayed payments are the #1 complaint. KYC and blocked accounts are also common | [Casino Guru Q1 2026](https://igamingfuture.com/casino-guru-reports-q1-2026-crc-results-nearly-5-3-million-returned-to-players/) |

### What this means for the project

- **The risk is real.** The typical iGaming rate (2–4%) is already above the 1.5% limit at Visa and Mastercard. If the limit is crossed, the casino pays fines and can lose its payment provider.
- **Part of it is product-fixable.** "Service not rendered" and "credit not processed" are together about 25–45% of iGaming chargebacks. These look like players who didn't get their money or didn't understand what happened, and that's where a PM can help.
- **Complaints match my image angle.** Public complaints are mostly about payments and withdrawals, the same pain that leads to chargebacks.

### Limits of this data

- Most of these figures come from companies that sell chargeback tools, so they may overstate the problem.
- These are market averages. Without the casino's own numbers, I can't say whether it's better or worse than the market.
- Next step: compare with the casino's real chargeback rate and reason codes from the payments team (anonymized, kept out of this repo).
