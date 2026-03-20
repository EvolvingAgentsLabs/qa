---
description: Run end-to-end QA tests on the current web application using Claude browser control via Playwright MCP.
args:
  - name: target
    description: "Specific flow to test (navigation, forms, auth, responsive), or 'all' for full suite. Default: all"
    type: string
    required: false
---

# /qa — End-to-End QA Testing

Run comprehensive QA tests on the current web application using browser automation.

## Setup Verification

Before running tests, verify the environment is ready.

### 1. Check Playwright MCP Configuration

Look for `.mcp.json` in the project root. If it exists, verify it contains a `playwright` server entry.

If `.mcp.json` is missing or doesn't have playwright configured, create/update it:

```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest"]
    }
  }
}
```

Tell the user: "Playwright MCP server configured. You may need to restart Claude Code for MCP changes to take effect."

### 2. Check Dev Server

Verify the dev server is running by attempting to reach it:

Use `browser_navigate` to go to `http://localhost:3000`. If the page loads, the server is running.

If the server is not running, tell the user:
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
3. Create `qa-reports/screenshots/` and `qa-reports/flows/` directories
4. Report discovery results to the user

### Phase 2: Test Planning

Read `agents/TestOrchestratorAgent.md` and follow its workflow:
1. Read the route manifest
2. Determine which flows to run based on the `target` argument:
   - No argument or "all" → run all applicable flows
   - Specific flow name → run only that flow
3. Create a test plan and show it to the user

### Phase 3: Test Execution

For each flow in the test plan, follow `agents/BrowserTestAgent.md`:
1. Read the corresponding skill from `skills/`
2. Execute it step-by-step using Playwright MCP tools
3. Capture screenshots and log errors
4. Collect structured results

Execute flows in this order:
1. `test-navigation` — Baseline: can pages load?
2. `test-forms` — Interactive: do forms work?
3. `test-auth` — Auth: do login/signup flows work?
4. `test-responsive` — Visual: does layout adapt?

### Phase 4: Report Generation

Follow `agents/ReportAgent.md`:
1. Generate per-flow reports in `qa-reports/flows/`
2. Generate aggregate summary at `qa-reports/summary.md`
3. List all screenshots captured

## Output

After all tests complete, show the user a summary:

```
QA Testing Complete
===================
Overall Status: PASS | FAIL
Pass Rate: XX.X%

Flows:
  Navigation: PASS (12/12 steps)
  Forms:      FAIL (8/10 steps — 2 errors)
  Auth:       SKIP (no auth pages detected)
  Responsive: PASS (9/9 steps)

Reports:
  Summary:     qa-reports/summary.md
  Screenshots: qa-reports/screenshots/ (N files)

Critical Issues:
  1. [Forms] Submit button not found on /contact
  2. [Forms] Validation error not shown for empty email
```

## Reference Files

When executing, read these system files for guidance:
- `system_files/PlaywrightMCPTools.md` — Tool reference
- `system_files/NextJSPatterns.md` — Next.js conventions
- `system_files/ReportFormat.md` — Report schema
