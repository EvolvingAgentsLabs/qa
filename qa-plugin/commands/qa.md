---
description: Run end-to-end QA tests on the current web application using static code analysis, persona simulation, and Chrome extension with Playwright crystallization.
args:
  - name: target
    description: "Specific flow to test (navigation, forms, auth, responsive, accessibility, i18n, personas, persona-admin, persona-user), or 'all' for full suite. Default: all"
    type: string
    required: false
  - name: auth
    description: "Authentication config — 'browser' to use current browser session, or path to a JSON file with test credentials per role (e.g., qa-auth.json)"
    type: string
    required: false
  - name: base_url
    description: "Application base URL. Default: http://localhost:3000"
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

### 4. Load Authentication Configuration

If the `auth` argument is provided, load authentication config for testing authenticated flows:

**Option A: `--auth browser`** — Use the current browser session
- The Chrome extension shares the browser's login state
- If the user is already logged in, all authenticated pages are testable
- Best for manual testing where the user logs in once before running `/qa`

**Option B: `--auth qa-auth.json`** — Load test credentials from a JSON file
- Read the JSON file with credentials per role:
  ```json
  {
    "credentials": {
      "user": { "email": "test-user@example.com", "password": "TestUser123!" },
      "editor": { "email": "test-editor@example.com", "password": "TestEditor123!" },
      "admin": { "email": "test-admin@example.com", "password": "TestAdmin123!" }
    },
    "login_url": "/login",
    "login_selectors": {
      "email_input": "input[name='email']",
      "password_input": "input[name='password']",
      "submit_button": "button[type='submit']"
    }
  }
  ```
- This file should NOT be committed to git (add to `.gitignore`)
- Warn the user if the file contains plaintext passwords

**Option C: No `--auth` argument** — Unauthenticated testing only
- All flows test public pages
- Protected route tests verify redirect behavior
- Persona flows are limited to visitor personas and unauthenticated accessible routes
- Report notes: "Authenticated flows not tested — pass `--auth` to enable"

Pass the auth config to the TestOrchestratorAgent and BrowserTestAgents.

**Auto-detection**: If no `--auth` argument is provided but a previous run's `personas.json` exists (check `qa-reports/latest-run.json` → `{run_dir}/personas.json`) with `test_credentials` fields, prompt the user:
```
Personas with test credentials detected but no --auth config provided.
To test authenticated flows, run:
  /qa --auth browser       (use current browser session)
  /qa --auth qa-auth.json  (use credentials file)
Proceeding with unauthenticated testing only.
```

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

### Phase 0c: Agent Context Ingestion

Ingest project-level agent context to guide all subsequent phases.

#### Read AGENTS.md

Search for `AGENTS.md` in the project root. If found:
1. Parse testing constraints, project philosophy, known issues, and expert patterns
2. Report to user:
   ```
   Agent Context Loaded
   ====================
   AGENTS.md: Found (3 testing constraints, 2 expert patterns)
   Known Issues: 1 (will be excluded from new findings)
   ```

If not found:
```
No AGENTS.md found — using default analysis mode.
Tip: Add AGENTS.md to your project root to customize how the agent tests your app.
```

#### Detect Bundled Documentation

Check for Next.js bundled docs:
1. Read `{project_root}/node_modules/next/package.json` for version
2. Check for docs at `node_modules/next/docs/` or `.next/docs/`
3. Report:
   ```
   Next.js Version: 16.2.0
   Bundled Docs: Available (version-accurate API specs will be used)
   ```

#### Detect @vercel/next-browser

Check for `{project_root}/node_modules/@vercel/next-browser/package.json`:
```
@vercel/next-browser: Detected v1.0.0
  RSC inspection, hydration debugging, and perf profiling enabled
```

Pass all agent context to subsequent phases.

### Phase 0b: Create Run Directory

Create a timestamped run directory to hold all output for this run:

