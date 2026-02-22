# Workflow: Create Architecture

## Purpose
Design the full system architecture based on PRD and project context.

## Prerequisites
- Approved PRD
- Project context file (`projects/<project>/project-context.yaml`)

## Steps

### Step 1: Analyze Requirements
1. Read PRD thoroughly — note all functional and non-functional requirements
2. Identify architectural drivers (performance, security, scalability)
3. List integration points (n8n, external APIs, OAuth providers)

### Step 2: Create System Context Diagram
1. Identify all external actors (users, APIs, services)
2. Draw C4 Level 1 — System Context using Mermaid
3. Define system boundaries

### Step 3: Design Component Architecture
1. Map Next.js App Router structure to requirements
2. Define component hierarchy:
   - App layouts and route groups
   - Feature modules and their boundaries
   - Shared libraries and utilities
3. Draw C4 Level 2 — Container diagram

### Step 4: Design Data Architecture
1. Define entities and relationships from PRD
2. Create ERD using Mermaid
3. Write initial Prisma schema
4. Plan indexes and query patterns
5. Coordinate with Data Engineer agent

### Step 5: Design API Contracts
1. Define all API routes needed
2. Specify request/response schemas
3. Plan authentication/authorization per endpoint
4. Document error response formats

### Step 6: Address Cross-Cutting Concerns
1. **Error Handling** — Strategy and error types
2. **Logging** — What, where, and how
3. **Caching** — ISR, SWR, CDN, database-level
4. **Security** — Auth flow, CSRF, input validation
5. **Monitoring** — Health checks, metrics, alerts

### Step 7: Write ADRs
For each significant decision, write an ADR:
- ADR-001: Why Next.js App Router over Pages Router
- ADR-002: Database choice rationale
- ADR-003: Authentication strategy
- Additional ADRs as needed

### Step 8: Validate & Save
1. Cross-reference with PRD — every requirement addressable
2. Check for consistency across all sections
3. Save to `_bmad-output/planning-artifacts/architecture.md`

## Output
- `architecture.md` with diagrams, ADRs, and technical decisions

## Template
Use: `_shared/templates/architecture-template.md`
