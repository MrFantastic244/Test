# Session 2 homework: product story (Option B)

**Vlad** · L1 customer support, iGaming · Status: 1 of 3 stories, the other two to follow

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
