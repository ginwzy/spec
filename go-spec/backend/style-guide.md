# Style Guide

> Production-oriented coding style rules for day-to-day Go development.

---

## Overview

This guide complements the official Go sources with practical production defaults drawn from the Uber Go Style Guide.

Use this document for the code-writing details that sit below project layout and above repository-specific framework rules.

Priority order:

1. Official Go language and standard-library guidance
2. Official Go module layout and review guidance
3. This production style supplement

---

## Naming And Imports

- Package names must be lower-case, short, and singular.
- Do not use `common`, `util`, `shared`, `lib`, or similarly vague package names.
- Function and method names should use `MixedCaps`.
- Test names may use underscores to group related cases, such as `TestParser_InvalidInput`.
- Import aliases are required when the package name does not match the last element of the import path.
- Otherwise, avoid import aliases unless there is a real name collision.

---

## Error Style

- Handle each error once.
- If a caller cannot recover locally, wrap and return the error instead of logging it and returning it.
- Use `fmt.Errorf(... %w ...)` when callers should be able to match the underlying error.
- Use `fmt.Errorf(... %v ...)` only when the underlying error should be hidden from callers.
- Keep wrapping context short and noun- or operation-oriented. Prefer `"new store: %w"` over `"failed to create new store: %w"`.

Example:

```go
u, err := getUser(id)
if err != nil {
    return fmt.Errorf("get user %q: %w", id, err)
}
```

---

## Concurrency And Lifecycle

- Do not fire-and-forget goroutines in production code.
- Every goroutine must either stop predictably on its own or have an explicit stop signal.
- There must be a way to wait for goroutine shutdown.
- Do not start goroutines in `init()`.
- Prefer synchronous APIs unless asynchronous behavior is part of the contract.

Example pattern:

```go
var (
    stop = make(chan struct{})
    done = make(chan struct{})
)

go func() {
    defer close(done)

    ticker := time.NewTicker(delay)
    defer ticker.Stop()

    for {
        select {
        case <-ticker.C:
            flush()
        case <-stop:
            return
        }
    }
}()
```

---

## Initialization

- Avoid `init()` where possible.
- Prefer explicit constructors, bootstrap helpers, or setup logic in `main`.
- If `init()` is unavoidable, it must stay deterministic and avoid I/O, environment coupling, and hidden process state.
- Libraries must not rely on `init` magic for normal operation.

---

## Time And Durations

- Use `time.Time` for instants.
- Use `time.Duration` for elapsed or configurable periods.
- When exchanging durations with systems that cannot carry `time.Duration`, include the unit in the field name, such as `intervalMillis`.
- When exchanging timestamps as strings, default to RFC 3339.
- Use `AddDate` for calendar changes and `Add` for absolute duration shifts.

---

## Structs And Zero Values

- Almost always use keyed fields when initializing structs.
- Test tables may omit field names only when the case struct is very small and still obvious.
- Use zero-value slices when building up values incrementally with `append`.
- Return `nil` instead of an explicit empty slice when the API does not require a non-nil slice.
- Check slice emptiness with `len(s) == 0`, not `s == nil`.

Example:

```go
user := User{
    FirstName: "John",
    LastName:  "Doe",
    Admin:     true,
}
```

---

## Performance-Aware Defaults

- Prefer `strconv` over `fmt` when converting primitive values to or from strings in hot code paths.
- Reach for readability first, then apply these micro-optimizations where the code does the conversion frequently or profiling shows pressure.

Example:

```go
s := strconv.Itoa(rand.Int())
```

---

## Testing Style

- Use table-driven tests when the same behavior must be checked across multiple input/output cases.
- Prefer the conventional names `tests` for the slice and `tt` for the current case.
- Use `t.Run` to preserve readable case names.
- Do not force complex mocking branches into a single table test. Split large or conditional scenarios into separate tests.

Example:

```go
tests := []struct {
    give     string
    wantHost string
    wantPort string
}{
    {
        give:     "192.0.2.0:8000",
        wantHost: "192.0.2.0",
        wantPort: "8000",
    },
}

for _, tt := range tests {
    t.Run(tt.give, func(t *testing.T) {
        host, port, err := net.SplitHostPort(tt.give)
        require.NoError(t, err)
        assert.Equal(t, tt.wantHost, host)
        assert.Equal(t, tt.wantPort, port)
    })
}
```

---

## Wrong Vs Correct

### Wrong

```go
func init() {
    go startBackgroundSync()
}
```

This hides lifecycle, error handling, and shutdown behavior.

### Correct

```go
func main() {
    runner := newRunner()
    if err := runner.Run(context.Background()); err != nil {
        log.Fatal(err)
    }
}
```

The process entrypoint owns initialization and lifecycle.
