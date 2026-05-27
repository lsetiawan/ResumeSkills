---
name: tech-resume-optimizer
description: Restructure, quantify, and tailor resumes for software engineering, data, DevOps, ML, and technical PM roles with technical metrics, projects, and stack-relevant skills. Use when the user mentions tech resume, SWE resume, developer resume, engineer CV, technical resume, PM resume, data engineer resume, DevOps resume, or tailoring for a tech job posting.
---

# Tech Resume Optimizer

## Workflow

1. **Identify target role** — SWE, Data, DevOps, ML, Technical PM? Determines emphasis and skill priorities.
2. **Restructure Skills section** — group by category; lead with technologies present in the JD; remove anything assumed (Office) or touched once.
3. **Rewrite each bullet** with the Technical Bullet Formula below; add scale + impact + technology used.
4. **Add/refine Projects section** — required for early career, career changers, and bootcamp grads; recommended for everyone with side work.
5. **Validate** — every bullet has a number or scale; every JD-listed technology appears in Skills AND ≥1 bullet; GitHub/portfolio URLs present in contact.
6. **Present** — deliver in Output Format below.

## Technical Bullet Formula

**[Action verb] + [Technical what] + [Scale / Impact] + [Technology used]**

Examples:
- "Optimized PostgreSQL queries and added Redis caching, **reducing API latency 60%** (500ms → 200ms) for **100K DAU**"
- "Built real-time notification system with **WebSockets + AWS SNS** handling **1M+ messages/day** at **99.9% delivery**"

Scale metrics to surface: users (DAU/MAU), requests/sec, data volume (GB/TB), uptime %, latency (ms), cost ($), team size, deployment frequency.

## Skills Section — Category Layout

```
Languages: Python, TypeScript, Go, SQL
Frameworks: React, Node.js, FastAPI
Databases: PostgreSQL, MongoDB, Redis
Cloud/Infra: AWS (EC2, S3, Lambda), Docker, Kubernetes, Terraform
Tools: Git, CI/CD, Datadog
```

**Include rule:** technologies you can discuss in a technical interview. Exclude assumed (Office), outdated stacks, or single-use tech. Order each line by JD relevance.

## Output Format

```markdown
# TECH RESUME OPTIMIZATION

## Skills Restructure
**Current:** [their current skills section]
**Optimized:**
Languages: ...
Frameworks: ...
Databases: ...
Cloud/Infra: ...

## Experience Rewrites

### [Company / Role]
**Current:** "[weak bullet]"
**Improved:** "[strong bullet with metric + technology]"
[Repeat per bullet]

## Projects Section
[Recommended projects with technologies and metrics]

## Gaps to Address
- [Missing skill from JD] → [Add via bullet, project, or cover letter]
```

## Quality Checklist

- [ ] Every experience bullet has a number, percentage, or scale indicator
- [ ] Every JD-listed technology appears in Skills section
- [ ] Top 3 JD technologies appear in ≥ 1 experience bullet each
- [ ] GitHub and portfolio URLs in contact section
- [ ] No assumed tech (Office), no outdated stacks, no skill bars
- [ ] Each listed project has technologies + a measurable outcome
- [ ] Only technologies user can discuss deeply in interviews are listed

See [EXAMPLES.md](./EXAMPLES.md) for role-specific bullet examples (SWE, Data Engineer, DevOps/SRE, Technical PM) and project section samples.
See [REFERENCE.md](./REFERENCE.md) for GitHub profile optimization, README templates, and stack-matching strategies.
