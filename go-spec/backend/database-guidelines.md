# Database Guidelines

> Persistence conventions for Go projects that use a database or durable store.

---

## Overview

Apply this guide when the project persists state in a database, embedded store, or remote data system.

This baseline does not force one ORM or query tool. The rules are about boundaries:

- keep persistence concerns out of transport and command wiring,
- keep transaction scope explicit,
- return domain-friendly errors instead of leaking driver details,
- test SQL and migrations against a real engine when the behavior matters.

---

## Query Patterns

- Accept `context.Context` as the first parameter on request-scoped store operations.
- Keep database access behind concrete store packages such as `internal/store`, `internal/postgres`, or `internal/sqlite`.
- Shape store methods around use cases, not raw table CRUD when possible.
- Return domain structs or dedicated record types from the store layer instead of leaking `sql.Rows`, `sql.Null*`, or driver-specific values upward.
- Always close rows and check `rows.Err()`.
- Wrap underlying driver errors with operation context.

Example:

```go
func (s *Store) CreateUser(ctx context.Context, p CreateUserParams) (User, error) {
    row := s.db.QueryRowContext(ctx, insertUserSQL, p.Email, p.Name)

    var u User
    if err := row.Scan(&u.ID, &u.Email, &u.Name, &u.CreatedAt); err != nil {
        return User{}, fmt.Errorf("create user: %w", err)
    }

    return u, nil
}
```

---

## Transactions

- Start a transaction at the application use-case boundary when multiple writes must succeed or fail together.
- Do not open hidden nested transactions deep inside helpers.
- Pass the transaction handle explicitly through a dedicated store type or interface for the transaction scope.
- Keep transactions short: validate and prepare data before entering the transaction when possible.
- Tie transaction lifetime to context cancellation.

---

## Migrations

- Store migrations in `migrations/` or `db/migrations/`.
- Treat applied migration files as immutable.
- Use ordered filenames such as `0001_create_users.sql` or timestamp-based equivalents.
- Keep schema changes and risky backfills easy to review. Split large changes into separate migrations.
- If the project supports down migrations, maintain them for reversible changes. If it does not, document the rollback procedure next to the migration plan.

---

## Naming Conventions

- Use `snake_case` for schema objects.
- Pick singular or plural table names once per project and keep the choice consistent.
- Use deterministic names for indexes and constraints, for example `idx_users_email` or `fk_orders_customer_id`.
- Avoid ambiguous column names such as `data`, `value`, or `info` unless the domain truly requires them.

---

## Validation And Error Matrix

| Situation | Store behavior | Boundary behavior |
|-----------|----------------|-------------------|
| No rows found | Translate to a domain-level not-found error or a wrapped sentinel | Map to 404, not-found CLI message, or equivalent user-safe state |
| Unique or conflict violation | Translate to a conflict error with operation context | Map to 409 or a retry/do-not-duplicate message |
| Invalid input detected before query | Reject before opening the transaction | Return validation error without touching the database |
| Transient connectivity issue | Wrap with operation context and let caller decide retry policy | Map to retryable failure or temporary unavailable state |
| Driver or query bug | Fail fast, wrap the operation, and capture diagnostics in tests/logs | Treat as internal error |

Do not leak raw SQL strings or driver-specific messages directly to end users.

---

## Tests Required

- Unit tests for query-building helpers and input normalization.
- Integration tests against a real database engine for non-trivial SQL, migrations, and transaction behavior.
- Migration tests that verify a fresh database can reach the latest schema.
- Regression tests for bug-prone queries such as joins, paging, upserts, and conflict handling.

At minimum, downstream projects should make `go test ./...` pass. Database-heavy repositories should also run dedicated integration tests in CI.

---

## Wrong vs Correct

### Wrong

```go
func (s *Store) UserByEmail(ctx context.Context, email string) (*User, error) {
    row := s.db.QueryRowContext(ctx, query, email)
    var u User
    if err := row.Scan(&u.ID, &u.Email); err != nil {
        return nil, err
    }
    return &u, nil
}
```

This leaks driver errors directly to callers.

### Correct

```go
func (s *Store) UserByEmail(ctx context.Context, email string) (*User, error) {
    row := s.db.QueryRowContext(ctx, query, email)
    var u User

    if err := row.Scan(&u.ID, &u.Email); err != nil {
        if errors.Is(err, sql.ErrNoRows) {
            return nil, fmt.Errorf("user by email %q: %w", email, ErrNotFound)
        }
        return nil, fmt.Errorf("user by email %q: %w", email, err)
    }

    return &u, nil
}
```

---

## Common Mistakes

- Starting transactions in handlers or command parsing code.
- Returning `sql.ErrNoRows` or driver-specific types directly from public package APIs.
- Hiding all queries behind a generic repository abstraction before the project has a real need.
- Editing an already-applied migration instead of writing a new one.
- Letting store packages depend on transport-layer request or response models.
