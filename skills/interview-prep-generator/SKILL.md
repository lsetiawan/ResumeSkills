---
name: interview-prep-generator
description: Generate role-specific predicted interview questions, build a bank of STAR stories from resume bullets, draft a "tell me about yourself" pitch, and prepare questions to ask interviewers. Use when the user mentions interview prep, behavioral questions, mock interview, job interview, STAR stories, or interview coaching.
---

# Interview Prep Generator

## Workflow

1. **Gather inputs** — confirm with user: resume, target job description, target company, interview format (recruiter screen, hiring manager, panel, technical, executive).
2. **Extract competencies from JD** — identify the 5-7 competencies the interview will test.
3. **Predict questions** — generate high-probability and medium-probability questions per competency.
4. **Build STAR story bank** — transform 8-10 resume bullets into STAR stories, mapped to competencies.
5. **Draft "Tell me about yourself"** pitch tailored to this role (90-120 seconds).
6. **Prepare questions to ask** for hiring manager, team, and executive interviewers.
7. **Validate** — each STAR story has quantified result; stories cover every JD competency; pitch references target role's key requirements.
8. **Present** — deliver in Output Format below.

## STAR Story Structure

- **S — Situation:** context (1-2 sentences)
- **T — Task:** your responsibility (1 sentence)
- **A — Action:** what YOU did (2-3 sentences, specific)
- **R — Result:** quantified outcome (1-2 sentences)

Each story should have 3 versions:
- Full (90s-2min) for "tell me about a time…"
- Short (60s) for follow-ups
- One-liner (15s) for "give me an example"

## Competencies to Cover (Story Bank Categories)

| Category | Stories needed |
|----------|----------------|
| Leadership | Led through challenge, managed conflict, made difficult decision, delegated, mentored |
| Problem-solving | Complex problem, fixed broken process, unexpected obstacle, incomplete information |
| Collaboration | Difficult colleague, aligned stakeholders, built consensus, influenced without authority |
| Achievement | Exceeded goals, delivered under pressure, took initiative, proudest accomplishment |
| Failure / Growth | Made mistake and learned, received critical feedback, failed and recovered |

## Tell Me About Yourself — Pitch Template

```
[Current role + scope + 1 standout achievement]  →
[Previous experience that's most relevant to target role]  →
[Why this role: what attracted you, what you want next, why this company]
```

Target: 90-120 seconds. Must reference target role's #1 requirement.

## Output Format

```markdown
# INTERVIEW PREP: [POSITION] AT [COMPANY]

## Competencies This Interview Will Test
1. [Competency] — JD evidence: "[quote]"
2. ...

## Predicted Questions

### High Probability
1. [Question] → use Story: [Story name]
2. [Question] → use Story: [Story name]

### Medium Probability
- [Question]

## STAR Story Bank

### Story 1 — [Name]
**Use for:** [Competencies]
**STAR:**
- S: [Situation]
- T: [Task]
- A: [Action]
- R: [Quantified result]
**Short version (60s):** [...]
**One-liner (15s):** [...]

### Story 2 — ...

## Tell Me About Yourself
[Pitch — 90-120 seconds, tailored to this role]

## Questions to Ask

**For Hiring Manager:**
1. [Question]
2. [Question]

**For Team Members:**
1. [Question]

**For Executive:**
1. [Question]

## Company Research Notes
- Recent news: [item]
- Key facts to reference: [facts]

## Validation
- [ ] Every STAR story has quantified result
- [ ] Stories cover all [N] JD competencies
- [ ] Pitch references target role's #1 requirement
```

## Quality Checklist

- [ ] 8-10 STAR stories built from resume bullets
- [ ] Stories mapped to every competency from JD
- [ ] Every R section has a number (%, $, count, ratio)
- [ ] Pitch is 90-120 seconds and references target role
- [ ] 3-4 questions ready per interviewer type
- [ ] At least one failure/growth story prepared
- [ ] Salary/leaving-current-job answers prepared
- [ ] Company research notes captured

See [QUESTIONS.md](./QUESTIONS.md) for question banks by category (behavioral, role-specific for PM/eng/marketing/sales, "about you", "about the role", "about the company") and the question types Claude should not ask.
See [DIFFICULT_QUESTIONS.md](./DIFFICULT_QUESTIONS.md) for prepared answers to the "greatest weakness", "why are you leaving", "tell me about a failure", and salary-history questions.
