---
name: job-description-analyzer
description: Parse a job posting, extract required vs. preferred requirements, compute a resume-to-JD match score, identify gaps, surface red flags, and generate a tailoring + cover-letter strategy. Use when the user mentions job posting, job description, am I qualified, match score, job fit, qualifications, or should I apply.
---

# Job Description Analyzer

## Workflow

1. **Gather inputs** — confirm with user: job description text + resume (or resume summary). If resume is missing, ask the user to paste or describe relevant experience before proceeding.
2. **Extract requirements** — categorize each requirement as Required, Preferred, or Soft skill. Use the language cues in [REFERENCE.md](./REFERENCE.md).
3. **Extract keywords** — hard skills, soft skills, industry/domain terms; note frequency.
4. **Compute match score** using the formula below; flag missing data points.
5. **Identify gaps** — Critical (deal-breaker), Major (addressable), Minor (downplay).
6. **Detect red flags** in the posting (workload, culture, compensation language).
7. **Generate tailoring strategy** — keyword integration, bullet rewrites, section reordering.
8. **Validate** — match calculation has all required-vs-preferred counts; gaps have explicit handling strategy; user confirms ambiguous requirements.
9. **Present** — deliver in Output Format below.

## Match Score Formula

```
Required match = (your required-skill matches) / (total required skills)
Preferred match = (your preferred-skill matches) / (total preferred skills)
Overall = (Required × 0.70) + (Preferred × 0.30)
```

### Interpretation
| Score | Recommendation |
|-------|----------------|
| 90-100% | Overqualified (may be flight risk) |
| 75-89% | Excellent fit — apply immediately |
| 60-74% | Good fit — apply with strong cover letter |
| 50-59% | Stretch — apply only if passionate |
| < 50% | Under-qualified — skip unless dream job |

## Handling Missing Data

If the user's resume / profile is incomplete, surface specific questions before scoring:
- "How many years have you worked with [skill]?"
- "Have you held a [title] role? When and for how long?"
- "Do you have [certification]?"

Don't score around assumptions — ask first.

## Output Format

```markdown
# JOB ANALYSIS REPORT

**Position:** [title]
**Company:** [company]
**Posting age:** [recency if known]

## OVERALL MATCH SCORE: [X]% [✅ / ⚠️ / ❌]
**Recommendation:** [APPLY / APPLY WITH STRONG COVER / STRETCH / SKIP]
**Time to tailor resume:** [estimate]

## Requirements Breakdown

### Required — [N]/[M] ✅
- ✅ [Requirement] (you: [evidence])
- ❌ [Requirement] (gap: [details])

### Preferred — [N]/[M]
- ✅/❌ [Requirement]

### Soft Skills — [N]/[M]
- ✅/❌ [Skill]

## Strengths to Emphasize (Top 3)
1. [Strength] → where to surface
2. ...

## Gaps to Address
**Critical:** [None / list — if any critical gap, recommend skipping]
**Major:** [gap] → strategy: [cover-letter framing]
**Minor:** [gap] → strategy: [downplay or related skill emphasis]

## Resume Tailoring Strategy
- Reorder: [recommendation]
- Keywords to add: [exact phrases]
- Bullets to enhance: [which roles, what to add]

## Cover Letter Talking Points
- Opening hook option(s)
- Match statement
- Gap handling (if any)

## Red Flags Detected
- ⚠️ [Flag] — interpretation

## Decision Recommendation
[APPLY / SKIP] — [one-paragraph rationale]
```

## Quality Checklist

- [ ] Every requirement categorized (Required / Preferred / Soft)
- [ ] Match score has explicit required/preferred breakdown
- [ ] All keywords surfaced with frequency
- [ ] Gaps classified Critical/Major/Minor with strategy each
- [ ] Red flags called out with interpretation
- [ ] Tailoring strategy specifies sections, bullets, exact phrases
- [ ] Recommendation aligned with score
- [ ] Missing user data surfaced as questions, not assumptions

See [EXAMPLE_REPORT.md](./EXAMPLE_REPORT.md) for a full worked report (Senior PM at TechCorp).
See [REFERENCE.md](./REFERENCE.md) for language cues to distinguish Required vs Preferred, red-flag catalog, and edge cases (vague JD, multiple roles in one posting, reposted jobs, internal postings).
