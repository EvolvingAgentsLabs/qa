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

- `{run_dir}/routes.json` must exist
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

### Step 10: Authenticated Login (when auth config provided)

If `auth_config` is available (from `--auth` argument):

1. Navigate to the login page
2. Fill email with credentials from `auth_config.credentials[role].email`
3. Fill password with credentials from `auth_config.credentials[role].password`
4. Click submit
5. Wait for navigation/redirect
6. Screenshot
7. **Assert**: One of:
   - Redirected to dashboard/home (URL no longer contains login path)
   - Dashboard content is visible (sidebar, user name, etc.)
   - Login form is no longer visible
8. If login succeeds:
   - Note the authenticated state for downstream tests
   - Test one protected route to verify session: navigate to a dashboard page
   - Screenshot the authenticated dashboard
   - Verify user-specific content appears (user name, avatar, role indicator)
9. If login fails:
   - **Classify as test-infra issue** if the error suggests credential/config problems (e.g., "Invalid credentials", "Account not found")
   - **Classify as app bug** if the error suggests a code issue (e.g., JavaScript error, blank page, infinite redirect)
   - Screenshot the error state

Repeat for each role in `auth_config.credentials` to verify role-based access:
- User credentials → user dashboard accessible, admin dashboard blocked
- Editor credentials → editor dashboard accessible, admin dashboard blocked
- Admin credentials → admin dashboard accessible, all sections visible

### Step 11: MFA Handling (if detected)

If MFA/2FA is required after login:

1. Check for MFA prompt page (TOTP, passkey, SMS code)
2. If MFA appears:
   - If `auth_config` includes `mfa_secret` for TOTP → generate code via `evaluate_javascript` and submit
   - If `--auth browser` mode → pause and tell user: "MFA required. Please complete MFA manually, then press Enter to continue."
   - If no MFA config → mark step as `skipped_mfa` and note in report
3. After MFA:
   - Verify redirect to dashboard
   - Screenshot authenticated state

### Step 12: Session Persistence Test

After successful login:

1. Navigate to a protected page → should load without re-auth
2. Navigate to another protected page → should still be authenticated
3. **Assert**: Session persists across navigations
4. Check for session timeout warnings or auto-logout indicators

### Step 13: Logout Test (if logout page/button detected)

1. Look for logout button/link in navigation (visually or via page content)
2. If found, click it
3. Screenshot
4. **Assert**: Redirected to login page or homepage
5. Navigate to a protected route → **Assert**: Redirected back to login (session cleared)

## Error Handling

- If no auth pages detected at all, exit with SKIP status
- When `auth_config` is provided, use those credentials for login testing. When NOT provided, test only form rendering, validation, and redirect behavior.
- **Classify failures**: Every auth failure must be classified as either `app_bug` or `test_infra`:
  - `app_bug`: JavaScript errors, blank pages, infinite redirects, broken form submission, incorrect redirect targets
  - `test_infra`: "Invalid credentials" (credentials not seeded), "Account not found" (test user missing), auth provider config errors (Supabase, Auth0, Firebase, Clerk, etc.), MFA required but no config
- If a protected route doesn't redirect (just shows the page), that itself may be a finding — log it as a warning, not a failure
- If OAuth buttons are present (Google, GitHub, etc.), note their presence but do NOT click them (they redirect to external services). Mark in trace as `not_crystallizable`.
- If a CAPTCHA appears, the Chrome extension will pause for manual intervention — note this in the trace
