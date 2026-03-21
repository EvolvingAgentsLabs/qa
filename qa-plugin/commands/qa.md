---
description: Run end-to-end QA tests on the current web application using static code analysis, persona simulation, and Chrome extension with Playwright crystallization.
args:
  - name: target
    description: "Specific flow to test (navigation, forms, auth, responsive, personas, persona-admin, persona-user), or 'all' for full suite. Default: all"
    type: string
    required: false
---

# /qa — End-to-End QA Testing

Run comprehensive QA tests on the current web application. Analyzes source code for security and functional issues, identifies user personas from the codebase and simulates their journeys, then tests through the browser using Chrome extension, and crystallizes passing tests to Playwright for CI.

## Setup Verification

Before running tests, verify the environment is ready.

### 1. Check Chrome Extension

Verify that Chrome integration is active. Run `/chrome` to check status.

If Chrome is not connected:
```
Chrome extension is not connected. Please:
1. Install the Claude in Chrome extension from the Chrome Web Store
2. Run: /chrome
3. Then run /qa again
```

### 2. Check Dev Server

Verify the dev server is running. Use the Chrome extension to navigate to `http://localhost:3000`.

If the page doesn't load, tell the user:
```
Dev server is not running. Please start it first:
  npm run dev    (or yarn dev, pnpm dev)

Then run /qa again.
```

Do NOT start the dev server automatically — the user should control this.

### 3. Determine Base URL

Default: `http://localhost:3000`

If the user passed a URL argument or the project uses a different port, use that instead.

## Test Execution

### Phase 0: Load Assertion Baseline

Check for an existing assertion baseline at `qa-reports/baseline.json`:

1. If the file exists, load it and note:
   - Run number (this will be run N+1)
   - Total tracked assertions
   - Previous coverage score
   - Report to user:
   ```
   Assertion Baseline Loaded
   =========================
   Previous runs: 5
   Tracked assertions: 34
   Last coverage score: 100.0%
   ```

2. If the file doesn't exist, this is the first run:
   ```
   No assertion baseline found — this is the first run.
   A baseline will be created from this run's assertions.
   ```

The baseline will be passed to the TestOrchestratorAgent for incremental tracking.

### Phase 1: Route Discovery

Execute the `skills/discover-routes.md` skill:
1. Scan the project for Next.js routes (App Router and/or Pages Router)
2. Generate `qa-reports/routes.json`
3. Create `qa-reports/screenshots/`, `qa-reports/flows/`, and `qa-reports/playwright/` directories
4. Report discovery results to the user

### Phase 2: Static Code Analysis & Persona Identification

Read `agents/CodeAnalysisAgent.md` and follow its workflow:
1. Collect source files from the route manifest and project directories
2. Run security analysis following `skills/analyze-security.md` and `system_files/SecurityPatterns.md`
3. Run functional analysis following `skills/analyze-functional.md` and `system_files/FunctionalPatterns.md`
4. **Run persona analysis** following `skills/analyze-personas.md` and `system_files/PersonaSimulation.md`:
   - Detect user persona types from auth roles, route guards, UI conditionals, data models
   - Generate 3 persona instances per type with behavioral profiles (methodical, impatient, exploratory, etc.)
   - Generate journeys for each persona based on accessible routes and goals
   - Save to `qa-reports/personas.json`
5. Generate dynamic E2E scenarios for browser-testable findings
6. Save results to `qa-reports/code-analysis.json`
7. Report findings summary to the user:

```
Code Analysis Complete
======================
Files analyzed: 45

Security Findings:
  Critical: 1  |  High: 2  |  Medium: 0  |  Low: 0

Functional Findings:
  High: 2  |  Medium: 2  |  Low: 1

Dynamic E2E Scenarios Generated: 4

Personas Identified: 3 types, 9 instances
  admin: Maria Chen (methodical), Jake Torres (impatient), Priya Sharma (exploratory)
  editor: Sam Wilson (cautious), Alex Rivera (power_user), Jordan Lee (confused)
  viewer: Casey Smith (methodical), Dana Park (impatient), Riley Jones (exploratory)
```

### Phase 3: Test Planning

