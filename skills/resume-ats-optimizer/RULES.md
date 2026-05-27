# ATS-Safe Rules — Detailed Reference

## File Format
- Use `.docx` (best for parsing) or text-based `.pdf` (never scanned image)
- File name pattern: `FirstName_LastName_Resume.pdf`

## Font & Formatting
- Standard fonts only: Arial, Calibri, Georgia, Times New Roman
- Body 10-12pt, headers 14-16pt
- No text boxes, tables, or multi-column layouts
- No headers/footers for important info (put contact in body)
- No images, graphics, or charts
- Consistent date format (MMM YYYY recommended)
- Standard bullets (•, -, *)

## Section Headers
Use ATS-recognized names. Reject creative renames.

| Use | Avoid |
|-----|-------|
| Professional Experience / Work Experience | "Where I've Been", "My Journey" |
| Education | "Academic Background", "Academic Pursuits" |
| Skills / Technical Skills | "Core Competencies", "What I Bring to the Table" |
| Professional Summary / Summary | "About Me", "Elevator Pitch" |

## Contact Information Layout
```
John Smith
email@example.com | (555) 123-4567 | linkedin.com/in/johnsmith
San Francisco, CA
```
Avoid: tables for contact info, special characters in email, multiple phones, full street address.

## Common ATS Failure Patterns

### Creative Formatting
- ❌ Two-column layout with graphics, skill bars, colored boxes
- ✅ Single column, text-only skills list, simple bullets

### Unconventional Section Names
- ❌ "My Journey", "What I Bring to the Table"
- ✅ Standard headers ATS recognizes

### Missing Keywords
- ❌ Paraphrasing JD terms ("databases" when JD says "PostgreSQL, MongoDB")
- ✅ Exact terminology from JD

### Keyword Stuffing
- ❌ Skills: Python, Python programming, Python developer, Python expert...
- ✅ Skills: Python, SQL, JavaScript, React, Node.js (then incorporate naturally in bullets)
