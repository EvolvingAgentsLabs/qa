# Individual Issue File Format

Standalone markdown files for each issue found during a QA run. Designed for direct Jira import, team sharing, and tracking across runs.

## Issue File Template (`{run_dir}/issues/{ID}.md`)

Each issue gets its own file with YAML frontmatter for structured metadata and the enriched 5-section bug format for details.

```markdown
---
id: SEC-001
title: "Unsanitized HTML rendering in blog comments"
severity: high
category: xss
source: code-analysis
location: "components/CommentSection.tsx:42"
status: open
e2e_verified: confirmed
run: "2026-03-21_14-30-00"
run_number: 6
---

# SEC-001 — Unsanitized HTML rendering in blog comments

**Severity**: High
**Category**: Security / XSS
**Source**: Code Analysis (confirmed via E2E)
**Location**: `components/CommentSection.tsx:42`

## Steps to Reproduce
1. Navigate to `/blog/test-post`
2. Enter `<img src=x onerror=alert(1)>` in the comment textarea
3. Click Submit
4. Observe: payload executes as HTML

## Evidence
- **Code Snippet** (`components/CommentSection.tsx:42`):
  ```tsx
  dangerouslySetInnerHTML={{ __html: comment.body }}
  ```
- **Screenshot**: [XSS payload rendered](../screenshots/forms-xss-sec001-001.png)
- **Console Log**: No sanitization library detected in bundle

## Technical Analysis
User-submitted comment body is rendered as raw HTML via `dangerouslySetInnerHTML` without any sanitization. This allows arbitrary script execution in the context of other users' browsers, enabling session hijacking, data theft, and defacement.

## Remediation
**Before** (`components/CommentSection.tsx:42`):
```tsx
dangerouslySetInnerHTML={{ __html: comment.body }}
```

**After**:
```tsx
import DOMPurify from 'dompurify';
// ...
dangerouslySetInnerHTML={{ __html: DOMPurify.sanitize(comment.body) }}
```

## Verification Steps
1. Re-run `/qa forms` — XSS dynamic scenario should pass
2. Manually submit `<script>alert(1)</script>` as a comment — should be stripped
3. Verify DOMPurify is imported and applied to all user-generated HTML

---

*Run [2026-03-21_14-30-00](../run-metadata.json) | [All Issues](INDEX.md) | [Summary](../summary.md)*
```

## Frontmatter Fields

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique issue identifier (e.g., `SEC-001`, `E2E-forms-002`, `A11Y-003`, `FUNC-001`) |
| `title` | string | Short descriptive title |
| `severity` | enum | `critical`, `high`, `medium`, `low` |
| `category` | string | Issue category (e.g., `xss`, `null_reference`, `functional`, `accessibility`, `i18n`) |
| `source` | enum | `code-analysis`, `e2e`, `accessibility`, `persona`, `i18n` |
| `location` | string | File path with line number (`file.tsx:42`) or page URL (`/contact`) |
| `status` | enum | `open`, `resolved`, `wont_fix` |
| `e2e_verified` | enum | `confirmed`, `not_reproducible`, `static_only`, `not_tested` |
| `run` | string | Run timestamp folder name (e.g., `2026-03-21_14-30-00`) |
| `run_number` | integer | Sequential run number from the assertion baseline |

## Issue ID Conventions

| Prefix | Source | Example |
|--------|--------|---------|
| `SEC-` | Security finding from code analysis | `SEC-001` |
| `FUNC-` | Functional finding from code analysis | `FUNC-003` |
| `E2E-{flow}-` | E2E test failure | `E2E-forms-002`, `E2E-nav-011` |
| `A11Y-` | Accessibility audit finding | `A11Y-001` |
| `I18N-` | Internationalization finding | `I18N-002` |
| `PERSONA-{type}-` | Persona-specific finding | `PERSONA-admin-001` |

## File Naming

Issue files are named by their ID: `{ID}.md`

Examples:
- `SEC-001.md`
- `E2E-forms-002.md`
- `A11Y-003.md`
- `PERSONA-admin-001.md`

## Screenshot References

Screenshots are referenced via relative paths from the issue file to the run's screenshots directory:

```markdown
![Description](../screenshots/forms-xss-sec001-001.png)
```

## Footer

Every issue file ends with a footer linking back to the run context:

```markdown
---

*Run [{run_timestamp}](../run-metadata.json) | [All Issues](INDEX.md) | [Summary](../summary.md)*
```

## INDEX.md Schema (`{run_dir}/issues/INDEX.md`)

The INDEX file provides a sortable overview of all issues found in the run.

```markdown
# Issue Index — Run {run_timestamp}

**Run #**: {run_number}
**Total Issues**: {count}
**Generated**: {ISO timestamp}

## Summary by Severity

| Severity | Count |
|----------|-------|
| Critical | 1 |
| High | 4 |
| Medium | 3 |
| Low | 2 |
| **Total** | **10** |

## Summary by Source

| Source | Count |
|--------|-------|
| Code Analysis | 5 |
| E2E Test | 3 |
| Accessibility | 1 |
| Persona | 1 |
| **Total** | **10** |

## All Issues

| ID | Severity | Category | Title | Source | Location | E2E Verified | File |
|----|----------|----------|-------|--------|----------|-------------|------|
| SEC-001 | high | xss | Unsanitized HTML rendering in blog comments | code-analysis | CommentSection.tsx:42 | confirmed | [SEC-001.md](SEC-001.md) |
| SEC-002 | critical | auth_bypass | Missing authorization on admin API | code-analysis | api/admin/route.ts:15 | confirmed | [SEC-002.md](SEC-002.md) |
| FUNC-001 | high | null_reference | Unguarded .map() on undefined array | code-analysis | UserList.tsx:23 | not_reproducible | [FUNC-001.md](FUNC-001.md) |
| E2E-forms-002 | high | functional | Submit button not found on contact page | e2e | /contact | — | [E2E-forms-002.md](E2E-forms-002.md) |
| A11Y-001 | medium | contrast | 3 color contrast failures on login page | accessibility | /login | — | [A11Y-001.md](A11Y-001.md) |

## Quick Filters

### Critical Issues
- [SEC-002](SEC-002.md) — Missing authorization on admin API

### Unverified High-Severity
- [FUNC-001](FUNC-001.md) — Unguarded .map() on undefined array (static only — needs E2E verification)

### E2E-Confirmed Code Issues
- [SEC-001](SEC-001.md) — Unsanitized HTML rendering in blog comments (confirmed via E2E)
- [SEC-002](SEC-002.md) — Missing authorization on admin API (confirmed via E2E)

---

*[Run Summary](../summary.md) | [Run Metadata](../run-metadata.json)*
```