1. Generate a timestamp in `YYYY-MM-DD_HH-MM-SS` format (local time)
2. Create the run directory structure:
   ```
   mkdir -p qa-reports/runs/{timestamp}/screenshots
   mkdir -p qa-reports/runs/{timestamp}/flows
   mkdir -p qa-reports/runs/{timestamp}/issues
   ```
3. Set `run_dir = qa-reports/runs/{timestamp}`
4. Write an initial `{run_dir}/run-metadata.json`:
   ```json
   {
     "run_timestamp": "{timestamp}",
     "run_number": {N},
     "started_at": "{ISO timestamp}",
     "completed_at": null,
     "duration_seconds": null,
     "status": "running",
     "target": "{target argument}",
     "base_url": "{base_url}",
     "auth_mode": "{browser|credentials|unauthenticated}",
     "flows_executed": [],
     "total_issues": 0,
     "issues_by_severity": {},
     "coverage_score": null,
     "pass_rate": null
   }
   ```
5. Pass `run_dir` to all subsequent phases

Report to user:
```
Run Directory Created
=====================
Run #{N} → {run_dir}
```

### Phase 1: Route Discovery

Execute the `skills/discover-routes.md` skill with `run_dir`:
1. Scan the project for Next.js routes (App Router and/or Pages Router)
2. Generate `{run_dir}/routes.json`
3. Ensure `{run_dir}/screenshots/`, `{run_dir}/flows/`, `{run_dir}/issues/`, and `qa-reports/playwright/` directories exist
4. Report discovery results to the user

### Phase 2: Static Code Analysis, Optimization & Persona Identification

Read `agents/CodeAnalysisAgent.md` and follow its workflow:
1. **Apply agent context** from Phase 0c (AGENTS.md constraints, bundled docs, expert patterns)
2. Collect source files from the route manifest and project directories
3. Run security analysis following `skills/analyze-security.md` and `system_files/SecurityPatterns.md`
4. Run functional analysis following `skills/analyze-functional.md` and `system_files/FunctionalPatterns.md`
5. **Run optimization analysis** following `skills/optimize-nextjs.md` and `system_files/NextJSPatterns.md`:
   - Identify Partial Prerendering (PPR) opportunities
   - Detect suboptimal Server/Client Component boundaries
   - Find useActionState and advanced React pattern adoption opportunities
   - Assess T-Zone optimization potential
   - Check AGENTS.md compliance (if expert patterns defined)
6. **Run persona analysis** following `skills/analyze-personas.md` and `system_files/PersonaSimulation.md`:
   - Detect user persona types from auth roles, route guards, UI conditionals, data models
   - Generate 3 persona instances per type with behavioral profiles (methodical, impatient, exploratory, etc.)
   - Generate journeys for each persona based on accessible routes and goals
   - Save to `{run_dir}/personas.json`
7. Generate dynamic E2E scenarios for browser-testable findings
8. Save results to `{run_dir}/code-analysis.json`
9. Report findings summary to the user:

