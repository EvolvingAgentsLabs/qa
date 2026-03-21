---
name: test-forms
description: Find forms on pages, test validation, submission, and error/success states
category: forms
chrome_tools:
  - navigate
  - screenshot
  - get_console_logs
  - get_page_content
  - click
  - type_text
  - press_key
  - evaluate_javascript
crystallizable: true
triggers:
  - "When pages with form elements are detected during route scanning"
---

# Skill: Test Forms

Find all forms across discovered pages, test required field validation, form submission, error messages, and success states.

**Testing method**: Claude Chrome extension (primary). Trace is recorded for Playwright crystallization.

## Prerequisites

- `qa-reports/routes.json` must exist
- Dev server must be running
- Chrome extension must be connected (`/chrome`)

## Steps

### Step 1: Identify Pages with Forms

For each page route in the manifest:

1. Navigate to the page using Chrome extension `navigate`
2. Screenshot the page — visually look for form elements
3. Use `get_page_content` to find form elements in the page content
4. Use `evaluate_javascript` to detect forms programmatically:
   ```javascript
   JSON.stringify(Array.from(document.querySelectorAll('form, input, textarea, select')).map(el => ({
     tag: el.tagName,
     type: el.type || '',
     name: el.name || '',
     id: el.id || '',
     testid: el.getAttribute('data-testid') || '',
     required: el.required || false,
     placeholder: el.placeholder || ''
   })))
   ```
5. Build a list of pages that contain forms and their form fields

If no forms are found across any page, report "No forms detected" and exit with status SKIP.

### Step 2: Test Empty Form Submission

For each page with a form:

1. Navigate to the page
2. Screenshot the initial form state
3. Find the submit button (visually or via `get_page_content`)
4. Click submit without filling any fields
5. Screenshot after submission attempt
6. **Assert**: Validation messages appear for required fields (check visually and via page content)
7. Screenshot: `forms-{page}-empty-submit-{step}.png`
8. Check console for errors
9. **Record Trace**: Log the click action with selector info

### Step 3: Test Required Field Validation

For each form, using the field info from Step 1:

1. Fill all fields EXCEPT one required field using `type_text`
2. Click submit
3. Screenshot
4. **Assert**: Validation error appears for the unfilled required field
5. Screenshot the validation state
6. **Record Trace**: Log all fill and click actions with selectors

### Step 4: Test Valid Form Submission

For each form:

1. Navigate fresh to the page
2. Screenshot the fresh form
3. Fill all fields with valid test data using `type_text`:
   - Text inputs: "Test Value"
   - Email inputs: "test@example.com"
   - Password inputs: "TestPassword123!"
   - Number inputs: "42"
   - Phone inputs: "+1234567890"
   - URL inputs: "https://example.com"
   - Textarea: "This is a test message for QA validation."
   - Select: Use `select_option` to choose the first non-empty option
   - Checkboxes: `click` to check them
4. Screenshot the filled form
5. Click submit
6. Wait a moment for response
7. Screenshot the result
8. **Assert**: One of the following indicates success:
   - Success message appears (check visually in screenshot)
   - Page navigated to a thank-you/confirmation page
   - Form fields were cleared
   - No error messages visible
9. Check console for errors
10. **Record Trace**: Log all interactions for crystallization

### Step 5: Test Input Constraints

For each form, if specific input types are detected:

- **Email field**: Type invalid email ("not-an-email") → click submit → assert validation error
- **Number field**: Type text value ("abc") → click submit → assert validation error
- **URL field**: Type invalid URL ("not-a-url") → click submit → assert validation error

Screenshot each validation state.

### Step 6: Record Results

Compile results per form, then aggregate:

```json
{
  "flow": "forms",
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

- If no submit button is found, try pressing Enter via `press_key` in the last input field
- If form submission triggers a page reload, re-navigate and re-screenshot
- If form submission triggers a network error, check console logs for details
- Continue testing remaining forms even if one form's tests fail
