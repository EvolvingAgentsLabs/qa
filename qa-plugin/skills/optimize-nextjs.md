---
name: optimize-nextjs
description: Analyze Next.js application for performance optimization opportunities — Partial Prerendering, Server/Client boundaries, advanced React patterns, and agent-native readiness
inputs:
  - source_files: Array of source file paths to analyze
  - nextjs_version: Detected Next.js version (from package.json)
  - agent_context: Optional AGENTS.md context with project philosophy and expert patterns
outputs:
  - optimization_findings: Array of optimization opportunities with impact ratings
---

# Next.js Optimization Analysis

Scan the application source code for performance and architecture optimization opportunities. This moves beyond bug-finding into **expert-level suggestions** — the kind of improvements that experienced frontend engineers miss or struggle to write manually.

## Reference

Read `system_files/NextJSPatterns.md` for the full agent-native pattern catalog.

## Analysis Steps

### 1. Detect Partial Prerendering (PPR) Opportunities

PPR serves a static shell instantly while streaming dynamic content. Scan for pages that would benefit:

**Grep patterns**:
```
# Pages with async data fetching (candidates for PPR)
grep -r "async function.*Page\|async function.*Default\|export default async" app/ --include="page.tsx" --include="page.ts"

# Pages WITHOUT Suspense boundaries around dynamic content
# (these render everything dynamically — PPR would help)
grep -rL "Suspense" app/ --include="page.tsx" | while read f; do
  grep -l "await\|fetch\|prisma\|db\." "$f"
done
```

**What to check**:
- Does the page have a static layout (header, nav, sidebar) with dynamic content (user data, dashboard stats)?
- Is the entire page wrapped in a single `async` component instead of splitting static/dynamic?
- Are there `<Suspense>` boundaries around the dynamic parts?
- Is `experimental.ppr` enabled in `next.config.js`?

**Finding format**:
```json
{
  "id": "OPT-{N}",
  "category": "ppr_opportunity",
  "severity": "high|medium",
  "title": "Page {route} could use Partial Prerendering",
  "file": "app/{path}/page.tsx",
  "explanation": "This page fetches data in the top-level component, blocking the entire page render. The static shell (header, nav, layout) could be served instantly with PPR.",
  "recommendation": "1. Wrap dynamic content in <Suspense fallback={<Loading />}>. 2. Enable PPR in next.config.js: experimental: { ppr: true }",
  "impact": "Faster TTFB, improved LCP — static shell renders in ~0ms instead of waiting for data"
}
```

### 2. Analyze Server/Client Component Boundaries

The default in App Router is Server Components. Client Components should only be used for interactivity. Scan for suboptimal boundaries:

**Grep patterns**:
```
# Client Components (files with "use client")
grep -rl "\"use client\"\|'use client'" app/ components/ --include="*.tsx" --include="*.ts"

# Large Client Components (potential splits)
# Check if "use client" files contain non-interactive sections
```

**What to check**:
- **Unnecessary Client Components**: Files with `"use client"` that don't use hooks, event handlers, or browser APIs — these should be Server Components
- **Oversized Client Components**: Client Components with large static sections that could be extracted to Server Components (smaller JS bundle)
- **Missing `"use client"`**: Interactive components that forgot the directive (will error at runtime)
- **Client Component wrapping Server Components**: A Client Component that wraps static children — consider inverting with the `children` pattern

**Finding format**:
```json
{
  "id": "OPT-{N}",
  "category": "component_boundary",
  "severity": "medium",
  "title": "Client Component {name} could be a Server Component",
  "file": "components/{path}.tsx",
  "explanation": "This file uses 'use client' but only renders static content. No hooks, event handlers, or browser APIs are used. This adds unnecessary JavaScript to the client bundle.",
  "recommendation": "Remove 'use client' directive. If a child needs interactivity, extract only that child as a Client Component.",
  "impact": "Reduced client JavaScript bundle size, faster page load"
}
```

### 3. Detect Advanced React Pattern Opportunities

Scan for patterns where newer React/Next.js capabilities would improve the code:

#### 3a. useActionState for Forms