Read `agents/TestOrchestratorAgent.md` and follow its workflow:
1. Read the route manifest
2. Check for existing crystallized Playwright scripts in `qa-reports/playwright/`
3. **Incorporate code analysis findings**: receive `code_analysis_findings` and `dynamic_scenarios` from Phase 2
4. Route dynamic scenarios to appropriate flows (XSS → test-forms, auth bypass → test-auth, etc.)
5. **Incorporate persona data**: receive `persona_data` from Phase 2, add persona flows to the plan
6. Determine which flows to run based on the `target` argument
7. Create a test plan distinguishing:
   - Flows with crystallized tests → try Playwright first
   - Flows without crystallized tests → Chrome extension
   - Dynamic scenarios appended to each flow
   - Persona flows executed after standard flows

### Phase 4: Test Execution (Playwright-First for Crystallized Flows)

For flows that have crystallized Playwright scripts:

1. Run the Playwright script: `npx playwright test qa-reports/playwright/{flow}.spec.ts`
2. If Playwright **passes** → flow is green, record result, skip Chrome testing for this flow
3. If Playwright **fails** → fall back to Chrome extension testing (Phase 5)
4. Record which Playwright tests passed/failed for the report

### Phase 5: Test Execution (Chrome Extension)

For flows without crystallized tests, OR flows where Playwright failed:

Follow `agents/BrowserTestAgent.md`:
1. Read the corresponding skill from `skills/`
2. Execute it step-by-step using Claude Chrome extension tools
3. **Execute dynamic scenarios** for this flow (from code analysis Phase 2)
4. Capture screenshots and log errors
5. Record the interaction trace (actions, selectors, assertions)
6. Collect structured results with enriched failure data

Execute flows in this order:
1. `test-navigation` — Baseline: can pages load?
2. `test-forms` — Interactive: do forms work?
3. `test-auth` — Auth: do login/signup flows work?
4. `test-responsive` — Visual: does layout adapt?
5. `test-code-findings` — Dynamic scenarios that didn't map to a standard flow (if any)

### Phase 5b: Persona Flow Execution

After standard flows complete, execute persona test flows:

Follow `skills/test-persona.md` for each persona instance from `qa-reports/personas.json`:
1. For each persona type (admin, editor, viewer, etc.):
   - Execute all 3 instances for that type
   - Each instance uses its behavioral profile (methodical, impatient, exploratory, etc.)
   - Each follows its generated journey through accessible routes
2. Capture screenshots, console logs, and assertions per persona step
3. Record interaction traces for crystallization
4. Report persona results:

```
Persona Testing
================
admin-1 Maria Chen (methodical):   PASS (4/4 steps)
admin-2 Jake Torres (impatient):    FAIL (2/4 steps — form submitted before validation)
admin-3 Priya Sharma (exploratory): PASS (6/6 steps)
editor-1 Sam Wilson (cautious):     PASS (5/5 steps)
...

Key Insight: Impatient personas fail on forms lacking client-side validation
```

### Phase 6: Crystallization

For flows that passed Chrome extension testing:

Follow `agents/CrystallizationAgent.md`:
1. Analyze the test trace from the Chrome extension run
2. Stabilize selectors (prefer data-testid, ARIA roles over CSS paths)
3. Generate Playwright test script at `qa-reports/playwright/{flow}.spec.ts`
4. Record crystallization status in `qa-reports/crystallization.json`

If a flow was previously crystallized but Playwright failed and Chrome re-passed:
- Re-crystallize with updated selectors
- Note in the report that re-crystallization occurred

### Phase 7: Assertion Baseline Update

Follow `system_files/AssertionBaseline.md`:
1. Collect all fingerprinted assertions from every flow's BrowserTestAgent output
2. Add code analysis findings as assertions (fingerprint: `code-{finding_id}`)
3. Diff current assertions against the baseline (see TestOrchestratorAgent step 9)
4. Classify dropped assertions (regression vs. expected vs. resolved)
5. Calculate coverage score and drift percentage
6. Update `qa-reports/baseline.json` with new/updated/dropped assertions
7. Append run entry to baseline history

Report baseline update to user:
```
Assertion Baseline Updated
==========================
Run #6 | Assertions: 34 (+2 new, -0 dropped, ~1 changed)
Coverage Score: 100.0% (no drift)
Baseline: qa-reports/baseline.json
```

