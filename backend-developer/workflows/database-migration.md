# Workflow: Database Migration

## Steps
1. **Understand change** — What schema changes are needed
2. **Coordinate** — Check with Data Engineer for schema design
3. **Update schema** — Modify `prisma/schema.prisma`
4. **Generate migration** — `npx prisma migrate dev --name descriptive-name`
5. **Review SQL** — Check generated migration SQL for correctness
6. **Test** — Run migration on fresh database, verify data integrity
7. **Seed** — Update seed script if needed
8. **Document** — Note breaking changes and rollback steps
