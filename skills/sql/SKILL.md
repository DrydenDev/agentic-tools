---
name: sql
description: This skill should be loaded when writing SQL queries, designing database schemas, creating migrations, working with indexes, writing joins or aggregations, optimizing queries, or when the user asks about database design, normalization, or SQL patterns. Applies to PostgreSQL, SQLite, MySQL, and standard SQL.
version: 0.1.0
user-invocable: false
---

# SQL Conventions

Apply these conventions when writing SQL or designing schemas.

## Schema design

- Use `snake_case` for table and column names.
- Every table needs a primary key — prefer `uuid` (generated via `gen_random_uuid()` in Postgres) over auto-increment integers for distributed/replicated systems; use `bigserial` for simpler setups.
- Use `created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()` and `updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()` on every table that tracks mutable records.
- Add `NOT NULL` constraints aggressively — nullable columns should be a deliberate choice, not the default.
- Prefer `TEXT` over `VARCHAR(n)` in PostgreSQL — there's no performance difference, and `TEXT` doesn't silently truncate.

## Normalization

- Normalize to 3NF by default — denormalize only when you have a measured performance problem, not speculatively.
- Don't store arrays or JSON for data you'll need to query/filter by — normalize it into a related table.
- Do use `JSONB` for truly schemaless data or semi-structured metadata that you'll access by key but rarely filter.

## Naming conventions

```sql
-- Tables: plural nouns
CREATE TABLE users (...);
CREATE TABLE project_members (...);

-- Foreign keys: [referenced_table_singular]_id
user_id UUID REFERENCES users(id)

-- Junction tables: [table_a]_[table_b] (alphabetical)
CREATE TABLE project_members (
  project_id UUID REFERENCES projects(id),
  user_id UUID REFERENCES users(id),
  PRIMARY KEY (project_id, user_id)
);

-- Indexes: idx_[table]_[column(s)]
CREATE INDEX idx_posts_user_id ON posts(user_id);
```

## Indexes

- Always index foreign key columns (PostgreSQL doesn't auto-index FKs).
- Index columns used in `WHERE`, `ORDER BY`, and `JOIN` conditions that run frequently.
- Partial indexes for common filtered queries:
  ```sql
  CREATE INDEX idx_active_users ON users(email) WHERE deleted_at IS NULL;
  ```
- Composite indexes: put the most selective column first, or the column used in range queries last.
- Don't over-index — every index adds write overhead. Index when you have a query to optimize.

## Query style

- Use explicit `JOIN` syntax, never implicit joins with commas.
- Use `LEFT JOIN` when the joined record might not exist — don't silently drop rows with `INNER JOIN` unless that's intentional.
- Always alias tables in multi-table queries for readability.
- Use CTEs (`WITH`) to make complex queries readable — don't nest subqueries more than 2 levels deep.

## Migrations

- Migrations are append-only — never modify an existing migration that has been applied to any shared environment.
- Make migrations reversible when possible (include a `down` operation).
- Test migrations on a copy of production data before running on production.
- Avoid long-running migrations that lock tables — for large tables, use concurrent index builds and multi-step `ALTER TABLE` patterns.

## PostgreSQL-specific

- Use `TIMESTAMPTZ` (not `TIMESTAMP`) — always store time with timezone.
- Use `GEN_RANDOM_UUID()` for UUID primary keys (built-in since PG 13).
- Use `RETURNING` to get updated/inserted rows without a follow-up query.
- Use `ON CONFLICT` for upserts instead of separate SELECT + INSERT logic.
- Use `EXPLAIN ANALYZE` to understand query plans before optimizing.

## Soft deletes

- If records must be recoverable, add `deleted_at TIMESTAMPTZ` and filter with `WHERE deleted_at IS NULL`.
- Add a partial index on `deleted_at IS NULL` columns that are frequently queried.
- Don't use soft deletes as a substitute for audit logs — they serve different purposes.
