---
name: resume-version-manager
description: Create a master resume, generate tailored versions for specific roles and companies, set up file-naming conventions and folder structures, and maintain an application tracker. Use when the user mentions resume versions, master resume, tailoring resume, multiple resume copies, CV for different roles, customize resume, or tracking job applications.
---

# Resume Version Manager

## Workflow

1. **Assess current state** — ask user: is there a master resume? Folder structure? Tracker? File format (`.docx`, `.pdf`)?
2. **Build/update master resume** — single source of truth with ALL experience, bullets, projects (no length limit).
3. **Scaffold folder structure** — run the shell commands below to create the layout.
4. **Create tailored version** — copy from master, select bullets that match the JD, name the file per convention.
5. **Validate** — verify page count for target role, keyword match ≥ 80% vs JD, naming convention compliance.
6. **Update tracker** — append entry to ApplicationTracker with company, role, version, date, status.
7. **Present** — deliver in Output Format below.

## Folder Structure

```bash
mkdir -p Resume/{Master,Tailored/{ProductManagement,Engineering,General},CoverLetters,Applications}
```

Resulting layout:
```
Resume/
├── Master/                    # LastName_Master_Resume.docx (source of truth)
├── Tailored/
│   ├── ProductManagement/     # LastName_PM_<Company>_<MonYear>.pdf
│   ├── Engineering/           # LastName_SWE_<Company>_<MonYear>.pdf
│   └── General/
├── CoverLetters/
└── Applications/              # ApplicationTracker.csv
```

Initialize the tracker:
```bash
echo "Company,Role,Version,Applied,Status,Notes" > Resume/Applications/ApplicationTracker.csv
```

## File Naming Convention

**Pattern:** `[LastName]_[RoleType]_[Company]_[MonYear].pdf`

**Examples:**
- `Smith_PM_Google_Jan2024.pdf`
- `Smith_SWE_Stripe_Feb2024.pdf`
- `Smith_Master_Resume_v3.docx`

Never use: `resume_final_v2.docx`, `resume (1).pdf`, `Untitled.docx`.

## Master → Tailored Workflow

```
master.docx → copy to new file → analyze JD → select relevant bullets
            → choose summary version → reorder skills → add JD keywords
            → trim to length → validate → save with naming convention
            → update tracker
```

Validate gates before save:
- Page count matches role expectation (1pg entry, 1-2pg mid, 2pg senior)
- Keyword match ≥ 80% vs JD
- Filename matches convention

## Output Format

```markdown
# RESUME VERSION MANAGEMENT

## Master Resume
- **Last updated:** [date]
- **Location:** [path]
- **Bullets available:** [count]

## Active Versions
### [Role Type]
| Company | File | Created | Status |
|---------|------|---------|--------|
| ... | ... | ... | ... |

## Setup Commands (if folder structure missing)
```bash
[mkdir commands]
```

## Update Queue
- [ ] [Pending master update]

## Next Actions
1. [Action]
```

## Quality Checklist

- [ ] Master resume current (< 90 days since last update)
- [ ] Folder structure matches convention
- [ ] All file names follow `[LastName]_[Role]_[Company]_[MonYear].pdf` pattern
- [ ] Each tailored version pulls bullets from master (no orphan content)
- [ ] Tracker entry exists for every submitted application
- [ ] Tailored page count matches role expectation
- [ ] Keyword match ≥ 80% vs target JD before save

See [TEMPLATES.md](./TEMPLATES.md) for the master resume structure, application tracker format, and update queue templates.
See [REFERENCE.md](./REFERENCE.md) for version categorization (role, industry, seniority) and common scenarios (similar roles, transitions, high volume).
