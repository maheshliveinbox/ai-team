# Deployment Checklist

## Pre-Deployment
- [ ] All CI checks passing on `main`
- [ ] Database migrations reviewed and tested
- [ ] Environment variables updated in Coolify
- [ ] No critical/high vulnerabilities in `pnpm audit`
- [ ] Feature flags configured for gradual rollout
- [ ] Rollback plan documented

## Deployment
- [ ] Trigger deploy via Coolify webhook / manual push
- [ ] Monitor deployment logs for errors
- [ ] Verify container starts successfully
- [ ] Database migrations applied cleanly

## Post-Deployment
- [ ] Health endpoint returns `healthy`
- [ ] Smoke test: login flow works
- [ ] Smoke test: critical user journeys work
- [ ] No error spikes in monitoring
- [ ] Performance metrics within targets
- [ ] n8n webhooks responding correctly

## Rollback (if needed)
- [ ] Revert to previous deployment in Coolify
- [ ] Rollback database migration if needed
- [ ] Notify team of rollback
- [ ] Create incident report
