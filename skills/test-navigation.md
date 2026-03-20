---
name: test-navigation
description: Test that all discovered pages load without errors, check for 404s, and verify internal links
category: navigation
requires_mcp:
  - browser_navigate
  - browser_snapshot
  - browser_take_screenshot
  - browser_console_messages
  - browser_click
triggers:
  - "Always runs as part of the full test suite"
---

# Skill: Test Navigation

Test every discovered page route to verify it loads without errors, has no JavaScript exceptions, and internal links work correctly.

## Prerequisites

- `qa-reports/routes.json` must exist (run `discover-routes` first)
- Dev server must be running on the base URL

## Steps

### Step 1: Load Route Manifest

Read `qa-reports/routes.json` and extract all page routes (skip API routes and dynamic routes with required params for now).

Filter to testable routes:
- Include all static routes (no dynamic segments)
- For dynamic routes, use a placeholder value (e.g., `/blog/test-post`)
- Skip catch-all routes unless a known valid path exists

### Step 2: Test Each Page

For each testable route:

1. **Navigate**: `browser_navigate({ url: "{base_url}{route_path}" })`

2. **Snapshot**: `browser_snapshot()` — Verify page rendered (DOM has content beyond just `<html>` shell)

3. **Console Check**: `browser_console_messages()` — Record any error-level messages

4. **Screenshot**: `browser_take_screenshot()` — Capture the page state
   - Save as `navigation-{page_name}-{step}.png`

5. **Assert**:
   - Page DOM snapshot is non-empty (has meaningful content)
   - No uncaught JavaScript errors in console
   - Page is not a 404/500 error page (check for error indicators in DOM)

### Step 3: Test 404 Handling

1. Navigate to a known non-existent route: `{base_url}/this-page-does-not-exist-qa-test`
2. Snapshot the page
3. **Assert**: The app shows a proper 404 page (not a blank page or crash)
4. Screenshot the 404 page

### Step 4: Test Internal Links

For the home page (or first 3 pages):

1. Navigate to the page
2. Snapshot to find all links (`<a>` elements with `href` starting with `/`)
3. For each internal link (up to 5 per page):
   - Click the link using `browser_click`
   - Snapshot the resulting page
   - **Assert**: Navigation occurred (URL changed or content changed)
   - **Assert**: No console errors on the new page
4. Use `browser_go_back` to return to the original page after each link test

### Step 5: Record Results

Compile all step results into the structured format:

```json
{
  "flow": "navigation",
  "steps_total": "<count>",
  "steps_passed": "<count>",
  "steps_failed": "<count>",
  "errors": [],
  "screenshots": [],
  "console_errors": []
}
```

## Error Handling

- If a page times out, mark it as FAIL and continue to the next page
- If a page returns 500, capture the error page screenshot and continue
- If navigation fails entirely (network error), log the error and skip remaining steps for that page
