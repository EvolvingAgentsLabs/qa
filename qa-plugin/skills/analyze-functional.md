---
name: analyze-functional
description: Static functional defect analysis of application source code
category: code-analysis
chrome_tools: []
crystallizable: false
triggers:
  - code-analysis phase
---

# Skill: Functional Analysis

Analyze application source code for functional defects. Follow the patterns defined in `system_files/FunctionalPatterns.md`.

## Inputs

- `routes_manifest`: Parsed `qa-reports/routes.json` with source file paths
- `source_dirs`: Directories to scan (e.g., `lib/`, `src/`, `components/`, `utils/`, `app/`, `pages/`)

## Steps

### Step 1: Identify Source Files

Use the same file list as security analysis (shared from CodeAnalysisAgent):
- All source files from `qa-reports/routes.json`
- All `.ts`, `.tsx`, `.js`, `.jsx` files from `lib/`, `src/`, `components/`, `utils/`, `app/`, `pages/`
- Exclude: `node_modules/`, `.next/`, `__tests__/`, `*.test.*`, `*.spec.*`, `*.d.ts`

### Step 2: Scan for Null/Undefined Reference Risks

For each source file, search for:
- `.map()`, `.filter()`, `.reduce()`, `.forEach()` on variables that may be undefined
- Destructuring from context, props, or API responses without defaults
- Non-null assertions (`!.`) on potentially null values
- Optional chaining ending in method calls that could mask errors

**For each match**:
1. Trace the variable — is it from state, props, API fetch, context?
2. Check if there's a null guard (`if (!x) return`, `x ?? default`, `x || default`)
3. Check if TypeScript strict mode would catch this
4. If unguarded and source is async/external → severity `high`, generate dynamic E2E scenario
5. If guarded or source is always defined → skip

### Step 3: Scan for Unhandled Errors

Search for:
- `await` calls without `try/catch`
- `fetch()` without error handling (no `.catch()`, no surrounding `try/catch`)
- `.then()` chains without `.catch()`
- Components that fetch data without React Error Boundaries
- `throw new Error` — check if caught by a caller

**For each match**:
1. Is the async call in a try/catch or does the caller handle errors?
2. Is there a React Error Boundary wrapping the component tree?
3. Does the fetch check `response.ok` before parsing JSON?
4. If completely unhandled → severity `high`
5. If partially handled (e.g., catch but no user feedback) → severity `medium`
6. Generate dynamic E2E scenario if the fetch is triggered by user navigation

### Step 4: Scan for Race Conditions

Search for:
- State updates using stale closures: `setState(stateVar + 1)` instead of `setState(prev => prev + 1)`
- `useEffect` with `fetch` but no AbortController or cleanup
- Multiple `setState` calls in the same async handler without batching
- Concurrent fetch requests writing to shared mutable state

**For each match**:
1. Is the state update in a rapid-fire context (click handler, form input)?
2. Could the component unmount during the async operation?
3. Are there dependent state updates that could go out of sync?
4. Severity: `medium` for most race conditions, `high` if affects data integrity
5. Dynamic E2E scenario: rapid-click test or navigation during loading

### Step 5: Scan for Missing Validation

Search for:
- Form `onSubmit` handlers that don't validate before submission
- API route handlers accessing `req.body.*` without schema validation
- Server Actions accessing `formData.get()` without type/format checks
- File upload handlers without type or size validation

**For each match**:
1. Is there client-side validation (Zod, Yup, manual checks)?
2. Is there server-side validation (even if client-side exists)?
3. For API routes: is the data used for database operations?
4. No validation on data-mutating operations → severity `medium`
5. Generate dynamic E2E scenario: submit form with invalid/empty data

### Step 6: Scan for React Anti-Patterns

Search for:
- Array index used as `key` prop in `.map()` rendering
- `Math.random()` or `Date.now()` as `key` prop
- `useEffect` with missing dependency array
- `useEffect` with empty deps `[]` but references changing values
- State updates inside `useEffect` that could cause infinite loops
- Conditional hook calls (hooks inside `if` blocks or early returns)

**For each match**:
1. Index-as-key: does the list get reordered, filtered, or items deleted? If so → `medium`
2. Missing deps: does the effect behave differently than intended? → `medium`
3. Infinite loop risk: does `useEffect` set state that's in its own deps? → `high`
4. Conditional hooks: always `high` (violates Rules of Hooks, can crash)
5. Dynamic E2E scenario only for issues that cause visible bugs

### Step 7: Scan for Dead Code

Search for:
- Exported functions/components never imported by any other file
- Code after `return` statements
- Impossible conditions (`if (false)`, `if (typeof x === 'undefined' && x.prop)`)
- Unused imports (check if IDE/linter already catches these)

**For each match**:
1. Verify the export is truly unused (grep for imports across the project)
2. Severity: `low` for all dead code
3. No dynamic E2E scenario (dead code doesn't affect runtime)

### Step 8: Compile Results

Produce a structured array of functional findings:

```json
[
  {
    "id": "FUNC-001",
    "severity": "high",
    "category": "null_reference",
    "title": "...",
    "file": "...",
    "line": 23,
    "code_snippet": "...",
    "explanation": "...",
    "dynamic_scenario": { ... } | null
  }
]
```

Assign sequential IDs: `FUNC-001`, `FUNC-002`, etc.

## Output

Return the array of findings to the CodeAnalysisAgent for aggregation.
