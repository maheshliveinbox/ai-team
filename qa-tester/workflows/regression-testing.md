# Workflow: Regression Testing
## Steps
1. **Run full test suite** — `pnpm test && npx playwright test`
2. **Review results** — Identify new failures vs known issues
3. **Analyze failures** — Root cause: code change, flaky test, or real bug?
4. **Report bugs** — Create issues for real bugs found
5. **Fix flaky tests** — Stabilize any non-deterministic tests
6. **Update coverage** — Note any coverage gaps
