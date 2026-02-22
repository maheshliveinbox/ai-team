# Workflow: Performance Audit

## Steps
1. **Measure Core Web Vitals** — LCP, FID, CLS with Lighthouse
2. **Analyze bundle** — `npx next-bundle-analyzer` to find large chunks
3. **Check images** — All using next/image? Properly sized?
4. **Review rendering** — Unnecessary Client Components? Missing Suspense?
5. **Database queries** — N+1 issues in Server Components?
6. **Fonts** — Using next/font for zero-CLS font loading?
7. **Third-party scripts** — Lazy-loaded? Impact measured?
8. **Report** — Document findings with before/after metrics
9. **Fix** — Create stories for top 3 improvements
