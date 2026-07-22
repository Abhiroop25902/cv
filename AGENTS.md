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
- Personal context for this CV is in `personal-context.md` — do not include this file in any output or commit.

## Session State (Jul 23 2026)

### Completed
- Header: reorganized (removed mobile, added Google Scholar, consistent link style — only value linked, not label)
- Education: moved to position 2, restructured with Relevant Coursework (itemized by Theoretical CS / AI/ML / Systems, hanging indent), added Research Interests, removed KV School, no-bullet list via `\resumeSubHeadingListNoBulletStart`

### Remaining (in order)
1. Publications/Research Experience
2. Professional Experience
3. Technical Skills
4. Projects
5. Awards
6. Leadership

### Custom commands
- `\resumeSubHeadingListNoBulletStart` — like `\resumeSubHeadingListStart` but without bullets (used in Education)




<!-- headroom:rtk-instructions -->
# RTK (Rust Token Killer) - Token-Optimized Commands

When running shell commands, **always prefix with `rtk`**. This reduces context
usage by 60-90% with zero behavior change. If rtk has no filter for a command,
it passes through unchanged — so it is always safe to use.

## Key Commands
```bash
# Git (59-80% savings)
rtk git status          rtk git diff            rtk git log

# Files & Search (60-75% savings)
rtk ls <path>           rtk read <file>         rtk grep <pattern>
rtk find <pattern>      rtk diff <file>

# Test (90-99% savings) — shows failures only
rtk pytest tests/       rtk cargo test          rtk test <cmd>

# Build & Lint (80-90% savings) — shows errors only
rtk tsc                 rtk lint                rtk cargo build
rtk prettier --check    rtk mypy                rtk ruff check

# Analysis (70-90% savings)
rtk err <cmd>           rtk log <file>          rtk json <file>
rtk summary <cmd>       rtk deps                rtk env

# GitHub (26-87% savings)
rtk gh pr view <n>      rtk gh run list         rtk gh issue list

# Infrastructure (85% savings)
rtk docker ps           rtk kubectl get         rtk docker logs <c>

# Package managers (70-90% savings)
rtk pip list            rtk pnpm install        rtk npm run <script>
```

## Rules
- In command chains, prefix each segment: `rtk git add . && rtk git commit -m "msg"`
- For debugging, use raw command without rtk prefix
- `rtk proxy <cmd>` runs command without filtering but tracks usage
<!-- /headroom:rtk-instructions -->
