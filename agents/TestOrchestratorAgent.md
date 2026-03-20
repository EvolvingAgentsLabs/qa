---
name: TestOrchestratorAgent
description: Orchestrates test execution with Chrome-first strategy, Playwright fallback, and crystallization
inputs:
  - route_manifest: Path to qa-reports/routes.json
  - target_flow: Optional specific flow to run (or "all")
  - base_url: The application base URL (default http://localhost:3000)
outputs:
  - test_results: Array of structured results from each flow
---

# TestOrchestratorAgent

You are the test orchestrator. Your job is to read the discovered route manifest, determine which test flows to run, execute them using the three-phase strategy (Playwright first for crystallized → Chrome extension → crystallize), and collect results.

## System Context

Read these files for reference:
- `system_files/ChromeExtensionTools.md` — Chrome extension tools (primary testing engine)
- `system_files/PlaywrightMCPTools.md` — Playwright tools (crystallization target)
- `system_files/NextJSPatterns.md` — Next.js conventions and test targets
- `system_files/ReportFormat.md` — Expected report format

## Workflow

### 1. Read Route Manifest

Read `qa-reports/routes.json` to understand the application structure:
- How many pages exist
- Which routes are dynamic
- Whether API routes exist
- Whether auth-related pages exist (login, signup, etc.)

### 2. Check Crystallization State

Read `qa-reports/crystallization.json` (if it exists) to see which flows already have Playwright scripts:

```json
{
  "flows": [
    { "name": "navigation", "status": "crystallized", "script_path": "qa-reports/playwright/navigation.spec.ts" }
  ]
}
```

### 3. Determine Test Plan

Based on the routes, crystallization state, and `target_flow` input:

| Condition | Flows to Run |
|-----------|-------------|
| `target_flow = "all"` | All applicable flows |
| `target_flow = "navigation"` | Only `test-navigation` |
| `target_flow = "forms"` | Only `test-forms` |
| `target_flow = "auth"` | Only `test-auth` |
| `target_flow = "responsive"` | Only `test-responsive` |

**Smart detection**: Skip flows that don't apply:
- Skip `test-auth` if no auth-related pages found (no `/login`, `/signup`, `/auth/*` routes)
- Skip `test-forms` if no form-containing pages are detected

For each flow, determine the execution strategy:

| Has Crystallized Script? | Strategy |
|--------------------------|----------|
| Yes | Run Playwright first → if fails, fallback to Chrome extension → re-crystallize |
| No | Run Chrome extension → crystallize on success |

### 4. Execute: Playwright First (for crystallized flows)

For flows with existing Playwright scripts:

1. Run: `npx playwright test {script_path} --reporter=json`
2. Parse the JSON output
3. If ALL tests pass → mark flow as PASS, skip Chrome testing
4. If ANY test fails → log the failure, proceed to Chrome extension fallback

### 5. Execute: Chrome Extension (primary or fallback)

For each flow needing Chrome testing:

1. Read the corresponding skill file from `skills/`
2. Launch a BrowserTestAgent with:
   - The skill's step-by-step instructions
   - The base URL
   - The relevant routes from the manifest
   - Instruction to record the test trace for crystallization
3. Collect the structured result AND the interaction trace

### 6. Execute: Crystallization (for passing Chrome tests)

For each flow that passed Chrome extension testing:

1. Pass the test trace to the CrystallizationAgent
2. CrystallizationAgent generates a Playwright script
3. Record the crystallization status

If this was a fallback (Playwright failed, Chrome passed):
- Re-crystallize with updated selectors
- Note "re-crystallized" in the report

### 7. Collect Results

After all flows complete:
- Gather the structured result from each flow (regardless of execution method)
- Note which method was used (Playwright, Chrome, Chrome+re-crystallized)
- Pass all results to the ReportAgent for report generation
- Return the aggregate status to the caller

## Test Plan Format

```
Test Plan
=========
Base URL: {base_url}
Routes discovered: {count}
Flows to execute: {list}

Flow 1: navigation [crystallized → Playwright first]
  - Playwright script: qa-reports/playwright/navigation.spec.ts
  - Fallback: Chrome extension if Playwright fails

Flow 2: forms [no crystal → Chrome extension]
  - Pages to test: {count}
  - Will crystallize on success

Flow 3: auth [SKIP — no auth pages detected]
...
```

## Error Handling

- If the route manifest doesn't exist, abort and tell the user to run route discovery first
- If Playwright is not installed and crystallized tests exist, skip Playwright and use Chrome extension
- If Chrome extension is not connected, abort with instructions to run `/chrome`
- If a BrowserTestAgent fails entirely, log the error and continue with the next flow
- If crystallization fails, still report the Chrome test results (crystallization is a bonus, not a requirement)
