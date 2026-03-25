# Error Handling

> Error semantics for Go packages, commands, and services.

---

## Overview

The default Go error model is enough for most projects:

- return `error` as the last result,
- add operation context when wrapping,
- use `errors.Is` and `errors.As` for decisions,
- reserve `panic` for unrecoverable programmer errors or impossible invariants,
- translate errors at transport or process boundaries.

---

## Error Types

### Default: Wrapped Errors

Use plain wrapped errors as the default shape.

```go
cfg, err := LoadConfig(path)
if err != nil {
    return fmt.Errorf("load config %q: %w", path, err)
}
```

### Sentinel Errors

Use sentinel errors only when callers need a stable decision point.

```go
var ErrNotFound = errors.New("not found")
var ErrConflict = errors.New("conflict")
```

Prefer a small, meaningful set of sentinels instead of one sentinel per function.

### Structured Error Types

Define custom error types only when callers need structured fields, such as validation details,
retry metadata, or partial failure information.

---

## Error Handling Patterns

- Keep the happy path flowing downward with early returns for errors.
- Add context at the layer that knows what operation failed.
- Error strings should start with lower-case text and should not end with punctuation.
- Do not log and return the same error repeatedly from every layer.
- Convert external library or driver errors into project-level meaning before they cross package boundaries.

Example:

```go
func LoadConfig(path string) (Config, error) {
    b, err := os.ReadFile(path)
    if err != nil {
        return Config{}, fmt.Errorf("read config %q: %w", path, err)
    }

    var cfg Config
    if err := json.Unmarshal(b, &cfg); err != nil {
        return Config{}, fmt.Errorf("decode config %q: %w", path, err)
    }

    return cfg, nil
}
```

---

## Boundary Mapping

### Library or Internal Package Boundary

- Return errors with enough context for the caller to decide what to do.
- Do not call `os.Exit`, print to stdout, or emit user-facing UI here.

### HTTP Boundary

Map stable error meanings to transport responses:

| Error kind | Typical HTTP status |
|------------|---------------------|
| Validation | 400 |
| Auth required | 401 |
| Forbidden | 403 |
| Not found | 404 |
| Conflict | 409 |
| Internal or unknown | 500 |

### CLI Boundary

- Print user-facing failure summaries once.
- Return a non-zero exit code from `main` or a thin runner.
- Keep stack traces or detailed diagnostics behind debug logging, not the default CLI message.

### TUI Boundary

- Show concise, recoverable messages in the UI.
- Send detailed diagnostics to logs or debug panes instead of exposing raw internals to the screen.

---

## Validation And Error Matrix

| Scenario | Package behavior | Boundary behavior |
|----------|------------------|-------------------|
| Invalid user input | Return a validation error with field context | Map to a user-fixable message |
| Missing dependency or file | Wrap the operation and preserve root cause | Show actionable remediation |
| Not found | Return or wrap `ErrNotFound` | Map to 404 or a not-found message |
| Conflict or duplicate | Return or wrap `ErrConflict` | Map to 409 or a do-not-retry message |
| Unexpected internal failure | Wrap with operation context | Log once and surface a generic internal error |

---

## Panic And Recover

- Do not use `panic` for ordinary control flow.
- Panic is acceptable for impossible states, programmer errors, or startup failures that prevent the process from running correctly.
- Recover only at a top-level boundary that can safely convert the failure into a logged crash or controlled shutdown.
- Never let internal `panic` usage leak as the normal external API contract of a package.

---

## Wrong vs Correct

### Wrong

```go
if err := save(user); err != nil {
    log.Printf("save user failed: %v", err)
    return err
}
```

This logs too early and guarantees duplicate log lines later.

### Correct

```go
if err := save(user); err != nil {
    return fmt.Errorf("save user: %w", err)
}
```

The caller can decide whether to retry, map, or log the error.

---

## Common Mistakes

- Capitalizing error strings or ending them with punctuation.
- Returning raw dependency errors across package boundaries when callers need domain meaning.
- Introducing custom error types before there is a concrete caller requirement.
- Calling `panic` because wiring or validation errors were inconvenient to return.
- Logging the same error at every layer.
