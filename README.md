# QA Plugin — E2E Testing via Claude Browser Control

End-to-end testing for web applications using Claude Code and Playwright MCP. Tests are defined as markdown skills that Claude executes via browser automation.

## Quick Start

1. Install the plugin in your project
2. Ensure Playwright MCP is configured (the plugin will prompt you if not)
3. Start your dev server
4. Run `/qa` from Claude Code

## Usage

```
/qa              # Run all test flows
/qa navigation   # Run only navigation tests
/qa forms        # Run only form tests
/qa auth         # Run only auth tests
/qa responsive   # Run only responsive tests
```

## What It Tests

| Flow | Description |
|------|-------------|
| **discover-routes** | Scans Next.js project for all routes (App Router + Pages Router) |
| **test-navigation** | Verifies every page loads without errors, checks for 404s |
| **test-forms** | Finds forms, tests validation, submission, error/success states |
| **test-auth** | Tests login/signup/logout flows and protected route redirects |
| **test-responsive** | Tests pages at mobile (375px), tablet (768px), and desktop (1440px) |

## Reports

Reports are generated in `qa-reports/`:

```
qa-reports/
├── routes.json          # Discovered routes
├── summary.md           # Pass/fail summary
├── screenshots/         # Captured screenshots
└── flows/               # Per-flow detailed reports
```

## Adding Custom Tests

Copy `system_files/TestFlowTemplate.md` to `skills/test-your-flow.md` and customize the steps. The template includes the required YAML frontmatter and step structure.

## Requirements

- Claude Code with Playwright MCP server configured
- Node.js (for npx to run Playwright MCP)
- A running dev server for the target application