```
Code Analysis Complete
======================
Files analyzed: 45
Agent Context: AGENTS.md loaded (3 constraints, 2 expert patterns)
Next.js Version: 16.2.0 (bundled docs available)

Security Findings:
  Critical: 1  |  High: 2  |  Medium: 0  |  Low: 0

Functional Findings:
  High: 2  |  Medium: 2  |  Low: 1

Optimization Findings:
  High: 1  |  Medium: 2  |  Low: 0
  PPR opportunities: 2 | Component boundaries: 1 | Pattern adoption: 2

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
3. `test-auth` — Auth: do login/signup flows work? (uses auth config if provided)
4. `test-responsive` — Visual: does layout adapt?
5. `test-accessibility` — Compliance: WCAG 2.1 AA checks (keyboard nav, ARIA, contrast, headings)
6. `test-i18n` — Internationalization: language switching, translated content, RTL support
7. `test-code-findings` — Dynamic scenarios that didn't map to a standard flow (if any)

### Phase 5b: Persona Flow Execution (MANDATORY)

After standard flows complete, execute persona test flows. **This phase is NOT optional** — persona testing is a core part of the QA suite. If no personas were generated (unlikely), skip with a note.

**Authentication handling for persona flows**:
- If `--auth browser` was passed: Use the current browser session. Log out and re-login as each persona role before their journey.
- If `--auth qa-auth.json` was passed: For each persona, log in with the matching role credentials from the auth config file before executing the journey.
- If no `--auth` was passed: Execute visitor personas fully. For authenticated personas, execute only their unauthenticated-accessible steps and mark auth-required steps as `skipped_no_auth` (NOT failed).

**Minimum execution**: Always execute at least:
1. All **visitor** persona instances (no auth needed)
2. The **methodical** instance of each authenticated role (if auth config provided)
3. At least 1 persona per detected role type

Follow `skills/test-persona.md` for each persona instance from `{run_dir}/personas.json`:
1. For each persona type (admin, editor, user, visitor, etc.):
   - Execute all 3 instances for that type (or available instances if auth limits)
   - Each instance uses its behavioral profile (methodical, impatient, exploratory, etc.)
   - Each follows its generated journey through accessible routes
   - **Auth-required personas without credentials**: Execute public-route steps, skip protected steps with clear classification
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
Review {run_dir}/summary.md for details.
```

### Phase 8: Report Generation

Follow `agents/ReportAgent.md` with `run_dir`:
1. Generate code analysis report at `{run_dir}/flows/code-analysis.md` using enriched bug format
2. Generate per-flow E2E reports in `{run_dir}/flows/` using enriched bug format for all failures
3. Generate aggregate summary at `{run_dir}/summary.md` with code analysis section and **coverage drift section**
4. Include crystallization status for each flow
5. Include **assertion baseline diff** with added/dropped/changed tables and coverage trend
6. **Generate individual issue files** at `{run_dir}/issues/{ID}.md` (see `system_files/IssueFileFormat.md`) and `{run_dir}/issues/INDEX.md`
7. List all screenshots captured
8. All issues (code analysis + E2E) use the enriched 5-section bug format from `system_files/EnrichedBugFormat.md`

### Phase 9: Finalize Run

After all phases complete:

1. Update `{run_dir}/run-metadata.json` with final metrics:
   ```json
   {
     "completed_at": "{ISO timestamp}",
     "duration_seconds": {total},
     "status": "pass|fail|partial",
     "flows_executed": ["navigation", "forms", ...],
     "total_issues": {count},
     "issues_by_severity": { "critical": 1, "high": 4, "medium": 3, "low": 2 },
     "coverage_score": 100.0,
     "pass_rate": 93.5
   }
   ```

2. Write `qa-reports/latest-run.json`:
   ```json
   {
     "latest_run": "{timestamp}",
     "run_dir": "qa-reports/runs/{timestamp}",
     "run_number": {N},
     "completed_at": "{ISO timestamp}",
     "status": "pass|fail|partial"
   }
   ```

## Output

After all tests complete, show the user a summary:

