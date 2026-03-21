# Functional Patterns Reference

Functional defect analysis checklist for TypeScript/React/Next.js applications. Focuses on patterns that cause runtime errors, incorrect behavior, or poor user experience.

## Severity Classification

| Severity | Definition | Examples |
|----------|-----------|----------|
| **High** | Causes crashes, data loss, or broken core functionality | Unhandled null reference, missing error boundary on critical page |
| **Medium** | Causes incorrect behavior under specific conditions | Race condition in form submission, missing validation on optional field |
| **Low** | Minor issues, poor UX, or code quality concerns | Missing loading state, dead code, console warnings |

## 1. Null / Undefined Reference Risks

**Severity**: High

**Grep Patterns**:
```
\?\.\w+\(                       # Optional chaining ending in method call — safe but may hide bugs
\!\.\w+                          # Non-null assertion — developer assumes non-null
(\w+)\s*\.\s*map\(              # .map() on potentially undefined array
(\w+)\s*\.\s*length             # .length on potentially undefined
const\s*\{[^}]+\}\s*=\s*\w+    # Destructuring without defaults (check if source can be undefined)
```

**Check for each match**:
1. Can the variable be `null` or `undefined` at runtime?
2. Is there a guard clause or default value?
3. Does TypeScript's strict mode catch this? (Check `tsconfig.json` for `strict: true`)

**Common Patterns**:
```typescript
// BAD: crashes if data is undefined
const items = data.results.map(r => r.name)

// GOOD: safe with fallback
const items = (data?.results ?? []).map(r => r.name)

// BAD: destructuring without defaults
const { user, settings } = useContext(AppContext)  // crashes if context is undefined

// GOOD: with defaults
const { user = null, settings = {} } = useContext(AppContext) ?? {}
```

**Dynamic E2E Scenario**: If null reference found in a page component:
- Navigate to the page
- Check for JavaScript errors in console
- If the component depends on data fetching, test with slow/failed network

## 2. Unhandled Errors

**Severity**: High

**Grep Patterns**:
```
await\s+\w+                     # async calls — check for try/catch
fetch\(                          # fetch without .catch or try/catch
\.then\((?!.*\.catch)           # .then() without .catch()
throw\s+new\s+Error             # Check if caught upstream
```

**Check**:
1. Is every `await` call wrapped in `try/catch`?
2. Does every `fetch()` handle network errors?
3. Are there React Error Boundaries for component trees that fetch data?
4. Do Server Actions handle errors gracefully?

**Common Patterns**:
```typescript
// BAD: unhandled fetch error
const data = await fetch('/api/users').then(r => r.json())

// GOOD: error handling
try {
  const res = await fetch('/api/users')
  if (!res.ok) throw new Error(`HTTP ${res.status}`)
  const data = await res.json()
} catch (err) {
  // handle error
}

// BAD: no error boundary
<UserProfile />  // crashes entire app if UserProfile throws

// GOOD: with error boundary
<ErrorBoundary fallback={<ErrorMessage />}>
  <UserProfile />
</ErrorBoundary>
```

**Dynamic E2E Scenario**: If unhandled fetch error found:
- Navigate to the page that triggers the fetch
- Check console for unhandled promise rejection errors
- Verify the page doesn't show a white screen / crash

## 3. Race Conditions

**Severity**: Medium

**Grep Patterns**:
```
setState\(.*\+                   # State update using stale closure
setState\(\w+\s*\+              # Non-functional state update (e.g., setCount(count + 1))
useEffect\(.*fetch              # Fetch in useEffect — check for cleanup/abort
Promise\.all\(                   # Concurrent operations — check for shared mutable state
```

**Check**:
1. State updates in event handlers: are they using functional updater (`setX(prev => ...)`) or stale closure (`setX(x + 1)`)?
2. Fetch in `useEffect`: is there an AbortController or cleanup flag?
3. Multiple concurrent fetches: do they share mutable state?
4. Form submission: is there double-submit protection?

