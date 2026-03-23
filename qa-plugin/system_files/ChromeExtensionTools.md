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

## @vercel/next-browser (Agent-Native Tools)

When `@vercel/next-browser` is detected in the project (Next.js 16.2+), additional purpose-built tools become available for debugging and optimizing Next.js frontends. **Prioritize these tools over standard Chrome extension equivalents when available**, as they provide deeper Next.js-specific insights.

### Detection

Check for `@vercel/next-browser` at startup:
```
node_modules/@vercel/next-browser/package.json
```

If detected, the following tools are available in addition to standard Chrome extension tools:

### RSC Inspection Tools

#### `inspect_rsc_payload`
Inspect React Server Component payloads for the current page. Shows the RSC wire format, component tree, and serialized data.
```
Use case: Verify Server Components are rendering on the server, not accidentally falling to client
```

#### `inspect_hydration_state`
Show hydration status for all components on the page. Identifies hydration mismatches, Client Component boundaries, and components that hydrated unnecessarily.
```
Use case: Detect hydration errors and suboptimal Client/Server boundaries
```

### Performance Tools

#### `measure_component_render`
Profile render times for specific components. Shows server render time, client hydration time, and re-render triggers.
```
Parameters:
  - selector (string): CSS selector or component name
```

#### `inspect_suspense_boundaries`
List all Suspense boundaries on the page with their status (resolved, pending, fallback). Shows which content is statically rendered vs. dynamically streamed.
```
Use case: Verify PPR (Partial Prerendering) is working — static shell served instantly, dynamic content streamed
```

#### `inspect_server_actions`
List all Server Actions registered on the page, their form bindings, and progressive enhancement status.
```
Use case: Verify forms use useActionState correctly and work without JavaScript
```

### When to Use @vercel/next-browser vs Chrome Extension

| Task | Preferred Tool |
|------|---------------|
| General page navigation | Chrome Extension `navigate` |
| Click/type/interact | Chrome Extension interaction tools |
| Screenshots | Chrome Extension `screenshot` |
| RSC payload verification | **@vercel/next-browser** `inspect_rsc_payload` |
| Hydration debugging | **@vercel/next-browser** `inspect_hydration_state` |
| Component performance | **@vercel/next-browser** `measure_component_render` |
| PPR verification | **@vercel/next-browser** `inspect_suspense_boundaries` |
| Server Action validation | **@vercel/next-browser** `inspect_server_actions` |
| Console logs | Chrome Extension `get_console_logs` |

**Fallback**: If `@vercel/next-browser` is not installed, all inspections fall back to standard Chrome extension tools with `evaluate_javascript` for DOM queries. The agent-native tools provide richer data but are not required.

## Key Differences from Playwright MCP

| Feature | Chrome Extension | @vercel/next-browser | Playwright MCP |
|---------|-----------------|---------------------|----------------|
| Auth state | Shares browser sessions | Shares browser sessions | Isolated, no auth |
| Visibility | Always visible | Always visible | Headless by default |
| Setup | Extension install only | npm install | `.mcp.json` config needed |
| CAPTCHAs | Pauses for human | Pauses for human | Blocks entirely |
| RSC inspection | Limited (JS eval) | **Native support** | Not available |
| Hydration debug | Limited (JS eval) | **Native support** | Not available |
| PPR verification | Manual checks | **Native support** | Not available |
| CI/CD | Not suitable | Not suitable | Designed for CI |

## Best Practices for QA Testing

1. **Use screenshots liberally**: Claude can visually analyze screenshots to detect layout issues, broken images, and visual regressions
2. **Check console logs after page loads**: Call `get_console_logs` to catch JavaScript errors
3. **Leverage login state**: If testing authenticated pages, log in manually once — the extension shares your session
4. **Use text descriptions for selectors**: When CSS selectors are fragile, describe elements in natural language
5. **Screenshot before and after**: Capture state before and after interactions for comparison
6. **Record GIFs for complex flows**: Use `record_gif` for multi-step flows to document behavior
7. **Use @vercel/next-browser for Next.js debugging**: When available, use RSC inspection and hydration tools to catch issues standard browser tools miss
8. **Inspect Suspense boundaries on dynamic pages**: Verify PPR is working correctly — static shell should render before dynamic content streams in
