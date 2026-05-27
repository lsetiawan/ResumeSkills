---
name: salary-negotiation-prep
description: Build a salary negotiation strategy — confirm market range with the user, calculate total compensation, draft counter-offer email and call scripts, and prepare alternative levers (signing bonus, equity, PTO). Use when the user mentions salary negotiation, compensation, total comp, TC, RSU, equity, signing bonus, job offer, counter offer, or asking for a raise.
---

# Salary Negotiation Prep

## Workflow

1. **Gather inputs** — confirm with user: role + level, location, years of experience, current offer (all components), competing offers if any, target range.
2. **Confirm market range with user** — Claude cannot browse Levels.fyi / Glassdoor / Blind in this session; ask the user to share what they've found from those sources OR list those sources for them to consult.
3. **Calculate total compensation** of the current offer (Base + Bonus + Equity + Benefits + Perks).
4. **Set the counter** — define ask amount, walk-away point, and alternative levers (signing bonus, equity, PTO, start date, title, performance review timing).
5. **Draft the counter-offer email and call script** using the templates in [TEMPLATES.md](./TEMPLATES.md).
6. **Prepare pushback playbook** — what to say if base is firm, if asked for current salary, if competing offer is asked.
7. **Validate** — user confirms market range, counter amount, and walk-away; recommend reviewing the script before sending.
8. **Present** — deliver in Output Format below.

## Critical Source Note

This skill **cannot** browse external compensation sites. Direct the user to:
- Levels.fyi (tech-specific)
- Glassdoor
- LinkedIn Salary
- Blind
- PayScale / Salary.com
- H1B salary data (public records)

Ask the user to provide ranges from 2-3 sources before computing a market position.

## Counter-Offer Framework

1. Express enthusiasm
2. Reinforce your value (specific achievement or experience)
3. Make a specific ask (number, not range)
4. Provide a brief justification
5. Open discussion (don't ultimatize)

## Alternative Levers (when base is firm)

| Lever | Why it's easier to approve |
|-------|----------------------------|
| Signing bonus | One-time, doesn't affect comp band |
| Additional equity | Often has separate budget |
| Earlier performance review | Accelerates next raise without budget hit |
| Extra PTO days | Low marginal cost |
| Remote work flexibility | Zero cash cost |
| Professional development budget | Annual budget often elastic |
| Title upgrade | Critical for future leverage |
| Relocation assistance | Often has separate pool |
| Start date adjustment | Free |

## Output Format

```markdown
# SALARY NEGOTIATION STRATEGY

## Market Research Summary (user-provided)
**Role:** [title] | **Level:** [...] | **Location:** [city / remote]
**Years experience:** [...]

**Market range (sources: [user-cited]):**
- 25th: $X
- 50th: $X (target)
- 75th: $X
- 90th: $X (stretch)

## Their Offer

| Component | Amount |
|-----------|--------|
| Base | $X |
| Signing | $X |
| Target Bonus | X% ($X) |
| Equity | $X (vest: ...) |
| Year 1 Total | $X |
| Ongoing Total | $X |

## Your Counter

| Component | Ask | Justification |
|-----------|-----|---------------|
| Base | $X | [Why — e.g., 50th-75th percentile for level] |
| Signing | $X | [Why — e.g., offset relocation, equity vesting delay] |
| [Other] | | |

**Walk-away point:** $X (confirmed with user)

## Counter-Offer Email
[Drafted from TEMPLATES.md]

## Counter-Offer Call Script
[Drafted from TEMPLATES.md]

## Pushback Playbook
- If base is firm → ask for [signing / equity / PTO]
- If asked for current salary → deflect ("focus on the value I'd bring; what's the budgeted range?")
- If asked about competing offers → only mention if true; frame as problem-solving, not threat

## Questions to Clarify Before Signing
- [ ] Equity vesting schedule
- [ ] Bonus payout history vs target
- [ ] Review cycle timeline
- [ ] Severance policy

## Validation
- [ ] User confirmed market range and sources
- [ ] User confirmed counter amount and walk-away
- [ ] Counter is specific (one number, not a range)
- [ ] Email/script reviewed by user before sending
```

## Quality Checklist

- [ ] Market range came from the user (2-3 sources cited)
- [ ] Total compensation calculated for current offer
- [ ] Counter is a specific number, not a range
- [ ] Walk-away point set explicitly with user
- [ ] Alternative levers listed for use if base is firm
- [ ] Pushback responses ready for the common 5 scenarios
- [ ] All scripts customized for this role / company

See [TEMPLATES.md](./TEMPLATES.md) for the counter-offer email and call scripts, plus scenario-specific scripts (first offer low, asked current salary, competing offers, base won't move, salary-history question).
See [TIMELINE.md](./TIMELINE.md) for the day-by-day negotiation cadence and do's/don'ts.
