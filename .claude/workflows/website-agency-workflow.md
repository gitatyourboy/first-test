# Website Agency Workflow

This document defines the standard workflow for building a client website using the agent team defined in `.claude/agents/`. Follow this workflow for every project.

---

## Overall Project Goal

> **Continue coordinating specialist sub-agents until the final deliverable satisfies every success criterion and is production-ready.**

The `project-manager` owns this goal. No phase is complete until the responsible specialist has confirmed their own success criteria are met. The project is not complete until the project manager has confirmed the overall goal is achieved.

---

## Architecture

The project manager runs a continuous goal loop. Specialist agents complete their work, self-evaluate against their criteria, and report back. Only the project manager decides whether the overall goal has been achieved.

```
client inputs
     │
     ▼
[business-analyst]  ──► docs/project-brief.md
     │                    └─ reports criteria status to PM
     ▼
[project-manager]   ──► REVIEWS criteria status
     │                    └─ if not met: re-delegates to business-analyst
     │                    └─ if met: advances to next phase
     ▼
[ui-analysis]       ──► docs/ui-analysis.md
     │                    └─ reports criteria status to PM
     ▼
[project-manager]   ──► REVIEWS criteria status
     │                    └─ if not met: re-delegates to ui-analysis
     │                    └─ if met: advances to next phase
     ▼
[frontend-developer] ──► source files + docs/build-notes.md
     │                    └─ reports criteria status to PM
     ▼
[project-manager]   ──► REVIEWS criteria status
     │                    └─ if not met: re-delegates to frontend-developer
     │                    └─ if met: advances to next phase
     ▼
[seo-performance]   ──► fixes applied + docs/seo-performance-report.md
     │                    └─ reports criteria status to PM
     ▼
[project-manager]   ──► REVIEWS criteria status
     │                    └─ if not met: re-delegates to seo-performance
     │                    └─ if met: advances to next phase
     ▼
[qa]                ──► docs/qa-report.md
     │                    └─ reports criteria status to PM
     ▼
[project-manager]   ──► REVIEWS criteria status
     │                    └─ if Critical/Major defects: re-delegates to frontend-developer
     │                    └─ if criteria met: overall goal achieved?
     │
     ├─ NO  ──► identify gap ──► re-delegate to relevant specialist(s) ──► loop
     │
     └─ YES ──► docs/delivery-checklist.md ──► DELIVERY
```

---

## The Project Manager Goal Loop

After every specialist returns work, the project manager applies this loop:

1. **RECEIVE** — Read the specialist's output and their reported success criteria status
2. **REVIEW** — Verify the work against the stated success criteria
3. **ASSESS** — Ask: "Has the overall project goal been achieved?"
4. **IF NO** — Identify the specific gap(s), re-delegate with precise instructions
5. **IF YES** — Compile delivery checklist and present to user

Phases repeat as needed. Any specialist may be re-engaged at any point.

---

## Phase 1 — Requirements Gathering

**Agent:** `business-analyst`
**Trigger:** Client questionnaire placed in `client-assets/questionnaire.md`
**Input:** `client-assets/`, `reference/`
**Output:** `docs/project-brief.md`

The business analyst reads everything the client has provided and converts it into a structured project brief. At handover, it reports its success criteria status to the project manager.

**Phase complete when:** PM confirms all business-analyst success criteria are met.

---

## Phase 2 — Build Planning

**Agent:** `project-manager`
**Trigger:** `docs/project-brief.md` criteria confirmed met
**Input:** `docs/project-brief.md`
**Output:** `docs/build-plan.md`

The project manager validates the brief, defines the phased task list, and plans assignments.

**Phase complete when:** `docs/build-plan.md` exists with all phases and assignments defined.

---

## Phase 3 — UI Analysis

**Agent:** `ui-analysis`
**Trigger:** `docs/build-plan.md` complete
**Input:** `reference/`, `docs/project-brief.md`, `client-assets/`
**Output:** `docs/ui-analysis.md`

The UI analysis agent examines reference material and produces the design blueprint. At handover, it reports its success criteria status to the project manager.

