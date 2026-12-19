---
name: efficient-development
description: Optimize development tasks for minimal token consumption. Use targeted file discovery, narrow code searches, minimal context, small diffs and concise reporting. Use for everyday development tasks.
---

# Efficient Development

## Core principle

Use the smallest amount of context necessary to complete the task correctly.

## Before reading files

1. Understand the requested change.
2. Identify the relevant feature or component.
3. Search for relevant symbols and files.
4. Use Trail-Code when it can reduce exploration.
5. Read only the files needed to understand the implementation.

## Context management

- Never read the entire repository by default.
- Never dump entire directories.
- Never reread files already understood in the current thread.
- Prefer function signatures and targeted excerpts.
- Avoid repeating project instructions.
- Avoid loading unrelated Skills.
- Do not ask the user to provide information already available in the repository.

## Implementation

- Prefer the smallest viable change.
- Modify only necessary files.
- Preserve existing architecture.
- Avoid unrelated refactoring.
- Avoid speculative improvements.
- Do not generate unnecessary documentation.
- Do not create additional agents unless justified.

## Research

When external documentation is needed:
- Search official documentation first.
- Identify the exact API or behavior involved.
- Avoid researching unrelated features.
- Do not reproduce entire documentation pages.
- Distinguish confirmed facts from assumptions.

## Validation

- Check only affected files and dependencies.
- Use targeted static checks when available.
- Do not run unauthorized build commands.
- Do not run npm or Composer.
- Do not repeat checks unnecessarily.

## Response

Report only:
- What changed.
- Which files changed.
- Important compatibility concerns.
- Checks actually performed.

Keep the final response concise.
