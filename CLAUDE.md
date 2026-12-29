# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

All rules and context live in `ai/core/`. This file only loads them.

## Context

Read and apply the following files as your context, in this order:

@ai/core/agents.md
@ai/core/product.md
@ai/core/architecture.md
@ai/core/coding-standards.md
@ai/core/testing.md
@ai/core/security.md
@ai/core/ui-ux.md

## Claude-Specific Schemas

When asked to create an agent, command, skill, or multi-agent flow, follow the schemas in:

@ai/schema/agent-schema.md
@ai/schema/command-schema.md
@ai/schema/skill-schema.md
@ai/schema/multi-agent-patterns.md

## Prompts

Reusable task prompts are in `ai/prompts/`. When the user asks for a review, refactor, test generation, etc., load and apply the relevant prompt:

- Review → @ai/prompts/review.md
- Refactor → @ai/prompts/refactor.md
- Generate tests → @ai/prompts/test-generator.md
- Write docs → @ai/prompts/doc-writer.md
- Design API → @ai/prompts/api-designer.md
- Fix bug → @ai/prompts/bugfix.md
- Implement feature → @ai/prompts/feature.md

## Working on This Repository Itself

This repository is a Markdown-only template for AI tool instructions; there is no code, build, lint, or test step. When the task is to change the rules themselves (rather than apply them to a project):

- `ai/core/` is the single source of truth. Add rules there, never in an adapter.
- Adapters are `CLAUDE.md` (uses `@file` includes), `AGENTS.md` (Codex, lists files to read), and `.github/copilot-instructions.md` (no include mechanism, so it inlines a summary of critical rules). When a rule in `ai/core/` changes materially, check whether the Copilot summary needs the same change, since it is the only adapter that duplicates content.
- Adding or renaming a file in `ai/core/` or `ai/prompts/` requires updating all three adapters and the folder tree in `README.md`.
- The placeholder sections in `product.md`, the example commands in `testing.md`, and the `src/` layout in `architecture.md` are template defaults, not facts about this repository.
- `Claude_Skills_Prompts/` is a separate collection of Claude Code slash-command/skill drafts (frontmatter + instructions); it is not loaded by any adapter.
