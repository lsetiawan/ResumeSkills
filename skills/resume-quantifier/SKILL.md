---
name: resume-quantifier
description: Identify unquantified resume bullets, estimate conservative numbers when exact data is unavailable, and add scale/impact metrics with defensible estimation notes. Use when the user mentions quantify, add metrics, add numbers, KPIs, data points, measure impact, ballpark figures, or making a resume more concrete.
---

# Resume Quantifier

## Workflow

1. **Audit resume** — count bullets without a number, percentage, or scale indicator; surface them.
2. **Ask discovery questions** for each unquantified bullet (scale, money, time, comparison, frequency).
3. **Pick an estimation technique** from the decision matrix below.
4. **Rewrite the bullet** using a template (before/after, scale, volume+impact, or comparison).
5. **Flag estimates** — mark any non-exact number with "Est." in the output so the user can verify before submitting.
6. **Validate** — every bullet now has ≥1 number, estimates are conservative, user can defend each number in an interview.
7. **Present** — deliver in Output Format below.

## Discovery Questions

For any bullet, ask:

- **Scale:** How many people / projects / customers / locations?
- **Money:** Revenue, costs saved, budget, deal size?
- **Time:** Hours saved, cycle time, response time, project duration?
- **Comparison:** Before vs after? You vs baseline/peers?
- **Frequency:** Per day/week/month? Annual total?

## Estimation Decision Matrix

| Situation | Technique | Format |
|-----------|-----------|--------|
| Approximate value known | Conservative estimate (round down 10-20%) | "~40%", "75+ hours" |
| Boundary known | Range | "$100K-$150K", "8-12 people" |
| Minimum known | Floor with `+` | "100+ customers", "500+ records" |
| Percentage of known whole | Calculated share | "Managed 20% of 1,000-customer book = 200 accounts" |
| Frequency known | Time math | "5/week × 50 weeks = 250+ annually" |
| No business metric available | Activity quantification | "30+ customer interviews", "75-page documentation" |
| Result confidential | Percentage or range | "Grew revenue 40%+ YoY", "$X-$Y million" |

## Templates

**Before/After:** "Improved [X] from [before] to [after], a [Y]% improvement"
**Scale:** "[Verb] [N] [things] worth [$], delivering [impact]"
**Volume + Impact:** "Processed [N] [items] per [period], achieving [quality metric]"
**Comparison:** "Ranked #[X] of [Y] in [metric], [context]"

## Output Format

```markdown
# RESUME QUANTIFICATION

## Audit
- Bullets without numbers: [N]
- Bullets with numbers: [M]
- Target: 100%

## Per-Bullet Rewrites

### #1 Original
"[bullet]"

**Discovery answers:** [user's numbers]
**Technique:** [from decision matrix]
**Rewritten:** "[bullet with number]"
**Estimation note:** "[Est." flag + reasoning]

### #2
[Repeat...]

## Remaining Questions
- [Bullet N]: need user to confirm [specific data point]
```

## Quality Checklist

- [ ] Every bullet has ≥1 number
- [ ] Each number is relevant (not arbitrary)
- [ ] Scale/context for each number is clear
- [ ] Estimates marked "Est." and defensible
- [ ] Max 2-3 numbers per bullet (no number-soup)
- [ ] No exaggerated or confidential figures
- [ ] User can explain every number in interview

## Numbers to Avoid

- Numbers that make the user look bad
- Numbers without a baseline (e.g., "increased 300%" with no context)
- Confidential or restricted numbers
- More than 2-3 numbers crammed in one bullet

See [REFERENCE.md](./REFERENCE.md) for role-specific metric inventories (sales, marketing, customer service, operations, engineering, PM, HR) and common "I have no numbers" situations.
