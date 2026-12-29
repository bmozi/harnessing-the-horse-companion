> Source: moved verbatim on 2026-12-29 from *Harnessing the Horse* manuscript `chapters/ch04-foundations.md` lines 61–116 (commit 3cb6f9f), when the restructured book cut it from the text.

### Minimum Viable Context File

A context file that tries to document everything documents nothing effectively. The agent's context window is finite — as of mid-2026, frontier models accept 128K to 1M tokens, but attention quality degrades long before the window fills. A context file must be selective, prioritizing the information that prevents the most common and most expensive failures.

The minimum viable context file has four sections:

```markdown
# CLAUDE.md (or AGENTS.md)

## Project Overview
[Project name] is a [brief description: what it does, who it serves, what
stage it is at]. The primary language is [language/version]. The project
follows [architectural pattern] as described in [reference].

Key technologies: [list with versions]
Package manager: [tool and lockfile location]
Build command: [exact command]
Test command: [exact command]
Lint command: [exact command]

## Conventions
- Error handling: [describe the pattern -- e.g., "Return errors as the
  last value; never panic outside of main"]
- Naming: [describe conventions -- e.g., "PascalCase for exported types,
  camelCase for local variables, snake_case for database columns"]
- File organization: [describe where things go -- e.g., "Domain logic in
  internal/domain/, adapters in internal/adapters/, handlers in
  internal/handlers/"]
- Testing: [describe the testing philosophy -- e.g., "Unit tests alongside
  source files as *_test.go; integration tests in test/integration/"]
- Dependencies: [policy -- e.g., "No new dependencies without documented
  rationale in IMPL_NOTES.md. Prefer stdlib over third-party."]

## Constraints
- MUST-NOT modify the database schema without an approved migration plan
- MUST-NOT add routes outside the /api/v2/ prefix
- MUST-NOT import from internal/legacy/ (deprecated; scheduled for removal)
- MUST-NOT use global mutable state
- MUST-NOT introduce new environment variables without updating
  deploy/env.example
- [Add project-specific prohibitions]

## Architecture Boundaries
- The domain layer (internal/domain/) MUST NOT import from adapter or
  handler packages
- The adapter layer (internal/adapters/) may import from domain but
  MUST NOT import from handlers
- External vendor SDKs are wrapped in adapter implementations; domain
  code never references vendor types directly
- See diagrams/system-context.mmd and diagrams/component.mmd for
  visual reference
```

This template is intentionally short. Four sections, one page of prose, a handful of concrete rules — roughly 400–600 tokens, small enough to fit in any model's context window without crowding out the session's working memory. It tells the agent: here is what this project is, here is how we write code, here is what you must not do, and here is where the architectural boundaries are.

Everything else is optional. Some teams add a "Key Entities" section describing core domain objects, a "Common Pitfalls" section drawn from production incidents, or a "Recent Changes" section highlighting active development. All are useful. None carries the weight the four core sections do.
