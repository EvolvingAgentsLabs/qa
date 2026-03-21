# Dynamic Data Patterns

Patterns for detecting and handling dynamic data (UUIDs, timestamps, session IDs, etc.) in assertions and crystallized Playwright scripts. Dynamic data changes between runs, so assertions must use pattern matchers instead of exact values.

## The Problem

When testing web apps, responses often contain dynamic values:
- UUIDs: `550e8400-e29b-41d4-a716-446655440000`
- Timestamps: `2025-01-15T10:30:00Z`
- Session tokens: `eyJhbGciOiJIUzI1NiJ9...`
- Auto-increment IDs: `42`, `43`
- CSRF tokens: `a8f3b2c1d4e5...`
- Nonces and random strings

If assertions check exact values, tests break on the next run because the values changed. Instead, assertions must detect dynamic data and use **pattern matchers**.

## Dynamic Data Detection

### Pattern Registry

When recording assertion values during test execution, scan for these patterns:

| Pattern Name | Regex | Example Match |
|-------------|-------|---------------|
| `uuid_v4` | `[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}` | `550e8400-e29b-41d4-a716-446655440000` |
| `uuid_any` | `[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}` | `a1b2c3d4-e5f6-7890-abcd-ef1234567890` |
| `iso_datetime` | `\d{4}-\d{2}-\d{2}T\d{2}:\d{2}:\d{2}(\.\d+)?(Z\|[+-]\d{2}:\d{2})` | `2025-01-15T10:30:00Z` |
| `iso_date` | `\d{4}-\d{2}-\d{2}` | `2025-01-15` |
| `unix_timestamp_ms` | `1[6-9]\d{11}` | `1705312200000` |
| `unix_timestamp_s` | `1[6-9]\d{8}` | `1705312200` |
| `jwt_token` | `eyJ[A-Za-z0-9_-]+\.eyJ[A-Za-z0-9_-]+\.[A-Za-z0-9_-]+` | `eyJhbGci...` |
| `hex_token` | `[0-9a-f]{32,64}` | `a8f3b2c1d4e5f6a7b8c9d0e1f2a3b4c5` |
| `base64_token` | `[A-Za-z0-9+/]{20,}={0,2}` | `dGhpcyBpcyBhIHRva2Vu` |
| `numeric_id` | `(?<=/)\d{1,10}(?=/\|$\|[?#])` | `/users/42/profile` → `42` |
| `mongo_objectid` | `[0-9a-f]{24}` | `507f1f77bcf86cd799439011` |
| `email_generated` | `(test\|qa\|auto)[^@]*@[^.]+\.\w+` | `test-1705312200@example.com` |
| `relative_time` | `\d+ (seconds?\|minutes?\|hours?\|days?) ago` | `5 minutes ago` |
| `short_hash` | `[0-9a-f]{7,8}` | `a1b2c3d` (git-style) |

### Detection Algorithm

When the BrowserTestAgent captures an assertion value:

1. **Check each pattern** in the registry against the value
2. If a pattern matches, tag the value as dynamic:
   ```json
   {
     "raw_value": "Created at 2025-01-15T10:30:00Z by user 550e8400-...",
     "dynamic_fields": [
       { "pattern": "iso_datetime", "match": "2025-01-15T10:30:00Z", "position": [11, 31] },
       { "pattern": "uuid_v4", "match": "550e8400-e29b-41d4-a716-446655440000", "position": [40, 76] }
     ],
     "stable_template": "Created at {{iso_datetime}} by user {{uuid_v4}}"
   }
   ```
3. Store the `stable_template` in the baseline instead of the raw value
4. On future runs, match against the template pattern instead of exact equality

### Context-Aware Detection

Some patterns are ambiguous (e.g., `12345` could be an ID or a zip code). Use context to disambiguate:

| Context | Interpretation |
|---------|---------------|
| URL path segment (`/users/42`) | Numeric ID — use pattern |
| JSON response field named `id`, `_id`, `userId` | Numeric/string ID — use pattern |
| JSON field named `createdAt`, `updatedAt`, `timestamp` | Timestamp — use pattern |
| JSON field named `token`, `sessionId`, `csrf` | Token — use pattern |
| Form input value typed by the test | Test data — use exact (we control it) |
| Page heading or label text | Static content — use exact |
| URL query parameter named `t`, `ts`, `_` | Cache buster — ignore entirely |

## Playwright Crystallization Patterns

When the CrystallizationAgent generates Playwright scripts, dynamic values must use regex matchers instead of exact string checks.

