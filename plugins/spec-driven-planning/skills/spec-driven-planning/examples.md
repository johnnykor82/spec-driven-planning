# Examples: Spec-Driven Planning in Action

---

## Example 1: REST API with Auth (3-level hierarchy)

**User request:** "Build a REST API for a task manager with JWT authentication"

### Pass 1: Planning

**Step 1 — Create spec.md**

```markdown
# Specification: Task Manager API

> Status: approved | Approved by: user | 2026-06-15
> Version: 1.0

## How To Read This Document

This specification is for the development team and reviewers. Requirements use
MUST/SHOULD/MAY language. MUST = launch blocker. SHOULD = important but not
blocking. MAY = nice to have. Once approved, changes require explicit user
instruction and are logged in the Change Log.

## Executive Summary

A REST API for multi-user task management with JWT authentication. Users can
create, read, update, and delete their own tasks. The API enforces per-user
isolation — users cannot access each other's tasks. Target: < 300ms p95 response
time, bcrypt password storage, refresh token rotation.

## Project Boundary

This project IS:
- A stateless REST API with JWT auth
- A multi-user system with per-user data isolation
- A CRUD API for tasks

This project IS NOT:
- A frontend or admin panel
- An OAuth/social login provider
- An email verification system

## Goals
1. REST API for task management (CRUD)
2. JWT-based authentication with refresh token rotation
3. Multi-user isolation (users see only their tasks)

## Personas & Use Cases

### Personas

| Persona | Role | Key Need |
|---------|------|----------|
| App Developer | API consumer | Simple, well-documented REST API |
| End User | API user | Secure task management |

### Primary Use Cases

| ID | Use Case | Persona | Priority |
|----|----------|---------|----------|
| UC-001 | Register and log in | End User | Must |
| UC-002 | Create, read, update, delete tasks | End User | Must |
| UC-003 | Stay logged in via refresh token | End User | Should |

## Functional Requirements
| ID | Requirement | Priority | Status |
|----|-------------|----------|--------|
| FR-001 | User registration (email + password) | Must | pending |
| FR-002 | User login returns JWT access + refresh tokens | Must | pending |
| FR-003 | Authenticated users can create tasks | Must | pending |
| FR-004 | Users can list, update, delete their own tasks | Must | pending |
| FR-005 | Users cannot access other users' tasks | Must | pending |
| FR-006 | Refresh token rotation | Should | pending |

## Non-Functional Requirements
| ID | Requirement | Metric | Priority | Status |
|----|-------------|--------|----------|--------|
| NFR-001 | Response time | p95 < 300ms | Must | pending |
| NFR-002 | Password storage | bcrypt, cost ≥ 12 | Must | pending |

## Architecture Overview

### Components

| Component | Responsibility |
|-----------|----------------|
| Auth Service | Registration, login, JWT issuance, refresh rotation |
| Task Service | CRUD operations with per-user isolation |
| Middleware | JWT validation, request logging, error handling |

### Data Flow

```
Client → POST /auth/login → Auth Service → JWT pair → Client
Client → GET /tasks (Bearer) → Middleware → Task Service → Response
```

## Acceptance Criteria
- [ ] AC-001: All FR-001–005 pass integration tests
- [ ] AC-002: NFR-001 verified under 100 concurrent users
- [ ] AC-003: NFR-002 verified by code review

## Out of Scope
- Email verification
- OAuth / social login
- Admin panel

## Constraints
| Constraint | Type | Details |
|------------|------|---------|
| Language | Technical | TypeScript, Node.js |
| Database | Technical | PostgreSQL |
| Timeline | Timeline | 2 weeks |

## Glossary
| Term | Definition |
|------|------------|
| JWT | JSON Web Token — signed auth token |
| Refresh rotation | New refresh token issued on each use, old one invalidated |

## Change Log
| Date | Change | Reason | Approved By |
|------|--------|--------|-------------|
| 2026-06-15 | Initial version | Project start | user |
```

**Step 2 — Create roadmap.md (all phases listed before any code is written)**