**Grep patterns**:
```
# Forms using onSubmit (could use Server Actions + useActionState)
grep -rn "onSubmit\|handleSubmit\|e\.preventDefault" app/ components/ --include="*.tsx"

# Server Actions without useActionState (no progressive enhancement)
grep -rn "\"use server\"\|'use server'" app/ --include="*.ts" --include="*.tsx"
```

**What to check**:
- Forms using `onSubmit` with `e.preventDefault()` instead of Server Actions → suggestion to migrate
- Server Actions used with basic `action={fn}` instead of `useActionState` → loses progressive enhancement and pending states
- Forms that don't work without JavaScript → progressive enhancement opportunity

**Finding format**:
```json
{
  "id": "OPT-{N}",
  "category": "react_pattern",
  "severity": "medium",
  "title": "Form in {file} could use useActionState for progressive enhancement",
  "explanation": "This form uses onSubmit with preventDefault, requiring JavaScript. With useActionState + Server Actions, the form works without JS and provides built-in pending/error states.",
  "recommendation": "Replace onSubmit handler with action={formAction} using useActionState. See: https://react.dev/reference/react/useActionState"
}
```

#### 3b. `use` Hook for Data Fetching

**Grep patterns**:
```
# useEffect for data fetching (anti-pattern in App Router)
grep -rn "useEffect.*fetch\|useEffect.*axios\|useEffect.*getData" app/ components/ --include="*.tsx"
```

**What to check**:
- `useEffect` + `fetch` in Client Components → could use the `use` hook with a Promise or move to a Server Component
- Manual loading/error states for data → `use` + Suspense provides these automatically
- Waterfall data fetching → could be parallel with Promise.all or moved to server

#### 3c. Action Composition

**Grep patterns**:
```
# Multiple sequential server calls that could be composed
grep -rn "await.*await" app/ --include="*.ts" --include="*.tsx" | grep -i "action\|mutation\|submit"
```

### 4. Identify T-Zone (Transition Zone) Optimizations

The "T-Zone" is where static meets dynamic. Components in this zone can be optimized:

**What to check**:
- Pages where navigation triggers full re-renders (missing `<template>` or `<layout>`)
- Components that fetch data on every render when the data rarely changes (missing revalidation strategy)
- Dynamic routes that could use `generateStaticParams` for common values
- `force-dynamic` or `no-store` on pages that could be ISR (Incremental Static Regeneration)

**Grep patterns**:
```
# Overly dynamic pages
grep -rn "force-dynamic\|dynamic.*=.*'force-dynamic'\|revalidate.*=.*0\|no-store" app/ --include="*.ts" --include="*.tsx"

# Missing generateStaticParams on dynamic routes
# (check [slug] directories without generateStaticParams)
```

### 5. Check AGENTS.md Compliance (if provided)

If `agent_context` includes expert patterns from AGENTS.md, validate them:

- For each expert pattern rule, scan the codebase for violations
- Report violations as optimization findings with the pattern source noted
- Example: If AGENTS.md says "All API routes must use withAuth()", check all `route.ts` files

### 6. Assess Agent-Native Readiness

Check how well the project supports agent-native tooling:

- **AGENTS.md present?**: Does the project have an `AGENTS.md` file?
- **@vercel/next-browser installed?**: Is the agent debugging tool available?
- **PPR enabled?**: Is Partial Prerendering configured?
- **Server Actions used?**: Are forms using the progressive enhancement pattern?

Generate a readiness score:
```json
{
  "id": "OPT-READINESS",
  "category": "agent_readiness",
  "severity": "low",
  "title": "Agent-Native Readiness Assessment",
  "readiness_score": "3/5",
  "checklist": {
    "agents_md": false,
    "vercel_next_browser": false,
    "ppr_enabled": true,
    "server_actions": true,
    "suspense_boundaries": false
  },
  "recommendation": "Add AGENTS.md to guide AI agents, install @vercel/next-browser for debugging, and add Suspense boundaries around dynamic content."
}
```

## Output

Collect all optimization findings into an array. Each finding follows the standard enriched format but uses `OPT-{N}` IDs and includes an `impact` field describing the user-facing improvement.

Optimization findings are included in `{run_dir}/code-analysis.json` under the `optimization_findings` key and get their own section in the report.
