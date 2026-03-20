# QA Plugin — E2E Testing via Claude Browser Control

End-to-end testing for web applications using Claude's Chrome extension with automatic Playwright crystallization. Tests are defined as markdown skills that Claude executes through real browser interaction.

## Architecture: Chrome First, Crystallize to Playwright

```
                    ┌─────────────────────┐
                    │   /qa command        │
                    └─────────┬───────────┘
                              │
                    ┌─────────▼───────────┐
                    │  Route Discovery     │
                    │  (Glob scan)         │
                    └─────────┬───────────┘
                              │
              ┌───────────────▼───────────────┐
              │  Has crystallized Playwright?  │
              └───┬───────────────────────┬───┘
                  │ Yes                   │ No
          ┌───────▼───────┐     ┌─────────▼─────────┐
          │ Run Playwright│     │ Run Chrome         │
          │ (fast, CI)    │     │ Extension (primary)│
          └───┬───────┬───┘     └─────────┬─────────┘
              │       │                   │
          Pass│   Fail│               Pass│
              │       │                   │
              │  ┌────▼────────┐    ┌─────▼──────────┐
              │  │ Fallback to │    │ Crystallize to  │
              │  │ Chrome ext  │    │ Playwright      │
              │  └──┬──────┬──┘    └─────────────────┘
              │     │      │
              │ Pass│  Fail│
              │     │      │
              │  ┌──▼───┐  │
              │  │Re-   │  │
              │  │cryst.│  │
              │  └──────┘  │
              │            │
          ┌───▼────────────▼───┐
          │   Report Agent     │
          └────────────────────┘
```

## Quick Start

1. Install the [Claude in Chrome extension](https://chromewebstore.google.com/detail/claude/fcoeoabgfenejglbffodgkkbkcdhcgfn) (v1.0.36+)
2. Start your dev server
3. Start Claude Code with Chrome: `claude --chrome`
4. Run `/qa`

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
├── routes.json              # Discovered routes
├── summary.md               # Pass/fail summary
├── crystallization.json     # Crystallization status
├── screenshots/             # Captured screenshots
├── flows/                   # Per-flow detailed reports
└── playwright/              # Crystallized Playwright scripts
    ├── playwright.config.ts
    ├── navigation.spec.ts
    ├── forms.spec.ts
    └── ...
```

## Running Crystallized Tests (CI/CD)

Once tests are crystallized, run them without Claude:

```bash
npx playwright test qa-reports/playwright/
```

If a Playwright test fails in CI, re-run `/qa` locally — Claude will re-test with Chrome and re-crystallize.

## Adding Custom Tests

Copy `system_files/TestFlowTemplate.md` to `skills/test-your-flow.md` and customize the steps.

## Requirements

- Claude Code v2.0.73+ with `--chrome` flag
- Claude in Chrome extension v1.0.36+
- Google Chrome or Microsoft Edge
- A running dev server for the target application
- (Optional) `@playwright/test` for running crystallized scripts
