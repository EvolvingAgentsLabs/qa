# Test Flow Template

Use this template to create custom test skills. Copy this file to `skills/test-your-flow.md` and customize.

---

## Template

```markdown
---
name: test-your-flow
description: Brief description of what this flow tests
category: custom
requires_mcp:
  - browser_navigate
  - browser_snapshot
  - browser_take_screenshot
  - browser_click
  - browser_fill
triggers:
  - "Describe conditions when this flow should run"
  - "e.g., 'When pages with checkout forms are detected'"
---

# Test Flow: Your Flow Name

## Prerequisites

Describe any preconditions:
- Specific routes that must exist
- Data that must be seeded
- Auth state required (logged in/out)

## Steps

### Step 1: Navigate to target page

1. Use `browser_navigate` to go to the target URL
2. Use `browser_snapshot` to capture the DOM state
3. Use `browser_console_messages` to check for JS errors
4. **Assert**: Page loaded without console errors

### Step 2: Describe the action

1. From the snapshot, find the target element by its role/name
2. Use `browser_click` or `browser_fill` with the element's ref
3. Use `browser_snapshot` to capture the updated state
4. **Assert**: Describe what should have changed

### Step 3: Verify the result

1. Check the DOM snapshot for expected changes
2. Use `browser_take_screenshot` to capture the final state
3. **Assert**: Describe the expected outcome

## Error Handling

- If Step N fails, capture a screenshot and log the error
- Continue to the next step unless it depends on the failed step
- If a critical step fails (marked with [CRITICAL]), abort the flow

## Assertions

List all assertions made in this flow:
1. Page loads without console errors
2. Target element is found in the DOM
3. Action produces the expected result

## Screenshots

Capture screenshots at these points:
- After initial page load: `{flow}-initial-{step}.png`
- On assertion failure: `{flow}-error-{step}.png`
- At flow completion: `{flow}-final-{step}.png`
```

---

## Guidelines

### Naming
- File name: `test-{your-flow}.md` (lowercase, hyphen-separated)
- Flow name in frontmatter: `test-{your-flow}`
- Screenshot prefix: `{your-flow}-{page}-{step}.png`

### Categories
Use one of: `navigation`, `forms`, `auth`, `responsive`, `api`, `accessibility`, `performance`, `custom`

### Writing Good Steps
1. Each step should have exactly one action and one assertion
2. Always snapshot after navigation or interaction
3. Always check console messages after page loads
4. Reference elements by their accessible role and name, not CSS classes
5. Include fallback behavior if an element isn't found

### Testing Dynamic Content
For pages with dynamic data:
- Use sample/placeholder values for dynamic segments (e.g., `/blog/test-post`)
- Check that the page structure renders correctly even if data is empty
- Verify loading states appear and resolve
