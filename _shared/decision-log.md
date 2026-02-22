# Decision Log

Lightweight Architecture Decision Records (ADR-lite).
Record significant decisions so future-you knows **what** was decided, **why**, and **when**.

---

## Format

```
### [DECISION-NNN] Short Title
- **Date:** YYYY-MM-DD
- **Status:** Accepted | Superseded by DECISION-XXX | Deprecated
- **Context:** Why was this decision needed?
- **Decision:** What was decided?
- **Consequences:** What are the trade-offs?
```

---

## Decisions

### DECISION-001: Multi-project AI team structure
- **Date:** 2026-02-23
- **Status:** Accepted
- **Context:** AI agent configs were initially embedded inside OpenClaw. With OnePropFirm as a second project, we needed a shared, project-agnostic structure.
- **Decision:** Create a standalone `ai-team` repo. Agent definitions are global; project-specific config lives in `projects/<name>/project-context.yaml`.
- **Consequences:** Agents are reusable across projects. Must `git pull` on VPS to sync changes. Each new project needs its own `project-context.yaml`.

### DECISION-002: BMAD methodology adapted for AI agents
- **Date:** 2026-02-23
- **Status:** Accepted
- **Context:** Needed a structured methodology to coordinate 10 specialized AI agents across the software lifecycle.
- **Decision:** Adopted BMAD's 4-phase structure (Analysis → Planning → Solutioning → Building) with added Operations phase. Each agent maps to 1-2 phases.
- **Consequences:** Clear phase boundaries via handoff contracts. Agents don't bleed context across phases. Requires discipline to follow phase gates.

### DECISION-003: Short stable agent IDs
- **Date:** 2026-02-23
- **Status:** Accepted
- **Context:** Folder names like `frontend-developer` are human-friendly but brittle as identifiers. Renaming a folder would break references.
- **Decision:** Assign short stable IDs (`pm`, `arch`, `fe`, `be`, `ux`, `devops`, `qa`, `scrum`, `data`, `n8n`) in `team-manifest.yaml`. Map IDs → display names + folder paths.
- **Consequences:** Cross-references use IDs not folder names. Safe to rename folders. IDs are terse for use in handoff contracts and workflow triggers.