**Common Patterns**:
```typescript
// BAD: race condition with stale closure
const [count, setCount] = useState(0)
const increment = () => setCount(count + 1)  // stale if called rapidly

// GOOD: functional updater
const increment = () => setCount(prev => prev + 1)

// BAD: fetch without cleanup (component might unmount)
useEffect(() => {
  fetch('/api/data').then(r => r.json()).then(setData)
}, [])

// GOOD: with abort controller
useEffect(() => {
  const controller = new AbortController()
  fetch('/api/data', { signal: controller.signal })
    .then(r => r.json()).then(setData)
    .catch(err => { if (err.name !== 'AbortError') throw err })
  return () => controller.abort()
}, [])
```

## 4. Missing Validation

**Severity**: Medium

**Grep Patterns**:
```
req\.body\.\w+                   # Direct property access on request body
e\.target\.value                 # Form input without validation
onSubmit.*(?!validate|schema|parse)  # Form submit handler without validation call
action\s*=\s*                    # Server Action — check for input validation
```

**Check**:
1. Do form handlers validate before submission?
2. Do API routes validate request bodies (Zod, Yup, manual checks)?
3. Are file uploads checked for type and size?
4. Are numeric inputs checked for range/NaN?

**Common Patterns**:
```typescript
// BAD: no validation
async function createUser(formData: FormData) {
  'use server'
  const name = formData.get('name') as string
  await db.user.create({ data: { name } })  // no validation!
}

// GOOD: with validation
async function createUser(formData: FormData) {
  'use server'
  const parsed = schema.safeParse({ name: formData.get('name') })
  if (!parsed.success) return { error: parsed.error.flatten() }
  await db.user.create({ data: parsed.data })
}
```

## 5. React Anti-Patterns

**Severity**: Low–Medium

**Grep Patterns**:
```
key=\{index\}                    # Using array index as key
key=\{Math\.random              # Random key (forces remount every render)
useEffect\(\s*\(\)\s*=>\s*\{[^}]*\}\s*\)$   # useEffect with missing dependency array
setState.*useEffect             # State update in useEffect (potential infinite loop)
```

**Check**:
1. Array `.map()` rendering: are keys stable and unique (not array index)?
2. `useEffect` dependency arrays: are all referenced values included?
3. Is there state update logic in `useEffect` that could loop?
4. Are hooks called conditionally? (violates Rules of Hooks)

**Common Patterns**:
```typescript
// BAD: index as key (breaks on reorder/delete)
{items.map((item, i) => <Item key={i} {...item} />)}

// GOOD: stable unique key
{items.map(item => <Item key={item.id} {...item} />)}

// BAD: missing deps
useEffect(() => {
  fetchData(userId)
}, [])  // missing userId

// GOOD: correct deps
useEffect(() => {
  fetchData(userId)
}, [userId])
```

## 6. Dead Code

**Severity**: Low

**Grep Patterns**:
```
export\s+(const|function|class)\s+\w+   # Check if exported symbol is imported anywhere
if\s*\(false\)                           # Impossible branch
return\s+.*\n.*\S                        # Code after return statement
```

**Check**:
1. Are there exported functions/components never imported?
2. Are there impossible conditions (`if (false)`, `if (0)`)?
3. Is there code after `return` statements?
4. Are there unused imports? (TypeScript compiler usually catches these)

## Finding Output Format

Each finding must include:

```json
{
  "id": "FUNC-001",
  "severity": "high",
  "category": "null_reference",
  "title": "Unguarded .map() on potentially undefined array",
  "file": "components/UserList.tsx",
  "line": 23,
  "code_snippet": "const names = users.map(u => u.name)",
  "explanation": "The 'users' variable comes from an API fetch and may be undefined before the response arrives or on error. Calling .map() on undefined will throw TypeError.",
  "dynamic_scenario": {
    "target_route": "/users",
    "target_element": null,
    "test_actions": [
      "Navigate to /users",
      "Check console for TypeError",
      "Verify user list renders or shows loading state"
    ],
    "expected_result": "Page renders without JavaScript errors, shows loading state or user list"
  }
}
```

If a finding is purely a code quality issue with no runtime impact, set `dynamic_scenario` to `null`.
