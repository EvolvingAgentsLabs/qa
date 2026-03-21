---
name: test-accessibility
description: Test pages for WCAG 2.1 AA accessibility compliance — keyboard navigation, ARIA, contrast, headings, form labels, focus management
category: accessibility
chrome_tools:
  - navigate
  - screenshot
  - get_console_logs
  - get_page_content
  - click
  - press_key
  - evaluate_javascript
crystallizable: partial
triggers:
  - "Always runs as part of the full test suite"
  - "Especially important for healthcare, government, and financial applications"
---

# Skill: Test Accessibility

Test discovered pages for WCAG 2.1 Level AA compliance. Uses a combination of automated DOM checks via `evaluate_javascript` and visual inspection via Claude's screenshot analysis.

**Testing method**: Claude Chrome extension (primary). Partially crystallizable — automated DOM checks crystallize, visual inspection checks do not.

## Prerequisites

- `{run_dir}/routes.json` must exist
- Dev server must be running
- Chrome extension must be connected (`/chrome`)

## Pages to Test

Select up to 5 key pages for accessibility testing (prioritize pages with forms and interactive elements):

1. Home page (`/`)
2. Login page (if exists)
3. Primary form page (signup, contact, etc.)
4. Dashboard or main authenticated page (if accessible)
5. Any page with complex interactive elements (tables, modals, dropdowns)

## Steps

### Step 1: Heading Hierarchy

For each selected page:

1. Navigate to the page
2. Use `evaluate_javascript` to extract all headings:
   ```javascript
   JSON.stringify(Array.from(document.querySelectorAll('h1, h2, h3, h4, h5, h6')).map(h => ({
     tag: h.tagName,
     text: h.textContent?.trim().substring(0, 80),
     level: parseInt(h.tagName[1])
   })))
   ```
3. **Assert**:
   - Exactly one `<h1>` exists per page
   - Heading levels don't skip (no h1 → h3 without h2)
   - Headings are non-empty
4. Screenshot and record findings

### Step 2: Image Alt Text

For each selected page:

1. Use `evaluate_javascript` to find images without alt text:
   ```javascript
   JSON.stringify(Array.from(document.querySelectorAll('img')).filter(img => !img.alt && !img.getAttribute('role')?.includes('presentation')).map(img => ({
     src: img.src?.substring(0, 100),
     width: img.width,
     height: img.height,
     hasAlt: !!img.alt,
     role: img.getAttribute('role')
   })))
   ```
2. **Assert**: All meaningful images have non-empty `alt` attributes
3. Decorative images should have `alt=""` or `role="presentation"`

### Step 3: Form Labels and ARIA

For each page with forms:

1. Use `evaluate_javascript` to check form accessibility:
   ```javascript
   JSON.stringify(Array.from(document.querySelectorAll('input, select, textarea')).filter(el => el.type !== 'hidden').map(el => {
     const id = el.id;
     const label = id ? document.querySelector(`label[for="${id}"]`) : null;
     const ariaLabel = el.getAttribute('aria-label');
     const ariaLabelledBy = el.getAttribute('aria-labelledby');
     const placeholder = el.placeholder;
     return {
       tag: el.tagName,
       type: el.type || 'text',
       name: el.name,
       id: id || null,
       hasLabel: !!label,
       labelText: label?.textContent?.trim().substring(0, 50) || null,
       ariaLabel: ariaLabel,
       ariaLabelledBy: ariaLabelledBy,
       placeholder: placeholder || null,
       hasAccessibleName: !!(label || ariaLabel || ariaLabelledBy)
     };
   }))
   ```
2. **Assert**: Every visible input has at least one of:
   - An associated `<label>` with `for` attribute matching the input's `id`
   - An `aria-label` attribute
   - An `aria-labelledby` attribute
3. **Assert**: Required fields have `aria-required="true"` or `required` attribute
4. Screenshot the form and note any unlabeled inputs

### Step 4: Color Contrast (Visual Inspection)

For each selected page:

1. Screenshot the page
2. **Visual inspection**: Look for text that appears hard to read due to low contrast:
   - Light gray text on white backgrounds
   - Low-contrast placeholder text in form inputs
   - Colored text on colored backgrounds
   - Small text with insufficient contrast
3. Use `evaluate_javascript` to check computed styles on key elements:
   ```javascript
   JSON.stringify(Array.from(document.querySelectorAll('p, span, a, label, button, h1, h2, h3')).slice(0, 20).map(el => {
     const style = window.getComputedStyle(el);
     return {
       tag: el.tagName,
       text: el.textContent?.trim().substring(0, 30),
       color: style.color,
       backgroundColor: style.backgroundColor,
       fontSize: style.fontSize
     };
   }))
   ```
