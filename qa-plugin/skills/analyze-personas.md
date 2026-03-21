---
name: analyze-personas
description: Identify user persona types from application source code and generate 3 persona instances per type with journeys
category: code-analysis
chrome_tools: []
crystallizable: false
triggers:
  - code-analysis phase (after security and functional analysis)
---

# Skill: Persona Analysis

Analyze application source code to identify the main user persona types, then generate 3 distinct persona instances per type with behavioral profiles and test journeys. Follow the strategy in `system_files/PersonaSimulation.md`.

## Inputs

- `routes_manifest`: Parsed `{run_dir}/routes.json` with source file paths and route structure
- `source_files`: File list from the security/functional analysis phase (already collected)
- `security_findings`: Security findings (to understand auth/permission patterns already detected)
- `functional_findings`: Functional findings (to understand UI conditional patterns already detected)

## Steps

### Step 1: Scan for Role/Permission Definitions

Search source files for explicit role and permission systems:

1. **Enum/type definitions**:
   - `enum.*Role`, `type.*Role`, `interface.*Role`
   - `'admin' | 'user' | 'editor'` (union type literals with role-like values)
   - `enum.*Plan`, `type.*Tier`, `type.*Subscription` (plan-based personas)

2. **Permission patterns**:
   - `hasPermission`, `canAccess`, `isAllowed`, `checkPermission`
   - `permissions.includes(`, `abilities.can(`
   - RBAC/ACL imports or configurations

3. **Boolean role checks**:
   - `isAdmin`, `isEditor`, `isModerator`, `isOwner`, `isGuest`, `isSuperAdmin`
   - `user.admin`, `session.admin`

For each match, record:
```json
{
  "signal": "role_definition",
  "source_file": "lib/types.ts",
  "line": 15,
  "evidence": "enum UserRole { ADMIN = 'admin', EDITOR = 'editor', VIEWER = 'viewer' }",
  "persona_types_detected": ["admin", "editor", "viewer"]
}
```

### Step 2: Scan for Route Guards & Auth Patterns

Search for auth middleware and route-level access control:

1. **Middleware patterns**:
   - `middleware.ts` or `middleware.js` — check for role-based routing
   - `requireRole(`, `requireAuth(`, `withAuth(`, `authorize(`
   - Redirect logic: `if (role === '...') redirect(...)`

2. **Route-level auth**:
   - Layout files with session checks: `app/(admin)/layout.tsx`, `app/(auth)/layout.tsx`
   - Route groups indicating role separation: `(admin)`, `(dashboard)`, `(public)`
   - Page-level auth checks: `getServerSession`, `useSession`, `auth()`

3. **Landing page per role**:
   - Different post-login redirects based on role
   - Dashboard variants: `/admin/dashboard` vs `/dashboard`

For each match, record the signal and detected persona types.

### Step 3: Scan for UI Conditional Rendering

Search for user-type-dependent UI elements:

1. **Role-gated components**:
   - `{user.role === '...' && <Component />}`
   - `{isAdmin && <AdminPanel />}`
   - `{canEdit && <EditButton />}`

2. **Plan/tier-gated features**:
   - `{user.plan === 'pro' && ...}`
   - `{isPremium && ...}`
   - Feature flag checks based on user tier

3. **Navigation variants**:
   - Sidebar items filtered by role
   - Conditional menu sections
   - Admin-only nav items

For each match, record which persona types see which UI elements.

### Step 4: Scan for Data Models

Search for user model definitions that reveal persona types:

1. **Prisma/DB schemas**:
   - `model User` with `role` field
   - Role enum in schema
   - Relationship patterns (User has many X, Admin has special access)

2. **TypeScript interfaces**:
   - `interface User { role: ..., plan: ..., type: ... }`
   - Session types with role fields

3. **API response types**:
   - User profile endpoints returning role/plan info

### Step 5: Compile Detected Persona Types

Deduplicate and consolidate all signals into a list of persona types:

```json
{
  "detected_persona_types": [
    {
      "type": "admin",
      "confidence": "high",
      "signals": [
        { "signal": "role_definition", "file": "lib/types.ts:15", "evidence": "enum UserRole has ADMIN" },
        { "signal": "route_guard", "file": "middleware.ts:23", "evidence": "admin routes require admin role" },
        { "signal": "ui_conditional", "file": "components/Sidebar.tsx:45", "evidence": "{isAdmin && <AdminNav />}" }
      ],
      "accessible_routes": ["/admin/dashboard", "/admin/users", "/admin/settings", "/dashboard", "/profile"],
      "exclusive_features": ["user management", "system settings", "audit logs"],
      "auth_required": true
    },
    {
      "type": "editor",
      "confidence": "high",
      "signals": [ ... ],
      "accessible_routes": ["/dashboard", "/posts/new", "/posts/edit/*", "/profile"],
      "exclusive_features": ["content creation", "post editing", "media uploads"],
      "auth_required": true
    },
    {
      "type": "viewer",
      "confidence": "medium",
      "signals": [ ... ],
      "accessible_routes": ["/dashboard", "/posts", "/profile"],
      "exclusive_features": [],
      "auth_required": true
    }
  ]
}
```

