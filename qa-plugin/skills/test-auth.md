---
name: test-auth
description: Test authentication flows — login, signup, logout, and protected route redirects
category: auth
chrome_tools:
  - navigate
  - screenshot
  - get_console_logs
  - get_page_content
  - get_page_metadata
  - click
  - type_text
  - press_key
  - evaluate_javascript
crystallizable: partial
triggers:
  - "When auth-related pages are detected (login, signup, signin, register, auth)"
---

# Skill: Test Auth

Test authentication flows if auth-related pages are detected. This includes login page rendering, signup page rendering, form validation, and protected route redirect behavior.

**Testing method**: Claude Chrome extension (primary). Partially crystallizable — OAuth flows and CAPTCHA steps cannot be crystallized.

## Prerequisites

- `qa-reports/routes.json` must exist
- Dev server must be running
- Chrome extension must be connected (`/chrome`)

## Steps

### Step 1: Detect Auth Pages

Scan the route manifest for auth-related routes. Look for paths containing:
- `/login`, `/signin`, `/sign-in`
- `/register`, `/signup`, `/sign-up`
- `/logout`, `/signout`, `/sign-out`
- `/auth/*` (any routes under /auth)
- `/forgot-password`, `/reset-password`

If NO auth pages are found, report "No authentication pages detected" and exit with status SKIP.

### Step 2: Test Login Page Rendering

If a login page exists:

1. Navigate to it using Chrome extension `navigate`
2. Screenshot — visually verify:
   - Page renders without errors
   - A form with email/username and password fields is visible
   - A submit/login button exists
   - Note any OAuth buttons (Google, GitHub, etc.)
3. **Assert**: Login form is present and functional-looking
4. Screenshot: `auth-login-render-001.png`
5. Check `get_console_logs` for errors
6. **Record Trace**: Log navigation, note form field selectors via `evaluate_javascript`

### Step 3: Test Login Validation

1. Click the login/submit button without filling any fields
2. Screenshot
3. **Assert**: Validation errors appear (required fields) — verify visually
4. Screenshot: `auth-login-empty-002.png`

5. Use `type_text` to fill email with invalid value (e.g., "notanemail")
6. Use `type_text` to fill password with short value (e.g., "x")
7. Click submit
8. Screenshot
9. **Assert**: Validation or error message appears
10. Screenshot: `auth-login-invalid-003.png`
11. **Record Trace**: Log all interactions

### Step 4: Test Login with Invalid Credentials

1. Clear fields and fill email with `qatest@nonexistent.example.com`
2. Fill password with `WrongPassword123!`
3. Click submit
4. Wait a moment for server response
5. Screenshot
6. **Assert**: Error message appears (e.g., "Invalid credentials", "User not found")
7. **Assert**: Page stays on login — verify via `get_page_metadata` (URL still contains login)
8. Screenshot: `auth-login-wrong-creds-004.png`
9. Check console for errors (expect no uncaught errors)

### Step 5: Test Signup Page Rendering

If a signup page exists:

1. Navigate to it
2. Screenshot — visually verify:
   - Page renders without errors
   - Registration form fields are visible (name, email, password, etc.)
   - A submit/register button exists
3. **Assert**: Signup form is present
4. Screenshot: `auth-signup-render-005.png`

### Step 6: Test Signup Validation

1. Click the register/submit button without filling any fields
2. Screenshot
3. **Assert**: Validation errors appear
4. Screenshot: `auth-signup-empty-006.png`

### Step 7: Test Protected Route Redirects

Look for routes that might be protected (common patterns):
- `/dashboard`, `/profile`, `/settings`, `/account`
- `/admin`, `/admin/*`

For each potentially protected route:

1. Navigate to it (while unauthenticated)
2. Wait a moment for redirect
3. Screenshot
4. Check `get_page_metadata` for current URL
5. **Assert**: One of:
   - Redirected to login page (URL changed to login/signin path)
   - Access denied / unauthorized message displayed
   - 401/403 error page shown
6. Screenshot: `auth-redirect-{page}-{step}.png`

### Step 8: Test Login/Signup Navigation

If both login and signup pages exist:

1. Navigate to login page
2. Screenshot — look for a "Sign up" or "Register" link
3. If found, click it
4. **Assert**: Navigated to signup page
5. Screenshot on signup page — look for a "Log in" or "Sign in" link
6. If found, click it
7. **Assert**: Navigated back to login page

### Step 9: Record Results

```json
{
  "flow": "auth",
  "method": "chrome_extension",
  "steps_total": "<count>",
  "steps_passed": "<count>",
  "steps_failed": "<count>",
  "steps_skipped": "<count>",
  "errors": [],
  "screenshots": [],
  "console_errors": []
}
```

Also compile the interaction trace. Mark OAuth and CAPTCHA steps as `not_crystallizable` in the trace.

## Error Handling

- If no auth pages detected at all, exit with SKIP status
- Do NOT attempt to create real accounts or log in with real credentials
- If a protected route doesn't redirect (just shows the page), that itself may be a finding — log it as a warning, not a failure
- If OAuth buttons are present (Google, GitHub, etc.), note their presence but do NOT click them (they redirect to external services). Mark in trace as `not_crystallizable`.
- If a CAPTCHA appears, the Chrome extension will pause for manual intervention — note this in the trace
