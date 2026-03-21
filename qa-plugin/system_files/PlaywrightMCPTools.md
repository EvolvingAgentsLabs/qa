# Playwright MCP Tools Reference

Reference for Playwright MCP tools used as the **crystallization target**. Chrome extension tests are converted to Playwright scripts using these APIs for CI/CD automation.

The Playwright MCP server (`@playwright/mcp@latest`) can also be used directly if Chrome extension is unavailable.

## Navigation

### `browser_navigate`
Navigate to a URL.
```
Parameters:
  - url (string, required): The URL to navigate to
```
Example: Navigate to the home page
```
browser_navigate({ url: "http://localhost:3000" })
```

### `browser_go_back`
Go back to the previous page.
```
Parameters: none
```

### `browser_go_forward`
Go forward to the next page.
```
Parameters: none
```

### `browser_wait`
Wait for a specified time.
```
Parameters:
  - time (number, required): Time to wait in milliseconds
```

## Page Inspection

### `browser_snapshot`
Capture an accessibility snapshot of the current page. Returns a structured representation of the page DOM including element roles, names, and ref attributes for targeting.
```
Parameters: none
```
**Important**: Always use `browser_snapshot` after navigation to get element refs for interaction. The `ref` attribute from the snapshot is used to target elements in click, fill, and other interaction tools.

### `browser_take_screenshot`
Capture a PNG screenshot of the current page.
```
Parameters:
  - raw (boolean, optional): If true, returns raw base64 data instead of saving to file
```

### `browser_console_messages`
Retrieve console messages from the browser. Use this to check for JavaScript errors.
```
Parameters: none
```
Returns: Array of console messages with level (log, warn, error) and text.

### `browser_network_requests`
Retrieve network requests made by the page.
```
Parameters: none
```

## Interaction

### `browser_click`
Click an element on the page.
```
Parameters:
  - element (string, required): Human-readable element description
  - ref (string, required): Element ref from browser_snapshot
```
Example: Click a button
```
browser_click({ element: "Submit button", ref: "submit-btn-ref" })
```

### `browser_fill`
Fill a form field with text. Clears existing content first.
```
Parameters:
  - element (string, required): Human-readable element description
  - ref (string, required): Element ref from browser_snapshot
  - value (string, required): Text to fill
```
Example: Fill an email input
```
browser_fill({ element: "Email input", ref: "email-ref", value: "test@example.com" })
```

### `browser_select_option`
Select an option from a dropdown/select element.
```
Parameters:
  - element (string, required): Human-readable element description
  - ref (string, required): Element ref from browser_snapshot
  - value (string, required): Value to select
```

### `browser_hover`
Hover over an element.
```
Parameters:
  - element (string, required): Human-readable element description
  - ref (string, required): Element ref from browser_snapshot
```

### `browser_drag`
Drag an element to another element.
```
Parameters:
  - startElement (string, required): Source element description
  - startRef (string, required): Source element ref
  - endElement (string, required): Target element description
  - endRef (string, required): Target element ref
```

### `browser_press_key`
Press a keyboard key or key combination.
```
Parameters:
  - key (string, required): Key to press (e.g., "Enter", "Tab", "Escape", "Control+a")
```

### `browser_type`
Type text character by character (for inputs that need keystroke events).
```
Parameters:
  - text (string, required): Text to type
  - submit (boolean, optional): Whether to press Enter after typing
```

## Tab Management

### `browser_tab_new`
Open a new browser tab.
```
Parameters:
  - url (string, optional): URL to open in the new tab
```

### `browser_tab_close`
Close the current tab.
```
Parameters: none
```

### `browser_tab_list`
List all open tabs.
```
Parameters: none
```

### `browser_tab_select`
Switch to a specific tab.
```
Parameters:
  - index (number, required): Tab index to switch to
```

## Viewport

### `browser_resize`
Resize the browser viewport.
```
Parameters:
  - width (number, required): Viewport width in pixels
  - height (number, required): Viewport height in pixels
```

## Best Practices

1. **Always snapshot before interacting**: Call `browser_snapshot` after every navigation to get current element refs
2. **Check console after loads**: Call `browser_console_messages` after page loads to catch JS errors
3. **Screenshot on failure**: Call `browser_take_screenshot` when an assertion fails
4. **Use refs, not selectors**: Playwright MCP uses `ref` attributes from snapshots, not CSS selectors
5. **Wait when needed**: Use `browser_wait` if content loads asynchronously
