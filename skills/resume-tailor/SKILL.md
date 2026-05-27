---
name: resume-tailor
description: Customize an existing resume or CV for a specific job posting by reordering sections, swapping bullets, and adding JD keywords while maintaining truthfulness. Use when the user mentions tailor resume, customize CV, target job, specific job posting, curriculum vitae for a role, or matching a job description.
---

# Resume Tailor

## Workflow

1. **Gather inputs** — confirm with user: master resume + target job description. If no JD analysis exists, invoke `job-description-analyzer` first.
2. **Identify JD priorities** — top 5 required skills, key responsibilities, must-have keywords, preferred terminology.
3. **Rewrite summary** to mirror the JD's lead requirements; replace generic objective language.
4. **Reorder skills** — top 5 mirror JD's top 5; add missing keywords using exact JD phrasing where truthful.
5. **Re-rank experience bullets** — top bullet per role addresses JD's primary requirement; rewrite phrasing to incorporate JD keywords while keeping facts true.
6. **Validate (gate)** — calculate keyword match ≥ 80% vs JD. If below, identify gaps and iterate steps 4-5 before presenting.
7. **Confirm truthfulness** — every change describes work the user actually did; no fabricated skills/numbers/titles.
8. **Present** — deliver in Output Format below.

## Tailoring Principles

You are not lying or fabricating — you are **highlighting** the most relevant parts of true experience.

| Acceptable | Not acceptable |
|------------|----------------|
| Reorder true information | Add skills you don't have |
| Emphasize relevant experience | Change numbers or metrics |
| Match JD's industry terminology | Create fake experiences |
| Add context to vague statements | Claim titles never held |
| Use exact JD phrasing when accurate | List certifications you don't hold |

## Tailoring Moves per Section

- **Summary:** rewrite around JD's top requirements and target title
- **Skills:** reorder so JD's top 5 lead; add missing keywords; remove low-relevance items if space-constrained
- **Experience:**
  - Move most relevant role up if recent role is less relevant
  - Swap bullet order: lead with most-relevant achievement
  - Rephrase bullets to incorporate JD keywords (truthfully)
- **Education:** surface relevant coursework / certifications

## Output Format

```markdown
# TAILORED RESUME CHANGES

## Target
Position: [title] at [company]
Match score (current → after): [X% → Y%]

## Summary
**Before:** [original]
**After:** [tailored]
**Keywords added:** [list]

## Skills
**New order:** [reordered list]
**Added:** [keywords]
**Removed:** [if any, with reason]

## Experience Changes

### [Company] — [Title]
- Move bullet [X] to position 1
- Modify bullet [Y]: "[before]" → "[after]"
- Add keyword "[phrase]" to bullet [Z]

[Repeat per role]

## Validation
- Keyword match: [Y%] (gate: ≥ 80%)
- Truthfulness verified: [yes — no fabricated skills/numbers]

## Naming Convention
Save as: `[LastName]_[RoleType]_[Company]_[MonYear].pdf`
```

## Quality Checklist

- [ ] Summary mentions target title or function
- [ ] Top 5 skills match JD's top 5 requirements
- [ ] Most relevant experience role positioned first
- [ ] Each role's top bullet addresses JD's primary requirement
- [ ] JD keywords appear in ≥ 2 sections (Skills + Experience minimum)
- [ ] Final keyword match score ≥ 80%
- [ ] All claims truthful (no added skills, no changed numbers)
- [ ] ATS formatting preserved (no tables, columns, headers/footers)
- [ ] File named per `[LastName]_[RoleType]_[Company]_[MonYear].pdf`

## Integration with job-description-analyzer

Expected input from analyzer: JD's critical keywords list, importance ranking, required vs. preferred skills, and current match score. Use those directly in steps 2 and 6.

See [SCENARIOS.md](./SCENARIOS.md) for tailoring playbooks (technical role at non-tech company, management role with IC background, startup ↔ big-co transitions).
See [KEYWORDS.md](./KEYWORDS.md) for keyword integration rules and placement strategy.
