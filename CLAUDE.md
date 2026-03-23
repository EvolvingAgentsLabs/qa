# QA Plugin — Claude Code Instructions

## Overview

This plugin provides agent-native QA and optimization for web applications using a **twelve-phase architecture**:

1. **Agent Context Ingestion** — Claude reads `AGENTS.md` (the "README for AIs") and bundled docs to understand project conventions, testing constraints, expert patterns, and the exact Next.js version in use
2. **Static Code Analysis** — Claude analyzes application source code for security vulnerabilities (including domain-specific patterns like HIPAA for healthcare) and functional defects, generating dynamic E2E scenarios for browser-testable findings
3. **Optimization Analysis** — Claude identifies Next.js optimization opportunities: Partial Prerendering (PPR), suboptimal Server/Client Component boundaries, `useActionState` adoption, T-Zone optimizations, and AGENTS.md compliance
4. **Persona Identification & Simulation** — Claude identifies user persona types from the code (auth roles, route guards, UI conditionals, data models), generates 3 distinct persona instances per type with different behavioral profiles, and simulates their journeys. Visitor personas are always generated regardless of auth system.
5. **Chrome Extension + @vercel/next-browser (Primary)** — Claude tests pages using the Claude in Chrome extension for intelligent, adaptive exploration. When `@vercel/next-browser` is detected, uses agent-native tools for RSC payload inspection, hydration debugging, and Suspense boundary verification
6. **Crystallization** — Chrome tests are crystallized to Playwright scripts for CI. Supports **partial crystallization** — passing steps are crystallized even when other steps fail, with `test.skip()` for failing steps.
7. **Fallback Loop** — If crystallized Playwright tests fail (e.g., page was updated), Claude re-tests with the Chrome extension and re-crystallizes
8. **Assertion Baseline Tracking** — Every assertion is fingerprinted and tracked across runs. Diffs detect regression coverage drift — "what did we stop checking for"
9. **Dynamic Data Handling** — UUIDs, timestamps, JWTs, and other dynamic values are detected and matched with patterns instead of exact values, making tests stable across runs
10. **Cross-Validation** — HIGH/CRITICAL static findings are probed via E2E to confirm or rule out runtime exploitability. Findings are classified as "confirmed via E2E", "not reproducible", or "static only".
11. **Accessibility Auditing** — WCAG 2.1 Level AA checks: heading hierarchy, alt text, form labels, color contrast, keyboard navigation, ARIA landmarks, focus management
12. **i18n Verification** — Language switching, content translation, locale URL handling, form label translation, error message localization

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

### Authentication (Optional — for testing authenticated flows)

To test authenticated flows (dashboards, protected routes, persona journeys), provide auth config:

```bash
/qa --auth browser        # Use current browser session (you're already logged in)
/qa --auth qa-auth.json   # Use credentials file with per-role test accounts
```

The credentials file format:
```json
{
  "credentials": {
    "user": { "email": "test-user@example.com", "password": "TestUser123!" },
    "editor": { "email": "test-editor@example.com", "password": "TestEditor123!" },
    "admin": { "email": "test-admin@example.com", "password": "TestAdmin123!" }
  },
  "login_url": "/login"
}
```

Without auth config, the plugin tests only public pages and classifies auth-dependent steps as `skipped_no_auth` (not failures).

### @vercel/next-browser (Optional — for Agent-Native Debugging)

When installed, provides purpose-built tools for debugging and optimizing Next.js frontends:
- RSC payload inspection (verify Server Components render correctly)
- Hydration state debugging (catch hydration mismatches invisible to standard testing)
- Suspense boundary visualization (verify PPR is working)
- Server Action inspection (verify progressive enhancement)

```bash
npm install -D @vercel/next-browser
```

The plugin auto-detects this package and prioritizes its tools when available.

### AGENTS.md (Optional — for Custom Agent Instructions)

Place an `AGENTS.md` file in your project root to tell the agent how to work with your codebase:
- Testing constraints (routes to skip, auth providers, custom rules)
- Project philosophy (Server Components by default, specific patterns)
- Known issues (avoid duplicate findings)
- Expert patterns (custom validation rules the agent should enforce)

### Playwright (Optional — for Crystallization)

Only needed if you want to crystallize tests for CI/CD. The plugin handles this automatically when crystallizing.

