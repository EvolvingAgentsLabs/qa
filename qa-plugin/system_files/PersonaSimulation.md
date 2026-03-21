# Persona Simulation

Strategy for identifying user personas from application code and generating persona-driven E2E test flows. For each persona **type** detected, 3 distinct persona **instances** are created with different behavioral profiles, then each simulates a realistic journey through the application.

## Why Persona Testing

Standard E2E tests verify that features work mechanically (click button, form submits). Persona testing asks: **does the application work for real people with real goals?**

- A power user navigates fast, uses keyboard shortcuts, opens multiple tabs
- A first-time visitor is confused by jargon, clicks the wrong thing, backtracks
- An admin checks edge cases, manages other users, views audit logs
- A mobile user on slow connection sees loading states, retries, abandons

Persona tests catch issues that mechanical tests miss: confusing UX flows, dead-end states, permission gaps, onboarding failures.

## Phase 1: Persona Detection from Code

### Detection Signals

Scan the codebase for signals that reveal user types. These are listed from strongest to weakest signal:

#### 1. Role/Permission Definitions (Strongest Signal)

```
Patterns to search for:
- enum Role { ... }, type Role = '...' | '...'
- role: 'admin' | 'user' | 'editor' | 'moderator'
- permissions: [...], hasPermission(...), can(...)
- isAdmin, isEditor, isModerator, isOwner, isGuest
- RBAC definitions, ACL tables, permission matrices
```

Example code signals:
```typescript
// Direct role enum → personas: admin, editor, viewer
enum UserRole { ADMIN = 'admin', EDITOR = 'editor', VIEWER = 'viewer' }

// Permission check → persona: someone who has and lacks this permission
if (user.permissions.includes('manage_users')) { ... }

// Boolean role check → personas: admin vs non-admin
{isAdmin && <AdminPanel />}
```

#### 2. Auth & Route Guards

```
Patterns to search for:
- middleware checking roles/permissions
- route-level auth requirements (admin routes, protected routes)
- withAuth, requireAuth, requireRole HOCs/wrappers
- redirect logic based on user type
- different landing pages per role
```

Example:
```typescript
// Route guard → personas: authenticated user, unauthenticated visitor
export const config = { matcher: ['/dashboard/:path*', '/admin/:path*'] }

// Role-specific redirect → personas: admin (→ /admin), user (→ /dashboard)
if (session.user.role === 'admin') redirect('/admin/dashboard')
else redirect('/dashboard')
```

#### 3. UI Conditional Rendering

```
Patterns to search for:
- {user.role === '...' && <Component />}
- {canEdit && <EditButton />}
- Conditional menu items based on permissions
- Feature flags per user tier/plan
- Subscription/plan-gated features
```

Example:
```tsx
// Plan-gated feature → personas: free user, pro user, enterprise user
{user.plan === 'pro' && <AdvancedAnalytics />}
{user.plan === 'enterprise' && <CustomBranding />}
```

#### 4. Data Models & Schemas

```
Patterns to search for:
- User model/interface with role or type field
- Prisma schema with User model and role enum
- Different user tables or type discriminators
- Subscription/plan models
```

#### 5. Navigation & Menus

```
Patterns to search for:
- Sidebar/navbar items filtered by role
- Admin nav vs user nav
- Dashboard variants per user type
- Onboarding flow for new users
```

#### 6. API Permission Patterns

```
Patterns to search for:
- API route handlers with different behavior per role
- Rate limiting tiers (free vs premium)
- Data scoping (own data vs all data)
- Bulk operations restricted to admin
```

### Universal Personas (Always Generated)

**Visitor personas are ALWAYS generated**, regardless of whether a role system is detected. Every application has unauthenticated visitors. These personas require NO authentication and can always be fully executed.

| Persona Type | Description | Auth Required |
|-------------|-------------|---------------|
| `visitor` | Unauthenticated user browsing the public site, evaluating whether to register | No |
| `first_time_visitor` | Lands on homepage for the first time, tries to understand the product | No |
| `returning_user` | Has visited before, goes directly to key features | No |

