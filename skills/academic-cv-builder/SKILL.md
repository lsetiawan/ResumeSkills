---
name: academic-cv-builder
description: Build, format, and organize academic CVs (curriculum vitae) with publications, presentations, grants, teaching, mentoring, and service sections. Use when the user mentions academic CV, curriculum vitae, faculty position, faculty CV, tenure, postdoc, professor resume, research CV, or academic job application.
---

# Academic CV Builder

## Workflow

1. **Gather inputs** — confirm with user: position type (tenure-track, postdoc, lecturer, research scientist), field/discipline, career stage, target institution type.
2. **Pick section order** from the Section Order table below.
3. **Draft each section** using the inline conventions; pull detailed templates from [TEMPLATES.md](./TEMPLATES.md).
4. **Apply discipline conventions** for publications (see [REFERENCE.md](./REFERENCE.md): author order, impact factors, numbered vs. categorized lists).
5. **Validate** — run the Quality Checklist; iterate until every box is checked.
6. **Present** — deliver in Output Format below.

## Section Order

| Target Position | Order |
|-----------------|-------|
| Research-focused (TT, postdoc, research scientist) | Contact → Education → Appointments → Publications → Grants → Presentations → Teaching → Mentoring → Service → Memberships → Honors |
| Teaching-focused (lecturer, teaching faculty) | Contact → Education → Appointments → Teaching → Course Development → Mentoring → Publications → Service → Honors |
| Administrative (chair, dean, director) | Contact → Education → Appointments → Leadership → Service → Publications → Grants → Teaching → Honors |

Length by stage: Grad student 2-4 pg · Postdoc 3-6 · Early-career faculty 5-10 · Mid-career 10-20 · Senior 15-30+. CVs grow over a career; don't pad, don't artificially constrain.

## Inline Conventions (must apply)

**Contact block** — include institution + ORCID:
```
First M. Last, Ph.D.
Department of Molecular Biology
University of Michigan, 2200 Bonisteel Blvd
Ann Arbor, MI 48109
email@umich.edu | (555) 123-4567 | ORCID: 0000-0002-1234-5678
```

**Publication entry** — bold your own name, include DOI, mark student co-authors with `*`:
```
12. **Last, F.M.**, Chen, A.*, & Senior, C.D. (2023). Title of the article.
    Journal of Cell Biology, 45(2), 123-145. https://doi.org/10.1000/jcb.2023.0045
```

**Grant entry** — role, title, dates, amount, lab share:
```
NIH R01 (Co-PI), "Mechanisms of synaptic plasticity," 2023-2028,
  $2.5M total ($500K to my lab)
```

Reverse chronological within every section. For discipline-specific variants (numbered vs categorized publications, impact factors), see [REFERENCE.md](./REFERENCE.md).

## Output Format

```markdown
# ACADEMIC CV — [NAME]

## Profile
Field: [discipline] | Position: [target] | Stage: [stage]

## Section Order (selected based on target)
1. [Section] · 2. [Section] · ...

## Drafted Sections
### Contact
[Filled contact block with ORCID]

### Education
[Entries with dissertation title, advisor, committee]

### Publications
[Discipline-appropriate format; user's name bolded]

### [Other sections per Section Order]

## Notes
- Conventions applied: [discipline-specific choices]
- To verify with user: [open questions]
```

## Quality Checklist

- [ ] Contact has institution + ORCID
- [ ] Education shows dissertation title, advisor, committee
- [ ] User's name **bolded** in every publication; DOIs present; students starred
- [ ] Grants show role (PI/Co-PI/Co-I), amount, and lab share where split
- [ ] Section order matches target position type
- [ ] Reverse chronological within each section
- [ ] No unexplained gaps
- [ ] Length matches career-stage band

See [TEMPLATES.md](./TEMPLATES.md) for the full template library (presentations, teaching, mentoring, service, awards) and [REFERENCE.md](./REFERENCE.md) for discipline conventions and role-specific emphasis.
