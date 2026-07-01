# Spec-Driven Planning

Keep an AI coding agent aligned for hours, not prompts.

Spec-Driven Planning is an Agent Skill for long-running, multi-phase agent work, packaged as a Codex plugin for easy installation in Codex. It turns an approved project specification into a resumable roadmap, hierarchical task tree, active-path context, progress log, scope-change protocol, and requirement-level verification.

The goal is simple: let an agent work across complex tasks without losing context, silently expanding scope, or marking work complete before it has been checked against the spec.

## What This Solves

Long agent sessions often fail in predictable ways:

- The agent forgets why the work started.
- A large plan grows too big to keep in context.
- Implementation drifts from the original requirements.
- Errors repeat across context resets.
- Work is marked done without requirement-level evidence.

This skill stores project memory in `.planning/` and teaches the agent to load only the active path:

```text
spec.md -> roadmap.md -> current phase plan -> current task plan
```

That gives the agent enough context to continue, while keeping the working set small.

## Prerequisite: An Approved Spec

This skill does not own the initial specification-writing phase. It assumes an approved `spec.md` already exists and treats that spec as the source of truth for planning, execution, and verification.

If you do not have a spec yet, create and approve one first. A good companion workflow is `spec-driven-development`, which handles the Specify phase: clarifying requirements, surfacing assumptions, and producing the initial human-approved specification.

Recommended flow:

1. Use `spec-driven-development` to write and approve the spec.
2. Use `spec-driven-planning` to decompose, execute, resume, and verify the work against that spec.

`spec-driven-development` is a recommended companion skill, but it is authored separately and is not bundled in this repository.

## How It Works

The skill enforces a two-pass workflow:

1. **Planning pass:** create or confirm the spec, build the full roadmap, detail the current phase, stub future phases, and clear the Planning Gate with user approval.
2. **Execution pass:** follow the active plan node, verify every step, fill the Spec Compliance table, update progress, and advance the active pointer.

It also includes:

- hierarchical `.planning/work/.../plan.md` files
- active phase/task/subtask pointers
- a Planning Gate before execution starts
- immutable approved specs unless the user explicitly changes scope
- Scope Change Protocol for discovered work
- 3-Strike Error Protocol
- findings and progress logs for context recovery
- requirement-level Spec Compliance tables

## Repository Layout

```text
.
├── .agents/plugins/marketplace.json
├── plugins/
│   └── spec-driven-planning/
│       ├── .codex-plugin/plugin.json
│       └── skills/
│           └── spec-driven-planning/
│               ├── SKILL.md
│               ├── examples.md
│               └── templates/
├── CHANGELOG.md
├── docs/
├── examples/
├── LICENSE
├── README.md
└── ROADMAP.md
```

## Install In Codex

Install this repository as a Codex plugin marketplace:

```bash
codex plugin marketplace add johnnykor82/spec-driven-planning
```

Then open the Codex plugin browser and install `spec-driven-planning`.

You can also use the skill directly from:

```text
plugins/spec-driven-planning/skills/spec-driven-planning
```

## Install In Claude Code Or Other Agent Skills Clients

This repository also contains a plain Agent Skills-compatible skill folder:

```text
plugins/spec-driven-planning/skills/spec-driven-planning
```

For Claude Code, copy that folder into your personal skills directory:

```bash
mkdir -p ~/.claude/skills
cp -R plugins/spec-driven-planning/skills/spec-driven-planning ~/.claude/skills/spec-driven-planning
```

Or place it in a project-local skills directory:

```text
.claude/skills/spec-driven-planning/SKILL.md
```

The Codex marketplace command installs the Codex plugin package. Claude Code and other Agent Skills clients should use the skill folder directly.

## Quick Start

After installation, start a new agent session in your project and ask:

```text
Use spec-driven-planning for this project. There is an approved spec in .planning/spec.md.
```

If there is no approved spec yet, first ask:

```text
Use spec-driven-development to write and approve the project spec. Then use spec-driven-planning to build the execution plan.
```

## Example

See [`examples/sample-planning-tree`](examples/sample-planning-tree) for a tiny `.planning/` tree that shows the intended file layout and active-path workflow.

## Feedback

Feedback is welcome:

- Open an issue for bugs, compatibility problems, or template suggestions.
- Join the Codex launch discussion: https://github.com/openai/codex/discussions/29699
- Join the Agent Skills launch discussion: https://github.com/agentskills/agentskills/discussions/433

## When To Use

Use this skill for:

- project plans and roadmaps
- large feature builds
- migrations and rewrites
- multi-step work across multiple sessions
- tasks likely to need 10+ tool calls
- work where spec compliance must be verifiable
- any existing project that already has `.planning/`

Do not use it for typo fixes, single-file edits, or quick tasks where a session-level checklist is enough.

## Version

Current version: `0.1.1`

Versioning is tracked in:

- `plugins/spec-driven-planning/.codex-plugin/plugin.json`
- `plugins/spec-driven-planning/skills/spec-driven-planning/SKILL.md`
- `CHANGELOG.md`

## License

MIT
