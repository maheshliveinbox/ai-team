# AI Engineering Team

Multi-project AI agent team powered by the **BMAD methodology** (Breakthrough Method of Agile AI-Driven Development).

## Quick Start

```bash
# Invoke an agent
/agent-pm create-prd          # Product Manager creates a PRD
/agent-arch create-architecture   # Architect designs the system
/agent-fe implement-story     # Frontend Developer implements a story
/agent-be create-api          # Backend Developer creates an API endpoint
```

## Structure

```
ai-team/
├── _config/                   # Team-wide configuration
│   ├── team-manifest.yaml     # Agent registry (IDs, roles, phases)
│   ├── workflow-map.yaml      # Phase → workflow → agent routing
│   └── handoff-contracts.yaml # Definition of Ready/Done per phase
│
├── _shared/                   # Shared resources (all projects)
│   ├── coding-standards.md    # Universal coding guidelines
│   ├── git-conventions.md     # Branch naming, commit format, PRs
│   ├── deployment-guide.md    # Coolify + Hetzner deployment
│   ├── glossary.md            # Domain terms and acronyms
│   ├── decision-log.md        # Architecture Decision Records
│   ├── templates/             # Document templates (PRD, story, etc.)
│   └── checklists/            # Quality gate checklists
│
├── projects/                  # Per-project configuration
│   ├── openclaw/
│   │   └── project-context.yaml   # Next.js + Prisma + Tailwind
│   └── onepropfirm/
│       └── project-context.yaml   # Astro + Fastify + Drizzle + Redis
│
└── <agent-name>/              # 10 agent workspaces
    ├── persona.yaml           # Identity, expertise, principles
    ├── knowledge.yaml         # Domain knowledge, patterns
    ├── skills.yaml            # Capabilities + constraints
    ├── workflows/*.md         # Step-by-step playbooks
    └── memory/                # Persistent agent context
```

## Agents

| ID | Agent | Invoke | Phase |
|----|-------|--------|-------|
| `pm` | 🎯 Product Manager | `/agent-pm` | Analysis, Planning |
| `arch` | 🏗️ Architect | `/agent-arch` | Planning, Solutioning |
| `ux` | ✨ UX Designer | `/agent-ux` | Planning |
| `fe` | 🎨 Frontend Developer | `/agent-fe` | Implementation |
| `be` | ⚙️ Backend Developer | `/agent-be` | Implementation |
| `data` | 🗄️ Data Engineer | `/agent-data` | Solutioning, Implementation |
| `qa` | 🧪 QA Tester | `/agent-qa` | Implementation, Verification |
| `devops` | 🚀 DevOps Engineer | `/agent-devops` | Implementation, Operations |
| `n8n` | 🔄 n8n Engineer | `/agent-n8n` | Implementation, Operations |
| `scrum` | 📋 Scrum Master | `/agent-sm` | All phases |

## How It Works

### BMAD Phases

```
Analysis → Planning → Solutioning → Implementation → Operations
  (pm)      (pm,arch,ux)  (arch,data)    (fe,be,qa,devops,n8n)  (devops,n8n)
```

Each phase has **handoff contracts** (see `_config/handoff-contracts.yaml`) that define:
- **Definition of Ready** — what must exist before entering the phase
- **Definition of Done** — what must be produced before moving on
- **Artifacts** — specific documents with owners and templates

### Agent File Conventions

| File | Contains | Example |
|------|----------|---------|
| `persona.yaml` | Who the agent IS | Expertise, principles, boundaries |
| `knowledge.yaml` | What the agent KNOWS | Patterns, best practices, references |
| `skills.yaml` | What the agent CAN DO | Capabilities, tools, constraints |
| `workflows/*.md` | HOW the agent does it | Step-by-step playbooks producing artifacts |

> **Rule:** `skills.yaml` = capabilities and constraints. `workflows/*.md` = playbooks producing artifacts. Don't blur the boundary.

## How To...

### Add a New Project

1. Create `projects/<project-name>/project-context.yaml`
2. Define tech stack, conventions, environments
3. Reference the appropriate shared resources from `_shared/`

### Add a New Agent

1. Create `<agent-name>/` directory with:
   - `persona.yaml`, `knowledge.yaml`, `skills.yaml`
   - `workflows/` directory with playbook `.md` files
   - `memory/.gitkeep`
2. Register in `_config/team-manifest.yaml` (assign a short stable ID)
3. Add workflows to `_config/workflow-map.yaml`
4. Update `_config/handoff-contracts.yaml` if the agent owns phase artifacts

### Add a New Workflow

1. Create `<agent-name>/workflows/<workflow-name>.md`
2. Register in `<agent-name>/skills.yaml` under `workflows:`
3. Add to `_config/workflow-map.yaml` with trigger, inputs, outputs

### Record a Decision

Add to `_shared/decision-log.md` using the ADR-lite format.

### Add a Domain Term

Add to `_shared/glossary.md` — this is the authoritative source.
