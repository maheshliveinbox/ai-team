# Workflow: Deploy to Coolify

## Steps
1. **Pre-deploy checks** — Run deploy checklist
2. **Environment vars** — Verify all required vars set in Coolify
3. **Database migrations** — Run `npx prisma migrate deploy` if needed
4. **Trigger deployment** — Push to main or trigger Coolify webhook
5. **Monitor deployment** — Watch Coolify logs for errors
6. **Health check** — Verify `/api/health` returns healthy
7. **Smoke test** — Test critical user flows
8. **Rollback plan** — Document rollback steps if issues arise