**Phase complete when:** PM confirms all ui-analysis success criteria are met.

---

## Phase 4 — Frontend Build

**Agent:** `frontend-developer`
**Trigger:** `docs/ui-analysis.md` criteria confirmed met
**Input:** `docs/project-brief.md`, `docs/ui-analysis.md`, `docs/build-plan.md`, `client-assets/`
**Output:** Website source files, `docs/build-notes.md`

The developer builds all pages and components. At handover, it reports its success criteria status to the project manager.

**Phase complete when:** PM confirms all frontend-developer success criteria are met.

---

## Phase 5 — SEO & Performance Optimisation

**Agent:** `seo-performance`
**Trigger:** Frontend build criteria confirmed met
**Input:** Source files, `docs/project-brief.md`, `docs/build-notes.md`
**Output:** Updated source files, `docs/seo-performance-report.md`

The SEO & performance agent audits and fixes on-page SEO, technical SEO, image optimisation, font loading, Core Web Vitals, and accessibility. At handover, it reports its success criteria status to the project manager.

**Phase complete when:** PM confirms all seo-performance success criteria are met.

---

## Phase 6 — QA & Testing

**Agent:** `qa`
**Trigger:** SEO & performance criteria confirmed met
**Input:** Source files, all `docs/` reports
**Output:** `docs/qa-report.md`

The QA agent tests the site against every requirement and issues a verdict. At handover, it reports its success criteria status to the project manager.

**Verdict definitions:**
- **Pass** — no Critical or Major defects; ready for delivery
- **Conditional Pass** — Minor defects only; can deliver with documented follow-up tasks
- **Fail** — Critical or Major defects present; must fix before delivery

**If Fail or Critical/Major defects found:** PM re-delegates specific defects to `frontend-developer`. After fixes, `frontend-developer` returns to PM. PM re-assigns `qa` for re-test of affected areas only.

**Phase complete when:** PM confirms all qa success criteria are met (verdict is Pass or Conditional Pass, zero Critical defects open).

---

## Phase 7 — Delivery

**Agent:** `project-manager`
**Trigger:** QA criteria confirmed met, overall project goal achieved
**Input:** All `docs/` output files
**Output:** `docs/delivery-checklist.md`

The project manager confirms the overall goal is achieved, compiles the final delivery checklist, and presents the result to the user.

**Phase complete when:** `docs/delivery-checklist.md` is complete and presented to the user for final approval.

---

## Agent Communication Rules

| Rule | Detail |
|------|---------|
| All work returns to PM | Specialists never route directly to another specialist — always back to project manager |
| Specialists self-evaluate | Every handover includes an explicit success criteria status report |
| PM owns the goal decision | Only the project manager decides whether the overall project goal is achieved |
| Agents do not re-read raw client inputs | Only the business analyst reads the questionnaire; all others use `docs/project-brief.md` |
| Agents document before handing over | Every agent produces its output document before returning to the project manager |
| Defects route through PM | QA defects go to PM, who routes them to `frontend-developer` — not directly |

---

## How to Start a New Project

1. Copy this template folder and rename it for the client (e.g. `clients/acme-corp/`)
2. Place the completed client questionnaire at `client-assets/questionnaire.md`
3. Add any uploaded assets (logos, images, copy, fonts) to `client-assets/`
4. Add reference website URLs or screenshots to `reference/`
5. Tell Claude: **"Use the Website Agency workflow to start the project."**

Claude will invoke the `business-analyst` agent first, then hand off to the `project-manager` to begin the goal loop.

---

## Output Documents Summary

| File | Produced by | Used by |
|------|------------|---------|
| `docs/project-brief.md` | business-analyst | all agents |
| `docs/build-plan.md` | project-manager | all agents |
| `docs/ui-analysis.md` | ui-analysis | frontend-developer |
| `docs/build-notes.md` | frontend-developer | seo-performance, qa |
| `docs/seo-performance-report.md` | seo-performance | qa, project-manager |
| `docs/qa-report.md` | qa | project-manager |
| `docs/delivery-checklist.md` | project-manager | user (final approval) |