If **no explicit role system** is detected (no auth, no roles, simple public site), add additional universal personas:

| Persona Type | Description | Auth Required |
|-------------|-------------|---------------|
| `power_user` | Uses keyboard shortcuts, tries advanced features, tests edge cases | No |
| `mobile_user` | Tests on smaller viewports, touch interactions, responsive behavior | No |

**Key**: Visitor personas provide baseline coverage even when auth credentials are not configured. They test the public-facing experience that ALL users encounter.

## Phase 2: Persona Instance Generation

For each detected persona **type**, generate **3 distinct persona instances** with different behavioral profiles.

### Persona Instance Schema

```json
{
  "persona_type": "admin",
  "instance_id": "admin-1",
  "name": "Maria Chen",
  "description": "Senior IT administrator, manages user accounts and system settings daily",
  "behavioral_profile": "methodical",
  "tech_level": "expert",
  "goal": "Verify all admin functions work: user management, settings, audit logs",
  "attributes": {
    "patience": "low",
    "navigation_style": "direct",
    "error_tolerance": "none",
    "typing_speed": "fast",
    "reads_instructions": false
  },
  "test_data": {
    "email": "qatest-admin1@nonexistent.example.com",
    "name": "Maria Chen",
    "role": "admin"
  },
  "journey": [
    { "action": "navigate", "target": "/admin/dashboard", "expectation": "Admin dashboard loads with stats" },
    { "action": "navigate", "target": "/admin/users", "expectation": "User management table is visible" },
    { "action": "click", "target": "Create User button", "expectation": "User creation form appears" },
    { "action": "navigate", "target": "/admin/settings", "expectation": "System settings are editable" }
  ]
}
```

### Behavioral Profiles

Each persona instance gets one of these profiles, which affects **how** they interact:

| Profile | Navigation | Errors | Pace | Description |
|---------|-----------|--------|------|-------------|
| `methodical` | Step-by-step, reads everything | Reports carefully | Slow | Follows the happy path, explores thoroughly |
| `impatient` | Skips ahead, clicks fast | Retries immediately | Fast | Clicks before page loads, submits incomplete forms, double-clicks |
| `exploratory` | Off the beaten path | Tries to break things | Variable | Tests edge cases, enters unusual data, navigates backwards |
| `confused` | Wrong sections, backtracks | Gives up easily | Slow | Misunderstands labels, clicks wrong links, uses browser back |
| `power_user` | Keyboard shortcuts, direct URLs | Works around issues | Fast | Types URLs directly, uses tab/enter, opens multiple tabs |
| `cautious` | Reads all warnings, hovers first | Alarmed by errors | Slow | Checks confirmation dialogs, reads tooltips, hesitates |

### 3-Instance Rule

For each persona type, the 3 instances should cover **different behavioral profiles**:

```
admin-1: Maria Chen    — methodical  (careful admin checking everything works)
admin-2: Jake Torres   — impatient   (rushed admin trying to do things fast)
admin-3: Priya Sharma  — exploratory (admin testing edge cases and limits)
```

```
user-1: Sam Wilson     — confused     (new user who doesn't know the interface)
user-2: Alex Rivera    — power_user   (experienced user who knows shortcuts)
user-3: Taylor Kim     — cautious     (careful user who reads everything first)
```

### Journey Generation

Each persona's journey is generated based on:

1. **Role access**: Which routes/features are accessible to this persona type
2. **Goal**: What the persona is trying to accomplish
3. **Behavioral profile**: How they navigate (direct vs. wandering, fast vs. slow)
4. **Available features**: Routes and UI elements detected from the codebase

Journey steps include:
- Navigation to pages this persona type would visit
- Interactions with features available to this role
- Error scenarios matching the behavioral profile (e.g., impatient persona submits empty forms)
- Edge cases relevant to this persona type

## Phase 3: Persona Test Execution

### Test Flow Per Persona Instance

Each persona instance becomes a test flow executed by the BrowserTestAgent. The flow:

