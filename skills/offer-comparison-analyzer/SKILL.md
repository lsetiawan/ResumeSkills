---
name: offer-comparison-analyzer
description: Compare 2+ job offers side-by-side with total compensation (base, bonus, equity, benefits, perks), apply a weighted decision matrix across monetary and non-monetary factors, and surface red flags. Use when the user mentions compare offers, job offers, salary comparison, total comp, TC, RSU, equity, signing bonus, benefits, or deciding between jobs.
---

# Offer Comparison Analyzer

## Workflow

1. **Gather all offer components** — for each offer, confirm: base, signing bonus, target annual bonus, equity (RSU/options + vest), benefits (401k match, health, HSA), perks (PTO, remote, dev budget). Ask if any field is missing — don't guess.
2. **Calculate total compensation** per offer for Year 1 and Ongoing using the Components below.
3. **Verify numbers with user** before scoring — confirm equity valuation, bonus expectations, benefits values.
4. **Score non-monetary factors** (career growth, work-life, team/culture, risk) 1-10 with the user.
5. **Define user priorities** as weights summing to 100%.
6. **Apply weighted decision matrix** and surface the higher-scoring offer.
7. **Detect red flags** in offer letters or company signals.
8. **Validate** — all compensation components captured, user has confirmed numbers, weights set explicitly.
9. **Present** — deliver in Output Format below; flag negotiation opportunities.

## Total Compensation Components

**Cash**
- Base salary
- Signing bonus (one-time, year 1 only)
- Target annual bonus (% of base)
- Commission (sales)
- Relocation assistance

**Equity**
- RSUs (current share price × shares granted; spread across vest)
- Stock options (current price − strike × shares)
- Vesting schedule (typical 4yr / 1yr cliff)
- Refresh-grant expectations

**Benefits** (annualized employer cost)
- Health insurance (employer portion)
- 401(k) match
- HSA / FSA contributions
- Life / disability insurance

**Perks** (assign $ value)
- PTO above standard (extra days × daily salary)
- Remote (commute + lunch savings)
- Professional dev budget
- Equipment / office stipend
- Meals, gym

**Formula:**
```
Year 1 Total = Base + Signing + Target Bonus + Annual Equity + Benefits + Perks
Ongoing Total = Base + Target Bonus + Annual Equity + Benefits + Perks
```

## Weighted Decision Matrix

```
Factor                  Weight (user-defined)
Total Compensation       __%
Career Growth            __%
Work-Life Balance        __%
Team & Culture           __%
Risk / Stability         __%
Location / Commute       __%
                        100%

For each offer, score each factor 1-10, then:
Weighted = Σ(factor_score × factor_weight)
```

## Output Format

```markdown
# JOB OFFER COMPARISON

## Offers
- A: [Role] at [Company A]
- B: [Role] at [Company B]

## Total Compensation

| Component | Offer A | Offer B | Notes |
|-----------|---------|---------|-------|
| Base | $X | $X | |
| Signing | $X | $X | (Year 1 only) |
| Target Bonus | $X (Y%) | $X (Y%) | |
| Equity (annual) | $X | $X | RSU valuation source: [...] |
| Benefits | $X | $X | |
| Perks | $X | $X | |
| **Year 1 Total** | $X | $X | |
| **Ongoing Total** | $X | $X | |

## Non-Monetary Factors (user-rated)

| Factor | Offer A | Offer B |
|--------|---------|---------|
| Career Growth | X/10 | X/10 |
| Work-Life Balance | X/10 | X/10 |
| Team & Culture | X/10 | X/10 |
| Risk / Stability | X/10 | X/10 |

## User Priority Weights
- Total Comp: __% · Growth: __% · WLB: __% · Culture: __% · Risk: __% · Location: __%

## Weighted Scores
- Offer A: [N.NN]
- Offer B: [N.NN]

## Key Differences
1. [...]
2. [...]
3. [...]

## Red Flags Detected
- ⚠️ [Flag with interpretation]

## Recommendation
Based on stated priorities, **Offer [A/B]** is the stronger choice because:
- [Reason 1]
- [Reason 2]

## Items to Clarify with Each Company
- [ ] [Question for A]
- [ ] [Question for B]

## Negotiation Opportunities
- [Opportunity 1 — specific element + market data point]
- [Opportunity 2]
```

## Quality Checklist

- [ ] All compensation components captured for every offer (none missing)
- [ ] Numbers verified with user before scoring
- [ ] Equity valuation source noted (current share price or 409A, vesting schedule)
- [ ] Weights explicitly set by user and sum to 100%
- [ ] Non-monetary scores assigned by user (not Claude)
- [ ] Year-1 and Ongoing totals separated
- [ ] Red flags surfaced
- [ ] Recommendation aligns with weighted score

See [RED_FLAGS.md](./RED_FLAGS.md) for the full red-flag catalog (offer-letter language, company signals, role signals) and questions to ask before deciding.