```
QA Testing Complete
===================
Overall Status: PASS | FAIL
Pass Rate: XX.X%
Run #6 | Coverage Score: 100.0%
Auth Mode: browser | credentials file | unauthenticated
Agent Context: AGENTS.md loaded | Next.js 16.2.0 | @vercel/next-browser active

Code Analysis:
  Security: 3 findings (1 critical, 2 medium)
  Functional: 5 findings (2 high, 3 low)
  Dynamic E2E scenarios: 4 generated, 3 passed, 1 failed
  Cross-validated: 2 static findings confirmed via E2E

Optimization:
  PPR opportunities: 2 pages (dashboard, profile)
  Component boundaries: 1 unnecessary Client Component
  React patterns: 2 forms could use useActionState
  Agent readiness: 4/5 (missing @vercel/next-browser)

Flows:
  Navigation:    PASS (12/12 steps + 1 dynamic scenario) [crystallized]
  Forms:         FAIL (8/10 steps + 2 dynamic scenarios — 1 failed) [partially crystallized]
  Auth:          PASS (7/8 steps — 1 skipped: OAuth) [chrome + @vercel/next-browser]
  Responsive:    PASS (9/9 steps) [re-crystallized — selectors updated]
  Accessibility: PARTIAL (15/18 checks — 3 contrast failures) [chrome]
  i18n:          PASS (8/8 — EN/ES verified) [chrome]

Personas (3 types, 9 instances):
  admin:   2/3 passed — Jake Torres (impatient) failed on form validation
  editor:  3/3 passed
  visitor: 3/3 passed
  Key insight: Impatient personas expose missing client-side validation

Failure Classification:
  Application bugs: 3
  Test infrastructure issues: 1 (auth provider reset-password config)
  Skipped (no auth): 2 steps

Assertion Baseline:
  Tracked assertions: 42 (+8 added, -0 dropped, ~1 changed)
  Coverage score: 100.0% (no drift from peak)
  Baseline file: qa-reports/baseline.json

Crystallization:
  Playwright scripts: qa-reports/playwright/ (4 flows, 1 partial)
  Dynamic data: 5 assertions use pattern matchers (uuid, timestamp)
  Run in CI: npx playwright test qa-reports/playwright/

Reports:
  Run Directory:  {run_dir}/
  Summary:        {run_dir}/summary.md
  Issue Index:    {run_dir}/issues/INDEX.md
  Issue Files:    {run_dir}/issues/ (N files)
  Code Analysis:  {run_dir}/flows/code-analysis.md
  Optimization:   {run_dir}/flows/optimization.md
  Accessibility:  {run_dir}/flows/accessibility.md
  i18n:           {run_dir}/flows/i18n.md
  Personas:       {run_dir}/personas.json
  Baseline:       qa-reports/baseline.json (persistent)
  Screenshots:    {run_dir}/screenshots/ (N files)

Critical Issues:
  1. [SEC-001] Unsanitized HTML rendering in CommentSection.tsx:42 (confirmed via E2E)
  2. [E2E-forms-002] Submit button not found on /contact
  3. [FUNC-001] Unguarded .map() on undefined in UserList.tsx:23
  4. [A11Y-001] 3 color contrast failures on login page (WCAG 2.1 AA)

Expert Optimizations:
  1. [OPT-001] /dashboard could use PPR — static shell in 0ms vs 800ms current TTFB
  2. [OPT-003] ContactForm should use useActionState for progressive enhancement
  3. [OPT-005] Sidebar component is Client Component but uses no interactivity
```

If coverage drift is detected, add a warning:
```
⚠ COVERAGE DRIFT DETECTED
  5 assertions dropped since run #4 (coverage: 85.3%)
  The test suite is checking for FEWER things than before.
  See "Coverage Drift" section in {run_dir}/summary.md
```

## Reference Files

When executing, read these system files for guidance:
- `system_files/ChromeExtensionTools.md` — Chrome extension + @vercel/next-browser tool reference (primary)
- `system_files/PlaywrightMCPTools.md` — Playwright tool reference (crystallization target)
- `system_files/NextJSPatterns.md` — Next.js conventions, agent-native patterns, and optimization targets
- `system_files/ReportFormat.md` — Report schema
- `system_files/SecurityPatterns.md` — Security vulnerability patterns
- `system_files/FunctionalPatterns.md` — Functional defect patterns
- `system_files/EnrichedBugFormat.md` — Required bug report format
- `system_files/AssertionBaseline.md` — Assertion baseline tracking and coverage drift
- `system_files/DynamicDataPatterns.md` — Dynamic data detection (UUIDs, timestamps, etc.)
- `system_files/PersonaSimulation.md` — Persona detection and simulation strategy
- `system_files/IssueFileFormat.md` — Individual issue file template and INDEX.md schema
- `skills/optimize-nextjs.md` — Next.js optimization analysis (PPR, RSC, useActionState, T-Zone)