4. **Assert**: Text elements meet WCAG AA contrast ratios:
   - Normal text (< 18pt): minimum 4.5:1 contrast ratio
   - Large text (>= 18pt or 14pt bold): minimum 3:1 contrast ratio
5. Note any potential contrast issues for manual review

### Step 5: Keyboard Navigation

For each selected page:

1. Navigate to the page
2. Use `press_key` with "Tab" to tab through all interactive elements
3. After each Tab press:
   - Use `evaluate_javascript` to check which element has focus:
     ```javascript
     JSON.stringify({
       tag: document.activeElement?.tagName,
       id: document.activeElement?.id,
       type: document.activeElement?.type,
       text: document.activeElement?.textContent?.trim().substring(0, 50),
       role: document.activeElement?.getAttribute('role'),
       tabIndex: document.activeElement?.tabIndex,
       hasFocusRing: window.getComputedStyle(document.activeElement)?.outlineStyle !== 'none'
     })
     ```
   - Screenshot to verify focus indicator is visible
4. **Assert**:
   - Tab order follows a logical sequence (generally left-to-right, top-to-bottom)
   - All interactive elements (links, buttons, inputs) are reachable via Tab
   - Focus indicator is visible on each focused element (outline, ring, highlight)
   - No focus traps (Tab doesn't get stuck in a section)
5. Test `press_key("Escape")` on modals/dropdowns — should close them
6. Test `press_key("Enter")` on focused buttons — should activate them

### Step 6: ARIA Roles and Landmarks

For each selected page:

1. Use `evaluate_javascript` to check landmark structure:
   ```javascript
   JSON.stringify({
     landmarks: Array.from(document.querySelectorAll('[role], main, nav, header, footer, aside, section[aria-label], section[aria-labelledby]')).map(el => ({
       tag: el.tagName,
       role: el.getAttribute('role') || el.tagName.toLowerCase(),
       label: el.getAttribute('aria-label') || el.getAttribute('aria-labelledby') || null
     })),
     hasMain: !!document.querySelector('main, [role="main"]'),
     hasNav: !!document.querySelector('nav, [role="navigation"]'),
     hasSkipLink: !!document.querySelector('a[href="#main"], a[href="#content"], .skip-link, .sr-only a')
   })
   ```
2. **Assert**:
   - Page has a `<main>` or `role="main"` landmark
   - Page has navigation landmark (`<nav>` or `role="navigation"`)
   - Interactive widgets use appropriate ARIA roles (dialog, alert, tab, etc.)
3. Check for skip-to-content link (first Tab stop should be skip link)

### Step 7: Dynamic Content Accessibility

If the page has dynamic elements (modals, dropdowns, alerts):

1. Trigger a modal (if exists):
   - Click the trigger button
   - **Assert**: Focus moves to the modal
   - **Assert**: Modal has `role="dialog"` and `aria-modal="true"`
   - **Assert**: Modal has an accessible name (`aria-label` or `aria-labelledby`)
   - Tab within the modal — **Assert**: Focus is trapped inside
   - Press Escape — **Assert**: Modal closes and focus returns to trigger

2. Trigger error messages (submit empty form):
   - **Assert**: Error messages have `role="alert"` or `aria-live="polite"` or `aria-live="assertive"`
   - **Assert**: Error messages are associated with their input via `aria-describedby`

3. Check loading states (if visible):
   - **Assert**: Loading indicators have `aria-busy="true"` or `role="status"`

### Step 8: Record Results

Compile accessibility findings:

```json
{
  "flow": "accessibility",
  "method": "chrome_extension",
  "steps_total": "<count>",
  "steps_passed": "<count>",
  "steps_failed": "<count>",
  "a11y_findings": [
    {
      "id": "A11Y-001",
      "severity": "medium",
      "wcag_criterion": "1.1.1 Non-text Content",
      "title": "3 images missing alt text on /signup",
      "page": "/signup",
      "elements_affected": 3,
      "remediation": "Add descriptive alt text to all informational images"
    }
  ],
  "errors": [],
  "screenshots": [],
  "console_errors": []
}
```

### Severity Classification for Accessibility

| Severity | WCAG Level | Examples |
|----------|-----------|---------|
| High | Level A violation | Missing alt text on informational images, no keyboard access to interactive elements, missing form labels |
| Medium | Level AA violation | Insufficient color contrast, missing focus indicators, heading hierarchy issues |
| Low | Best practice / Level AAA | Missing skip links, suboptimal ARIA usage, redundant roles |

## Error Handling

- If `evaluate_javascript` fails on a page, fall back to visual inspection via screenshots
- If keyboard navigation gets stuck (focus trap), note it as a finding and use `navigate` to continue
- Continue testing all pages even if one page has many accessibility issues
- For authenticated pages that redirect to login, mark as `skipped_no_auth`