**Confidence levels**:
- `high` — 2+ strong signals (role enum, route guard, UI conditional)
- `medium` — 1 strong signal or 2+ weak signals
- `low` — Only inferred from patterns (no explicit definition)

### Step 6: Always Generate Visitor Personas

**Always** generate `visitor` type personas, regardless of whether a role system was detected. Every application has unauthenticated visitors, and visitor personas require NO authentication to test.

| Type | Description | Accessible Routes | Auth Required |
|------|-------------|-------------------|---------------|
| `visitor` | Unauthenticated user browsing public pages, evaluating whether to register | All public routes (/, /login, /signup, /terms, /changelog, etc.) | No |

Generate 3 visitor instances with different behavioral profiles:
- `visitor-1`: Methodical — reads privacy policy, terms, checks features before signing up
- `visitor-2`: Impatient — goes directly to signup, skips reading, wants to register fast
- `visitor-3`: Exploratory — tests language switching, tries protected routes, explores edge cases

**In addition**, if NO role system is detected (no auth, no roles, simple public site), add:

| Type | Description | Accessible Routes |
|------|-------------|-------------------|
| `first_time_visitor` | New user exploring the product | All public routes |
| `returning_user` | Experienced user with a goal | All public routes, bookmarked pages |
| `power_user` | Advanced user testing limits | All public routes, keyboard nav |

**Key**: Visitor personas are the safety net — they always execute, even without auth credentials, providing guaranteed persona test coverage on every run.

### Step 7: Generate 3 Persona Instances Per Type

For each persona type, generate 3 instances following the schema in `system_files/PersonaSimulation.md`:

**Instance 1** — Methodical or cautious profile:
- Follows the happy path carefully
- Reads everything, fills forms correctly
- Tests that the main flow works end-to-end

**Instance 2** — Impatient or power_user profile:
- Skips steps, navigates fast
- Submits forms before loading completes
- Tests that the app handles rushed interaction

**Instance 3** — Exploratory or confused profile:
- Tries edge cases, navigates to wrong sections
- Enters unusual data, uses browser back button
- Tests that the app handles unexpected behavior

For each instance, generate a **journey** — an ordered list of actions that simulate a realistic session:

```json
{
  "persona_type": "editor",
  "instance_id": "editor-2",
  "name": "Jake Torres",
  "description": "Freelance writer who works on tight deadlines, publishes multiple articles daily",
  "behavioral_profile": "impatient",
  "tech_level": "intermediate",
  "goal": "Create and publish a new blog post as fast as possible",
  "attributes": {
    "patience": "low",
    "navigation_style": "direct",
    "error_tolerance": "retries_once",
    "typing_speed": "fast",
    "reads_instructions": false
  },
  "test_data": {
    "email": "qatest-editor2@nonexistent.example.com",
    "name": "Jake Torres",
    "role": "editor"
  },
  "journey": [
    { "action": "navigate", "target": "/dashboard", "expectation": "Dashboard loads quickly" },
    { "action": "click", "target": "New Post button or link", "expectation": "Post editor opens" },
    { "action": "type_text", "target": "Title field", "value": "QA Test: Breaking News Article", "expectation": "Title accepted" },
    { "action": "type_text", "target": "Content/body field", "value": "This is a test article body for QA persona testing. Content should be saved.", "expectation": "Content accepted" },
    { "action": "click", "target": "Publish/Submit button", "expectation": "Post published or saved, confirmation shown" },
    { "action": "navigate", "target": "/posts", "expectation": "New post appears in the list" }
  ]
}
```

**Journey generation rules**:
- Each journey has 4-8 steps (realistic session length)
- Steps follow the persona's goal (admin → manage users, editor → create content)
- Steps use routes from `accessible_routes` for this persona type
- The behavioral profile influences HOW actions are described (impatient → "clicks immediately", confused → "navigates to wrong section first")
- Include at least one error/recovery scenario matching the profile

### Step 8: Compile Results

Produce the persona analysis output:

```json
{
  "analyzed_at": "ISO timestamp",
  "detection_method": "role_based | intent_based | hybrid",
  "persona_types_count": 3,
  "persona_instances_count": 9,
  "persona_types": [ ... ],
  "persona_instances": [ ... ]
}
```

Save to `{run_dir}/personas.json`.

## Output

Return two things to the CodeAnalysisAgent:

1. **persona_types**: Array of detected persona types with accessible routes and features
2. **persona_instances**: Array of all persona instances (3 per type) with journeys

These will be passed to the TestOrchestratorAgent for execution.

## Report to User

```
Persona Analysis Complete
==========================
Detection method: role-based (explicit role enum found)
Persona types identified: 3

  admin (high confidence):
    Signals: role enum, middleware guard, UI conditional rendering
    Exclusive features: user management, system settings
    Instances: Maria Chen (methodical), Jake Torres (impatient), Priya Sharma (exploratory)

  editor (high confidence):
    Signals: role enum, route guard, content creation pages
    Exclusive features: post creation, media uploads
    Instances: Sam Wilson (cautious), Alex Rivera (power_user), Jordan Lee (confused)

  viewer (medium confidence):
    Signals: role enum, default role in user model
    Exclusive features: none (read-only access)
    Instances: Casey Smith (methodical), Dana Park (impatient), Riley Jones (exploratory)

Total persona test flows: 9
Full results: {run_dir}/personas.json
```
