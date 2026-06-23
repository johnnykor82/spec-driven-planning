# Specification: Publish Spec-Driven Planning

> **Status:** approved
> **Approved by:** author
> **Approved on:** 2026-06-23
> **Version:** 1.0

## Executive Summary

Publish `spec-driven-planning` as an open-source Codex skill/plugin so other users can install it, inspect the templates, and try the workflow on long-running projects.

## Project Boundary

This project IS:

- A public GitHub repository.
- A Codex skill-only plugin.
- Documentation for installing and trying the skill.
- A small example `.planning/` tree.

This project IS NOT:

- A hosted web service.
- A replacement for spec-writing workflows.
- A bundled copy of the separately authored `spec-driven-development` skill.

## Functional Requirements

| ID | Requirement | Priority | Status |
|----|-------------|----------|--------|
| FR-001 | Repository contains a valid Codex plugin manifest | Must | complete |
| FR-002 | Repository contains the `spec-driven-planning` skill and templates | Must | complete |
| FR-003 | README explains that an approved spec is required | Must | complete |
| FR-004 | README provides a Codex install path | Must | complete |
| FR-005 | Repository includes a sample `.planning/` tree | Should | complete |

## Non-Functional Requirements

| ID | Requirement | Metric | Priority | Status |
|----|-------------|--------|----------|--------|
| NFR-001 | Install instructions are concise | Install command visible in README | Must | complete |
| NFR-002 | Repository is easy to inspect | Key docs at repo root | Should | complete |

## Acceptance Criteria

- [x] AC-001: `plugin.json` validates.
- [x] AC-002: `SKILL.md` validates.
- [x] AC-003: README documents the companion-spec workflow.
- [x] AC-004: A public GitHub release exists.

## Change Log

| Date | Change | Reason | Approved By |
|------|--------|--------|-------------|
| 2026-06-23 | Initial version | Public release | author |
