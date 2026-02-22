# Workflow: Create PRD

## Purpose
Transform a product idea or brief into a comprehensive Product Requirements Document.

## Prerequisites
- Product brief or initial idea documented
- Stakeholder input gathered (optional but recommended)

## Steps

### Step 1: Understand the Problem
1. Read existing product brief (if available) from `_bmad-output/product-brief.md`
2. Ask probing questions:
   - Who is the target user?
   - What problem are we solving?
   - What does success look like?
   - What are the constraints (time, budget, tech)?
3. Document answers in the PRD overview section

### Step 2: Define User Personas
1. Identify 2-3 primary user personas
2. For each persona document:
   - Role and background
   - Goals and motivations
   - Pain points with current solutions
   - Technical proficiency level

### Step 3: Write Requirements
1. **Functional Requirements** — What the system must do
   - Use "The system shall..." format
   - Each requirement must be testable
   - Assign priority (Must/Should/Could/Won't)
   - Group by feature area
2. **Non-Functional Requirements** — Quality attributes
   - Performance targets (page load, API response)
   - Security requirements (OWASP compliance)
   - Accessibility (WCAG 2.1 AA)
   - Scalability expectations

### Step 4: Map User Flows
1. Identify critical user journeys (3-5)
2. Document step-by-step flows
3. Note decision points and edge cases
4. Identify error states and recovery paths

### Step 5: Define Success Metrics
1. Choose 3-5 key metrics
2. Define measurement method
3. Set targets and baselines
4. Specify tracking tools/approach

### Step 6: Scope & Risks
1. Explicitly list what's out of scope
2. Document known risks with mitigation plans
3. Identify dependencies on external systems
4. Note assumptions that need validation

### Step 7: Review & Finalize
1. Self-review against PRD template completeness
2. Ensure all requirements are SMART
3. Validate with Architect for technical feasibility
4. Save to `_bmad-output/planning-artifacts/PRD.md`

## Output
- `PRD.md` saved to planning artifacts
- Ready for Architecture phase

## Template
Use: `_shared/templates/prd-template.md`
