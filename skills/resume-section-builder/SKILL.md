---
name: resume-section-builder
description: Build, structure, and order resume and CV sections (summary, skills, experience, education, projects) tailored to career stage and target role. Use when the user mentions resume sections, skills section, summary section, experience section, CV layout, work history, career summary, or what to include on a resume.
---

# Resume Section Builder

## Workflow

1. **Gather inputs** — confirm with user: career stage (entry/mid/senior/executive), target role type, target job description (if any), special situation (career change, gap, multiple roles same company).
2. **Pick section order** from the Section Order table below based on role type.
3. **Decide which optional sections to include** using the Summary and Additional Sections decision rules.
4. **Draft each section** using formulas and templates (Summary formula, Skills layout options, Experience bullet count per stage).
5. **Validate** — length matches career stage, top bullets per role address JD's top requirements, no excluded items (assumed tech, outdated skills, vague objectives).
6. **Present** — deliver in Output Format below.

## Summary Formula

`[Title/Identity] + [Years/Experience] + [Key Skills] + [Value Proposition]`

**Include summary if:** career changer, senior, returning to workforce, highly specialized role.
**Skip if:** entry level, straightforward progression, space constrained.

**Avoid:** "Seeking a challenging position", "Hard-working team player", "Results-oriented", third person, objective statements.

## Section Order by Role Type

| Role Type | Order |
|-----------|-------|
| Standard | Contact → Summary (optional) → Skills → Experience → Education → Additional |
| Technical | Contact → Skills (priority) → Experience → Projects → Education → Certifications |
| Recent Graduate | Contact → Education (priority) → Skills → Internships → Projects → Activities |
| Executive | Contact → Executive Summary → Career Highlights → Experience → Board Roles → Education |
| Career Changer | Contact → Summary (transition narrative) → Skills (transferable) → Experience (reframed) → Bridge Experience → Education |

## Bullet Count per Role by Career Stage

| Stage | Recent Roles | Older Roles |
|-------|--------------|-------------|
| Entry (0-2yr) | 3-5 bullets | Include projects |
| Mid (3-10yr) | 4-6 bullets | 2-3 bullets |
| Senior (10+yr) | 5-6 bullets, leadership/strategy focus | 2-3 bullets |

## Skills Section — 3 Layout Options

**Simple list (ATS-safest):**
```
SKILLS
Python, JavaScript, SQL, React, Node.js, AWS, Docker, Git, Agile
```

**Categorized (technical roles):**
```
TECHNICAL SKILLS
Languages: Python, JavaScript, TypeScript, SQL
Frameworks: React, Node.js, Django, FastAPI
Cloud: AWS (EC2, S3, Lambda), Docker, Kubernetes
Tools: Git, JIRA, Datadog
```

**Proficiency tiers (use cautiously):**
```
SKILLS
Expert: Python, SQL, Product Management
Advanced: AWS, Data Analysis
Proficient: Machine Learning, Figma
```

Exclude: Microsoft Office (assumed), "basic" skills, skills you can't discuss in an interview, soft skills (show via experience), outdated tech.

## Output Format

```markdown
# RESUME SECTION RECOMMENDATIONS

## Profile
Career stage: [Entry / Mid / Senior / Executive]
Target role type: [Standard / Technical / etc.]
Special situation: [None / Career change / Gap / Multiple roles same company]

## Section Order
1. [Section] — why
2. [Section] — why
...

## Drafted Sections

### Summary
**Include?** [Yes/No, reason]
**Draft:** [Written summary if included]

### Skills
**Layout:** [Simple / Categorized / Proficiency]
**Draft:**
[Organized skills list]

### Experience
**Bullets per role:** Recent [N], Older [M]
**Top bullet for [most recent role]:** [draft]

### Education
**Include:** [Items]
**Exclude:** [Items]

### Additional Sections
**Add:** [Section] — [reason]
**Skip:** [Section] — [reason]
```

## Quality Checklist

- [ ] Section order matches role type and career stage
- [ ] Summary present only when justified by rules
- [ ] Skills are relevant, organized, and exclude assumed/outdated tech
- [ ] Bullet counts match career stage table
- [ ] Education detail matches stage (more for entry, less for senior)
- [ ] Additional sections add value (not filler)
- [ ] All sections support the target role
- [ ] Total length: 1pg entry, 1-2pg mid, 2pg senior (3 max)

See [EXAMPLES_BY_STAGE.md](./EXAMPLES_BY_STAGE.md) for full summary drafts at each career stage and additional-section formats (projects, volunteer, languages, publications).
