# QA Plugin — Claude Code Instructions

## Overview

This plugin provides end-to-end testing for web applications using a **four-phase architecture**:

1. **Static Code Analysis** — Claude analyzes application source code for security vulnerabilities and functional defects, generating dynamic E2E scenarios for browser-testable findings
2. **Chrome Extension (Primary)** — Claude tests pages using the Claude in Chrome extension for intelligent, adaptive exploration, including dynamic scenarios from code analysis
3. **Crystallization** — Successful Chrome tests are analyzed and converted to Playwright scripts for repeatable CI automation
4. **Fallback Loop** — If crystallized Playwright tests fail (e.g., page was updated), Claude re-tests with the Chrome extension and re-crystallizes

## Prerequisites

### Claude in Chrome Extension (Required)

The primary testing engine. Install from:
- [Chrome Web Store](https://chromewebstore.google.com/detail/claude/fcoeoabgfenejglbffodgkkbkcdhcgfn) (v1.0.36+)
- Works with Google Chrome and Microsoft Edge

Enable in Claude Code:
```bash
claude --chrome        # Start with Chrome flag
# or
/chrome                # Enable from within a session
```

### Playwright (Optional — for Crystallization)

Only needed if you want to crystallize tests for CI/CD. The plugin handles this automatically when crystallizing.

If you want to run crystallized tests manually:
```bash
npm install -D @playwright/test
npx playwright install
```

### Dev Server

The application's dev server must be running before tests execute. The plugin checks for a server on `localhost:3000` by default. If using a different port, pass it as an argument.

## Four-Phase Architecture

### Phase 1: Static Code Analysis

Claude reads application source code and analyzes for:
- **Security vulnerabilities**: XSS, injection, auth bypass, hardcoded secrets, insecure API patterns
- **Functional defects**: null references, unhandled errors, race conditions, missing validation, React anti-patterns

For each browser-testable finding, a **dynamic E2E scenario** is generated and routed to the appropriate test flow (forms, navigation, auth). These scenarios are executed alongside standard E2E tests.

### Phase 2: Chrome Extension Testing (Exploratory)

Claude uses the Chrome extension to browse your app like a real user:
- Navigates pages, clicks elements, fills forms
- Sees the actual rendered page (not just DOM snapshots)
- Shares your browser's login state — test authenticated pages naturally
- Adapts when UI changes — Claude "sees" the page and adjusts
- Captures screenshots and console logs as evidence
- Executes dynamic scenarios from code analysis

**Why Chrome first?** Chrome extension tests are resilient to UI changes because Claude uses visual understanding and natural language element descriptions rather than brittle CSS selectors.

### Phase 3: Crystallization (Playwright Codegen)

After a Chrome test passes, the CrystallizationAgent analyzes the test trace and generates a Playwright script:
- Maps text-based element descriptions to stable selectors (`data-testid`, ARIA roles)
- Converts navigation and interaction steps to Playwright API calls
- Preserves assertions and screenshot capture points
- Saves scripts to `qa-reports/playwright/`

**Why crystallize?** Playwright scripts run headlessly in CI/CD without Claude. They're fast, deterministic, and free.

### Phase 4: Fallback Loop

When running subsequent QA passes:
1. Check if crystallized Playwright tests exist for a flow
2. Run the Playwright script first (fast, no Claude needed)
3. If Playwright passes → flow is green, move on
4. If Playwright fails → fall back to Chrome extension re-test
5. If Chrome extension passes → re-crystallize with updated selectors
6. If Chrome extension also fails → genuine regression, report it

## Conventions

### Report Output

All test reports are written to `qa-reports/` in the project root:
- `qa-reports/routes.json` — Discovered route manifest
- `qa-reports/code-analysis.json` — Structured code analysis findings
- `qa-reports/summary.md` — Aggregate pass/fail summary
- `qa-reports/screenshots/` — All captured screenshots
- `qa-reports/flows/` — Per-flow detailed reports
- `qa-reports/flows/code-analysis.md` — Code analysis detailed report with enriched bug format
- `qa-reports/playwright/` — Crystallized Playwright scripts
- `qa-reports/crystallization.json` — Crystallization status manifest

### Code Analysis Output

The CodeAnalysisAgent produces:
- `qa-reports/code-analysis.json` — Structured findings (security + functional) with dynamic scenarios
- `qa-reports/flows/code-analysis.md` — Human-readable report using enriched bug format

### Enriched Bug Format

ALL issues — whether from code analysis or E2E testing — use the enriched 5-section bug format defined in `system_files/EnrichedBugFormat.md`:
1. **Steps to Reproduce** — How to trigger or observe the issue
2. **Evidence** — Code snippet, screenshot, or console log
3. **Technical Analysis** — Root cause explanation
4. **Remediation** — Specific fix with before/after code
5. **Verification Steps** — How to confirm the fix

### Test Flow Execution (Chrome Extension)

When executing test flows via Chrome extension:
1. Always take a `screenshot` after navigation to verify visual state
2. Always check `get_console_logs` for JavaScript errors after page loads
3. Capture `screenshot` on any assertion failure
4. Use descriptive screenshot names: `{flow}-{page}-{step}.png`
5. Log all errors with element context and page URL
6. Record the interaction trace for crystallization
7. Execute dynamic scenarios from code analysis after standard skill steps

### Adding Custom Test Flows

Use `system_files/TestFlowTemplate.md` as a starting point. Create new skills in `skills/` following the same YAML frontmatter + step-by-step pattern.

### Error Handling

- If a page fails to load, log the error and continue to the next page
- If an element is not found, describe what was expected and capture a screenshot
- If the dev server is not running, abort with a clear error message
- Never let a single test failure stop the entire suite
- If Chrome extension disconnects, prompt user to run `/chrome` to reconnect
