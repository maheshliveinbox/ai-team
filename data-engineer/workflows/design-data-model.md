# Workflow: Design Data Model
## Steps
1. **Read PRD/Architecture** — Understand entities and relationships
2. **Identify entities** — Users, resources, relationships
3. **Define relationships** — One-to-one, one-to-many, many-to-many
4. **Write Prisma schema** — Models, fields, types, constraints
5. **Add indexes** — Based on expected query patterns
6. **Soft deletes** — Add deletedAt where needed
7. **Audit fields** — createdAt, updatedAt on all models
8. **Review** — Walk through with Architect agent
9. **Save** — Output as part of architecture doc
