---
name: test-forms
description: Find forms on pages, test validation, submission, and error/success states
category: forms
requires_mcp:
  - browser_navigate
  - browser_snapshot
  - browser_take_screenshot
  - browser_console_messages
  - browser_click
  - browser_fill
  - browser_press_key
triggers:
  - "When pages with form elements are detected during route scanning"
---

# Skill: Test Forms

Find all forms across discovered pages, test required field validation, form submission, error messages, and success states.

## Prerequisites

- `qa-reports/routes.json` must exist
- Dev server must be running

## Steps

### Step 1: Identify Pages with Forms

For each page route in the manifest:

1. Navigate to the page: `browser_navigate({ url: "{base_url}{route}" })`
2. Snapshot: `browser_snapshot()`
3. Search the snapshot for form elements:
   - Elements with role "form"
   - `<input>`, `<textarea>`, `<select>` elements
   - Buttons with type "submit" or text like "Submit", "Send", "Save"
4. Build a list of pages that contain forms and their form fields

If no forms are found across any page, report "No forms detected" and exit with status SKIP.

### Step 2: Test Empty Form Submission

For each page with a form:

1. Navigate to the page
2. Snapshot to get element refs
3. Find the submit button
4. Click submit without filling any fields: `browser_click({ element: "Submit button", ref: "<ref>" })`
5. Snapshot after submission
6. **Assert**: Validation messages appear for required fields
7. Screenshot: `forms-{page}-empty-submit-{step}.png`
8. Check console for errors

### Step 3: Test Required Field Validation

For each form, identify required fields (fields with `required` attribute or `aria-required="true"`):

1. Fill all fields EXCEPT one required field
2. Click submit
3. Snapshot
4. **Assert**: Validation error appears for the unfilled required field
5. Screenshot the validation state

### Step 4: Test Valid Form Submission

For each form:

1. Navigate fresh to the page
2. Snapshot to get element refs
3. Fill all fields with valid test data:
   - Text inputs: "Test Value"
   - Email inputs: "test@example.com"
   - Password inputs: "TestPassword123!"
   - Number inputs: "42"
   - Phone inputs: "+1234567890"
   - URL inputs: "https://example.com"
   - Textarea: "This is a test message for QA validation."
   - Select: Choose the first non-empty option
   - Checkboxes: Check them
4. Click submit
5. Wait 2 seconds for response: `browser_wait({ time: 2000 })`
6. Snapshot
7. **Assert**: One of the following indicates success:
   - Success message appears in the DOM
   - Page navigated to a thank-you/confirmation page
   - Form fields were cleared
   - No error messages visible
8. Screenshot: `forms-{page}-valid-submit-{step}.png`
9. Check console for errors

### Step 5: Test Input Constraints

For each form, if specific input types are detected:

- **Email field**: Try invalid email ("not-an-email") → assert validation error
- **Number field**: Try text value ("abc") → assert validation error
- **URL field**: Try invalid URL ("not-a-url") → assert validation error
- **Min/max length**: Try values outside bounds → assert validation error

### Step 6: Record Results

Compile results per form, then aggregate:

```json
{
  "flow": "forms",
  "steps_total": "<count>",
  "steps_passed": "<count>",
  "steps_failed": "<count>",
  "errors": [],
  "screenshots": [],
  "console_errors": []
}
```

## Error Handling

- If no submit button is found, try pressing Enter in the last input field
- If form submission triggers a page reload, re-navigate and re-snapshot
- If form submission triggers a network request that fails, log the error from console messages
- Continue testing remaining forms even if one form's tests fail
