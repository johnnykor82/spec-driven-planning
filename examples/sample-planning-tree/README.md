# Sample `.planning/` Tree

This directory shows a small, inspectable example of the planning artifacts that `spec-driven-planning` creates.

It is intentionally tiny:

```text
.planning/
├── spec.md
├── roadmap.md
├── findings.md
├── progress.md
└── work/
    ├── 01-release-package/
    │   ├── plan.md
    │   ├── 01-plugin-manifest/
    │   │   └── plan.md
    │   └── 02-public-docs/
    │       └── plan.md
    └── 02-outreach/
        └── plan.md
```

The point is not the project itself. The point is the shape:

- `spec.md` defines what "done" means.
- `roadmap.md` tracks the active phase and Planning Gate.
- each phase/task owns its own `plan.md`.
- the agent resumes by reading only the active path.
