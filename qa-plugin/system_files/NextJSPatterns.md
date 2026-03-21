# Next.js Testing Patterns

Reference for Next.js route conventions and common testing patterns.

## Route Discovery

### App Router (Next.js 13+)

Routes are defined by `page.tsx` files inside the `app/` directory:

```
app/page.tsx                    → /
app/about/page.tsx              → /about
app/blog/page.tsx               → /blog
app/blog/[slug]/page.tsx        → /blog/:slug (dynamic)
app/blog/[...slug]/page.tsx     → /blog/* (catch-all)
app/shop/[[...slug]]/page.tsx   → /shop/* (optional catch-all)
app/(marketing)/pricing/page.tsx → /pricing (route group, ignore parens)
```

**Special files** (not routes, do not test as pages):
- `layout.tsx` — Shared layout wrapper
- `loading.tsx` — Loading UI (Suspense boundary)
- `error.tsx` — Error boundary
- `not-found.tsx` — 404 page
- `template.tsx` — Re-rendered layout
- `default.tsx` — Parallel route fallback

**API routes** (App Router):
```
app/api/health/route.ts         → GET/POST /api/health
app/api/users/[id]/route.ts     → GET/POST /api/users/:id
```

### Pages Router (Legacy)

Routes are defined by files inside `pages/`:
```
pages/index.tsx                 → /
pages/about.tsx                 → /about
pages/blog/[slug].tsx           → /blog/:slug
pages/[...slug].tsx             → /* (catch-all)
```

**Special files** (not routes):
- `_app.tsx` — App wrapper
- `_document.tsx` — HTML document
- `_error.tsx` — Error page

**API routes** (Pages Router):
```
pages/api/health.ts             → /api/health
pages/api/users/[id].ts         → /api/users/:id
```

## Common Test Targets

### Navigation
- All discovered page routes load without 500 errors
- Navigation between pages works (internal links)
- Dynamic routes with sample params render correctly
- 404 page displays for unknown routes
- Middleware redirects work as expected

### Layouts
- Root layout renders on all pages
- Nested layouts render in correct hierarchy
- Layout state persists across navigation within the layout group

### Loading States
- Pages with `loading.tsx` show loading UI briefly
- Suspense boundaries resolve correctly

### Error Boundaries
- Pages with `error.tsx` handle runtime errors gracefully
- Error boundaries don't crash the entire app

### Forms
Common form patterns in Next.js:
- Server Actions (`action={serverAction}`)
- Client-side form with `onSubmit`
- Controlled inputs with React state
- Form validation (required fields, patterns)
- File upload forms

### Authentication
Common auth patterns:
- Login page at `/login`, `/signin`, or `/auth/login`
- Signup page at `/register`, `/signup`, or `/auth/register`
- Protected routes redirect to login when unauthenticated
- Session/cookie-based auth or JWT
- OAuth redirect flows (Google, GitHub, etc.)

### Responsive Design
Standard breakpoints:
- Mobile: 375px width
- Tablet: 768px width
- Desktop: 1440px width

Things to check:
- Navigation menu collapses to hamburger on mobile
- Content doesn't overflow horizontally
- Images and media scale appropriately
- Touch targets are adequately sized on mobile
- Text remains readable at all sizes
