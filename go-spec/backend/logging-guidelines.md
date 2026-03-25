# Logging Guidelines

> Structured logging defaults for reusable Go backends.

---

## Overview

Use structured logging and keep logs machine-readable by default.

For new Go projects, the baseline default is the standard library `log/slog` package unless a
downstream repository already has an established logger.

Goals:

- one consistent logger setup per process,
- stable field names,
- enough context to debug failures,
- no secrets or high-risk personal data in logs,
- log once at the boundary that owns the decision.

---

## Default Logger Choice

- Prefer `log/slog` for new projects.
- Initialize the logger in `main` and inject it downward.
- Do not create ad hoc global loggers across unrelated packages.

Example:

```go
handler := slog.NewJSONHandler(os.Stderr, &slog.HandlerOptions{Level: slog.LevelInfo})
logger := slog.New(handler)
```

Downstream projects may replace the handler or logger implementation, but the structured field model should remain stable.

---

## Log Levels

| Level | Use for | Avoid |
|-------|---------|-------|
| Debug | High-volume development detail, branch tracing, temporary diagnostics | Default production noise |
| Info | Normal lifecycle events, startup, shutdown, successful background jobs, important state transitions | Per-item spam in hot paths |
| Warn | Recoverable anomalies, degraded dependencies, fallback paths | Expected validation failures |
| Error | Failed requests, failed jobs, or failed startup steps that need attention | Duplicate logs for the same failure |

Do not call `Fatal` or exit the process from reusable packages.

---

## Structured Logging

- Use stable keys such as `component`, `operation`, `request_id`, `trace_id`, `user_id`, `path`, or `duration_ms`.
- Prefer strongly typed fields over concatenated prose.
- Keep field names consistent across packages.
- Attach request or job context once, then reuse the derived logger where it helps readability.

Example:

```go
logger.Info(
    "request completed",
    "component", "http",
    "operation", "create_user",
    "request_id", requestID,
    "duration_ms", duration.Milliseconds(),
)
```

---

## What To Log

- Process lifecycle: startup, shutdown, config source, version
- Boundary failures: request failure, job failure, worker crash, migration failure
- Important control-plane events: leader election, cache warmup, dependency reconnect
- Security-relevant events: auth failure counts, permission denials, unusual access patterns

---

## What Not To Log

- Secrets, tokens, passwords, or raw credentials
- Full request or response bodies unless the downstream project has a reviewed redaction policy
- Sensitive personal data by default
- High-cardinality payloads at info level
- The same error at multiple layers

When a value might be sensitive, redact it or log a stable identifier instead.

---

## Boundary Pattern: Log Once

- Inner packages should usually return enriched errors.
- The outer boundary should decide whether to log, retry, map to a response, or crash.
- If a lower layer must log, it should do so only when it fully handles the failure and will not return it upward.

---

## Common Mistakes

- Mixing human prose and structured fields inconsistently.
- Logging an error and then returning it to be logged again.
- Emitting debug-level event streams at info level.
- Creating package-local logger globals instead of dependency injection.
- Logging raw configuration, environment variables, or secrets during startup.
