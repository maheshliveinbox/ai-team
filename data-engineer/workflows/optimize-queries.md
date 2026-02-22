# Workflow: Optimize Queries
## Steps
1. **Identify slow queries** — Check application logs or pg_stat_statements
2. **Run EXPLAIN ANALYZE** — Understand query plan
3. **Check indexes** — Missing or unused indexes
4. **Optimize** — Rewrite query, add index, or restructure
5. **Benchmark** — Before/after metrics
6. **Document** — Record optimization and rationale
