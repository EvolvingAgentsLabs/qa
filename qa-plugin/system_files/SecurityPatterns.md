# Security Patterns Reference

Security analysis checklist for Next.js/React web applications. Adapted from OWASP Top 10 with framework-specific patterns.

## Severity Classification

| Severity | Definition | Examples |
|----------|-----------|----------|
| **Critical** | Immediate exploitation risk, data breach potential | Hardcoded secrets, SQL injection, auth bypass on admin routes |
| **High** | Significant vulnerability, requires specific conditions | XSS via user input, IDOR, missing auth on API routes |
| **Medium** | Exploitable with user interaction or limited impact | CORS misconfiguration, sensitive data in logs, open redirects |
| **Low** | Minor risk, defense-in-depth concern | Missing security headers, verbose error messages, deprecated crypto |

## 1. Hardcoded Secrets

**Severity**: Critical

**Grep Patterns**:
```
API_KEY\s*[:=]\s*["'][A-Za-z0-9]
SECRET\s*[:=]\s*["'][A-Za-z0-9]
PASSWORD\s*[:=]\s*["'][^"']+["']
TOKEN\s*[:=]\s*["'][A-Za-z0-9]
AKIAI[A-Z0-9]{16}               # AWS Access Key
sk-[A-Za-z0-9]{48}              # OpenAI API Key
ghp_[A-Za-z0-9]{36}             # GitHub Personal Access Token
mongodb\+srv://[^"'\s]+          # MongoDB connection string
postgres://[^"'\s]+              # PostgreSQL connection string
```

**Check**: Scan all source files (NOT `.env`, `.env.local`, `.env.*`). Secrets should only appear in `.env*` files (which should be gitignored).

**False Positives**:
- References to `process.env.API_KEY` (reading from env, not hardcoding)
- Placeholder values: `"your-api-key-here"`, `"REPLACE_ME"`, `"xxx"`
- Test fixtures with clearly fake values

## 2. Cross-Site Scripting (XSS)

**Severity**: High

**Grep Patterns**:
```
dangerouslySetInnerHTML
innerHTML\s*=
document\.write\(
\.insertAdjacentHTML\(
eval\(
new Function\(
```

**Check for each match**:
1. Is the input sanitized before rendering? (DOMPurify, sanitize-html)
2. Does the value come from user input, URL params, or external API?
3. In React/Next.js, JSX auto-escapes — only `dangerouslySetInnerHTML` bypasses this

**False Positives**:
- `dangerouslySetInnerHTML` with DOMPurify sanitization → Safe
- `innerHTML` in build scripts or dev tools → Not runtime
- Static HTML strings with no dynamic content → Safe

**Dynamic E2E Scenario**: If XSS is found in a form field or URL parameter, generate a test that:
- Navigates to the page
- Injects `<img src=x onerror=alert(1)>` or `"><script>alert(1)</script>` into the vulnerable input
- Verifies the payload is escaped/stripped in the rendered output

## 3. Injection (SQL / NoSQL / Command)

**Severity**: Critical

**Grep Patterns**:
```
\$\{.*\}.*(?:SELECT|INSERT|UPDATE|DELETE|DROP)   # Template literal SQL
query\(.*\+                                       # String concatenation in queries
exec\(.*\+                                        # Command injection
\.raw\(.*\$\{                                     # Prisma raw queries with interpolation
\.aggregate\(\[.*\$                               # MongoDB aggregation with user input
```

**Check**:
- Is parameterized querying used? (Prisma, Knex parameterized, pg parameterized)
- Are user inputs passed through ORM methods (safe) vs raw queries (unsafe)?
- For `exec`/`spawn` — is user input passed to shell commands?

**False Positives**:
- Prisma's standard API methods (`.findMany()`, `.create()`) → Safe (parameterized)
- Static SQL strings without interpolation → Safe
- `exec` in build scripts or package.json scripts → Not runtime

## 4. Authentication & Authorization Bypass

**Severity**: High–Critical

