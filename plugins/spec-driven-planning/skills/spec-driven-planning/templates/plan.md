# Plan: [Name]

<!--
  PURPOSE: One node in the plan hierarchy. Same template for every level:
           phase plan, task plan, subtask plan, sub-subtask plan, etc.
  LEVEL:   Set "Level" below to know where you are in the tree.
  RULE:    If this file exceeds ~80 lines of actual content, decompose further.
           Create sub-directories with their own plan.md files.
-->

## Level
<!-- phase | task | subtask | (use "subtask" for all deeper levels too) -->
phase

## Parent
<!-- Path to the parent plan file. "roadmap" if this is a top-level phase. -->
`.planning/roadmap.md`

## Status
<!-- pending | planning | in_progress | complete | cancelled -->
pending

## Goal

<!-- One sentence: what completing this unit of work achieves. -->

---

## Spec Coverage

<!--
  Which spec requirements does this plan address?
  Copy IDs from spec.md. These will be verified in the Compliance section below.
-->

| Req ID | Requirement Summary |
|--------|---------------------|
| FR-001 | |
| NFR-001 | |

---

## Active Task / Step

<!--
  If this is NOT a leaf node: track the active child here.
    Active Task: 02-user-service
  If this IS a leaf node (steps only, no sub-directories): set to "none (leaf)".
    Active Task: none (leaf)
  Update this pointer as tasks/steps complete.
-->
Active Task: 01-[first-child-name]

---

## Tasks

<!--
  USE THIS SECTION when this node has sub-directories (child plan.md files).
  Each task gets its own directory + plan.md.
  Status: pending | in_progress | complete | cancelled
-->

### 01-[task-name]
- **Status:** pending
- **Goal:**
- **Spec coverage:** FR-001
- **Plan:** `./01-[task-name]/plan.md`
- **Acceptance criteria:**
  - [ ]

### 02-[task-name]
- **Status:** pending
- **Goal:**
- **Spec coverage:** FR-002
- **Plan:** `./02-[task-name]/plan.md`
- **Acceptance criteria:**
  - [ ]

<!--
  If this node is a LEAF (no children), delete the Tasks section above
  and use the Steps section below instead.
-->

---

## Steps

<!--
  USE THIS SECTION only for leaf nodes — no sub-plan.md files, just direct actions.
  Each step should be a single focused action or small group of actions.
  Verification: the command or check that confirms this step is done.
-->

- [ ] **Step 1:** [action]
  - *Verification:* `[command]` or `[manual check]`
- [ ] **Step 2:** [action]
  - *Verification:*
- [ ] **Step 3:** [action]
  - *Verification:*

---

## Spec Compliance

<!--
  Fill this section BEFORE marking this plan complete.
  Status: ✓ met | ✗ not met | ~ partial | pending
  Verification: the evidence (test output, measurement, manual check result).

  Cannot mark Status (top of file) as "complete" while Compliance Status is PARTIAL or pending.
-->

| Req ID | Status | Verification Evidence |
|--------|--------|-----------------------|
| FR-001 | pending | |
| NFR-001 | pending | |

**Compliance Status: PENDING**
<!-- Update to: VERIFIED — [date] when all requirements are met. -->

---

## Decisions Made

<!-- Technical decisions specific to this unit of work. -->

| Decision | Rationale |
|----------|-----------|
| | |

---

## Errors Encountered

<!--
  Log EVERY error, even if quickly resolved.
  This prevents repeating the same mistake and guides the 3-Strike Protocol.
  Attempt: increment on each retry (1, 2, 3 → escalate to user after 3).
-->

| Error | Attempt | Resolution |
|-------|---------|------------|
| | 1 | |

---

## Notes

<!-- Anything else relevant: caveats, edge cases, follow-up items for later phases. -->

-
