---
name: analyze-security
description: Static security analysis of application source code
category: code-analysis
chrome_tools: []
crystallizable: false
triggers:
  - code-analysis phase
---

# Skill: Security Analysis

Analyze application source code for security vulnerabilities. Follow the patterns defined in `system_files/SecurityPatterns.md`.

## Inputs

- `routes_manifest`: Parsed `qa-reports/routes.json` with source file paths
- `source_dirs`: Directories to scan (e.g., `lib/`, `src/`, `components/`, `utils/`, `app/`, `pages/`)

## Steps

### Step 1: Identify Source Files

1. Read `qa-reports/routes.json` and collect all `source_file` paths from routes and API routes
2. Glob for additional source files:
   - `lib/**/*.{ts,tsx,js,jsx}`
   - `src/**/*.{ts,tsx,js,jsx}`
   - `components/**/*.{ts,tsx,js,jsx}`
   - `utils/**/*.{ts,tsx,js,jsx}`
   - `app/**/*.{ts,tsx,js,jsx}` (includes API routes, server actions, middleware)
   - `pages/**/*.{ts,tsx,js,jsx}` (Pages Router)
3. Deduplicate the file list
4. Exclude: `node_modules/`, `.next/`, `__tests__/`, `*.test.*`, `*.spec.*`, `*.d.ts`

### Step 2: Scan for Hardcoded Secrets

For each source file, search for:
- API keys, tokens, passwords assigned as string literals
- AWS access keys (`AKIAI...`)
- Cloud provider credentials
- Database connection strings with embedded passwords
- Private keys or certificates

**For each match**:
1. Verify it's a real secret (not a reference to `process.env.*`, not a placeholder)
2. Record finding with severity `critical`
3. No dynamic E2E scenario (server-side issue)

### Step 3: Scan for XSS Vulnerabilities

Search for:
- `dangerouslySetInnerHTML` — check if input is sanitized
- `innerHTML` assignments — check if in client-side code
- `document.write()` — almost always dangerous
- `eval()` or `new Function()` with dynamic input

**For each match**:
1. Trace the input source — does it come from user input, URL params, API response?
2. Check for sanitization (DOMPurify, sanitize-html, escaped output)
3. If unsanitized user input → severity `high`, generate dynamic E2E scenario
4. If sanitized → note as false positive, do not record

### Step 4: Scan for Injection Vulnerabilities

Search for:
- Raw SQL queries with string interpolation
- Prisma `.$queryRaw` or `.$executeRaw` with template literals containing user input
- MongoDB queries with user-controlled operators
- `child_process.exec()` with concatenated user input

**For each match**:
1. Check if parameterized queries are used
2. Check if input is validated/sanitized before query
3. If raw query with user input → severity `critical`
4. Dynamic E2E scenario only if input comes from a form or URL param

### Step 5: Scan for Auth/Authorization Issues

Search for:
- API route handlers without authentication checks
- Missing or incomplete `middleware.ts` (not covering protected routes)
- JWT or session tokens stored in localStorage
- Protected pages without server-side auth verification

**For each match**:
1. Check if auth is handled by middleware, higher-order function, or in-handler check
2. Check if the route handles sensitive operations (data mutation, admin functions)
3. Public-read API routes without auth → acceptable, don't flag
4. Data-mutating API routes without auth → severity `high`, generate dynamic E2E scenario

### Step 6: Scan for Insecure API Patterns

Search for:
- CORS configured with wildcard `*`
- API routes accessing `req.body` properties without validation
- Sensitive data in GET query parameters
- Missing rate limiting on authentication endpoints
- Verbose error messages exposing internal details

**For each match**:
1. Assess impact based on what data/operations the API handles
2. CORS wildcard on public API → `low`; on authenticated API → `high`
3. No input validation on data-mutating route → `medium`

### Step 7: Scan for Next.js-Specific Issues

Search for:
- Server Actions (`"use server"`) without input validation
- Server Components directly accessing database without auth checks
- Client Components importing server-only modules
- Environment variables exposed to client (not prefixed with `NEXT_PUBLIC_`)

**For each match**:
1. Check if Server Actions validate with Zod or similar
2. Check if Server Components verify session before data access
3. Private env vars in client code → severity `critical`

### Step 8: Compile Results

Produce a structured array of security findings:

```json
[
  {
    "id": "SEC-001",
    "severity": "high",
    "category": "xss",
    "title": "...",
    "file": "...",
    "line": 42,
    "code_snippet": "...",
    "explanation": "...",
    "dynamic_scenario": { ... } | null
  }
]
```

Assign sequential IDs: `SEC-001`, `SEC-002`, etc.

## Output

Return the array of findings to the CodeAnalysisAgent for aggregation.
