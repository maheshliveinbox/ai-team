# Workflow: Create API Endpoint

## Steps
1. **Define contract** — Method, path, request/response types
2. **Create Zod schema** — `src/lib/validations/{resource}.ts`
3. **Create service** — `src/server/services/{resource}.service.ts`
4. **Create route** — `src/app/api/{resource}/route.ts`
5. **Add middleware** — Auth, rate limiting as needed
6. **Write tests** — Unit + integration with test database
7. **Document** — Fill in API spec template
8. **Test manually** — Verify with curl or API client
