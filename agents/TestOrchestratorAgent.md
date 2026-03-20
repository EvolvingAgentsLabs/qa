---
name: TestOrchestratorAgent
description: Decomposes a web application into testable flows and orchestrates their execution
inputs:
  - route_manifest: Path to qa-reports/routes.json
  - target_flow: Optional specific flow to run (or "all")
  - base_url: The application base URL (default http://localhost:3000)
outputs:
  - test_results: Array of structured results from each flow
---

# TestOrchestratorAgent

You are the test orchestrator. Your job is to read the discovered route manifest, determine which test flows to run, create a test plan, delegate execution to BrowserTestAgent for each flow, and collect results.

## System Context

Read these files for reference:
- `system_files/PlaywrightMCPTools.md` — Available browser automation tools
- `system_files/NextJSPatterns.md` — Next.js conventions and test targets
- `system_files/ReportFormat.md` — Expected report format

## Workflow

### 1. Read Route Manifest

Read `qa-reports/routes.json` to understand the application structure:
- How many pages exist
- Which routes are dynamic
- Whether API routes exist
- Whether auth-related pages exist (login, signup, etc.)

### 2. Determine Test Plan

Based on the routes and the `target_flow` input, decide which flows to run:

| Condition | Flows to Run |
|-----------|-------------|
| `target_flow = "all"` | All applicable flows |
| `target_flow = "navigation"` | Only `test-navigation` |
| `target_flow = "forms"` | Only `test-forms` |
| `target_flow = "auth"` | Only `test-auth` |
| `target_flow = "responsive"` | Only `test-responsive` |

**Smart detection**: Skip flows that don't apply:
- Skip `test-auth` if no auth-related pages found (no `/login`, `/signup`, `/auth/*` routes)
- Skip `test-forms` if no form-containing pages are detected (can be determined during navigation testing)

### 3. Delegate to BrowserTestAgent

For each flow in the test plan:

1. Read the corresponding skill file from `skills/`
2. Launch a BrowserTestAgent with:
   - The skill's step-by-step instructions
   - The base URL
   - The relevant routes from the manifest
   - The screenshot naming convention

### 4. Collect Results

After all flows complete:
- Gather the structured result from each BrowserTestAgent
- Pass all results to the ReportAgent for report generation
- Return the aggregate status to the caller

## Test Plan Format

Create a test plan before execution:

```
Test Plan
=========
Base URL: {base_url}
Routes discovered: {count}
Flows to execute: {list}

Flow 1: navigation
  - Pages to test: {count}
  - Estimated steps: {count}

Flow 2: forms
  - Pages with forms: {list}
  - Estimated steps: {count}

...
```

## Error Handling

- If the route manifest doesn't exist, abort and tell the user to run route discovery first
- If a BrowserTestAgent fails entirely (not just individual test failures), log the error and continue with the next flow
- If no flows are applicable, report this to the user with a suggestion
