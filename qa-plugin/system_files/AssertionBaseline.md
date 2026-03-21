# Assertion Baseline Tracking

Persistent assertion baseline that tracks what the QA suite checks across runs. Enables detection of **regression coverage drift** — the silent erosion of test coverage when assertions disappear between runs.

## Core Concept

Every assertion executed during a QA run gets a **fingerprint** — a stable identifier derived from its flow, location, and what it checks. These fingerprints are collected into a **baseline** that persists in `qa-reports/baseline.json`. On subsequent runs, the current assertion set is diffed against the baseline to detect:

- **Added assertions**: New checks introduced this run (coverage growth)
- **Dropped assertions**: Checks that existed before but are missing now (coverage drift)
- **Changed assertions**: Same check location but different expected value or matcher
- **Stable assertions**: Unchanged checks (coverage continuity)

## Assertion Fingerprint

Each assertion gets a deterministic fingerprint based on:

```
fingerprint = hash(flow + ":" + step_id + ":" + assertion_type + ":" + target)
```

Components:
- **flow**: The test flow name (e.g., "navigation", "forms", "auth")
- **step_id**: Step identifier within the flow (e.g., "step-1", "dynamic-SEC-001")
- **assertion_type**: What kind of check (e.g., "page_loaded", "element_visible", "no_console_errors", "text_content", "url_match", "input_validation")
- **target**: The assertion target (e.g., URL path, element selector, expected text pattern)

Example fingerprints:
```
navigation:step-1:page_loaded:/                    → "nav-home-load"
forms:step-3:element_visible:button[type=submit]   → "forms-submit-btn"
forms:dynamic-SEC-001:xss_safe:textarea[name=comment] → "forms-xss-comment"
auth:step-2:url_match:/dashboard                   → "auth-login-redirect"
```

## Baseline Format (`qa-reports/baseline.json`)

```json
{
  "version": 2,
  "created_at": "ISO timestamp of first run",
  "updated_at": "ISO timestamp of last update",
  "run_count": 5,
  "assertions": {
    "nav-home-load": {
      "fingerprint": "nav-home-load",
      "flow": "navigation",
      "step_id": "step-1",
      "assertion_type": "page_loaded",
      "target": "/",
      "description": "Home page loads without errors",
      "first_seen": "ISO timestamp",
      "last_seen": "ISO timestamp",
      "last_result": "pass",
      "consecutive_passes": 5,
      "total_passes": 5,
      "total_failures": 0,
      "total_runs": 5,
      "value_pattern": null,
      "dynamic_fields": []
    },
    "forms-submit-btn": {
      "fingerprint": "forms-submit-btn",
      "flow": "forms",
      "step_id": "step-3",
      "assertion_type": "element_visible",
      "target": "button[type=submit]",
      "description": "Submit button is visible on contact form",
      "first_seen": "ISO timestamp",
      "last_seen": "ISO timestamp",
      "last_result": "pass",
      "consecutive_passes": 3,
      "total_passes": 4,
      "total_failures": 1,
      "total_runs": 5,
      "value_pattern": null,
      "dynamic_fields": []
    }
  },
  "history": [
    {
      "run_at": "ISO timestamp",
      "run_number": 5,
      "run_dir": "qa-reports/runs/2026-01-15_10-45-00",
      "total_assertions": 34,
      "passed": 32,
      "failed": 2,
      "added": 2,
      "dropped": 0,
      "changed": 1,
      "coverage_score": 100.0
    }
  ]
}
```

## Baseline Diff Algorithm

On each run:

### 1. Load Previous Baseline

Read `qa-reports/baseline.json`. If it doesn't exist, this is the first run — all assertions are "added" and the baseline is created from scratch.

### 2. Collect Current Assertions

During test execution, every assertion produces a fingerprinted entry:

```json
{
  "fingerprint": "nav-home-load",
  "flow": "navigation",
  "step_id": "step-1",
  "assertion_type": "page_loaded",
  "target": "/",
  "description": "Home page loads without errors",
  "result": "pass",
  "value": null,
  "dynamic_fields": []
}
```

### 3. Compute Diff

```
previous_set = set of fingerprints in baseline
current_set  = set of fingerprints in this run

added   = current_set - previous_set    (new assertions)
dropped = previous_set - current_set    (missing assertions)
stable  = current_set & previous_set    (still present)
```

For `stable` assertions, check if the assertion details changed:
- Different `assertion_type` → **changed**
- Different `target` → **changed**
- Same type and target but different `value_pattern` → **changed** (value updated)

