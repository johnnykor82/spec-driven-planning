# Launch Announcement Drafts

## GitHub Discussion

Title:

```text
Spec-Driven Planning: a skill for long-running Codex projects
```

Body:

```markdown
I published a Codex skill/plugin called **Spec-Driven Planning**:

https://github.com/johnnykor82/spec-driven-planning

It is a workflow for long-running, multi-phase Codex work where the agent needs to keep going for hours without losing the thread.

The idea is:

1. Start from an approved project specification.
2. Turn it into a hierarchical `.planning/` tree.
3. Keep only the active path in context: spec -> roadmap -> current phase -> current task.
4. Verify every completed node against the original spec.

It includes:

- a Planning Gate before execution starts
- active phase/task/subtask pointers
- scope-change protocol
- 3-strike error protocol
- findings and progress logs
- requirement-level compliance tables
- templates and an example planning tree

Important note: this skill assumes an approved spec already exists. If there is no spec yet, use a companion workflow such as `spec-driven-development` first, then use this skill for decomposition, execution, resume, and verification.

Install path:

```bash
codex plugin marketplace add johnnykor82/spec-driven-planning
```

I would love feedback from people doing longer Codex sessions: where the protocol feels too strict, where it saves context, and where the templates should be simpler.
```

## OpenAI Developer Community

Title:

```text
Spec-Driven Planning: a Codex skill for long-running agent work
```

Body:

```markdown
I published a small open-source Codex skill/plugin:

https://github.com/johnnykor82/spec-driven-planning

It is meant for long-running Codex projects where a single session may span many steps, files, checks, and context shifts.

The core trick is to store project memory in `.planning/` and load only the active path:

```text
spec.md -> roadmap.md -> current phase -> current task
```

The skill assumes an approved project spec already exists. If there is no spec, a separate spec-writing workflow such as `spec-driven-development` should run first.

The repo includes templates, examples, a Codex plugin manifest, and a sample `.planning/` tree.

I am especially interested in feedback from people who use Codex for multi-hour implementation work, migrations, rewrites, or feature builds.
```

## Agent Skills / General Community

Title:

```text
Spec-Driven Planning: active-path planning for long-running coding agents
```

Body:

```markdown
I published `spec-driven-planning`, an Agent Skill for long-running software work, packaged as a Codex plugin too:

https://github.com/johnnykor82/spec-driven-planning

It assumes an approved spec, then creates a hierarchical `.planning/` tree with active-path context:

```text
spec.md -> roadmap.md -> current phase -> current task
```

The goal is continuity for multi-hour agent sessions: better resume behavior, less scope drift, explicit progress logs, scope-change handling, error tracking, and requirement-level verification before work is marked complete.

It has been field-tested in my own long-running Codex sessions. Formal evals are not published yet; I am adding an eval protocol for comparing runs with and without the skill.

Install options:

- Codex: `codex plugin marketplace add johnnykor82/spec-driven-planning`
- Claude Code / Agent Skills clients: use the skill folder at `plugins/spec-driven-planning/skills/spec-driven-planning`

Feedback welcome, especially around template shape and compatibility with non-Codex Agent Skills clients.
```
