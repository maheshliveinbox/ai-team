# Workflow: Create Integration
## Steps
1. **Define integration** — Which services, what data flows between them
2. **API research** — Endpoints, auth methods, rate limits
3. **Design webhook contract** — Request/response format with Backend Dev
4. **Build n8n workflow** — Trigger → Transform → Send
5. **Add retry logic** — Handle transient failures
6. **Add error alerts** — Notify on persistent failures
7. **Test end-to-end** — App → n8n → external service → verify
8. **Document** — Integration diagram, failure modes, monitoring