### Assertion Patterns

**URL with dynamic segment:**
```typescript
// BAD: Exact URL match (breaks when ID changes)
await expect(page).toHaveURL('http://localhost:3000/users/42/profile');

// GOOD: Pattern match for dynamic segment
await expect(page).toHaveURL(/\/users\/\d+\/profile/);
```

**Text content with timestamp:**
```typescript
// BAD: Exact text (breaks next second)
await expect(page.getByTestId('created')).toHaveText('Created: Jan 15, 2025 10:30 AM');

// GOOD: Pattern match for date
await expect(page.getByTestId('created')).toHaveText(/Created: .+/);
```

**Text content with UUID:**
```typescript
// BAD: Exact UUID
await expect(page.getByTestId('order-id')).toHaveText('Order #550e8400-e29b-41d4-a716-446655440000');

// GOOD: Pattern match for UUID
await expect(page.getByTestId('order-id')).toHaveText(/Order #[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}/);
```

**API response with mixed dynamic/static:**
```typescript
// BAD: Exact JSON match
expect(responseBody).toEqual({ id: 42, name: 'Test User', createdAt: '2025-01-15T10:30:00Z' });

// GOOD: Structural match with dynamic fields
expect(responseBody).toMatchObject({
  name: 'Test User',
});
expect(responseBody.id).toEqual(expect.any(Number));
expect(responseBody.createdAt).toMatch(/\d{4}-\d{2}-\d{2}T\d{2}:\d{2}:\d{2}/);
```

**Page content with relative time:**
```typescript
// BAD: Exact relative time (changes every minute)
await expect(page.getByTestId('posted')).toHaveText('Posted 5 minutes ago');

// GOOD: Pattern match
await expect(page.getByTestId('posted')).toHaveText(/Posted \d+ (seconds?|minutes?|hours?|days?) ago/);
```

### Navigation Patterns

**Dynamic route segments:**
```typescript
// When navigating to a page that returns a dynamic ID in the URL:
await page.click('[data-testid="create-button"]');

// BAD: Expect exact URL
await expect(page).toHaveURL('http://localhost:3000/items/42');

// GOOD: Expect pattern
await expect(page).toHaveURL(/\/items\/\d+$/);
```

### Annotation Convention

In crystallized Playwright scripts, annotate dynamic matchers:

```typescript
// [DYNAMIC: uuid_v4] Order ID is generated per-creation
await expect(page.getByTestId('order-id')).toHaveText(/Order #[0-9a-f-]{36}/);

// [DYNAMIC: iso_datetime] Timestamp changes per-run
await expect(page.getByTestId('created')).toHaveText(/Created: .+/);

// [STABLE] Static label text
await expect(page.getByRole('heading')).toHaveText('Order Details');
```

## Baseline Integration

Dynamic data detection feeds into the assertion baseline:

1. **Fingerprinting**: Dynamic fields are excluded from the fingerprint — the assertion identity is stable even when values change
2. **Value tracking**: The `value_pattern` field in the baseline stores the template (e.g., `"Created at {{iso_datetime}}"`) rather than the raw value
3. **Drift detection**: If a previously static value becomes dynamic (or vice versa), the baseline records this as a **changed** assertion

### Example Baseline Entry with Dynamic Data

```json
{
  "fingerprint": "nav-order-detail-created",
  "flow": "navigation",
  "step_id": "step-5",
  "assertion_type": "text_content",
  "target": "[data-testid='created']",
  "description": "Order creation timestamp is displayed",
  "value_pattern": "Created at {{iso_datetime}}",
  "dynamic_fields": ["iso_datetime"],
  "first_seen": "2025-01-11T10:00:00Z",
  "last_seen": "2025-01-15T10:30:00Z",
  "last_result": "pass",
  "total_runs": 5
}
```

## Test Data Conventions

For test inputs that the QA plugin controls, use deterministic values that won't be confused with dynamic data:

| Field Type | Test Value | Why |
|-----------|-----------|-----|
| Name | `QA Test User` | Clearly test data |
| Email | `qatest@nonexistent.example.com` | RFC 2606 reserved domain |
| Phone | `+1-555-0100` | Reserved fictional range |
| URL | `https://example.com/test` | RFC 2606 reserved domain |
| Number | `42` | Low, recognizable |
| Password | `TestPassword123!` | Meets common requirements |
| Date | Current date | Dynamic but controlled |
| Text | `QA automated test input` | Clearly test data |

Using recognizable test values prevents them from being misidentified as dynamic server data.