**Grep Patterns**:
```
# API routes without auth checks
export\s+(async\s+)?function\s+(GET|POST|PUT|DELETE|PATCH)  # App Router API handlers
# Check if auth middleware is applied

# JWT in localStorage (vulnerable to XSS)
localStorage\.setItem\(.*token
localStorage\.setItem\(.*jwt
localStorage\.setItem\(.*session

# Missing middleware auth
middleware\.ts                    # Check if exists and covers protected routes
```

**Check**:
1. List all API route handlers (`app/api/**/route.ts`, `pages/api/**/*.ts`)
2. For each handler: does it check authentication before processing?
3. Check middleware.ts: does it protect `/api/*`, `/dashboard/*`, `/admin/*`?
4. Are session tokens stored in httpOnly cookies (safe) or localStorage (XSS-vulnerable)?

**Dynamic E2E Scenario**: If an API route lacks auth:
- Navigate to a protected page without authentication
- Verify redirect to login (or 401 response)
- Test direct API call without auth headers

## 5. Insecure API Patterns

**Severity**: Medium–High

**Grep Patterns**:
```
# No input validation
req\.body\.                      # Direct access without validation
req\.query\.                     # URL params without validation
request\.json\(\)               # Unvalidated request body

# CORS wildcard
Access-Control-Allow-Origin.*\*
cors\(\)                         # Default CORS (allows all)

# Sensitive data in GET params
# Check for passwords, tokens, SSNs in query strings

# Missing rate limiting on auth endpoints
# Check for rate-limit middleware on /api/auth/*, /api/login
```

**Check**:
1. Do API routes validate input with Zod, Yup, or manual checks?
2. Is CORS configured with specific origins or wildcard?
3. Are sensitive operations (login, password reset) rate-limited?
4. Is sensitive data (passwords, tokens) passed in URL query strings?

## 6. Server Component / Server Action Issues (Next.js 13+)

**Severity**: Medium–High

**Grep Patterns**:
```
"use server"                    # Server Actions — check input validation
# Server Components accessing DB directly without auth check
prisma\.|db\.|mongoose\.        # In files without "use client"
```

**Check**:
1. Server Actions: do they validate inputs before database operations?
2. Server Components: do they check auth before fetching sensitive data?
3. Are Server Action form inputs validated server-side (not just client-side)?

**False Positives**:
- Server Components reading public data → Safe
- Server Actions with Zod validation → Safe

## 7. Sensitive Data Exposure

**Severity**: Medium

**Grep Patterns**:
```
console\.log\(.*password
console\.log\(.*token
console\.log\(.*secret
console\.log\(.*key
JSON\.stringify\(.*user         # Might log sensitive user data
```

**Check**:
- Are secrets or PII logged to console?
- Are error messages exposing internal details (stack traces, DB schemas)?
- Is sensitive data included in client-side bundles?

## 8. Healthcare / HIPAA Compliance Patterns

**Severity**: Medium–Critical (context-dependent)

These patterns are relevant when the application handles Protected Health Information (PHI), electronic health records (EHR), or medical data. Apply these checks when healthcare-related signals are detected in the codebase (FHIR, DICOM, patient data, medical records, ePHI, HIPAA references).

### Detection Signals

Search for indicators that this is a healthcare application:
```
FHIR|DICOM|HL7|ICD-10|SNOMED|LOINC
patient|medical|health|clinical|diagnosis|prescription
PHI|ePHI|HIPAA|hipaa
row.level.security|RLS|rls.*policy
```

### 8a. Password Policy (NIST SP 800-63B)

**Severity**: Medium

**Grep Patterns**:
```
MIN_PASSWORD_LENGTH|minPasswordLength|password.*min.*length
password.*length.*[<>=]\s*[4-7][^0-9]   # Password minimum below 8
```

**Check**:
- NIST SP 800-63B requires minimum 8 characters for memorized secrets
- Healthcare platforms handling PHI should enforce at least 8 characters
- Check signup pages, password reset pages, and password validation utilities
- If MIN_PASSWORD_LENGTH < 8 → severity `medium`, generate dynamic E2E scenario

