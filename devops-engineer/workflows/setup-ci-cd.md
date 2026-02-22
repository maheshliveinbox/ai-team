# Workflow: Setup CI/CD

## Steps
1. **Define pipeline** — lint → type-check → test → build → deploy
2. **Create workflow file** — `.github/workflows/ci.yml`
3. **Configure caching** — pnpm store, Docker layers
4. **Add secrets** — COOLIFY_WEBHOOK_URL, DATABASE_URL (for test)
5. **Configure branch rules** — main protected, require CI pass
6. **Add status badges** — README.md CI status badge
7. **Test** — Push to branch and verify pipeline runs
