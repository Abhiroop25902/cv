# AGENTS.md

## Structure

Single-file LaTeX resume/CV (`abhiroopCV.tex`). No build system, no dependencies beyond a LaTeX distribution.

## Build

```bash
pdflatex abhiroopCV.tex && rm -f *.aux *.log *.fls *.fdb_latexmk *.out *.synctex.gz
```

`abhiroopCV.pdf` is committed alongside the `.tex` — update PDF on each meaningful change.

## Conventions

- Build artifacts (`*.aux`, `*.log`, `*.out`, `*.synctex.gz`, `*.fls`, `*.fdb_latexmk`) must be cleaned before committing.
- After every `.tex` edit, rebuild PDF: `pdflatex abhiroopCV.tex && rm -f *.aux *.log *.fls *.fdb_latexmk *.out *.synctex.gz`
- Commented-out sections (Certifications, etc.) are kept in the `.tex` as commented blocks for quick toggling — do not delete them.
- Em-dashes (—) must never be used in the `.tex` — they are a tell for AI-generated content.
- `personal-context.md` contains private session notes and user details. Do not commit or share externally.

## Custom LaTeX commands

| Command | Purpose |
|---|---|
| `\resumeItem{title}{body}` | Bullet item with bold title |
| `\resumeSubheading{name}{loc}{title}{dates}` | Section header with left/right alignment |
| `\projectSubheading{name}{dates}` | Project header (name + date) |
| `\resumeSubItem{title}{body}` | Indented `\resumeItem` |
| `\resumeSubHeadingListStart` / `\resumeSubHeadingListEnd` | Bulleted list wrapper |
| `\resumeSubHeadingListNoBulletStart` | List wrapper without bullets (used in Education) |
| `\resumeItemListStart` / `\resumeItemListEnd` | Inner bullet list for sub-items |


