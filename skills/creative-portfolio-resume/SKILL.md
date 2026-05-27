---
name: creative-portfolio-resume
description: Produce two resume versions for creative professionals — an ATS-safe text resume for online portals and a designed PDF resume for portfolios, networking, and direct outreach. Use when the user mentions creative resume, designer resume, visual resume, portfolio resume, design CV, UX resume, marketing resume, writer resume, or photographer resume.
---

# Creative Portfolio Resume

## Workflow

1. **Gather inputs** — confirm with user: creative field (design, UX, marketing, writer, photo/video), seniority, portfolio URL, target submission channel.
2. **Decide on two versions** — ATS-safe for online portals; designed PDF for portfolio/networking/direct.
3. **Draft the ATS-safe version** — single column, ATS-safe font, hyperlinks to portfolio, content-only design.
4. **Spec the designed version** with concrete values (see Concrete Spec Example below — fill in actual fonts, colors, sizes; don't leave placeholders).
5. **Integrate portfolio links** — top-of-resume URL + per-bullet case-study links (see Bullet Example below).
6. **Validate** with the concrete checks below; if any fail, iterate before delivering.
7. **Present** — deliver in Output Format below.

Channel rule: portals/job boards/recruiter platforms → ATS-safe. Networking, direct email, portfolio site, in-person → designed. Uncertain → ATS-safe.

## Designed-Version Spec — propose concrete values (never `[brackets]`)

Example starter spec the user can adapt: Söhne Bold 28pt headline / Söhne Regular 10.5pt body (line-height 1.4); text `#111`, accent `#2D5BFF`, secondary `#6B6B6B` on white; two-column (sidebar 30% / main 70%), 0.6" margins, 12-col / 16px gutter grid. 4-level hierarchy: name → section → role → bullet.

## Bullet + Case-Study Example

Concrete inline integration (use this pattern on both versions):

```
Lead Product Designer · Shopify Plus · 2022 – Present
• Redesigned checkout flow, reducing cart abandonment 35% and
  recovering $2M ARR ↗ shopify.designs/checkout-case-study
• Built design system adopted by 14 product teams,
  cutting new-feature design time 40% ↗ shopify.designs/ds
```

The `↗ url` pattern is hyperlinked in the designed PDF and plain-text in the ATS-safe `.docx`.

## ATS-Safe Constraints (must satisfy)

- Single column, no tables, no text boxes, no images, no icons
- Standard fonts (Calibri, Garamond, Georgia, Helvetica) — no custom typefaces
- Bold/italic OK; skill bars and color blocks not OK
- Contact in body, not header/footer
- Bullet symbol consistent (`•`, `-`, or `*`)
- File: `.docx` or text-based `.pdf` (never image-export)

## Quality Gate (run all 6 — iterate on any failure, do not deliver until all pass)

Structural (require concrete values, not placeholders):

1. Two versions produced (ATS-safe + designed); both have portfolio URL; relevant bullets follow `[action + outcome] ↗ url`; body ≥ 10pt; no typos.
2. Designed-version spec has actual fonts, hex codes, and sizes (no `[brackets]`).

Tests (re-run each after every fix):

3. **ATS parse** — save as `.docx`, open in TextEdit/Notepad; every section, bullet, and URL appears in reading order with no garbled characters.
4. **B&W print** — export designed version to grayscale PDF; all text readable (no accent-only content lost).
5. **Mobile preview** — open designed PDF on phone; two-column layout doesn't break.
6. **Link test** — click every portfolio and case-study URL.

## Output

Deliver under `# CREATIVE RESUME STRATEGY` with: profile (field + channels), the two version files, concrete designed-version spec, portfolio integration (top URL + per-bullet links), and Quality Gate results (6 checks above).

See [REFERENCE.md](./REFERENCE.md) for field-specific guidance and tool recommendations.
