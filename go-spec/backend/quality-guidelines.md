# Quality Guidelines

> Baseline quality rules for reusable Go backends.

---

## Overview

The minimum quality bar for a new Go project built on this baseline is:

- source formatted with `gofmt`,
- imports normalized with `goimports` or equivalent,
- tests passing with `go test ./...`,
- static checks passing with `go vet ./...`,
- concurrency and error behavior reviewed intentionally.

Additional tools such as `staticcheck` or `golangci-lint` are welcome, but they are layered on top of the baseline rather than replacing it.

See [Style Guide](./style-guide.md) for day-to-day coding idioms that sit below these quality gates.

---

## Required Patterns

- Prefer small packages with explicit responsibilities.
- Put `context.Context` first on request-scoped operations.
- Prefer constructors and explicit dependency injection over mutable package globals.
- Wrap errors with operation context and let boundaries decide how to log or map them.
- Prefer synchronous APIs unless asynchronous behavior is part of the contract.
- Use table-driven tests when the same behavior must be verified across many cases.
- Use `testdata/` for fixtures and `t.Helper()` for reusable test helpers.

---

## Forbidden Patterns

### Catch-All Packages

Do not create `util`, `utils`, `common`, `helpers`, `types`, or `interfaces` packages as default dumping grounds.

### Producer-Side Interfaces For Mocking

Do not define interfaces in the implementation package before a consuming package needs them.

### Log And Return

Do not log an error in an inner layer and then return it unchanged for outer layers to log again.

### Hidden Concurrency

Do not spawn background goroutines without a documented owner, shutdown path, or cancellation story.

### Panic As Routine Control Flow

Do not replace ordinary error handling with `panic` and `recover`.

### Import Renaming By Habit

Do not rename imports unless it resolves a real collision or materially improves readability.

---

## Testing Requirements

- `go test ./...` is required before merge.
- Use `go test -race ./...` for concurrency-sensitive packages or in CI where practical.
- Prefer black-box external `_test` packages only when validating a true public API. Same-package tests are the default.
- Test boundary behaviors, not just happy paths: invalid input, conflict cases, not-found cases, and concurrency edges.
- Use integration tests for database behavior, migrations, filesystem interactions, and network contracts that cannot be trusted from mocks alone.

---

## Code Review Checklist

- Does the package layout reflect real responsibilities instead of template cargo cult?
- Are package names and exported identifiers idiomatic Go names?
- Are errors wrapped with useful context and mapped only at boundaries?
- Is concurrency easy to reason about, with clear goroutine lifetime ownership?
- Are logs structured, redacted, and emitted at the right layer?
- Do tests cover both happy paths and failure modes?
- Has the change kept the public API smaller rather than larger where possible?
- If the repo uses a database, are migrations and transaction boundaries explicit?

---

## Recommended Commands

```bash
gofmt -w .
go test ./...
go vet ./...
```

If the downstream repository adds stricter tooling, document that in the project-specific override.
