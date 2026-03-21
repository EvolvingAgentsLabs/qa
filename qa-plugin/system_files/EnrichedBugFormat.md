# Enriched Bug Report Format

Universal bug report format used for ALL issues found by the QA plugin — both static code analysis findings and E2E test failures. Every issue in every report must follow this structure.

## Format

```markdown
## Bug: {ID} — {Title}

**Severity**: Critical | High | Medium | Low
**Source**: Code Analysis | E2E Test ({flow name})
**Category**: Security | Functional | UI
**Location**: {file:line} or {page URL}

### Steps to Reproduce
1. Navigate to...
2. Perform action...
3. Observe...

### Evidence
- **Code Snippet**: (for code analysis) file:line + code block
- **Screenshot**: (for E2E) screenshot reference
- **Console Log**: (if applicable) error message

### Technical Analysis
Root cause explanation — WHY this happens. 2-4 sentences.

### Remediation
Specific fix with before/after code example.

### Verification Steps
1. How to confirm the fix (re-run /qa, manual check)
```

## Field Guidelines

### ID
- Code analysis security findings: `SEC-001`, `SEC-002`, ...
- Code analysis functional findings: `FUNC-001`, `FUNC-002`, ...
- E2E test failures: `E2E-{flow}-001` (e.g., `E2E-forms-001`, `E2E-nav-001`)

### Severity
- **Critical**: Immediate risk — security breach, data loss, complete feature failure
- **High**: Significant issue — exploitable vulnerability, crash under normal use
- **Medium**: Moderate impact — incorrect behavior under specific conditions, partial feature failure
- **Low**: Minor concern — cosmetic issue, code quality, defense-in-depth improvement

### Source
- `Code Analysis` — found by static analysis of source code (CodeAnalysisAgent)
- `E2E Test (navigation)` — found during navigation E2E flow
- `E2E Test (forms)` — found during forms E2E flow
- `E2E Test (auth)` — found during auth E2E flow
- `E2E Test (responsive)` — found during responsive E2E flow
- `E2E Test (code-findings)` — found during dynamic scenarios from code analysis

### Category
- **Security** — XSS, injection, auth bypass, secrets exposure, CORS issues
- **Functional** — crashes, incorrect behavior, unhandled errors, missing validation
- **UI** — layout broken, elements overlapping, unresponsive at breakpoints

### Location
- For code analysis: `components/CommentSection.tsx:42`
- For E2E failures: `http://localhost:3000/contact` or route path `/contact`

### Steps to Reproduce
For code analysis findings that CAN be exercised via browser:
1. Include navigation to the affected page
2. Include the specific user action that triggers the vulnerability/bug
3. Include what to observe

For code analysis findings that CANNOT be exercised via browser:
1. "Open file {path} at line {N}"
2. "Observe {pattern}"
3. "This is a server-side issue not testable via browser"

For E2E failures:
1. Include the exact steps the test performed
2. Include the assertion that failed
3. Reference the screenshot

### Evidence
Include ALL available evidence:
- **Code Snippet**: Always include for code analysis findings. Show 3-5 lines of context around the issue. Use markdown code blocks with language annotation.
- **Screenshot**: Always include for E2E failures. Reference by filename: `screenshots/{name}.png`
- **Console Log**: Include if JavaScript errors were observed. Show the exact error message.

### Technical Analysis
Explain WHY the issue exists:
- What is the root cause?
- Under what conditions does it manifest?
- What is the potential impact?
- Is it consistently reproducible or intermittent?

Keep to 2-4 sentences. Be specific, not generic.

### Remediation
Provide a concrete fix:
- Show before/after code for code analysis findings
- Suggest specific changes (add validation, sanitize input, add error boundary)
- Reference relevant documentation or best practices
- If multiple fix approaches exist, recommend the simplest one

```markdown
**Before**:
```tsx
<div dangerouslySetInnerHTML={{ __html: comment.body }} />
```

**After**:
```tsx
import DOMPurify from 'dompurify'
<div dangerouslySetInnerHTML={{ __html: DOMPurify.sanitize(comment.body) }} />
```
```

### Verification Steps
How to confirm the fix works:
1. Re-run `/qa` and verify this issue no longer appears
2. Manual verification steps specific to this issue
3. For security fixes: reference a specific test payload that should be blocked

## Example: Code Analysis Finding

```markdown
## Bug: SEC-003 — Unsanitized HTML rendering in blog comments

**Severity**: High
**Source**: Code Analysis
**Category**: Security
**Location**: components/CommentSection.tsx:42

### Steps to Reproduce
1. Navigate to any blog post (e.g., /blog/hello-world)
2. Submit a comment containing `<img src=x onerror=alert(document.cookie)>`
3. Observe the comment renders the payload as executable HTML

### Evidence
- **Code Snippet**: components/CommentSection.tsx:42
  ```tsx
  <div dangerouslySetInnerHTML={{ __html: comment.body }} />
  ```

### Technical Analysis
User-submitted comment content is passed directly to `dangerouslySetInnerHTML` without sanitization. This bypasses React's built-in XSS protection, allowing attackers to inject arbitrary HTML and JavaScript. Any user visiting a page with a malicious comment would execute the attacker's script in their browser context.

### Remediation
**Before**:
```tsx
<div dangerouslySetInnerHTML={{ __html: comment.body }} />
```

**After**:
```tsx
import DOMPurify from 'dompurify'
<div dangerouslySetInnerHTML={{ __html: DOMPurify.sanitize(comment.body) }} />
```

### Verification Steps
1. Re-run `/qa` — SEC-003 should no longer appear
2. Submit a comment with `<script>alert(1)</script>` and verify it renders as plain text
3. Verify legitimate HTML formatting (bold, italic) still works after sanitization
```

## Example: E2E Test Failure

```markdown
## Bug: E2E-forms-002 — Contact form submit button unresponsive

**Severity**: High
**Source**: E2E Test (forms)
**Category**: Functional
**Location**: /contact

### Steps to Reproduce
1. Navigate to /contact
2. Fill in Name: "Test User"
3. Fill in Email: "test@example.com"
4. Fill in Message: "Hello world"
5. Click the "Send Message" button
6. Observe: nothing happens, no success/error message appears

### Evidence
- **Screenshot**: screenshots/forms-contact-submit-005.png
- **Console Log**: `TypeError: Cannot read properties of undefined (reading 'submit')`

### Technical Analysis
The form's onSubmit handler references a `formRef.current.submit()` call, but the ref is not attached to the form element. The `useRef` is declared but never passed as a `ref` prop to the `<form>` element, so `formRef.current` is always `null`. This prevents all form submissions on the contact page.

### Remediation
**Before** (components/ContactForm.tsx:15):
```tsx
const formRef = useRef<HTMLFormElement>(null)
// ...
<form onSubmit={handleSubmit}>
```

**After**:
```tsx
const formRef = useRef<HTMLFormElement>(null)
// ...
<form ref={formRef} onSubmit={handleSubmit}>
```

### Verification Steps
1. Re-run `/qa forms` — the contact form submit step should pass
2. Manually navigate to /contact, fill the form, and verify submission works
```