**Dynamic E2E Scenario**: Attempt to sign up with a 6-character password and verify it's rejected.

### 8b. Session Timeout / Auto-Logout

**Severity**: Medium

**Grep Patterns**:
```
session.*timeout|session.*expire|auto.*logout|idle.*timeout
maxAge|max_age|SESSION_DURATION|TOKEN_EXPIRY
inactivity.*timer|idle.*timer
```

**Check**:
- HIPAA requires automatic logoff after a period of inactivity
- Check for session timeout configuration (recommended: 15-30 minutes for healthcare)
- Check for idle detection (mouse/keyboard inactivity tracking)
- If NO session timeout is configured → severity `medium`
- If timeout exceeds 60 minutes → severity `low`

### 8c. Audit Logging

**Severity**: Medium

**Grep Patterns**:
```
audit.*log|access.*log|activity.*log
log.*access|log.*view|log.*download|log.*export
patient.*access.*log|record.*access
```

**Check**:
- HIPAA requires audit trails for access to ePHI
- Check if sensitive record access is logged (who accessed, when, what)
- Check if file downloads/views are tracked
- If NO audit logging for PHI access → severity `medium`

### 8d. Data Encryption

**Severity**: High

**Grep Patterns**:
```
encrypt|decrypt|AES|RSA|crypto
storage.*encrypt|encrypt.*at.*rest
HTTPS|TLS|SSL
```

**Check**:
- PHI must be encrypted at rest and in transit
- Check if cloud storage (S3, Supabase Storage, GCS) is configured with encryption
- Check if sensitive fields are encrypted before database storage
- Check for HTTPS enforcement (no HTTP fallback)
- If sensitive data stored unencrypted → severity `high`

### 8e. Consent and Authorization

**Severity**: Medium

**Grep Patterns**:
```
consent|authorize|permission|share.*record|grant.*access
access.*control|role.*access|record.*sharing
```

**Check**:
- User consent should be required before sharing sensitive records with other users
- Check for explicit consent recording (timestamps, consent text version)
- Check for access revocation capability
- If no consent mechanism for sensitive data sharing → severity `medium`

### 8f. Data Export / Download Controls

**Severity**: Medium

**Grep Patterns**:
```
download|export|print|email.*send
pdf.*generate|report.*generate
bulk.*export|data.*export
```

**Check**:
- PHI exports should be logged and restricted
- Check if bulk data export is restricted to authorized roles
- Check if exported files are watermarked or tracked
- Check for DLP (data loss prevention) controls on file downloads

### 8g. Production Environment Files

**Severity**: High

**Grep Patterns**:
```
\.env\.production|\.env\.staging|\.env\.local
```

**Check**:
- Production environment files should NEVER be in the repository
- Check `.gitignore` for `.env*` patterns
- If `.env.production` exists in working directory → severity `high`
- Check if files contain actual secrets vs. placeholder values

## Finding Output Format

Each finding must include:

```json
{
  "id": "SEC-001",
  "severity": "high",
  "category": "xss",
  "title": "Unsanitized HTML rendering via dangerouslySetInnerHTML",
  "file": "components/CommentSection.tsx",
  "line": 42,
  "code_snippet": "dangerouslySetInnerHTML={{ __html: comment.body }}",
  "explanation": "User-submitted comment body is rendered as raw HTML without sanitization. An attacker could inject malicious scripts.",
  "dynamic_scenario": {
    "target_route": "/blog/[slug]",
    "target_element": "textarea[name='comment']",
    "test_actions": [
      "Navigate to /blog/test-post",
      "Type '<img src=x onerror=alert(1)>' into comment textarea",
      "Click submit button",
      "Check rendered comment for escaped HTML"
    ],
    "expected_result": "Payload is escaped or stripped, not rendered as HTML"
  }
}
```

If a finding cannot be exercised via browser (e.g., hardcoded secret in server code), set `dynamic_scenario` to `null`.