1. **Setup**: If the persona requires auth, navigate to login with test credentials
2. **Journey execution**: Follow the persona's journey step by step
3. **Behavioral simulation**: Apply the behavioral profile:
   - `impatient`: Click rapidly, don't wait for loading indicators to finish
   - `confused`: Navigate to wrong sections first, then correct
   - `exploratory`: Try invalid inputs, click unexpected elements
   - `power_user`: Use keyboard navigation (Tab, Enter, shortcuts)
4. **Assertion per step**: Verify the app handles this persona's behavior correctly
5. **Evidence capture**: Screenshots at each step, console errors, page content

### Persona Test Naming

```
Flow name:  test-persona-{type}-{instance_number}
Examples:   test-persona-admin-1, test-persona-user-2, test-persona-editor-3

Screenshot: persona-{type}-{instance}-{page}-{step}.png
Examples:   persona-admin-1-dashboard-001.png, persona-user-2-profile-003.png

Bug ID:     PERSONA-{type}-{instance}-{step}
Examples:   PERSONA-admin-1-003, PERSONA-user-2-007
```

### What Persona Tests Assert

Unlike standard E2E tests that check "does the button work", persona tests check:

1. **Access control**: Can this persona access what they should? Are they blocked from what they shouldn't?
2. **Feature completeness**: Does the persona have all the UI elements needed for their role?
3. **Error recovery**: When the persona makes a mistake (wrong input, wrong page), can they recover?
4. **Flow completeness**: Can the persona complete their intended goal end-to-end?
5. **Consistency**: Do different personas see consistent behavior for shared features?

## Phase 4: Persona Report

### Per-Persona Report

Each persona instance gets a section in the report:

```markdown
## Persona: Maria Chen (admin-1)

**Type**: Admin
**Profile**: Methodical
**Goal**: Verify all admin functions work

### Journey Results

| Step | Action | Page | Result | Notes |
|------|--------|------|--------|-------|
| 1 | Navigate to admin dashboard | /admin/dashboard | PASS | Dashboard loaded with stats |
| 2 | Navigate to user management | /admin/users | PASS | User table visible, 15 users |
| 3 | Click Create User | /admin/users/new | FAIL | Form missing email validation |
| 4 | Navigate to settings | /admin/settings | PASS | All settings editable |

**Persona Coverage**: 3/4 steps passed (75%)
**Issues Found**: 1 (form validation gap for admin user creation)
```

### Aggregate Persona Summary

```markdown
## Persona Test Summary

| Type | Instance | Profile | Steps | Passed | Failed | Coverage |
|------|----------|---------|-------|--------|--------|----------|
| admin | Maria Chen | methodical | 4 | 3 | 1 | 75% |
| admin | Jake Torres | impatient | 4 | 2 | 2 | 50% |
| admin | Priya Sharma | exploratory | 6 | 4 | 2 | 67% |
| user | Sam Wilson | confused | 5 | 3 | 2 | 60% |
| user | Alex Rivera | power_user | 5 | 5 | 0 | 100% |
| user | Taylor Kim | cautious | 5 | 5 | 0 | 100% |

**Key Insight**: Admin flows have lower pass rates than user flows — admin-specific
features (user creation, settings) have gaps that don't affect regular users.

**Cross-Persona Issues**:
- Impatient personas consistently fail on forms that lack client-side validation
- Confused personas get lost when breadcrumbs are missing on nested pages
```

## Integration with Existing Flows

Persona testing does NOT replace standard flows (navigation, forms, auth, responsive). It adds a layer on top:

1. **Standard flows** test features mechanically → "does form submit work?"
2. **Dynamic scenarios** test code-analysis findings → "is this XSS vulnerability exploitable?"
3. **Persona flows** test user journeys holistically → "can an admin complete their daily tasks?"

Persona tests run AFTER standard flows (they depend on knowing which pages load and which forms work).

## Crystallization

Persona test flows ARE crystallizable, but with caveats:
- The behavioral profile (impatient clicks, confused navigation) is simplified in Playwright
- Auth-dependent personas need test user setup in Playwright fixtures
- The journey steps crystallize normally (navigate, click, type, assert)
- Mark behavioral simulation steps as `[PERSONA]` in the crystallized script
