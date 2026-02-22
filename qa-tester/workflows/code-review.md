# Workflow: Code Review
## Steps
1. **Review PR description** — Understand what and why
2. **Check against PR checklist** — `_shared/checklists/pr-review-checklist.md`
3. **Review code** — Logic, edge cases, error handling
4. **Check types** — No `any`, proper generics, Zod schemas
5. **Review tests** — Coverage, quality, determinism
6. **Security scan** — No secrets, input validation, auth checks
7. **Performance** — N+1 queries, unnecessary re-renders, bundle impact
8. **Provide feedback** — Constructive, specific, actionable
