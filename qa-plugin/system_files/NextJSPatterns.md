# Next.js Testing Patterns

Reference for Next.js route conventions, common testing patterns, and **agent-native patterns** for Next.js 16.2+.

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

## Agent-Native Patterns (Next.js 16.2+)

Next.js 16.2 introduces "agent-native" capabilities — features designed for AI agents to understand, debug, and optimize Next.js applications. These patterns go beyond bug-finding into expert-level optimization.

### AGENTS.md

The "README for AIs." A file in the project root that tells agents how to work with the codebase.

```
AGENTS.md → Project root
```

**What to extract**:
- Testing constraints (routes to skip, auth providers, custom rules)
- Project philosophy (Server Components by default, specific patterns)
- Known issues (avoid duplicate findings)
- Expert patterns (custom validation rules the agent should enforce)

**Compliance check**: If `AGENTS.md` defines patterns (e.g., "all API routes use `withAuth()`"), the CodeAnalysisAgent should validate compliance.

### Partial Prerendering (PPR)

PPR serves a static shell instantly while streaming dynamic content via Suspense boundaries.

**Configuration** (`next.config.js`):
```javascript
experimental: {
  ppr: true  // or 'incremental' for per-route opt-in
}
```

**Correct pattern**:
```tsx
// Static shell renders instantly, dynamic content streams
export default function Dashboard() {
  return (
    <div>
      <Header />           {/* Static — renders at build time */}
      <Sidebar />          {/* Static */}
      <Suspense fallback={<DashboardSkeleton />}>
        <DashboardStats />  {/* Dynamic — streams after shell */}
      </Suspense>
    </div>
  )
}
```

**Anti-pattern** (entire page waits for data):
```tsx
export default async function Dashboard() {
  const stats = await fetchStats()  // Blocks the entire page
  return <div><Header /><Sidebar /><Stats data={stats} /></div>
}
```

**Test targets**:
- Static shell renders before dynamic content (use `@vercel/next-browser` `inspect_suspense_boundaries`)
- Suspense fallback is visible briefly during streaming
- Page is interactive before all data loads

### Server/Client Component Boundaries

**Default**: Server Components (no `"use client"`)
**Client Components**: Only for interactivity (hooks, event handlers, browser APIs)

**Correct patterns**:
```tsx
// Server Component (default) — no "use client"
export default async function UserProfile({ id }) {
  const user = await getUser(id)
  return <Profile user={user} />
}

// Client Component — only for interactive parts
"use client"
export function LikeButton({ postId }) {
  const [liked, setLiked] = useState(false)
  return <button onClick={() => setLiked(!liked)}>Like</button>
}
```

**Anti-patterns to detect**:
- `"use client"` on files that don't use hooks or event handlers
- Large Client Components with static sections (should be split)
- Data fetching in `useEffect` instead of Server Components
- Client Components wrapping Server Components (should use `children` pattern)

### useActionState (Progressive Enhancement)

Forms should use `useActionState` with Server Actions for progressive enhancement — they work without JavaScript.

**Correct pattern**:
```tsx
"use client"
import { useActionState } from "react"
import { submitForm } from "./actions"

export function ContactForm() {
  const [state, formAction, isPending] = useActionState(submitForm, null)
  return (
    <form action={formAction}>
      <input name="email" required />
      <button disabled={isPending}>
        {isPending ? "Sending..." : "Submit"}
      </button>
      {state?.error && <p>{state.error}</p>}
    </form>
  )
}
```

**Anti-pattern** (requires JavaScript):
```tsx
"use client"
export function ContactForm() {
  const handleSubmit = (e) => {
    e.preventDefault()  // Form breaks without JS
    fetch("/api/contact", { method: "POST", body: new FormData(e.target) })
  }
  return <form onSubmit={handleSubmit}>...</form>
}
```

**Test targets**:
- Form submits with JavaScript disabled (progressive enhancement)
- Pending state shows during submission
- Error state displays on failure
- Use `@vercel/next-browser` `inspect_server_actions` to verify Server Action binding

### T-Zone (Transition Zone) Optimizations

Components in the zone between static and dynamic can be tuned for better performance.

**What to check**:
- `force-dynamic` or `revalidate: 0` on pages that could use ISR
- Dynamic routes without `generateStaticParams` for common values
- Missing `revalidatePath` / `revalidateTag` after mutations (stale data)
- Layouts that re-render on navigation (missing proper layout structure)

**Grep patterns**:
```
force-dynamic             → Could this be ISR instead?
revalidate = 0            → No caching at all — intentional?
export const dynamic      → Check value and assess appropriateness
no-store                  → Fetch never cached — is this needed?
```

### @vercel/next-browser Integration

Agent-native debugging tool for Next.js. When installed, provides:
- RSC payload inspection (verify Server Components render correctly)
- Hydration state debugging (catch hydration mismatches)
- Suspense boundary visualization (verify PPR working)
- Server Action inspection (verify progressive enhancement)

**Detection**: Check `node_modules/@vercel/next-browser/package.json`

See `system_files/ChromeExtensionTools.md` for the full tool reference.
