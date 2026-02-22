# Deployment Guide — Coolify on Hetzner

## Architecture Overview
```
Internet → Cloudflare (DNS) → Hetzner VPS → Traefik (Coolify) → Docker Containers
                                                ├── Next.js App
                                                ├── PostgreSQL
                                                ├── n8n
                                                └── Monitoring
```

## Coolify Setup

### Application Deployment
1. **Connect GitHub repo** to Coolify
2. **Configure build settings:**
   - Build pack: Nixpacks or Dockerfile
   - Build command: `pnpm build`
   - Start command: `pnpm start`
   - Port: `3000`
3. **Set environment variables** in Coolify dashboard
4. **Enable auto-deploy** on push to `main`

### Environment Variables
```bash
# Application
NODE_ENV=production
NEXT_PUBLIC_APP_URL=https://openclaw.com
NEXTAUTH_URL=https://openclaw.com
NEXTAUTH_SECRET=<generate-with-openssl>

# Database
DATABASE_URL=postgresql://user:pass@db:5432/openclaw

# n8n Integration
N8N_WEBHOOK_URL=https://n8n.openclaw.com
N8N_API_KEY=<your-n8n-api-key>
```

### Database (PostgreSQL via Coolify)
1. Create a PostgreSQL service in Coolify
2. Note the internal connection string
3. Set `DATABASE_URL` in the app's environment
4. Run migrations: `npx prisma migrate deploy`

### SSL/TLS
- Automatically handled by Coolify via Let's Encrypt
- Traefik manages certificate renewal
- Force HTTPS redirect enabled by default

## CI/CD Pipeline (GitHub Actions)

```yaml
# .github/workflows/deploy.yml
name: Deploy
on:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
      - run: pnpm install --frozen-lockfile
      - run: pnpm type-check
      - run: pnpm lint
      - run: pnpm test

  deploy:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - name: Trigger Coolify Webhook
        run: |
          curl -X POST "${{ secrets.COOLIFY_WEBHOOK_URL }}"
```

## Monitoring

### Uptime Monitoring
- Deploy Uptime Kuma via Coolify
- Monitor: App health endpoint, Database, n8n
- Alerts: Discord webhook or email

### Health Endpoint
```typescript
// app/api/health/route.ts
export async function GET() {
  const dbHealthy = await checkDatabase();
  return Response.json({
    status: dbHealthy ? 'healthy' : 'degraded',
    timestamp: new Date().toISOString(),
    version: process.env.APP_VERSION,
  });
}
```

## Backup Strategy
- **Database**: Daily `pg_dump` via cron → stored on separate volume
- **Application**: Git is the source of truth
- **n8n workflows**: Export as JSON, commit to repo
- **Coolify config**: Export and backup periodically

## Rollback
1. Coolify keeps previous deployments
2. Use Coolify dashboard to rollback to previous version
3. For database: restore from most recent `pg_dump`
