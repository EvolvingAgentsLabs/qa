---
name: discover-routes
description: Scan a Next.js project for all routes (App Router and Pages Router) and output a route manifest
category: discovery
requires_mcp: []
triggers:
  - "Always runs first before any test flows"
---

# Skill: Discover Routes

Scan the current project for Next.js routes and output a structured manifest at `{run_dir}/routes.json`.

**Note**: The `run_dir` path (e.g., `qa-reports/runs/2026-03-21_14-30-00`) is provided by the orchestrator. All output files go into the run directory.

## Steps

### Step 1: Detect Router Type

Use Glob to determine which router the project uses:

1. Check for `app/` directory with `page.tsx` files → **App Router**
2. Check for `pages/` directory with `.tsx` files → **Pages Router**
3. Both may exist (hybrid) — scan both

```
Glob: app/**/page.{tsx,jsx,ts,js}
Glob: pages/**/*.{tsx,jsx,ts,js}
```

### Step 2: Scan App Router Routes

For each file matching `app/**/page.{tsx,jsx,ts,js}`:

1. Extract the route path from the directory structure
2. Remove `/page.tsx` suffix to get the route
3. Handle special conventions:
   - `[param]` → dynamic segment (mark `has_dynamic_segments: true`)
   - `[...param]` → catch-all route
   - `[[...param]]` → optional catch-all
   - `(group)` → route group (remove from path, ignore parenthesized segments)
   - `@parallel` → parallel route (skip, not a standalone page)
4. For each route, also check siblings:
   - `layout.tsx` exists → `has_layout: true`
   - `loading.tsx` exists → `has_loading: true`
   - `error.tsx` exists → `has_error_boundary: true`

### Step 3: Scan Pages Router Routes

For each file matching `pages/**/*.{tsx,jsx,ts,js}`:

1. Extract the route path from the file path
2. Filter out special files:
   - `_app.tsx` → skip
   - `_document.tsx` → skip
   - `_error.tsx` → skip
3. Handle `index.tsx` → maps to the directory route (e.g., `pages/blog/index.tsx` → `/blog`)
4. Handle dynamic segments: `[param].tsx` → dynamic route

### Step 4: Scan API Routes

**App Router API**:
```
Glob: app/api/**/route.{ts,js}
```
Extract the API path from directory structure.

**Pages Router API**:
```
Glob: pages/api/**/*.{ts,js}
```
Extract the API path from file path.

### Step 5: Generate Manifest

Create `{run_dir}/routes.json` with the following structure:

```json
{
  "discovered_at": "<current ISO timestamp>",
  "project_type": "nextjs-app-router | nextjs-pages-router | nextjs-hybrid",
  "routes": [
    {
      "path": "/",
      "type": "page",
      "source_file": "app/page.tsx",
      "has_layout": true,
      "has_dynamic_segments": false,
      "has_loading": false,
      "has_error_boundary": false
    }
  ],
  "api_routes": [
    {
      "path": "/api/health",
      "source_file": "app/api/health/route.ts"
    }
  ],
  "summary": {
    "total_pages": 0,
    "total_api_routes": 0,
    "dynamic_routes": 0,
    "route_groups": 0
  }
}
```

### Step 6: Create Output Directories

Ensure the run output directories exist:
```
mkdir -p {run_dir}/screenshots
mkdir -p {run_dir}/flows
mkdir -p {run_dir}/issues
```

Write the manifest to `{run_dir}/routes.json`.

## Output

The route manifest at `{run_dir}/routes.json`. Print a summary to the user:

```
Route Discovery Complete
========================
Project type: Next.js App Router
Pages found: 12
API routes found: 5
Dynamic routes: 3
Route groups: 1

Manifest written to {run_dir}/routes.json
```
