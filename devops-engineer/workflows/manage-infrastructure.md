# Workflow: Manage Infrastructure

## Steps
1. **Security audit** — Run security checklist
2. **Update packages** — `apt update && apt upgrade` on VPS
3. **Check disk usage** — Clean old Docker images `docker system prune`
4. **Backup verification** — Ensure latest pg_dump completed
5. **SSL check** — Verify cert auto-renewal working
6. **Performance review** — CPU, memory, disk I/O metrics
7. **Document findings** — Infrastructure health report
