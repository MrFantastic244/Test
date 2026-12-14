# Session 2 homework

**Vlad** · Customer support, iGaming

**Target:** Product Manager, maybe Product Owner later
**Background:** QA, BA, UI/UX, Agile methodology, AI, SQL

- [Option A: job posts](#option-a-what-pm-job-posts-ask-for)
- [Option B: product story](#story-1-sports-bonus-not-credited-automatically) (1 of 3)

## Option A: what PM job posts ask for

8 iGaming product posts, checked on 14 December 2026. Some are closed; they still show what employers asked for.

### The posts

| # | Company and role | Experience asked | Status |
|---|---|---|---|
| 1 | [King Group, Junior PM](https://freehire.me/jobs/junoir-product-manager-king-group-oe7mpkns) (office-based) | 6+ months as junior PM, BA, project manager or similar | Open when last captured, 29 Oct |
| 2 | [Infingame, PM](https://himalayas.app/companies/infingame/jobs/product-manager) | 5+ years PM | Apply before 5 Feb 2027 |
| 3 | [Growe Talents, PM](https://himalayas.app/companies/growe-talents/jobs/product-manager-igaming) | 2+ years, plus iGaming | Deadline passed 12 Dec |
| 4 | [Happify Code, PM](https://djinni.co/jobs/857459-product-manager-igaming/) | 2+ years analytics, 1+ iGaming | Closed |
| 5 | [Softsich, PM](https://djinni.co/jobs/724025-igaming-product-manager/) | 3+ years PM, 2+ in iGaming | Closed |
| 6 | [Betsson, PM / Associate PM / Intern](https://freehire.me/jobs/product-manager-associate-pm-sportsbook-games-racing-mobile-application-ai-automation-product-management-intern-betss-wlkuqote) | 2+ years (PM, APM); none stated for intern | Closed 11 Dec |
| 7 | [Hard Rock Digital, Associate PM](https://himalayas.app/companies/hard-rock-digital/jobs/associate-product-manager-associate-game-producer-casino-games) | 3+ years | Deadline passed 24 Nov |
| 8 | [Gioventi, Casino PM](https://djinni.co/jobs/841750-product-manager/) | Post says both 2+ and 4+ years | No closing notice, updated 7 Dec |

### Requirements that repeat

| Requirement | Posts | Count | In my background? |
|---|---|---|---|
| Working across teams and stakeholders | 1-8 | 8/8 | Not in the list above |
| Previous product or related experience | 1-3, 5-8 | 7/8 | No PM title yet |
| Metrics and analytics | 1, 4-8 | 6/8 | Partly: SQL |
| Development process, delivery, Agile | 1-3, 5-7 | 6/8 | Yes: Agile, QA |
| iGaming experience required | 2-5, 8 | 5/8 | Yes: customer support |
| English level stated | 2-5, 8 | 5/8 | Not in the list above |
| Writing requirements and documentation | 1, 3, 7 | 3/8 | Yes: BA |
| Testing product hypotheses | 1, 2, 5 | 3/8 | Not in the list above |
| UX/UI knowledge | 1, 5 | 2/8 | Yes: UI/UX |
| AI tools | 6 | 1/8 | Yes: AI |
| SQL named explicitly | none | 0/8 | Yes: SQL |

### What this means

- **Biggest gap: product experience.** Only post 1 (and the intern track in post 6, now closed) is open to someone without years in the role.
- **Strongest edge: iGaming knowledge**, if support work is shown as product evidence, not only as tickets handled.
- **Learn first:** product metrics (GGR, NGR, retention, conversion, ARPU, LTV), then problem, hypothesis, expected result.
- **SQL and AI help but will not get me hired alone.**

Still to do with Diego: compare these gaps with the Playtech and FanDuel posts.

## Option B: product story

## Story 1: Sports bonus not credited automatically

**In one line:** some players activate a sports bonus, deposit, and never receive it. The cause is not confirmed and I have no measured result yet.

### Problem

- A player activates a sports bonus and then deposits, but the bonus is not added.
- They may spend the deposit before noticing, and then complain.
- From my initial observations, about **10% of players** are affected. I have not yet verified this against data.
- It seems tied to the bonus itself, not to a payment method or a missed activation step.
- I know of no previously recorded technical fault between the deposit and bonus systems.

**Hypothesis:** the configuration or automatic crediting of a specific sports bonus is wrong.

### Action

**What I did:** noticed the pattern in support work and narrowed it down to the bonus itself.

**What I propose next:**

1. **Validate:** collect the related tickets and check a sample of eligible deposits, to see how often crediting fails and for which bonus.
2. **Align:** as PM, explain the player impact, set the priority and define the expected result.
3. **Build:** developers trace the crediting process and fix the cause.
4. **Test:** QA checks bonus configurations and deposit scenarios.
5. **Communicate:** a designer reviews whether players need a clearer bonus status or notification.

### Result

**Not measured yet.** Success would mean that every eligible player who activates the bonus before a qualifying deposit receives it automatically.

| Metric | Definition | Why |
|---|---|---|
| Crediting failure rate (main) | Eligible deposits with no bonus ÷ all eligible deposits | Shows whether the fix works |
| Support tickets | Missing-bonus tickets per 100 eligible deposits | Shows player impact, adjusted for traffic |
| Wrong credits (guardrail) | Bonuses given to ineligible deposits | Catches a fix that over-credits |

Target, for illustration only: failure rate from about 10% to under 1%. The real baseline has to come from step 1, and the result should be checked again some weeks after release.

### Open questions

- Which bonus or bonuses are affected?
- Is the 10% a share of players or of deposits?
- When did it start?
