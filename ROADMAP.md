# Roadmap

## Distribution Roadmap

### Phase 1 - Publish

- Create a public GitHub repository.
- Package the skill as a Codex skill-only plugin.
- Add a marketplace file so users can install it with `codex plugin marketplace add`.
- Include a clear README, examples, templates, license, and changelog.

### Phase 2 - First Users

- Share the repository in `openai/codex` Discussions.
- Share a short announcement in the OpenAI Developer Community.
- Post a practical example: "How I keep Codex working for hours on one project without losing context."
- Ask early users to open issues with failed workflows, confusing instructions, and missing templates.

### Phase 3 - Compatibility

- Validate the skill against the Agent Skills specification.
- Add installation notes for direct Agent Skills users outside Codex.
- Keep the Codex plugin packaging as the primary install path.

### Phase 4 - Proof

- Add one or two real-world case studies with before/after planning traces.
- Add a short demo showing resume after context loss.
- Add a sample `.planning/` tree generated for a medium-sized project.

### Phase 5 - Hardening

- Add a validation script for `.planning/` trees.
- Add optional snippets for common project types: web app, API, migration, refactor.
- Improve templates based on user feedback.

## Product Roadmap

### 0.1.x

- Polish wording and examples.
- Verify install flow across Codex CLI and app.
- Collect feedback from early users.

### 0.2.x

- Add planning-tree validation helper.
- Add more compact templates for smaller projects.
- Add example specs that pair cleanly with `spec-driven-development`.

### 0.3.x

- Add optional automation helpers for active-path resolution and progress summaries.
- Add richer examples for migrations, rewrites, and UI builds.
