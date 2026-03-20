# Claude Chrome Extension Tools Reference

Complete reference for browser automation tools available via the Claude in Chrome extension (`claude-in-chrome` MCP).

## Overview

The Claude Chrome extension provides browser control through a real Chrome instance. Unlike headless Playwright, it:
- Shares your browser's login state (access any site you're signed into)
- Runs in a visible Chrome window in real time
- Opens new tabs for browser tasks
- Pauses on login pages or CAPTCHAs for manual intervention
- Requires no project-level configuration — just `claude --chrome` or `/chrome`

## Prerequisites

- Google Chrome or Microsoft Edge browser
- [Claude in Chrome extension](https://chromewebstore.google.com/detail/claude/fcoeoabgfenejglbffodgkkbkcdhcgfn) v1.0.36+
- Claude Code v2.0.73+
- Direct Anthropic plan (Pro, Max, Teams, or Enterprise)

## Enabling

```bash
# Start with Chrome flag
claude --chrome

# Or enable from within a session
/chrome

# Enable by default (increases context usage)
/chrome → "Enabled by default"
```

Run `/mcp` and select `claude-in-chrome` to see all available tools.

## Available Tools

### Navigation

#### `navigate`
Navigate to a URL in the current tab.
```
Parameters:
  - url (string, required): The URL to navigate to
```

#### `go_back`
Navigate back in browser history.

#### `go_forward`
Navigate forward in browser history.

### Page Inspection

#### `screenshot`
Capture a screenshot of the current page. Returns a visual image that Claude can analyze directly.

#### `get_page_content`
Get the text content and structure of the current page. Returns readable content from the DOM.

#### `get_console_logs`
Retrieve JavaScript console messages (log, warn, error levels).

#### `get_page_metadata`
Get page metadata including title, URL, meta tags.

### Interaction

#### `click`
Click an element on the page.
```
Parameters:
  - selector (string): CSS selector or text description of the element
```

#### `type_text`
Type text into an input field.
```
Parameters:
  - selector (string): CSS selector or text description of the input
  - text (string): Text to type
```

#### `press_key`
Press a keyboard key.
```
Parameters:
  - key (string): Key name (e.g., "Enter", "Tab", "Escape")
```

#### `select_option`
Select an option from a dropdown.
```
Parameters:
  - selector (string): CSS selector of the select element
  - value (string): Value to select
```

#### `scroll`
Scroll the page.
```
Parameters:
  - direction (string): "up" or "down"
  - amount (number, optional): Pixels to scroll
```

### Tab Management

#### `new_tab`
Open a new tab, optionally with a URL.
```
Parameters:
  - url (string, optional): URL to open
```

#### `close_tab`
Close the current tab.

#### `list_tabs`
List all open tabs with titles and URLs.

#### `switch_tab`
Switch to a specific tab.
```
Parameters:
  - index (number): Tab index
```

### Advanced

#### `evaluate_javascript`
Execute JavaScript in the page context. Use for complex assertions or DOM queries not covered by other tools.
```
Parameters:
  - expression (string): JavaScript to evaluate
```

#### `wait_for_element`
Wait for an element to appear in the DOM.
```
Parameters:
  - selector (string): CSS selector to wait for
  - timeout (number, optional): Max wait time in ms
```

#### `record_gif`
Record browser interactions as a GIF.

## Key Differences from Playwright MCP

| Feature | Chrome Extension | Playwright MCP |
|---------|-----------------|----------------|
| Auth state | Shares browser sessions | Isolated, no auth |
| Visibility | Always visible | Headless by default |
| Setup | Extension install only | `.mcp.json` config needed |
| CAPTCHAs | Pauses for human | Blocks entirely |
| Selectors | CSS selectors + text | Refs from snapshots |
| Page content | Direct text/visual | Accessibility tree snapshots |
| Recording | GIF capture built-in | Not available |
| CI/CD | Not suitable | Designed for CI |

## Best Practices for QA Testing

1. **Use screenshots liberally**: Claude can visually analyze screenshots to detect layout issues, broken images, and visual regressions
2. **Check console logs after page loads**: Call `get_console_logs` to catch JavaScript errors
3. **Leverage login state**: If testing authenticated pages, log in manually once — the extension shares your session
4. **Use text descriptions for selectors**: When CSS selectors are fragile, describe elements in natural language
5. **Screenshot before and after**: Capture state before and after interactions for comparison
6. **Record GIFs for complex flows**: Use `record_gif` for multi-step flows to document behavior
