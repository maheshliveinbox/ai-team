# Workflow: Implement Frontend Story

## Purpose
Implement a user story focused on frontend UI and interactions.

## Prerequisites
- Story file with acceptance criteria
- Architecture doc (frontend section)
- Design system / UX spec (if applicable)

## Steps

### Step 1: Understand the Story
1. Read story file — understand acceptance criteria fully
2. Read relevant architecture sections
3. Identify components needed (new vs existing)
4. List API endpoints / Server Actions required

### Step 2: Plan Implementation
1. Break story into subtasks:
   - [ ] Component structure
   - [ ] Data fetching approach
   - [ ] State management needs
   - [ ] Error/loading states
   - [ ] Responsive breakpoints
   - [ ] Accessibility requirements
2. Identify dependencies on backend work

### Step 3: Build Components
1. Create/update components following project structure
2. Use Server Components by default
3. Add `'use client'` only for interactive parts
4. Apply Tailwind CSS with responsive design
5. Add proper TypeScript types for all props

### Step 4: Connect Data
1. Implement data fetching (Server Component or SWR)
2. Create/use Server Actions for mutations
3. Add Zod validation for form inputs
4. Handle loading, error, and empty states

### Step 5: Test
1. Write unit tests for logic-heavy components
2. Write E2E test for the user flow
3. Test accessibility with axe-core
4. Test responsive design across breakpoints
5. Verify keyboard navigation

### Step 6: Review & Submit
1. Self-review against acceptance criteria
2. Run `pnpm lint && pnpm type-check && pnpm test`
3. Check bundle size impact
4. Create PR following git conventions

## Output
- Working feature with tests
- PR ready for code review
