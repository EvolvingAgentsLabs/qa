# QA Plugin — E2E Testing via Claude Browser Control

End-to-end testing for web applications using static code analysis and Claude's Chrome extension with automatic Playwright crystallization. Tests are defined as markdown skills that Claude executes through real browser interaction.

## Architecture: Analyze Code, Chrome First, Crystallize to Playwright

```mermaid
flowchart TD
    A["/qa command"] --> B["Route Discovery\n(Glob scan)"]
    B --> C["Static Code Analysis\n(Security + Functional)"]
    C -- "dynamic scenarios" --> D{"Has crystallized\nPlaywright?"}

    D -- "Yes" --> E["Run Playwright\n(fast, CI)"]
    D -- "No" --> F["Run Chrome Extension\n(primary) + dynamic scenarios"]

    E -- "Pass" --> R["Report Agent\n(enriched bug format)"]
    E -- "Fail" --> G["Fallback to\nChrome Extension"]

    F -- "Pass" --> H["Crystallize to\nPlaywright"]
    H --> R

    G -- "Pass" --> I["Re-crystallize"]
    G -- "Fail" --> R
    I --> R
```

## Installation

Inside Claude Code, run:

```
/plugin marketplace add EvolvingAgentsLabs/qa
/plugin install qa-plugin@EvolvingAgentsLabs-qa
```

Then reload plugins:

```
/reload-plugins
```

## Quick Start

1. Install the plugin (see above)
2. Install the [Claude in Chrome extension](https://chromewebstore.google.com/detail/claude/fcoeoabgfenejglbffodgkkbkcdhcgfn) (v1.0.36+)
3. Start your dev server
4. Start Claude Code with Chrome: `claude --chrome`
5. Run `/qa`

## Usage

```
/qa              # Run all test flows (with code analysis)
/qa navigation   # Run only navigation tests
/qa forms        # Run only form tests
/qa auth         # Run only auth tests
/qa responsive   # Run only responsive tests
```

## What It Tests

| Flow | Description |
|------|-------------|
| **Static Code Analysis** | Scans source code for security vulnerabilities (XSS, injection, auth bypass, secrets) and functional defects (null refs, unhandled errors, race conditions, missing validation) |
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
├── code-analysis.json       # Code analysis findings (security + functional)
├── summary.md               # Pass/fail summary with code analysis
├── crystallization.json     # Crystallization status
├── screenshots/             # Captured screenshots
├── flows/                   # Per-flow detailed reports
│   ├── code-analysis.md     # Code analysis report (enriched bug format)
│   ├── navigation.md
│   ├── forms.md
│   └── ...
└── playwright/              # Crystallized Playwright scripts
    ├── playwright.config.ts
    ├── navigation.spec.ts
    ├── forms.spec.ts
    └── ...
```

## Enriched Bug Reports

Every issue found — whether from code analysis or E2E testing — uses an enriched 5-section format:

```markdown
## Bug: SEC-001 — Unsanitized HTML rendering

**Severity**: High
**Source**: Code Analysis
**Category**: Security
**Location**: components/CommentSection.tsx:42

### Steps to Reproduce
1. Navigate to /blog/hello-world
2. Submit a comment containing <script>alert(1)</script>
3. Observe the comment renders as executable HTML

### Evidence
- Code Snippet: dangerouslySetInnerHTML={{ __html: comment.body }}

### Technical Analysis
User-submitted content is passed directly to dangerouslySetInnerHTML
without sanitization, bypassing React's built-in XSS protection.

### Remediation
Use DOMPurify to sanitize: DOMPurify.sanitize(comment.body)

### Verification Steps
1. Re-run /qa — SEC-001 should no longer appear
2. Submit a comment with script tags and verify they render as text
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
