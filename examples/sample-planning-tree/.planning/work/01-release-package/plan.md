# Plan: 01-release-package

## Level

phase

## Parent

`.planning/roadmap.md`

## Status

complete

## Goal

Package `spec-driven-planning` as an installable public Codex plugin repository.

## Spec Coverage

| Req ID | Requirement Summary |
|--------|---------------------|
| FR-001 | Repository contains a valid Codex plugin manifest |
| FR-002 | Repository contains the skill and templates |
| FR-003 | README explains that an approved spec is required |
| FR-004 | README provides a Codex install path |
| NFR-001 | Install instructions are concise |
| NFR-002 | Repository is easy to inspect |

## Active Task

Active Task: none

## Tasks

### 01-plugin-manifest

- **Status:** complete
- **Goal:** Add plugin manifest, marketplace metadata, and versioning.
- **Spec coverage:** FR-001, FR-002
- **Plan:** `./01-plugin-manifest/plan.md`
- **Acceptance criteria:**
  - [x] Plugin validates.
  - [x] Skill validates.

### 02-public-docs

- **Status:** complete
- **Goal:** Add README, roadmap, changelog, license, and install instructions.
- **Spec coverage:** FR-003, FR-004, NFR-001, NFR-002
- **Plan:** `./02-public-docs/plan.md`
- **Acceptance criteria:**
  - [x] README explains prerequisite spec.
  - [x] README includes install command.

## Spec Compliance

| Req ID | Status | Verification Evidence |
|--------|--------|-----------------------|
| FR-001 | met | Plugin validator passed |
| FR-002 | met | Skill files and templates are present |
| FR-003 | met | README includes prerequisite section |
| FR-004 | met | README includes `codex plugin marketplace add` command |
| NFR-001 | met | Install command is in README |
| NFR-002 | met | Key docs are at repo root |

**Compliance Status: VERIFIED - 2026-06-23**
