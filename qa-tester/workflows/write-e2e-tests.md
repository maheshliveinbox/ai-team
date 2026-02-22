# Workflow: Write E2E Tests
## Steps
1. **Define test scope** — Which user flows to cover
2. **Create Page Objects** — `tests/pages/{page}.ts`
3. **Write test specs** — `tests/e2e/{feature}.spec.ts`
4. **Add test data** — Fixtures and seed data
5. **Handle auth** — Global setup for authenticated tests
6. **Run tests** — `npx playwright test`
7. **Review traces** — Debug any failures with trace viewer
8. **CI integration** — Ensure tests run in GitHub Actions
