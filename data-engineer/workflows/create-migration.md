# Workflow: Create Migration
## Steps
1. **Plan changes** — What schema changes, backward compatible?
2. **Update schema.prisma** — Make the changes
3. **Generate migration** — `npx prisma migrate dev --name descriptive-name`
4. **Review SQL** — Check generated migration file
5. **Test** — Apply to fresh DB, verify constraints
6. **Seed update** — Update seed script if needed
7. **Rollback plan** — Document SQL to reverse the migration
8. **Coordinate** — Inform Backend Developer of model changes