### 4. Classify Dropped Assertions

Not all dropped assertions are bad. Classify the reason:

| Reason | Severity | Example |
|--------|----------|---------|
| Flow skipped (target filter) | Info | User ran `/qa forms` — navigation assertions drop |
| Flow skipped (no pages) | Info | Auth flow skipped because no auth pages detected |
| Route removed | Info | Page `/old-page` was deleted from the app |
| Step removed from flow | Warning | A test step was removed or refactored |
| Regression — assertion lost | Alert | An assertion that was consistently checked is gone without explanation |

**Heuristic**: If a flow ran but an assertion within it is missing, that's a **regression**. If the entire flow was skipped, that's **expected**.

### 5. Calculate Coverage Score

```
coverage_score = (current_assertions / max_historical_assertions) * 100
```

Where `max_historical_assertions` is the highest assertion count ever recorded. This means coverage can only reach 100% by matching or exceeding the peak.

**Coverage drift** = the percentage of peak assertions that have been lost:
```
coverage_drift = ((max_assertions - current_assertions) / max_assertions) * 100
```

### 6. Update Baseline

After diffing:
- **Added assertions**: Insert into baseline with `first_seen = now`, `total_runs = 1`
- **Stable assertions**: Update `last_seen`, increment `total_runs`, update `last_result` and pass/fail counts
- **Dropped assertions**: Do NOT remove from baseline immediately. Mark with `dropped_at` timestamp. Only remove after 5 consecutive runs where the assertion is absent AND the flow ran.
- **Changed assertions**: Update the assertion details, reset `consecutive_passes`, note the change

### 7. Append to History

Add a run entry to the `history` array (keep last 50 runs):

```json
{
  "run_at": "ISO timestamp",
  "run_number": 6,
  "run_dir": "qa-reports/runs/2026-01-15_10-45-00",
  "total_assertions": 34,
  "passed": 32,
  "failed": 2,
  "added": 2,
  "dropped": 0,
  "changed": 1,
  "coverage_score": 100.0
}
```

## Coverage Drift Report Format

The ReportAgent includes a **Coverage Drift** section in `{run_dir}/summary.md`:

```markdown
## Coverage Drift

**Baseline**: 34 assertions tracked across 5 runs
**This Run**: 34 assertions (32 passed, 2 failed)
**Coverage Score**: 100.0% (no drift)

### Added Assertions (+2)
| Assertion | Flow | Description |
|-----------|------|-------------|
| forms-phone-validation | forms | Phone input validates format |
| nav-404-check | navigation | 404 page shows correct message |

### Dropped Assertions (-0)
No assertions were dropped this run.

### Changed Assertions (~1)
| Assertion | Flow | Change |
|-----------|------|--------|
| forms-email-pattern | forms | Expected pattern updated: `*@*.*` → `*@*.{2,}` |

### Coverage Trend (Last 5 Runs)
| Run | Date | Assertions | Added | Dropped | Score |
|-----|------|------------|-------|---------|-------|
| #5  | Jan 15 | 34 | +2 | -0 | 100.0% |
| #4  | Jan 14 | 32 | +1 | -0 | 100.0% |
| #3  | Jan 13 | 31 | +3 | -1 | 96.9% |
| #2  | Jan 12 | 29 | +5 | -0 | 100.0% |
| #1  | Jan 11 | 24 | +24 | -0 | 100.0% |
```

## Handling Partial Runs

When the user runs `/qa forms` (targeting a single flow):
- Only assertions from the `forms` flow are in the current set
- Do NOT mark assertions from other flows as "dropped"
- Only diff within the targeted flow(s)
- Note in the report: "Partial run — only forms flow was tested. Baseline comparison limited to forms assertions."

## Code Analysis Assertions in Baseline

Code analysis findings are also tracked as assertions:

```json
{
  "fingerprint": "code-SEC-001",
  "flow": "code-analysis",
  "step_id": "SEC-001",
  "assertion_type": "vulnerability_check",
  "target": "components/CommentSection.tsx:42",
  "description": "XSS: dangerouslySetInnerHTML without sanitization",
  "first_seen": "ISO timestamp",
  "last_seen": "ISO timestamp",
  "last_result": "fail",
  "total_runs": 5
}
```

This means the baseline tracks BOTH E2E assertions AND code analysis findings. If a code finding disappears (the code was fixed), it's tracked as a **resolved** assertion rather than a dropped one.
