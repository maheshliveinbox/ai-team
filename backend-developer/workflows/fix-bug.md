# Workflow: Fix Backend Bug

## Steps
1. **Reproduce** — Confirm with request details (method, path, body)
2. **Check logs** — Review error messages and stack traces
3. **Isolate** — Is it service logic, database, or integration issue?
4. **Root cause** — Identify the exact failing code path
5. **Fix** — Apply minimal change to fix root cause
6. **Write test** — Regression test that catches this specific bug
7. **Verify** — Run full test suite, check related functionality
8. **PR** — Create PR linking to bug issue