If you want to run crystallized tests manually:
```bash
npm install -D @playwright/test
npx playwright install
```

### Dev Server

The application's dev server must be running before tests execute. The plugin checks for a server on `localhost:3000` by default. If using a different port, pass it as an argument.

## Architecture

### Phase 0c: Agent Context Ingestion

Before any analysis, Claude ingests project-level context:
- **AGENTS.md**: Reads the project's "README for AIs" to understand testing constraints, project philosophy, known issues, and expert patterns
- **Bundled Documentation**: Scans for Next.js bundled docs (`.next/docs/`, `node_modules/next/docs/`) to use version-accurate API specs
- **@vercel/next-browser Detection**: Checks if agent-native debugging tools are installed

This context flows through all subsequent phases, ensuring the agent is an expert in the specific codebase.

### Phase 1: Static Code Analysis

Claude reads application source code and analyzes for:
- **Security vulnerabilities**: XSS, injection, auth bypass, hardcoded secrets, insecure API patterns
- **Functional defects**: null references, unhandled errors, race conditions, missing validation, React anti-patterns
- **Domain-specific checks**: Healthcare/HIPAA patterns (password policy, session timeout, audit logging, PHI protection) when medical/health signals are detected

For each browser-testable finding, a **dynamic E2E scenario** is generated and routed to the appropriate test flow (forms, navigation, auth). These scenarios are executed alongside standard E2E tests.

### Phase 2: Persona Identification & Simulation

During code analysis, Claude identifies the main user persona types from the codebase by scanning for:
- **Role definitions**: enums, types, permission checks (`enum UserRole { ADMIN, EDITOR, VIEWER }`)
- **Route guards**: middleware, auth HOCs, role-based redirects
- **UI conditionals**: components rendered based on user type or plan
- **Data models**: User schema with role fields, subscription tiers

For each persona **type** detected (e.g., admin, editor, free user), Claude generates **3 distinct persona instances** with different behavioral profiles:
- **Methodical**: Follows the happy path carefully, tests that main flow works
- **Impatient**: Clicks fast, skips steps, submits forms before validation
- **Exploratory**: Tries edge cases, enters unusual data, navigates backwards
- **Confused**: Goes to wrong sections, misreads labels, uses browser back
- **Power user**: Types URLs directly, uses keyboard nav, tests advanced features
- **Cautious**: Reads everything, hovers before clicking, checks confirmation dialogs

**Visitor personas are always generated** — they require no authentication and provide guaranteed persona coverage on every run. Authenticated persona journeys execute fully when auth config is provided, or execute public-route steps only when auth is not available.

### Phase 2b: Optimization Analysis

During code analysis, Claude also identifies Next.js optimization opportunities:
- **Partial Prerendering (PPR)**: Pages with static shells blocking on dynamic data that could use Suspense + PPR for instant static shell delivery
- **Server/Client Component Boundaries**: Client Components that should be Server Components (unnecessary JS bundle), or oversized Client Components that could be split
- **Advanced React Patterns**: Forms using `onSubmit` instead of `useActionState` + Server Actions (missing progressive enhancement), `useEffect` data fetching instead of Server Components
- **T-Zone Optimization**: `force-dynamic` on pages that could use ISR, missing `generateStaticParams`, suboptimal revalidation strategies
- **AGENTS.md Compliance**: If expert patterns are defined in AGENTS.md, validates the codebase against them

Optimization findings use `OPT-{N}` IDs and include impact descriptions focused on user-facing improvements (TTFB, LCP, bundle size).

### Phase 3: Chrome Extension + @vercel/next-browser Testing (Exploratory)

Claude uses the Chrome extension to browse your app like a real user:
- Navigates pages, clicks elements, fills forms
- Sees the actual rendered page (not just DOM snapshots)
- Shares your browser's login state — test authenticated pages naturally
- Adapts when UI changes — Claude "sees" the page and adjusts
- Captures screenshots and console logs as evidence
- Executes dynamic scenarios from code analysis

When `@vercel/next-browser` is detected, Claude also uses agent-native tools:
- **RSC payload inspection**: Verifies Server Components render correctly on the server
- **Hydration state debugging**: Catches hydration mismatches invisible to standard testing
- **Suspense boundary verification**: Confirms PPR is working (static shell renders before dynamic content)
- **Server Action inspection**: Validates forms use progressive enhancement correctly