```markdown
# Roadmap: Task Manager API

## Project Goal
A production-ready REST API for task management with JWT auth and per-user isolation.

## Planning Gate
- [x] spec.md approved by user
- [x] All phases listed with effort estimates
- [x] plan.md exists for every phase
- [x] All tasks in Phase 01 have detailed plan.md
- [x] Stubs exist for Phases 02–04 tasks
- [x] User approved plan

Gate Status: CLEARED — 2026-06-15

## Active Phase
Active Phase: 01-foundation

## Phases

### 01-foundation
- Status: in_progress
- Goal: Project skeleton, DB, config, base middleware
- Spec coverage: NFR-001 (observability foundation)
- Estimated effort: 1 day
- Plan: .planning/work/01-foundation/plan.md
- Tasks: 3

### 02-auth
- Status: pending
- Goal: Registration, login, JWT issuance, refresh rotation
- Spec coverage: FR-001, FR-002, FR-006, NFR-002
- Estimated effort: 2 days
- Plan: .planning/work/02-auth/plan.md
- Tasks: 4 (stubs)

### 03-tasks-api
- Status: pending
- Goal: Full CRUD for tasks, per-user isolation
- Spec coverage: FR-003, FR-004, FR-005
- Estimated effort: 1.5 days
- Plan: .planning/work/03-tasks-api/plan.md
- Tasks: 3 (stubs)

### 04-testing-and-delivery
- Status: pending
- Goal: Integration tests, performance check, final review
- Spec coverage: AC-001, AC-002, AC-003
- Estimated effort: 1 day
- Plan: .planning/work/04-testing-and-delivery/plan.md
- Tasks: 3 (stubs)
```

**Step 3 — Phase plan (Level 1)**

File: `.planning/work/02-auth/plan.md`
```markdown
# Plan: 02-auth

## Level
phase

## Parent
`.planning/roadmap.md`

## Status
pending

## Goal
Implement registration, login, and JWT token lifecycle with refresh rotation.

## Spec Coverage
| Req ID | Requirement Summary |
|--------|---------------------|
| FR-001 | User registration with email + password |
| FR-002 | Login returns JWT access + refresh tokens |
| FR-006 | Refresh token rotation |
| NFR-002 | Passwords stored with bcrypt cost ≥ 12 |

## Active Task
Active Task: 01-user-model

## Tasks

### 01-user-model
- Status: pending
- Goal: User DB schema, model, hashed password storage
- Spec coverage: FR-001, NFR-002
- Plan: ./01-user-model/plan.md
- Acceptance criteria:
  - [ ] Users table created with migration
  - [ ] Password hashed with bcrypt cost=12 on save

### 02-registration-endpoint
- Status: pending
- Goal: POST /auth/register — validate, hash, persist, return 201
- Spec coverage: FR-001
- Plan: ./02-registration-endpoint/plan.md

### 03-login-and-tokens
- Status: pending
- Goal: POST /auth/login — verify, issue JWT pair
- Spec coverage: FR-002, NFR-001
- Plan: ./03-login-and-tokens/plan.md

### 04-refresh-rotation
- Status: pending
- Goal: POST /auth/refresh — rotate refresh token, issue new access token
- Spec coverage: FR-006
- Plan: ./04-refresh-rotation/plan.md
```

**Step 4 — Task plan (Level 2)**

File: `.planning/work/02-auth/03-login-and-tokens/plan.md`
```markdown
# Plan: 03-login-and-tokens

## Level
task

## Parent
`.planning/work/02-auth/plan.md`

## Status
pending

## Goal
POST /auth/login endpoint: verify credentials, issue JWT access token (15m) + refresh token (7d).

## Spec Coverage
| Req ID | Requirement Summary |
|--------|---------------------|
| FR-002 | Login returns JWT access + refresh tokens |
| NFR-001 | Response < 300ms p95 |

## Active Task
Active Task: none (leaf)

## Steps

- [ ] **Step 1:** Create `src/auth/token.service.ts` — `issueTokenPair(userId)` → {accessToken, refreshToken}
  - *Verification:* unit test: token.service.spec.ts passes
- [ ] **Step 2:** Persist refresh token in `refresh_tokens` table (userId, token hash, expiresAt)
  - *Verification:* row appears in DB after issueTokenPair call
- [ ] **Step 3:** Create `POST /auth/login` handler — bcrypt.compare, call issueTokenPair, return 200
  - *Verification:* `curl -X POST .../auth/login -d '{"email":"...","password":"..."}' | jq .`
- [ ] **Step 4:** Return 401 on wrong credentials (no info leak)
  - *Verification:* wrong password returns 401 with generic message
- [ ] **Step 5:** Measure response time under load
  - *Verification:* `autocannon -c 100 -d 10 .../auth/login` → p95 < 300ms

## Spec Compliance
| Req ID | Status | Verification Evidence |
|--------|--------|-----------------------|
| FR-002 | pending | |
| NFR-001 | pending | |

**Compliance Status: PENDING**

## Errors Encountered
| Error | Attempt | Resolution |
|-------|---------|------------|
| | 1 | |
```

