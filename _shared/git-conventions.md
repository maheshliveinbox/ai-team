# Git Conventions — OpenClaw

## Branch Naming
```
type/ticket-short-description
```

| Type | Purpose | Example |
|------|---------|---------|
| `feat` | New feature | `feat/OC-42-user-auth` |
| `fix` | Bug fix | `fix/OC-55-login-redirect` |
| `chore` | Maintenance | `chore/OC-60-upgrade-deps` |
| `refactor` | Code refactoring | `refactor/OC-71-api-layer` |
| `docs` | Documentation | `docs/OC-80-api-reference` |
| `test` | Test additions | `test/OC-90-auth-e2e` |
| `ci` | CI/CD changes | `ci/OC-95-deploy-pipeline` |

## Commit Messages (Conventional Commits)
```
type(scope): short description

[optional body]

[optional footer]
```

### Examples
```
feat(auth): add Google OAuth login flow
fix(api): handle null user in /profile endpoint
chore(deps): upgrade Next.js to 15.1.0
refactor(db): extract user queries into service layer
docs(readme): add API endpoint documentation
test(auth): add e2e tests for login flow
ci(deploy): add staging deployment workflow
```

### Rules
- **Type is required** — One of: feat, fix, chore, refactor, docs, test, ci
- **Scope is recommended** — Feature area or component name
- **Description is imperative** — "add feature" not "added feature"
- **Max 72 chars** for subject line
- **Body wraps at 80 chars** — Explain what and why, not how
- **Breaking changes** — Add `BREAKING CHANGE:` in footer or `!` after type

## Pull Requests
### Title Format
```
type(scope): description [OC-XX]
```

### PR Requirements
- [ ] Descriptive title following convention
- [ ] Link to GitHub issue/project card
- [ ] Description of changes and rationale
- [ ] Screenshots for UI changes
- [ ] Tests added/updated
- [ ] Self-reviewed the diff
- [ ] No `console.log` or debug code
- [ ] At least 1 reviewer assigned

### Merge Strategy
- **Squash and merge** into `main`
- Delete branch after merge
- Ensure CI passes before merge

## Workflow
```
main (protected)
  └── feat/OC-42-user-auth (feature branch)
       ├── commit: feat(auth): add login page
       ├── commit: feat(auth): add OAuth providers
       └── commit: test(auth): add login e2e tests
       → Squash merge into main
```