**Why Chrome first?** Chrome extension tests are resilient to UI changes because Claude uses visual understanding and natural language element descriptions rather than brittle CSS selectors. `@vercel/next-browser` adds Next.js-specific deep inspection that standard tools cannot provide.

### Phase 4: Crystallization (Playwright Codegen)

After Chrome tests run, the CrystallizationAgent analyzes the test trace and generates a Playwright script:
- Maps text-based element descriptions to stable selectors (`data-testid`, ARIA roles)
- Converts navigation and interaction steps to Playwright API calls
- Detects dynamic data (UUIDs, timestamps, tokens) and uses regex matchers instead of exact values
- Preserves assertions and screenshot capture points
- Saves scripts to `qa-reports/playwright/`

**Partial crystallization**: Flows with some failing steps are still crystallized — passing steps become normal test blocks, failing steps are wrapped in `test.skip()` with the failure reason. This means CI gets partial coverage immediately instead of nothing.

**Why crystallize?** Playwright scripts run headlessly in CI/CD without Claude. They're fast, deterministic, and free.

### Phase 5: Fallback Loop

When running subsequent QA passes:
1. Check if crystallized Playwright tests exist for a flow
2. Run the Playwright script first (fast, no Claude needed)
3. If Playwright passes → flow is green, move on
4. If Playwright fails → fall back to Chrome extension re-test
5. If Chrome extension passes → re-crystallize with updated selectors
6. If Chrome extension also fails → genuine regression, report it

### Phase 6: Assertion Baseline Tracking

Every assertion executed during a QA run gets a **fingerprint** — a stable identifier based on its flow, step, type, and target. These fingerprints are collected into a **baseline** that persists in `qa-reports/baseline.json`. On subsequent runs, the current assertion set is diffed against the baseline to detect:

- **Added assertions**: New checks introduced (coverage growth)
- **Dropped assertions**: Checks that existed before but are missing now (coverage drift)
- **Changed assertions**: Same check but different expected value
- **Resolved findings**: Code analysis issues that were fixed

The key metric: **coverage score** = `current_assertions / max_historical_assertions * 100`. If the score drops, the report flags it as "regression coverage drift" — meaning the test suite is checking for fewer things than before.

### Phase 7: Dynamic Data Handling

UUIDs, timestamps, JWTs, session tokens, and other values that change between runs are automatically detected using a pattern registry (see `system_files/DynamicDataPatterns.md`). When detected:

- **In assertions**: The value is stored as a template (e.g., `"Order #{{uuid_v4}}"`) instead of the raw value
- **In crystallized Playwright scripts**: Regex matchers are used instead of exact string checks
- **In the baseline**: Dynamic fields are excluded from fingerprints so assertions stay stable across runs

### Phase 8: Cross-Validation

HIGH and CRITICAL static findings are verified at runtime whenever possible:
- For each high-severity finding with a dynamic scenario, the BrowserTestAgent probes the vulnerability
- Results update the finding status: `confirmed_e2e`, `not_reproducible_e2e`, or `static_only`
- The report clearly distinguishes confirmed vulnerabilities from static-only findings

### Phase 9: Accessibility Auditing

WCAG 2.1 Level AA checks via `skills/test-accessibility.md`:
- **Heading hierarchy**: One h1 per page, no skipped levels
- **Image alt text**: All informational images have alt attributes
- **Form labels**: All inputs have associated labels or ARIA attributes
- **Color contrast**: Text meets 4.5:1 (normal) or 3:1 (large) contrast ratios
- **Keyboard navigation**: All interactive elements reachable via Tab, visible focus indicators
- **ARIA landmarks**: Page has main, nav landmarks; modals have proper roles
- **Dynamic content**: Alerts have aria-live, modals trap focus

### Phase 10: i18n Verification

Internationalization checks via `skills/test-i18n.md`:
- **Language switching**: Switcher works, URL updates with locale prefix
- **Content translation**: Headings, nav, buttons, and labels are translated
- **Form localization**: Labels, placeholders, and validation messages are in correct locale
- **Error pages**: 404 and error pages respect current locale
- **Locale persistence**: Selected language persists across page navigation

## Failure Classification

Every failing E2E step is classified to separate real bugs from test infrastructure issues:

