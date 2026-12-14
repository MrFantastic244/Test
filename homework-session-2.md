# Session 2 homework

**Vlad** · Customer support, iGaming

- [Option A: job posts](#option-a-what-pm-job-posts-ask-for)
- [Option B: product story](#story-1-sports-bonus-not-credited-automatically) (1 of 3)

## Option A: what PM job posts ask for

8 iGaming product posts, checked on 14 December 2026. Some are closed; they still show what employers asked for.

### The posts

| # | Company and role | Experience asked |
|---|---|---|
| 1 | [King Group, Junior PM](https://freehire.me/jobs/junoir-product-manager-king-group-oe7mpkns) (office-based) | 6+ months as junior PM, BA, project manager or similar |
| 2 | [Infingame, PM](https://himalayas.app/companies/infingame/jobs/product-manager) | 5+ years PM |
| 3 | [Growe Talents, PM](https://himalayas.app/companies/growe-talents/jobs/product-manager-igaming) | 2+ years, plus iGaming |
| 4 | [Happify Code, PM](https://djinni.co/jobs/857459-product-manager-igaming/) | 2+ years analytics, 1+ iGaming |
| 5 | [Softsich, PM](https://djinni.co/jobs/724025-igaming-product-manager/) | 3+ years PM, 2+ in iGaming |
| 6 | [Betsson, PM / Associate PM / Intern](https://freehire.me/jobs/product-manager-associate-pm-sportsbook-games-racing-mobile-application-ai-automation-product-management-intern-betss-wlkuqote) | 2+ years (PM, APM); none stated for intern |
| 7 | [Hard Rock Digital, Associate PM](https://himalayas.app/companies/hard-rock-digital/jobs/associate-product-manager-associate-game-producer-casino-games) | 3+ years |
| 8 | [Gioventi, Casino PM](https://djinni.co/jobs/841750-product-manager/) | Post says both 2+ and 4+ years |

### Requirements that repeat

| Requirement | What the posts say |
|---|---|
| Agile | Agile named in 1 post |
| BA | One post accepts BA experience |
| QA / testing | Working with QA, QA workflows or acceptance testing |
| UI/UX | UX/UI principles |
| AI | Hands-on AI tools |
| SQL | Not named |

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

## Product manager, product owner or product analyst?

- **Product manager:** builds hypotheses, improves how the product functions and runs tests.
- **Product owner:** the "CEO of the product", a 360-degree specialist or general manager.
- **Product analyst:** studies data and user behaviour, and writes research reports.

**My choice: product manager.** My company has product managers, so this is the path I am choosing. In the future I might move into product owner, which as I understand it has more responsibility.

**Product analyst:** the work centres on analysing data, and I do not feel confident in that yet.

**For job posts:** I target junior and associate product manager roles, and read each post's duties, because companies use these titles differently.

## 7 main requirements for product managers

1. **Communication:** explaining goals and requirements to different teams.
2. **Data and metrics:** measuring results and finding causes behind the numbers.
3. **User research and UX:** understanding users' problems and needs.
4. **Strategy and prioritisation:** choosing what to build and where to spend limited time and money.
5. **Collaboration and influence:** aligning people without formal authority.
6. **Technical understanding and Agile:** knowing how the team builds, and testing ideas in short cycles.
7. **Problem solving:** thinking critically and handling the unexpected.

Summarised from [Coursera](https://www.coursera.org/articles/product-manager-skills) and [Aha!](https://www.aha.io/roadmapping/guide/product-management/what-skills-are-required-to-be-a-product-manager). There is no official list of seven.
