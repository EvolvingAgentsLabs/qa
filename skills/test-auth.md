---
name: test-auth
description: Test authentication flows — login, signup, logout, and protected route redirects
category: auth
requires_mcp:
  - browser_navigate
  - browser_snapshot
  - browser_take_screenshot
  - browser_console_messages
  - browser_click
  - browser_fill
  - browser_press_key
triggers:
  - "When auth-related pages are detected (login, signup, signin, register, auth)"
---

# Skill: Test Auth

Test authentication flows if auth-related pages are detected. This includes login page rendering, signup page rendering, form validation, and protected route redirect behavior.

## Prerequisites

- `qa-reports/routes.json` must exist
- Dev server must be running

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

1. Navigate to it: `browser_navigate({ url: "{base_url}{login_path}" })`
2. Snapshot: `browser_snapshot()`
3. **Assert**:
   - Page renders without errors
   - A form with email/username and password fields is visible
   - A submit/login button exists
4. Screenshot: `auth-login-render-001.png`
5. Check console for errors

### Step 3: Test Login Validation

1. Click the login/submit button without filling any fields
2. Snapshot
3. **Assert**: Validation errors appear (required fields)
4. Screenshot: `auth-login-empty-002.png`

5. Fill email with invalid value (e.g., "notanemail")
6. Fill password with short value (e.g., "x")
7. Click submit
8. Snapshot
9. **Assert**: Validation or error message appears
10. Screenshot: `auth-login-invalid-003.png`

### Step 4: Test Login with Invalid Credentials

1. Fill email with `qatest@nonexistent.example.com`
2. Fill password with `WrongPassword123!`
3. Click submit
4. Wait 3 seconds: `browser_wait({ time: 3000 })`
5. Snapshot
6. **Assert**: Error message appears (e.g., "Invalid credentials", "User not found")
7. **Assert**: Page stays on login (not redirected to dashboard)
8. Screenshot: `auth-login-wrong-creds-004.png`
9. Check console for errors (expect no uncaught errors)

### Step 5: Test Signup Page Rendering

If a signup page exists:

1. Navigate to it: `browser_navigate({ url: "{base_url}{signup_path}" })`
2. Snapshot
3. **Assert**:
   - Page renders without errors
   - Registration form fields are visible (name, email, password, etc.)
   - A submit/register button exists
4. Screenshot: `auth-signup-render-005.png`

### Step 6: Test Signup Validation

1. Click the register/submit button without filling any fields
2. Snapshot
3. **Assert**: Validation errors appear
4. Screenshot: `auth-signup-empty-006.png`

### Step 7: Test Protected Route Redirects

Look for routes that might be protected (common patterns):
- `/dashboard`, `/profile`, `/settings`, `/account`
- `/admin`, `/admin/*`

For each potentially protected route:

1. Navigate to it (while unauthenticated): `browser_navigate({ url: "{base_url}{protected_path}" })`
2. Wait 2 seconds for redirect: `browser_wait({ time: 2000 })`
3. Snapshot
4. **Assert**: One of:
   - Redirected to login page (URL contains login/signin path)
   - Access denied / unauthorized message displayed
   - 401/403 error page shown
5. Screenshot: `auth-redirect-{page}-{step}.png`

### Step 8: Test Login/Signup Navigation

If both login and signup pages exist:

1. Navigate to login page
2. Snapshot — look for a "Sign up" or "Register" link
3. If found, click it
4. **Assert**: Navigated to signup page
5. Snapshot on signup page — look for a "Log in" or "Sign in" link
6. If found, click it
7. **Assert**: Navigated back to login page

### Step 9: Record Results

```json
{
  "flow": "auth",
  "steps_total": "<count>",
  "steps_passed": "<count>",
  "steps_failed": "<count>",
  "steps_skipped": "<count>",
  "errors": [],
  "screenshots": [],
  "console_errors": []
}
```

## Error Handling

- If no auth pages detected at all, exit with SKIP status
- Do NOT attempt to create real accounts or log in with real credentials
- If a protected route doesn't redirect (just shows the page), that itself may be a finding — log it as a warning, not a failure
- If OAuth buttons are present (Google, GitHub, etc.), note their presence but do NOT click them (they redirect to external services)
