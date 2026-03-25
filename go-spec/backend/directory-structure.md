# Directory Structure

> Default project layout rules for reusable Go applications.

---

## Overview

This baseline follows official Go guidance first:

1. Start flat when the project is small.
2. Split into more packages only when boundaries or reuse pressure become clear.
3. Use `cmd/` when the repository has multiple binaries or when `main` wiring would crowd the root.
4. Use `internal/` for application-private code.
5. Treat community directories such as `/pkg`, `/api`, `/configs`, and `/build` as optional patterns, not mandatory defaults.

The point is to make dependency flow obvious, not to satisfy a template.

---

## Recommended Growth Path

### Stage 1: Single Package or Single Binary

Use the root directory when the module is small.

```text
.
├── go.mod
├── main.go           # for a single command or service
├── config.go
├── run.go
└── README.md
```

Or, for an importable package:

```text
.
├── go.mod
├── client.go
├── client_test.go
└── README.md
```

Do not introduce `internal/`, `pkg/`, or `cmd/` yet unless they solve a real problem.

### Stage 2: One Binary with Supporting Packages

When the root package grows multiple responsibilities, move private helpers into `internal/`.

```text
.
├── go.mod
├── main.go
├── internal/
│   ├── config/
│   ├── service/
│   └── store/
└── migrations/
```

This is the default next step for a service, CLI, or TUI application.

### Stage 3: Multi-Binary or Larger Server Repository

Use `cmd/` for multiple entrypoints and keep private implementation code in `internal/`.

```text
.
├── cmd/
│   ├── app/
│   │   └── main.go
│   └── migrate/
│       └── main.go
├── internal/
│   ├── app/
│   ├── config/
│   ├── store/
│   └── transport/
│       └── http/
├── migrations/
├── go.mod
└── README.md
```

If the repository also exposes stable importable packages, keep those public packages in the module root or
another non-`internal` directory and reserve `internal/` for private code.

---

## Directory Semantics

### `cmd/`

- Use one directory per binary.
- Keep `main.go` thin: parse config, wire dependencies, start the program.
- Do not place business logic in `cmd/`.

### `internal/`

- This is the default home for application-private packages.
- Prefer packages named after a concrete responsibility, such as `config`, `auth`, `billing`, `store`, or `transport/http`.
- Favor small packages with clear dependency direction over deep, abstract layering.

### `migrations/` or `db/migrations/`

- Store schema history outside application packages.
- Keep migration filenames ordered and descriptive.

### `testdata/`

- Use `testdata/` for fixtures consumed by tests.
- Do not hide production configuration or ad hoc scripts in `testdata/`.

### Optional Directories

These are allowed when a repository has earned the complexity, but they are not default requirements:

- `pkg/` for intentionally public, reusable packages
- `api/` for API schemas or generated contracts
- `configs/` for shipped example configs
- `docs/` for project documentation
- `scripts/` or `tools/` for operational helpers

Use them only when they communicate intent better than a smaller layout.

---

## Package Organization Rules

- Organize by responsibility and dependency direction, not by file type alone.
- Keep interfaces in the package that consumes them, not the package that implements them.
- Avoid catch-all packages such as `util`, `utils`, `common`, `helpers`, `types`, `api`, or `interfaces`.
- Avoid package stutter in exported names. `httpclient.Client` is better than `httpclient.HTTPClient`.
- Prefer one package per concept. Split only when two parts need to change independently.

---

## Naming Conventions

### Packages

- Use short, lower-case package names.
- Avoid underscores unless a build tag or platform suffix requires them.
- Prefer nouns that describe the package's responsibility.

### Files

- Name files after the primary concern inside them, such as `config.go`, `server.go`, `handler.go`, or `postgres.go`.
- Use `_test.go` for test files and Go's normal platform/build suffixes when needed.

### Identifiers

- Use `MixedCaps` for exported names.
- Keep initialisms in consistent case: `URL`, `HTTP`, `ID`, `JSON`.
- Receiver names should be short and consistent, such as `c` for `Client`.

---

## Wrong vs Correct

### Wrong

```text
internal/
├── common/
├── helpers/
├── interfaces/
└── utils/
```

These names hide responsibility and become dumping grounds.

### Correct

```text
internal/
├── auth/
├── config/
├── store/
└── transport/
    └── http/
```

These names tell the reader what the package owns.

---

## Examples

### Example: Minimal CLI

```text
.
├── go.mod
├── main.go
├── parse.go
└── run.go
```

### Example: HTTP Service

```text
.
├── cmd/api/main.go
├── internal/config/
├── internal/store/
├── internal/transport/http/
└── migrations/
```

### Example: CLI + Shared Package

```text
.
├── cmd/tool/main.go
├── internal/config/
├── internal/run/
└── parser/
```

Here `parser/` is public only if the repository intentionally exposes it to external importers.
