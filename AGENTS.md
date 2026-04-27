# AGENTS.md

> ⚠️ **Example only.** This file is a minimal illustration of the ADR-driven workflow.
> It is **not** a complete AGENTS.md for a real project — adapt and extend it for your codebase.

## Architecture Decisions

This project follows an **ADR-driven** development practice. All significant architectural
decisions live as Architecture Decision Records (ADRs) in the `adr/` directory.

### Before any architectural work

**Before making any architectural decisions, scan the ADRs in `adr/` to get a good
understanding of the overall architecture.** Existing decisions are the source of truth
for patterns, conventions, and constraints in this codebase. Build on them — don't
contradict or duplicate them.

### When creating an ADR

When the user asks to create or update an Architecture Decision Record, **load the
`adr` skill from `.agents/skills/adr/SKILL.md`** and follow it. The skill defines:

- The clarifying-questions phase
- The ADR template and required sections
- The `adr/NNN-short-description.md` naming convention
- What ADRs should and should not contain

Do not start implementing the feature in the same turn — produce the ADR first, get
agreement, then implement in a follow-up step.

## Project conventions

_(Add your build, test, lint, and contribution rules here.)_