| Classification | Description |
|---|---|
| `app_bug` | Genuine application code issue (JavaScript error, missing element, wrong behavior) |
| `test_infra` | Test environment issue (credentials not seeded, auth provider config, slow server) |
| `skipped_no_auth` | Step requires authentication but no `--auth` config was provided |
| `skipped_not_testable` | Step cannot be tested (OAuth redirect, CAPTCHA, requires manual intervention) |

The report shows both raw pass rate and **adjusted pass rate** (excluding test-infra and skipped steps).

## Conventions

### Report Output

Each QA run creates a timestamped directory under `qa-reports/runs/`. Persistent files stay at the `qa-reports/` root.

**Directory structure**:
```
qa-reports/
├── baseline.json              # PERSISTENT — assertion baseline across runs
├── crystallization.json       # PERSISTENT — crystallization state
├── playwright/                # PERSISTENT — crystallized Playwright scripts for CI
├── latest-run.json            # Points to the most recent run
└── runs/
    └── 2026-03-21_14-30-00/   # Timestamped run folder
        ├── run-metadata.json  # Run context (timestamp, args, duration, status)
        ├── routes.json
        ├── code-analysis.json
        ├── personas.json
        ├── summary.md
        ├── screenshots/
        ├── flows/
        │   ├── code-analysis.md
        │   ├── optimization.md
        │   ├── personas.md
        │   ├── accessibility.md
        │   ├── i18n.md
        │   └── ...
        └── issues/            # Individual Jira-ready issue files
            ├── INDEX.md
            ├── SEC-001.md
            ├── E2E-forms-002.md
            └── ...
```

**Persistent files** (survive across runs):
- `qa-reports/baseline.json` — Assertion baseline with history (includes `run_dir` per entry for traceability)
- `qa-reports/crystallization.json` — Crystallization status manifest
- `qa-reports/playwright/` — Crystallized Playwright scripts (including partial crystallizations)
- `qa-reports/latest-run.json` — Quick pointer to the most recent run directory

**Per-run files** (in `{run_dir}/`):
- `run-metadata.json` — Run context (timestamp, target, duration, status, metrics)
- `routes.json` — Discovered route manifest
- `code-analysis.json` — Structured code analysis findings
- `personas.json` — Detected persona types and instances with journeys
- `summary.md` — Aggregate pass/fail summary with coverage drift and persona sections
- `screenshots/` — All captured screenshots
- `flows/` — Per-flow detailed reports (code-analysis.md, optimization.md, personas.md, accessibility.md, i18n.md, etc.)
- `issues/INDEX.md` — Sortable issue table with summary-by-severity, summary-by-source, quick filters
- `issues/{ID}.md` — One standalone Jira-ready file per issue

### Individual Issue Files

Every issue found during a run gets a standalone markdown file at `{run_dir}/issues/{ID}.md` with:
- **YAML frontmatter** for structured metadata (id, title, severity, category, source, location, status, e2e_verified, run, run_number) — compatible with Jira import
- **Enriched 5-section body** (Steps to Reproduce, Evidence, Technical Analysis, Remediation, Verification Steps)
- **Screenshot references** via relative paths (`../screenshots/`)
- **Footer** with cross-references to INDEX.md and summary.md

Issue IDs follow the convention: `SEC-{N}`, `FUNC-{N}`, `E2E-{flow}-{N}`, `A11Y-{N}`, `I18N-{N}`, `PERSONA-{type}-{N}`.

See `system_files/IssueFileFormat.md` for the full template and INDEX.md schema.

### Code Analysis Output

The CodeAnalysisAgent produces:
- `{run_dir}/code-analysis.json` — Structured findings (security + functional + domain-specific) with dynamic scenarios and cross-validation status
- `{run_dir}/flows/code-analysis.md` — Human-readable report using enriched bug format with cross-validation summary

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
8. Classify every failure as `app_bug`, `test_infra`, `skipped_no_auth`, or `skipped_not_testable`

### Adding Custom Test Flows

Use `system_files/TestFlowTemplate.md` as a starting point. Create new skills in `skills/` following the same YAML frontmatter + step-by-step pattern.

### Error Handling

- If a page fails to load, log the error and continue to the next page
- If an element is not found, describe what was expected and capture a screenshot
- If the dev server is not running, abort with a clear error message
- Never let a single test failure stop the entire suite
- If Chrome extension disconnects, prompt user to run `/chrome` to reconnect
- Classify failures to distinguish app bugs from test infrastructure issues