### Pass 2: Execution

When executing task `02-auth / 03-login-and-tokens`, the agent reads:
1. `.planning/spec.md` — relevant requirements (FR-002, NFR-001)
2. `.planning/roadmap.md` — just the Active Phase line (quick orientation)
3. `.planning/work/02-auth/plan.md` — phase context, Active Task pointer
4. `.planning/work/02-auth/03-login-and-tokens/plan.md` — the actual steps

**4 small files. Not one giant file.**

After completing all steps:
- Fill compliance table → `Compliance Status: VERIFIED — 2026-06-16`
- Mark task `complete` in phase plan
- Advance `Active Task: 04-refresh-rotation`
- Log session summary in `progress.md`

---

## Example 2: Discovering Unplanned Work

During implementation of `03-tasks-api / 01-create-task`, the agent realises that task creation needs input validation that wasn't explicitly mentioned in the plan.

**Scope Change Protocol:**

1. PAUSE — do not just add validation silently
2. Classify: Is input validation in scope per spec?
   - Check spec.md: FR-003 says "authenticated users can create tasks" — validation is implied by "create tasks" but not specified
   - It's in-scope (implied) but unplanned
3. Add to the current task plan:
   ```markdown
   - [ ] **Step 2b (discovered):** Validate task input — title required, max 255 chars; due_date must be future
     - *Verification:* POST without title returns 400; POST with past due_date returns 400
   ```
4. Note in findings.md: "Input validation not listed in spec FR-003 but required for correctness. Added to 01-create-task."
5. Resume execution

No silent scope creep. The plan reflects what was actually done.

---

## Example 3: Deep Hierarchy (5 levels)

For a very large project, the hierarchy might go deep:

```
roadmap.md                         ← All phases
  work/03-payments/plan.md         ← Phase: payment system
    work/03-payments/
      02-checkout-flow/plan.md     ← Task: checkout flow
        01-cart-validation/plan.md ← Subtask: validate cart
          01-stock-check/plan.md   ← Sub-subtask: stock availability
            plan.md                ← Leaf: actual steps here
```

When working on the stock check, the agent reads:
- spec.md (always)
- roadmap.md → Active Phase: 03-payments
- 03-payments/plan.md → Active Task: 02-checkout-flow
- 02-checkout-flow/plan.md → Active Subtask: 01-cart-validation
- 01-cart-validation/plan.md → Active Subtask: 01-stock-check
- 01-stock-check/plan.md → steps

6 files. Each small. No giant monolith.

---

## Example 4: Error Recovery

During `02-auth / 04-refresh-rotation`:

```
Attempt 1: Tried storing raw refresh token → SQL error (field too short)
  → Logged in errors table
  → Fix: hash token before storing, store hash instead

Attempt 2: Hashed token stored fine, but lookup fails → can't compare hashes
  → Different approach: store token in Redis with TTL instead of SQL

Attempt 3: Redis works. Token rotation logic correct. All tests pass.
  → Resolution logged: "Use Redis for refresh tokens, not SQL column"
  → decisions.md updated with rationale
```

Error log in `04-refresh-rotation/plan.md`:
```markdown
## Errors Encountered
| Error | Attempt | Resolution |
|-------|---------|------------|
| SQL field too short for raw JWT | 1 | Hash token before storing |
| Hash comparison fails on lookup | 2 | Switch to Redis with TTL |
| Redis TTL + rotation logic works | 3 | Complete |
```

The wrong turns stay in the plan. They prevent repeating the same mistakes in similar tasks.

---

## The Key Difference vs Single-File Planning

| Approach | Large project plan file | What the agent loads per task |
|----------|------------------------|-------------------------------|
| Single `task_plan.md` | 500+ lines | Entire 500+ line file |
| Hierarchical `plan.md` tree | 30–60 lines per file | 4–6 small files (the active path) |

Same information. Radically less context consumed. Goals stay sharp.
