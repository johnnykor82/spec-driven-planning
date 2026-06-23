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
Spec-Driven Planning: an Agent Skill for long-running coding agents
```

Body:

```markdown
I published `spec-driven-planning`, an Agent Skill/Codex plugin for long-running software work:

https://github.com/johnnykor82/spec-driven-planning

It assumes an approved spec, then creates a hierarchical project plan with active-path context, progress logs, scope-change handling, error tracking, and requirement-level verification.

It is designed for the failure mode where an agent can code well for a while, but loses the project thread over long tasks. Instead of loading one giant plan, the agent reads only the active path through the plan tree.

Feedback welcome, especially around template shape and compatibility with non-Codex Agent Skills clients.
```
