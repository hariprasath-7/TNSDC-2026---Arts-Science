# TNSDC 2026 Study Material

Structured, beginner-friendly, self-study and lab-ready course material for **TNSDC 2026**, inspired by the curated practice architecture of `gokul-1998/python-questions` and upgraded for clean navigation, searchable Markdown, and strict separation of practice questions from solutions.

## Tracks

| Track | Status | Courses | Modules | Total Hours | Prerequisites |
|---|---|---:|---:|---:|---|
| [Arts & Science](./arts-and-science/README.md) | Phase 1 Complete (Courses 1–2 full; Courses 3–6 scaffolded) | 6 | 40 | 50 | Zero coding prerequisite |
| Engineering | Planned (future phase) | — | — | — | — |

## How This Repository Is Organized

Every track lives in its own top-level folder so multiple curricula can share consistent conventions:

```text
tnsdc-2026-study-material/
├── README.md
├── .gitignore
└── arts-and-science/
    ├── README.md                              # Full 6-course / 40-module matrix & pacing guide
    ├── sources/
    │   └── tnsdc-2026-arts-and-science-catalog.csv
    └── courses/
        └── course-0X-<slug>/
            ├── README.md                      # Course metadata, modules & verbatim official links
            ├── summary.md                     # Visual cheat sheet (Mermaid diagrams & tables)
            ├── modules/
            │   └── mod-0Y-<slug>/
            │       └── mod-0Y.md              # Plain-English concepts, examples & takeaways
            ├── practice/
            │   ├── mod-0Y-practice.md         # 5 MCQs + 1 scenario/prompt task + 1 lab checklist
            │   └── course-assessment.md       # Course-level mini-project & rubric
            └── solutions/
                ├── mod-0Y-solutions.md        # Explanations, model prompts & lab answer notes
                └── course-assessment-solutions.md
```

## Study Design Rules

- **Strict zero-padded kebab-case** for all folders and filenames so sorting always matches curriculum order.
- **Pure Markdown everywhere** — works in GitHub, VS Code, Obsidian, or any browser with zero Python/Jupyter setup required.
- **Questions separated from answers** — `practice/` files never spoil answers; check `solutions/` only after attempting each question.
- **Official links kept verbatim** — missing links are explicitly marked `TBD` (no guessed URLs).
- **Errata & corrections tracked transparently** in each track's `README.md`.
- **Architecture & decision log:** see [`DESIGN.md`](./DESIGN.md).
