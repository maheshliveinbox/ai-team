# Workflow: Check Implementation Readiness

## Purpose
Validate that all planning documents are cohesive and the project is ready to build.

## Steps
1. **PRD Completeness** — Every requirement has acceptance criteria
2. **Architecture Coverage** — Every requirement has a technical approach
3. **Story Quality** — All stories follow INVEST, have estimates
4. **Dependency Check** — No circular dependencies, external deps documented
5. **Risk Review** — All high risks have mitigation plans
6. **Tech Stack Confirmed** — All tools/libraries validated
7. **Generate Report** — `readiness-report.md` with pass/fail per check

## Output
- `readiness-report.md` with go/no-go recommendation
