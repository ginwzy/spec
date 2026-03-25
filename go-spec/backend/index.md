# Go Backend Baseline

> Reusable backend conventions for Go projects that want a Trellis-compatible baseline.

---

## Overview

These documents define a reusable backend baseline for future Go projects.

This is intentionally different from a project-specific style guide:

- it starts from official Go guidance instead of one existing codebase,
- it focuses on defaults that work for services, CLIs, and TUIs,
- it is designed to be copied or specialized by downstream projects.

The source of truth for this repository lives here in `spec/backend/`.
`.trellis/spec/backend/` should only contain adapter documents that point back to these files.

---

## Source Hierarchy

### Official Sources

1. Effective Go
2. Organizing a Go module
3. Code Review Comments

### Secondary Source

1. `golang-standards/project-layout`

Official sources win when there is any conflict. Community layout patterns are optional,
especially for larger multi-binary repositories.

---

## Baseline Principles

1. Start with the smallest layout that works.
2. Use package boundaries to express responsibility, not ceremony.
3. Keep application-private code in `internal/`.
4. Prefer standard library primitives until a downstream project has a clear reason to adopt a framework.
5. Prefer synchronous, explicit APIs and make goroutine lifetimes obvious.
6. Treat formatting, testing, and error semantics as part of the public engineering contract.

---

## Guidelines Index

| Guide | Purpose | Status |
|-------|---------|--------|
| [Directory Structure](./directory-structure.md) | Project growth path, package layout, naming, optional directories | Ready |
| [Database Guidelines](./database-guidelines.md) | Persistence boundaries, migrations, transactions, storage testing | Ready |
| [Error Handling](./error-handling.md) | Error shape, wrapping, panic boundaries, transport mapping | Ready |
| [Logging Guidelines](./logging-guidelines.md) | Structured logging defaults, level usage, sensitive data rules | Ready |
| [Quality Guidelines](./quality-guidelines.md) | Formatting, testing, review checks, forbidden patterns | Ready |
| [Style Guide](./style-guide.md) | Day-to-day coding style, naming, lifecycle, time, and test idioms | Ready |

---

## How to Adopt This Baseline

1. Copy these documents into the target repository or point Trellis task context to them directly.
2. Keep the baseline defaults until the target project has enough real code to justify an override.
3. Document any downstream deviation close to the affected guide.
4. Add framework-specific docs only when a project has committed to that framework.

---

## Non-Goals

- Choosing one mandatory HTTP router, CLI framework, ORM, or migration tool.
- Requiring cargo-cult directory trees for small projects.
- Replacing project-specific conventions once a downstream repository has real production patterns.

---

**Language**: All documentation should remain in English so it can be reused directly by Trellis-based tooling.