If regressions detected:
```
⚠ Assertion Baseline Updated
==============================
Run #6 | Assertions: 30 (+1 new, -5 dropped, ~0 changed)
Coverage Score: 88.2% (drift detected!)

DROPPED ASSERTIONS (regressions):
  - forms:step-3:element_visible:button[type=submit] — Submit button visibility check
  - forms:step-5:input_validation:email — Email format validation
  - ... (3 more)

These checks were previously passing but are no longer being tested.
Review qa-reports/summary.md for details.
```

### Phase 8: Report Generation

Follow `agents/ReportAgent.md`:
1. Generate code analysis report at `qa-reports/flows/code-analysis.md` using enriched bug format
2. Generate per-flow E2E reports in `qa-reports/flows/` using enriched bug format for all failures
3. Generate aggregate summary at `qa-reports/summary.md` with code analysis section and **coverage drift section**
4. Include crystallization status for each flow
5. Include **assertion baseline diff** with added/dropped/changed tables and coverage trend
6. List all screenshots captured
7. All issues (code analysis + E2E) use the enriched 5-section bug format from `system_files/EnrichedBugFormat.md`

## Output

After all tests complete, show the user a summary:

```
QA Testing Complete
===================
Overall Status: PASS | FAIL
Pass Rate: XX.X%
Run #6 | Coverage Score: 100.0%

Code Analysis:
  Security: 3 findings (1 critical, 2 medium)
  Functional: 5 findings (2 high, 3 low)
  Dynamic E2E scenarios: 4 generated, 3 passed, 1 failed

Flows:
  Navigation: PASS (12/12 steps + 1 dynamic scenario) [crystallized]
  Forms:      FAIL (8/10 steps + 2 dynamic scenarios — 1 failed) [chrome — not crystallized]
  Auth:       SKIP (no auth pages detected)
  Responsive: PASS (9/9 steps) [re-crystallized — selectors updated]

Personas (3 types, 9 instances):
  admin:  2/3 passed — Jake Torres (impatient) failed on form validation
  editor: 3/3 passed
  viewer: 3/3 passed
  Key insight: Impatient personas expose missing client-side validation

Assertion Baseline:
  Tracked assertions: 34 (+2 added, -0 dropped, ~1 changed)
  Coverage score: 100.0% (no drift from peak)
  Baseline file: qa-reports/baseline.json

Crystallization:
  Playwright scripts: qa-reports/playwright/ (3 flows)
  Dynamic data: 5 assertions use pattern matchers (uuid, timestamp)
  Run in CI: npx playwright test qa-reports/playwright/

Reports:
  Summary:       qa-reports/summary.md
  Code Analysis: qa-reports/flows/code-analysis.md
  Personas:      qa-reports/personas.json
  Baseline:      qa-reports/baseline.json
  Screenshots:   qa-reports/screenshots/ (N files)

Critical Issues:
  1. [SEC-001] Unsanitized HTML rendering in CommentSection.tsx:42
  2. [E2E-forms-002] Submit button not found on /contact
  3. [FUNC-001] Unguarded .map() on undefined in UserList.tsx:23
```

If coverage drift is detected, add a warning:
```
⚠ COVERAGE DRIFT DETECTED
  5 assertions dropped since run #4 (coverage: 85.3%)
  The test suite is checking for FEWER things than before.
  See "Coverage Drift" section in qa-reports/summary.md
```

## Reference Files

When executing, read these system files for guidance:
- `system_files/ChromeExtensionTools.md` — Chrome extension tool reference (primary)
- `system_files/PlaywrightMCPTools.md` — Playwright tool reference (crystallization target)
- `system_files/NextJSPatterns.md` — Next.js conventions
- `system_files/ReportFormat.md` — Report schema
- `system_files/SecurityPatterns.md` — Security vulnerability patterns
- `system_files/FunctionalPatterns.md` — Functional defect patterns
- `system_files/EnrichedBugFormat.md` — Required bug report format
- `system_files/AssertionBaseline.md` — Assertion baseline tracking and coverage drift
- `system_files/DynamicDataPatterns.md` — Dynamic data detection (UUIDs, timestamps, etc.)
- `system_files/PersonaSimulation.md` — Persona detection and simulation strategy
