# AGENTS.md

## Project structure

Single-file LaTeX resume/CV (`abhiroopCV.tex`). No build system, no dependencies beyond a LaTeX distribution.

## Key commands

Build PDF and clean artifacts:
```bash
pdflatex abhiroopCV.tex && rm -f *.aux *.log *.fls *.fdb_latexmk *.out *.synctex.gz
```

## Conventions

- `abhiroopCV.pdf` is committed alongside the `.tex` — update the PDF on each meaningful change.
- Build artifacts (`*.aux`, `*.log`, `*.out`, `*.synctex.gz`, `*.fls`, `*.fdb_latexmk`) must be cleaned before committing — `.gitignore` covers only `.idea`, `out/`, `.DS_Store`.
- Commented-out sections (Certifications, etc.) are kept in the `.tex` as commented blocks for quick toggling — do not delete them.
- Build artifacts (`*.aux`, `*.log`, `*.out`, `*.synctex.gz`, `*.fls`, `*.fdb_latexmk`) can be cleaned after each build.


