# Coding Standards — OpenClaw

## TypeScript

### General Rules
- **Strict mode enabled** — `strict: true` in `tsconfig.json`
- **No `any` type** — Use `unknown` + type guards instead
- **Explicit return types** on exported functions
- **Prefer `const` assertions** for literal types
- **Use discriminated unions** over optional fields where possible

### Naming
| Element | Convention | Example |
|---------|-----------|---------|
| Components | PascalCase | `UserProfile.tsx` |
| Files | kebab-case | `user-profile.tsx` |
| Functions | camelCase | `getUserById()` |
| Constants | SCREAMING_SNAKE | `MAX_RETRY_COUNT` |
| Types/Interfaces | PascalCase | `UserProfile`, `ApiResponse` |
| Database tables | snake_case | `user_accounts` |
| API routes | kebab-case | `/api/user-profile` |
| CSS classes | Tailwind utilities | `className="flex items-center"` |

### File Structure
```typescript
// 1. External imports
import { useState } from 'react';

// 2. Internal imports (absolute paths with @/)
import { Button } from '@/components/ui/button';
import { cn } from '@/lib/utils';

// 3. Types
interface Props { ... }

// 4. Constants
const MAX_ITEMS = 10;

// 5. Component/Function
export function MyComponent({ ... }: Props) { ... }
```

## React / Next.js

### Component Rules
- **Server Components by default** — Only add `'use client'` when needed
- **Colocate related files** — Component, tests, and styles together
- **Extract hooks** — Business logic goes in custom hooks
- **Props interface** — Always define, never use inline types
- **Composition over inheritance** — Use children and render props

### Server Actions
```typescript
'use server';

import { z } from 'zod';
import { revalidatePath } from 'next/cache';

const schema = z.object({ ... });

export async function createItem(formData: FormData) {
  const validated = schema.parse(Object.fromEntries(formData));
  // ... database operation
  revalidatePath('/items');
}
```

### Error Handling
- Use Error Boundaries for UI errors
- Use `try/catch` in Server Actions
- Return typed error objects, not thrown strings
- Log errors with context (user ID, action, input)

## Tailwind CSS
- **No arbitrary values** unless absolutely necessary
- **Use design tokens** from `tailwind.config.ts`
- **Responsive-first** — Design mobile-first with `sm:`, `md:`, `lg:`
- **Dark mode** — Support with `dark:` variants
- **Extract components** — Use `@apply` sparingly, prefer component composition

## PostgreSQL / Prisma
- **Always add indexes** for foreign keys and frequently queried columns
- **Use enums** for fixed value sets
- **Soft delete** — Add `deletedAt` instead of hard deleting records
- **Timestamps** — Every table gets `createdAt` and `updatedAt`
- **UUIDs** — Use `uuid` for primary keys in user-facing tables

## Testing
- **Test behavior, not implementation** — What, not how
- **AAA pattern** — Arrange, Act, Assert
- **Descriptive names** — `it('should return 404 when user not found')`
- **No test interdependence** — Each test runs in isolation
- **Mock external services** — Never call real APIs in tests
