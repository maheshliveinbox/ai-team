# Pull Request Review Checklist

## Code Quality
- [ ] Code follows project coding standards
- [ ] No unnecessary complexity or over-engineering
- [ ] Functions are small and focused (< 50 lines)
- [ ] No duplicated code
- [ ] Meaningful variable and function names
- [ ] No magic numbers (use named constants)

## TypeScript
- [ ] No `any` types
- [ ] Explicit return types on exports
- [ ] Proper error handling (no swallowed errors)
- [ ] Zod schemas for validation

## React / Next.js
- [ ] Server Components used by default
- [ ] `'use client'` only where necessary
- [ ] No unnecessary re-renders
- [ ] Proper loading/error states
- [ ] Images use `next/image`

## Security
- [ ] No secrets or credentials in code
- [ ] Input validation on all user inputs
- [ ] SQL injection prevention (Prisma parameterized)
- [ ] XSS prevention (no `dangerouslySetInnerHTML`)
- [ ] CSRF protection on mutations
- [ ] Auth checks on protected routes/actions

## Testing
- [ ] Unit tests for business logic
- [ ] Integration tests for API endpoints
- [ ] E2E tests for critical user flows
- [ ] Edge cases covered
- [ ] Tests are deterministic

## Performance
- [ ] No N+1 query issues
- [ ] Large lists are paginated
- [ ] Images optimized and lazy-loaded
- [ ] Bundle size impact considered

## Documentation
- [ ] Complex logic has comments
- [ ] API changes documented
- [ ] README updated if needed
- [ ] Breaking changes noted
