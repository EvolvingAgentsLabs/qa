---
name: test-navigation
description: Test that all discovered pages load without errors, check for 404s, and verify internal links
category: navigation
chrome_tools:
  - navigate
  - screenshot
  - get_console_logs
  - get_page_content
  - click
  - go_back
crystallizable: true
triggers:
  - "Always runs as part of the full test suite"
---

# Skill: Test Navigation

Test every discovered page route to verify it loads without errors, has no JavaScript exceptions, and internal links work correctly.

**Testing method**: Claude Chrome extension (primary). Trace is recorded for Playwright crystallization.

## Prerequisites

- `{run_dir}/routes.json` must exist (run `discover-routes` first)
- Dev server must be running on the base URL
- Chrome extension must be connected (`/chrome`)

## Steps

### Step 1: Load Route Manifest

Read `{run_dir}/routes.json` and extract all page routes (skip API routes and dynamic routes with required params for now).

Filter to testable routes:
- Include all static routes (no dynamic segments)
- For dynamic routes, use a placeholder value (e.g., `/blog/test-post`)
- Skip catch-all routes unless a known valid path exists

### Step 2: Test Each Page

For each testable route:

1. **Navigate**: Use Chrome extension `navigate` to go to `{base_url}{route_path}`

2. **Screenshot**: Capture a `screenshot` — visually verify the page rendered correctly:
   - Page has visible content (not blank)
   - No error messages or stack traces visible
   - Layout appears reasonable

3. **Console Check**: `get_console_logs` — Record any error-level messages

4. **Page Content**: `get_page_content` — Verify meaningful content exists

5. **Assert**:
   - Page renders with visible content (verify via screenshot)
   - No uncaught JavaScript errors in console
   - Page is not a 404/500 error page

6. **Record Trace**: Log the navigation action with page URL and title for crystallization

### Step 3: Test 404 Handling

1. Navigate to a known non-existent route: `{base_url}/this-page-does-not-exist-qa-test`
2. Screenshot the result
3. **Assert**: The app shows a proper 404 page (not a blank page or crash)
4. Check console for errors

### Step 4: Test Language Switcher (if detected)

If a language switcher was detected during page testing:

1. Navigate to the home page
2. Find and click the language switcher
3. Screenshot the language options
4. If a non-default language option exists:
   - Click the non-default language (e.g., Spanish/Espanol)
   - Wait for page to update
   - Screenshot the page in the new language
   - **Assert**: URL changed to include locale prefix (e.g., `/en/` → `/es/`)
   - **Assert**: Page content visually appears translated
   - Switch back to default language
   - **Assert**: Page returns to original language
5. If no language switcher found, note observation (not a failure)

**Note**: For comprehensive i18n testing, the `test-i18n` flow performs deeper checks (form labels, validation messages, legal pages in all locales).

### Step 5: Test Internal Links

For the home page (or first 3 pages):

1. Navigate to the page
2. Screenshot and examine for links visually
3. Use `get_page_content` to find internal links (hrefs starting with `/`)
4. For each internal link (up to 5 per page):
   - Click the link using `click` (describe the link text)
   - Screenshot the resulting page
   - **Assert**: Navigation occurred (page content changed)
   - **Assert**: No console errors on the new page
   - **Record Trace**: Log the click action with selector info for crystallization
5. Use `go_back` to return to the original page after each link test

### Step 6: Gather Selector Info for Crystallization

For each element interacted with, try to identify stable selectors:
- Use `evaluate_javascript("document.querySelector('a[href=\"/about\"]')?.getAttribute('data-testid')")` to check for test IDs
- Note the link text, ARIA role, and href for selector stabilization

### Step 7: Record Results

Compile all step results into the structured format:

```json
{
  "flow": "navigation",
  "method": "chrome_extension",
  "steps_total": "<count>",
  "steps_passed": "<count>",
  "steps_failed": "<count>",
  "errors": [],
  "screenshots": [],
  "console_errors": []
}
```

Also compile the interaction trace for crystallization.

## Error Handling

- If a page times out, mark it as FAIL and continue to the next page
- If a page returns 500, capture the error page screenshot and continue
- If navigation fails entirely (network error), log the error and skip remaining steps for that page
- If Chrome extension disconnects mid-test, prompt user to `/chrome` and resume
