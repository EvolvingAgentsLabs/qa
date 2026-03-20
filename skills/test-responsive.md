---
name: test-responsive
description: Test pages at three viewport sizes (mobile, tablet, desktop) and capture comparison screenshots
category: responsive
requires_mcp:
  - browser_navigate
  - browser_snapshot
  - browser_take_screenshot
  - browser_console_messages
  - browser_resize
triggers:
  - "Always runs as part of the full test suite"
---

# Skill: Test Responsive

Test pages at three standard viewport sizes to verify responsive layout behavior. Captures comparison screenshots at each breakpoint.

## Prerequisites

- `qa-reports/routes.json` must exist
- Dev server must be running

## Viewport Sizes

| Name | Width | Height |
|------|-------|--------|
| Mobile | 375px | 812px |
| Tablet | 768px | 1024px |
| Desktop | 1440px | 900px |

## Steps

### Step 1: Select Pages to Test

From the route manifest, select up to 5 key pages for responsive testing:

Priority order:
1. Home page (`/`)
2. Any page with complex layout (detected during navigation testing)
3. Pages with forms
4. Pages with navigation menus
5. Other static pages

Skip dynamic routes and API routes.

### Step 2: Test at Desktop (1440px)

Set viewport to desktop first (baseline):

1. Resize: `browser_resize({ width: 1440, height: 900 })`

For each selected page:
1. Navigate: `browser_navigate({ url: "{base_url}{route}" })`
2. Snapshot: `browser_snapshot()`
3. **Assert**:
   - Content does not overflow horizontally
   - Navigation menu is visible (if present)
   - No layout issues in snapshot
4. Screenshot: `responsive-desktop-{page}-{step}.png`
5. Console check: `browser_console_messages()`

### Step 3: Test at Tablet (768px)

1. Resize: `browser_resize({ width: 768, height: 1024 })`

For each selected page:
1. Navigate: `browser_navigate({ url: "{base_url}{route}" })`
2. Snapshot: `browser_snapshot()`
3. **Assert**:
   - Content adapts to medium width
   - No horizontal overflow
   - Images/media scale appropriately (if visible in snapshot)
4. Screenshot: `responsive-tablet-{page}-{step}.png`
5. Console check: `browser_console_messages()`

### Step 4: Test at Mobile (375px)

1. Resize: `browser_resize({ width: 375, height: 812 })`

For each selected page:
1. Navigate: `browser_navigate({ url: "{base_url}{route}" })`
2. Snapshot: `browser_snapshot()`
3. **Assert**:
   - Content fits within mobile width
   - Navigation may have collapsed to hamburger menu
   - Text is not clipped or overflowing
   - Form inputs are full-width or adequately sized
4. Screenshot: `responsive-mobile-{page}-{step}.png`
5. Console check: `browser_console_messages()`

### Step 5: Test Mobile Navigation (if hamburger menu detected)

At mobile viewport (375px):

1. Navigate to home page
2. Snapshot — look for hamburger menu icon (button with "menu" or "navigation" role, or three-line icon)
3. If found:
   - Click the hamburger menu: `browser_click({ element: "Menu button", ref: "<ref>" })`
   - Snapshot
   - **Assert**: Navigation menu opens/expands
   - Screenshot: `responsive-mobile-menu-open-{step}.png`
   - Click the menu again or click a close button
   - Snapshot
   - **Assert**: Menu closes
4. If no hamburger found, note this (not necessarily a failure — some sites keep full nav on mobile)

### Step 6: Reset Viewport

Reset to desktop viewport for any subsequent tests:
```
browser_resize({ width: 1440, height: 900 })
```

### Step 7: Record Results

```json
{
  "flow": "responsive",
  "steps_total": "<count>",
  "steps_passed": "<count>",
  "steps_failed": "<count>",
  "errors": [],
  "screenshots": [],
  "console_errors": []
}
```

## Error Handling

- If `browser_resize` is not available, skip this flow entirely with a note
- If a page looks broken at a particular viewport, capture the screenshot and mark as FAIL but continue
- Some pages may intentionally not be responsive (e.g., admin dashboards) — still capture screenshots for manual review
- Console errors that only appear at specific viewports are noteworthy — flag them in the report
