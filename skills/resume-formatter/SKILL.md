---
name: resume-formatter
description: Restructure, format, and standardize resumes and CVs for ATS compatibility and human scannability. Use when the user mentions resume formatting, CV layout, ATS-friendly formatting, applicant tracking system, .docx resume, .pdf resume, clean resume design, or professional layout.
---

# Resume Formatter

## Workflow

1. **Gather inputs** — confirm with user: current resume content, target role/industry, file format, length constraint.
2. **Audit against rules** — check Document Setup, ATS-Safe Rules, and Section Order below.
3. **Identify issues** — list specific violations (font size mismatch, contact in header, table for skills, etc.).
4. **Apply fixes** — restructure sections, normalize fonts/spacing, move contact info to body, swap bullet symbols.
5. **Validate** — page count matches target experience level, every checklist item passes, file naming follows convention.
6. **Present** — deliver in Output Format below.

## Document Setup

- **Page count:** Entry (0-5yr) 1pg · Mid (5-15yr) 1-2pg · Senior (15+yr) 2pg (3 max)
- **Margins:** 0.5"-1" all sides (never below 0.5")
- **Fonts:** Arial, Calibri, Helvetica, Times New Roman, Georgia
- **Font sizes:** Name 16-20pt · Section headers 12-14pt · Body 10-12pt (min 10)
- **Line spacing:** 1.0-1.15 · After paragraph 6-12pt · Between sections 12-16pt
- **File naming:** `FirstName_LastName_Resume.pdf` (never `resume_final_v2.docx`)

## ATS-Safe Rules

| Use | Avoid |
|-----|-------|
| Single column | Multi-column layouts |
| Standard bullets (•, -, *) | Text boxes, skill bars, graphics |
| Contact info in body | Headers/footers for important info |
| Bold/italic sparingly | Tables (except simple contact line) |
| Consistent date format (MMM YYYY) | Images, charts, colors for essential info |
| Standard section headers | Unconventional names ("My Journey") |

## Section Order

```
1. Contact Information
2. Professional Summary (optional)
3. Skills / Technical Skills
4. Professional Experience
5. Education
6. Certifications (if relevant)
7. Additional (volunteer, languages)
```

## Output Format

```markdown
# RESUME FORMATTING REVIEW

## Issues Found
- [ ] [Specific issue with location and rule violated]

## Recommended Changes

### Document Setup
- Margins: [Current] → [Recommended]
- Font: [Current] → [Recommended]
- Font sizes: [Current] → [Recommended]

### Section Order
**Current:** [order]
**Recommended:** [order with reasoning]

### ATS Compatibility Fixes
- [Specific fix with location]

### Visual Improvements
- [Specific change]

## Before / After
**Before:** [Brief description of problem area]
**After:** [Description of corrected version]
```

## Quality Checklist

- [ ] Page count matches experience level
- [ ] Single font family throughout
- [ ] Body 10-12pt consistently
- [ ] No tables, columns, or text boxes
- [ ] Contact info in body (not header/footer)
- [ ] Section headers use standard names
- [ ] Bullet points consistent (•, -, or *)
- [ ] Date format consistent throughout
- [ ] File saved as `.docx` or text-based `.pdf`
- [ ] File name follows convention

See [TEMPLATES.md](./TEMPLATES.md) for section-by-section formatting templates (contact, experience, skills, education).
See [RULES.md](./RULES.md) for full ATS-safe rules and common formatting mistakes.
