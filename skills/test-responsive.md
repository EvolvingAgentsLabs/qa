---
name: test-responsive
description: Test pages at three viewport sizes (mobile, tablet, desktop) and capture comparison screenshots
category: responsive
chrome_tools:
  - navigate
  - screenshot
  - get_console_logs
  - click
  - evaluate_javascript
crystallizable: true
triggers:
  - "Always runs as part of the full test suite"
---

# Skill: Test Responsive

Test pages at three standard viewport sizes to verify responsive layout behavior. Captures comparison screenshots at each breakpoint.

**Testing method**: Claude Chrome extension (primary). Claude's visual analysis is especially valuable here — it can detect layout issues that selector-based tests miss. Trace is recorded for Playwright crystallization.

## Prerequisites

- `qa-reports/routes.json` must exist
- Dev server must be running
- Chrome extension must be connected (`/chrome`)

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
2. Any page with complex layout
3. Pages with forms
4. Pages with navigation menus
5. Other static pages

Skip dynamic routes and API routes.

### Step 2: Test at Desktop (1440px)

Set viewport to desktop first (baseline):

1. Resize the browser window using `evaluate_javascript`:
   ```javascript
   window.resizeTo(1440, 900)
   ```
   Or use the Chrome DevTools protocol via the extension if available.

For each selected page:
1. Navigate to the page
2. Screenshot — visually verify:
   - Content fills the width appropriately
   - Navigation menu is fully visible
   - No layout issues
   - Images and media display correctly
3. `get_console_logs` — check for errors
4. Screenshot: `responsive-desktop-{page}-{step}.png`
5. **Record Trace**: Log navigation and viewport size

### Step 3: Test at Tablet (768px)

1. Resize to tablet: `evaluate_javascript("window.resizeTo(768, 1024)")`

For each selected page:
1. Navigate to the page
2. Screenshot — visually verify:
   - Content adapts to medium width
   - No horizontal scrollbar / overflow
   - Images scale appropriately
   - Navigation may start to adapt
3. `get_console_logs` — check for errors
4. Screenshot: `responsive-tablet-{page}-{step}.png`

### Step 4: Test at Mobile (375px)

1. Resize to mobile: `evaluate_javascript("window.resizeTo(375, 812)")`

For each selected page:
1. Navigate to the page
2. Screenshot — visually verify:
   - Content fits within mobile width (no horizontal overflow)
   - Text is readable
   - Navigation may have collapsed to hamburger menu
   - Form inputs are adequately sized
   - Touch targets appear large enough
3. `get_console_logs` — check for errors
4. Screenshot: `responsive-mobile-{page}-{step}.png`

### Step 5: Test Mobile Navigation (if hamburger menu detected)

At mobile viewport (375px):

1. Navigate to home page
2. Screenshot — look for hamburger menu icon visually
3. If found:
   - Click the hamburger menu
   - Screenshot
   - **Assert**: Navigation menu opens/expands (verify visually)
   - Screenshot: `responsive-mobile-menu-open-{step}.png`
   - Click the menu again or a close button
   - Screenshot
   - **Assert**: Menu closes
4. If no hamburger found, note this observation (not necessarily a failure)

### Step 6: Visual Comparison

For the home page, compare the three screenshots side by side:
- Desktop: `responsive-desktop-home-*.png`
- Tablet: `responsive-tablet-home-*.png`
- Mobile: `responsive-mobile-home-*.png`

Note any issues:
- Content that overflows at smaller viewpoints
- Elements that disappear unexpectedly
- Text that becomes unreadable
- Images that don't scale

### Step 7: Reset Viewport

Reset to desktop viewport:
```javascript
window.resizeTo(1440, 900)
```

### Step 8: Record Results

```json
{
  "flow": "responsive",
  "method": "chrome_extension",
  "steps_total": "<count>",
  "steps_passed": "<count>",
  "steps_failed": "<count>",
  "errors": [],
  "screenshots": [],
  "console_errors": []
}
```

Also compile the interaction trace for crystallization (viewport changes + navigations).

## Error Handling

- If viewport resize doesn't work via `evaluate_javascript`, note this and test at the browser's current size
- If a page looks broken at a particular viewport, capture the screenshot and mark as FAIL but continue
- Some pages may intentionally not be responsive (e.g., admin dashboards) — still capture screenshots for manual review
- Console errors that only appear at specific viewports are noteworthy — flag them in the report
