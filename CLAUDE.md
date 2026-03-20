# QA Plugin — Claude Code Instructions

## Overview

This plugin provides end-to-end testing for web applications using Claude's browser control via Playwright MCP. Each test flow is a markdown skill that instructs Claude how to test specific functionality.

## Prerequisites

### Playwright MCP Server

The target project must have a `.mcp.json` file configuring the Playwright MCP server. If missing, create it:

```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest"],
      "env": {
        "DISPLAY": ":1"
      }
    }
  }
}
```

For headed mode (visible browser), use:
```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest", "--headless=false"]
    }
  }
}
```

### Dev Server

The application's dev server must be running before tests execute. The plugin checks for a server on `localhost:3000` by default. If using a different port, pass it as an argument.

## Conventions

### Report Output

All test reports are written to `qa-reports/` in the project root:
- `qa-reports/routes.json` — Discovered route manifest
- `qa-reports/summary.md` — Aggregate pass/fail summary
- `qa-reports/screenshots/` — All captured screenshots
- `qa-reports/flows/` — Per-flow detailed reports

### Test Flow Execution

When executing test flows:
1. Always take a `browser_snapshot` after navigation to verify DOM state
2. Always check `browser_console_messages` for JavaScript errors after page loads
3. Capture `browser_take_screenshot` on any assertion failure
4. Use descriptive screenshot names: `{flow}-{page}-{step}.png`
5. Log all errors with selector context and page URL

### Adding Custom Test Flows

Use `system_files/TestFlowTemplate.md` as a starting point. Create new skills in `skills/` following the same YAML frontmatter + step-by-step pattern.

### Error Handling

- If a page fails to load, log the error and continue to the next page
- If a selector is not found, wait up to 5 seconds before marking as failure
- If the dev server is not running, abort with a clear error message
- Never let a single test failure stop the entire suite
