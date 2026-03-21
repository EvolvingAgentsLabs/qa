# Test Flow Template

Use this template to create custom test skills. Copy this file to `skills/test-your-flow.md` and customize.

---

## Template

```markdown
---
name: test-your-flow
description: Brief description of what this flow tests
category: custom
chrome_tools:
  - navigate
  - screenshot
  - get_console_logs
  - click
  - type_text
crystallizable: true
triggers:
  - "Describe conditions when this flow should run"
  - "e.g., 'When pages with checkout forms are detected'"
---

# Test Flow: Your Flow Name

**Testing method**: Claude Chrome extension (primary). Trace is recorded for Playwright crystallization.

## Prerequisites

Describe any preconditions:
- Specific routes that must exist
- Data that must be seeded
- Auth state required (logged in/out)

## Steps

### Step 1: Navigate to target page

1. Use Chrome extension `navigate` to go to the target URL
2. Take a `screenshot` — visually verify the page loaded correctly
3. Check `get_console_logs` for JavaScript errors
4. **Assert**: Page loaded without console errors
5. **Record Trace**: Log navigation action with URL and page title

### Step 2: Describe the action

1. Visually identify the target element in the screenshot
2. Use `click` or `type_text` to interact with the element
3. Take a `screenshot` to capture the updated state
4. **Assert**: Describe what should have changed
5. **Record Trace**: Log the interaction with selector info:
   - Use `evaluate_javascript` to get data-testid, id, or ARIA role
   - Note the element's text content as fallback

### Step 3: Verify the result

1. Take a `screenshot` to capture the final state
2. Use `get_page_content` to check for expected text
3. Check `get_console_logs` for any new errors
4. **Assert**: Describe the expected outcome

## Error Handling

- If Step N fails, capture a screenshot and log the error
- Continue to the next step unless it depends on the failed step
- If a critical step fails (marked with [CRITICAL]), abort the flow

## Assertions

List all assertions made in this flow:
1. Page loads without console errors
2. Target element is found on the page
3. Action produces the expected result

## Screenshots

Capture screenshots at these points:
- After initial page load: `{flow}-initial-{step}.png`
- After each interaction: `{flow}-{action}-{step}.png`
- On assertion failure: `{flow}-error-{step}.png`
- At flow completion: `{flow}-final-{step}.png`

## Crystallization Notes

Mark steps that CANNOT be crystallized to Playwright:
- Steps requiring visual judgment (e.g., "does this look right?")
- Steps involving OAuth redirects or CAPTCHAs
- Steps that depend on Claude's adaptive behavior

For crystallizable steps, ensure selector recording:
- Always try `evaluate_javascript` to get data-testid first
- Fall back to id, ARIA role+name, text content, then CSS path
```

---

## Guidelines

### Naming
- File name: `test-{your-flow}.md` (lowercase, hyphen-separated)
- Flow name in frontmatter: `test-{your-flow}`
- Screenshot prefix: `{your-flow}-{page}-{step}.png`

### Categories
Use one of: `navigation`, `forms`, `auth`, `responsive`, `api`, `accessibility`, `performance`, `custom`

### Crystallizability
Set `crystallizable` in frontmatter to:
- `true` — All steps can be converted to Playwright
- `partial` — Some steps require Chrome extension (e.g., OAuth, CAPTCHA, visual judgment)
- `false` — Flow inherently requires Claude's intelligence (rare)

### Writing Good Steps
1. Each step should have exactly one action and one assertion
2. Always screenshot after navigation or interaction
3. Always check console logs after page loads
4. Describe elements naturally first, then identify stable selectors
5. Record trace entries for every interaction (enables crystallization)

### Testing Dynamic Content
For pages with dynamic data:
- Use sample/placeholder values for dynamic segments (e.g., `/blog/test-post`)
- Check that the page structure renders correctly even if data is empty
- Verify loading states appear and resolve

### Selector Recording for Crystallization
For each element you interact with, use `evaluate_javascript` to gather selector info:
```javascript
// Check for data-testid (most stable)
document.querySelector('button[type="submit"]')?.getAttribute('data-testid')

// Check for id
document.querySelector('button[type="submit"]')?.id

// Check ARIA attributes
document.querySelector('button[type="submit"]')?.getAttribute('aria-label')
```

Record ALL available selectors — the CrystallizationAgent will pick the most stable one.
