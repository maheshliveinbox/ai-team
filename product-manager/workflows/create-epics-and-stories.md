# Workflow: Create Epics and Stories

## Purpose
Break the PRD and architecture into implementable epics and user stories.

## Prerequisites
- Approved PRD (`PRD.md`)
- Architecture document (`architecture.md`)

## Steps

### Step 1: Identify Epics
1. Read PRD functional requirements
2. Group related requirements into epics (3-7 stories each)
3. Name each epic descriptively: "User Authentication", "Dashboard", etc.
4. Define epic-level acceptance criteria

### Step 2: Write User Stories
For each epic, create stories following INVEST:
- **I**ndependent — Can be built separately
- **N**egotiable — Details can change
- **V**aluable — Delivers user value
- **E**stimable — Team can estimate effort
- **S**mall — Completable in one sprint
- **T**estable — Has clear pass/fail criteria

### Step 3: Add Technical Context
Reference the architecture document to:
1. Identify which components each story touches
2. Note API endpoints needed
3. Specify database changes required
4. Flag integration points

### Step 4: Estimate & Prioritize
1. Assign story points (1, 2, 3, 5, 8, 13)
2. Apply RICE scoring for prioritization
3. Identify dependencies between stories
4. Order stories within each epic

### Step 5: Save Artifacts
1. Create `epics/` directory in planning artifacts
2. One file per epic: `epic-[slug].md`
3. Include all stories within epic file
4. Update sprint-status.yaml if exists

## Output
- `epics/*.md` files ready for sprint planning

## Template
Use: `_shared/templates/story-template.md`
