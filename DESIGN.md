# Design Decisions & Architecture (`DESIGN.md`)

This document captures the planning decisions, structural conventions, and rollout roadmap agreed on for **TNSDC 2026 Study Material**.

## 1. Inspiration & Audit Takeaways (`gokul-1998/python-questions`)

The repository blueprint is modeled on the best parts of `gokul-1998/python-questions` (`84` commits, `1,294` files) while fixing its organic pain points:

| Kept & Upgraded | Avoided / Fixed |
|---|---|
| Clear per-unit study notes + structured practice | Personal top-level wrapper folder (`gokul/`) |
| Strict separation of **practice** vs **solutions** (Era 2 `ppa_grpa_practice/` pattern) | Inconsistent naming (`lect_1.2` vs `lect-1.3`, `ppa` vs `PPA`, spaces in filenames) |
| Top-level matrix README with topic/count table and **errata/corrections log** | Sparse 1-line root `README.md` |
| Dedicated source catalog alongside extracted text | Screenshot-only answers (`472` PNGs, ~24 MB unsearchable) |
| Concise per-course visual summaries | Missing units (`week8`/`week9` absent) and zero-byte placeholder files |

## 2. Core Design Choices (Locked)

- **Scope & Monorepo Layout:** Top-level tracks (`arts-and-science/` now, `engineering/` planned later) inside `tnsdc-2026-study-material`.
- **Naming Convention:** Strict zero-padded kebab-case everywhere (`course-01-...`, `mod-01-...`, `mod-01-practice.md`, `mod-01-solutions.md`).
- **Curriculum Mapping (Arts & Science):** Mirrors the source Excel sheet **directly** — **6 courses, 40 modules, 50 hours** — plus a suggested 10-week pacing guide in `arts-and-science/README.md`.
- **Format:** **Pure Markdown everywhere** (zero Python/Jupyter setup required for Arts & Science undergrads).
- **Audience & Tone:** Beginner-friendly undergraduate students — plain English, relatable campus and workplace scenarios, zero coding prerequisite.
- **Visual Cheat Sheets:** Each course `summary.md` includes **Mermaid diagrams** and quick-reference comparison tables.
- **Practice Density (Per Module & Course):**
  - `5` MCQs
  - `1` scenario / prompt challenge
  - `1` hands-on lab checklist
  - `1` course-level mini-project / assessment (`practice/course-assessment.md`)
  - All answers, model responses, and scoring rubrics live strictly in separate `solutions/` files.
- **Source & Link Policy:**
  - All source rows and hyperlinks preserved **verbatim** in `arts-and-science/sources/tnsdc-2026-arts-and-science-catalog.csv`.
  - Unlinked modules (Course 1, rows 2–8) are explicitly marked **`TBD`** — never guessed URLs.
  - Course 2's single course-level path URL (`A9`) is referenced explicitly as course-level across all 6 modules.
  - Alternating sheet fills (gray `#FFF2F2F2` on Courses 1, 3, 5; green `#FFD9F2D0` on Courses 2, 4, 6) are visual readability grouping only, not separate tracks.

## 3. Standard Course Folder Blueprint

```text
course-0X-<slug>/
├── README.md                          # Metadata, hours, module index, verbatim official links
├── summary.md                         # Visual cheat sheet (Mermaid diagrams & comparison tables)
├── modules/
│   └── mod-0Y-<slug>/
│       └── mod-0Y.md                  # Objectives, plain-English concepts, example, terms, takeaways
├── practice/
│   ├── mod-0Y-practice.md             # 5 MCQs + 1 scenario/prompt task + 1 lab checklist (no answers)
│   └── course-assessment.md           # Course-level mini-project & self-check
└── solutions/
    ├── mod-0Y-solutions.md            # Answer key, explanations, model response, lab rubric
    └── course-assessment-solutions.md # Model solution & 10-point scoring rubric
```

## 4. Rollout Status & Roadmap

- [x] **Phase 1 — Complete (Commit `1cd0fd8`, pushed via `3082ccd`):**
  - Repo setup, `.gitignore`, root `README.md`, `arts-and-science/README.md`, and verbatim 40-row CSV catalog
  - **Course 1** (`Digital Literacy for Workplace`, 8 hrs, 7 modules) — complete
  - **Course 2** (`AI Fluency`, 6 hrs, 6 modules) — complete
  - **Courses 3–6** — scaffolded with verbatim official links
- [ ] **Phase 2 — Pending Approval:**
  - **Course 3:** `AI Powered Work` (10 hrs, 8 modules)
  - **Course 4:** `LowCode Automation in Work` (12 hrs, 10 modules)
  - **Course 5:** `Security in the AI Era` (10 hrs, 7 modules)
  - **Course 6:** `Microsoft Applied Skills` (4 hrs, 2 modules)
- [ ] **Future Track:**
  - `engineering/` — `TNSDC 2026 - Engineering` sheet (7 courses, 50 hrs)

## 5. Quality Verification Checklist

Run before every phase commit:
1. **Zero empty files** (no 0-byte placeholders).
2. **All internal relative Markdown links resolve** (`0` broken links).
3. **Catalog parity:** row counts, course hours, and `link_status` counts match `arts-and-science/README.md`.
4. **Practice/solution separation:** no answer keys leaked inside `practice/` files.
