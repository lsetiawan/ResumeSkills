---
name: resume-ats-optimizer
description: Optimize resumes for Applicant Tracking Systems (ATS), calculate keyword match scores against job descriptions, and fix ATS parsing issues. Use when the user mentions ATS, applicant tracking system, resume optimization, keyword matching, resume not getting interviews, CV scan, job application keywords, or resume review.
---

# Resume ATS Optimizer

## Workflow

1. **Gather inputs** — confirm with user: current resume content, target job description, file format being submitted.
2. **Scan for parsing issues** — check against ATS-Safe Rules below; flag every violation with its location.
3. **Extract JD keywords** — categorize as Critical (must-have), Important (nice-to-have), and Industry terms.
4. **Calculate match score** — `Match = (keywords matched / total required keywords) × 100`.
5. **Generate recommendations** — exact placements for missing keywords in Summary, Skills, and Experience bullets.
6. **Validate** — if projected score is below 80%, iterate: identify remaining gaps and propose additional changes before presenting.
7. **Present** — deliver in Output Format below.

## ATS-Safe Rules

**Required:**
- `.docx` or text-based `.pdf` (never scanned image)
- Standard fonts: Arial, Calibri, Times New Roman, Georgia
- Single column, no tables/text boxes/columns
- Contact info in body, NOT in header/footer
- Standard section headers ("Professional Experience", "Education", "Skills")
- Exact phrasing from JD for critical keywords (don't paraphrase)
- File name: `FirstName_LastName_Resume.pdf`

**Critical keyword density:** 2-4 occurrences spread across Summary + Skills + Experience. Important keywords: 1-2 times. Vary natural phrasing — never stack identical terms.

## Output Format

```markdown
# ATS COMPATIBILITY REPORT

## Match Score: [X]/100 (Target: 80%+)

## Parsing Issues
- ✅/❌ [Issue with specific location]

## Keyword Analysis
**Critical (Must Have):**
- ✅/❌ [Keyword] — Found [N]× / MISSING (JD mentions [N]×)

**Important:**
- [Same format]

## Recommended Changes
**1. Add Missing Keywords**
- In [section]: change "[current]" → "[improved with keyword]"

**2. Fix Parsing Issues**
- [Specific fix with location]

## Projected Match Score: [Y]%
```

## Quality Checklist

- [ ] All critical keywords appear 2-4× total
- [ ] Projected match score ≥ 80%
- [ ] All ATS-Safe Rules satisfied
- [ ] No keyword stuffing (varied phrasing)
- [ ] Exact JD phrasing used for top 5 critical terms
- [ ] Contact info in body, not header/footer

See [RULES.md](./RULES.md) for the complete ATS-safe checklist and common failure patterns.
See [EXAMPLES.md](./EXAMPLES.md) for industry-specific keyword sets (tech, business/finance, healthcare, marketing) and edge cases (career changers, recent grads, executive level).
