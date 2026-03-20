---
description: Run end-to-end QA tests on the current web application using Claude Chrome extension with Playwright crystallization.
args:
  - name: target
    description: "Specific flow to test (navigation, forms, auth, responsive), or 'all' for full suite. Default: all"
    type: string
    required: false
---

# /qa — End-to-End QA Testing

Run comprehensive QA tests on the current web application. Uses Chrome extension for intelligent testing, then crystallizes passing tests to Playwright for CI.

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

### Phase 1: Route Discovery

Execute the `skills/discover-routes.md` skill:
1. Scan the project for Next.js routes (App Router and/or Pages Router)
2. Generate `qa-reports/routes.json`
3. Create `qa-reports/screenshots/`, `qa-reports/flows/`, and `qa-reports/playwright/` directories
4. Report discovery results to the user

### Phase 2: Test Planning

Read `agents/TestOrchestratorAgent.md` and follow its workflow:
1. Read the route manifest
2. Check for existing crystallized Playwright scripts in `qa-reports/playwright/`
3. Determine which flows to run based on the `target` argument
4. Create a test plan distinguishing:
   - Flows with crystallized tests → try Playwright first
   - Flows without crystallized tests → Chrome extension

### Phase 3: Test Execution (Playwright-First for Crystallized Flows)

For flows that have crystallized Playwright scripts:

1. Run the Playwright script: `npx playwright test qa-reports/playwright/{flow}.spec.ts`
2. If Playwright **passes** → flow is green, record result, skip Chrome testing for this flow
3. If Playwright **fails** → fall back to Chrome extension testing (Phase 4)
4. Record which Playwright tests passed/failed for the report

### Phase 4: Test Execution (Chrome Extension)

For flows without crystallized tests, OR flows where Playwright failed:

Follow `agents/BrowserTestAgent.md`:
1. Read the corresponding skill from `skills/`
2. Execute it step-by-step using Claude Chrome extension tools
3. Capture screenshots and log errors
4. Record the interaction trace (actions, selectors, assertions)
5. Collect structured results

Execute flows in this order:
1. `test-navigation` — Baseline: can pages load?
2. `test-forms` — Interactive: do forms work?
3. `test-auth` — Auth: do login/signup flows work?
4. `test-responsive` — Visual: does layout adapt?

### Phase 5: Crystallization

For flows that passed Chrome extension testing:

Follow `agents/CrystallizationAgent.md`:
1. Analyze the test trace from the Chrome extension run
2. Stabilize selectors (prefer data-testid, ARIA roles over CSS paths)
3. Generate Playwright test script at `qa-reports/playwright/{flow}.spec.ts`
4. Record crystallization status in `qa-reports/crystallization.json`

If a flow was previously crystallized but Playwright failed and Chrome re-passed:
- Re-crystallize with updated selectors
- Note in the report that re-crystallization occurred

### Phase 6: Report Generation

Follow `agents/ReportAgent.md`:
1. Generate per-flow reports in `qa-reports/flows/`
2. Generate aggregate summary at `qa-reports/summary.md`
3. Include crystallization status for each flow
4. List all screenshots captured

## Output

After all tests complete, show the user a summary:

```
QA Testing Complete
===================
Overall Status: PASS | FAIL
Pass Rate: XX.X%

Flows:
  Navigation: PASS (12/12 steps) [crystallized]
  Forms:      FAIL (8/10 steps — 2 errors) [chrome — not crystallized]
  Auth:       SKIP (no auth pages detected)
  Responsive: PASS (9/9 steps) [re-crystallized — selectors updated]

Crystallization:
  Playwright scripts: qa-reports/playwright/ (3 flows)
  Run in CI: npx playwright test qa-reports/playwright/

Reports:
  Summary:     qa-reports/summary.md
  Screenshots: qa-reports/screenshots/ (N files)

Critical Issues:
  1. [Forms] Submit button not found on /contact
  2. [Forms] Validation error not shown for empty email
```

## Reference Files

When executing, read these system files for guidance:
- `system_files/ChromeExtensionTools.md` — Chrome extension tool reference (primary)
- `system_files/PlaywrightMCPTools.md` — Playwright tool reference (crystallization target)
- `system_files/NextJSPatterns.md` — Next.js conventions
- `system_files/ReportFormat.md` — Report schema
