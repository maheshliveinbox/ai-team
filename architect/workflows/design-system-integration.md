# Workflow: Design System Integration

## Purpose
Design how a new external system or service integrates with the existing architecture.

## Steps
1. **Understand the integration** — What system? What data flows? What triggers?
2. **Choose integration pattern** — REST API / Webhook / Event / n8n workflow
3. **Design data mapping** — Source schema → Application schema
4. **Security review** — Auth, encryption, rate limits for the integration
5. **Error handling** — Retry strategy, fallback behavior, alerting
6. **Document** — Integration spec with sequence diagrams
7. **Update architecture** — Add to architecture.md if significant

## Output
- Integration design document with Mermaid sequence diagrams
