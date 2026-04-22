---
name: supabase
description: This skill should be loaded when working with Supabase — writing database queries, designing RLS policies, working with Supabase Storage, Supabase Auth, Edge Functions, migrations, or when the user asks about Supabase patterns, the Supabase client, or backend concerns in a Supabase-backed project.
version: 0.1.0
user-invocable: false
---

# Supabase Conventions

Apply these conventions when working with Supabase.

## Migrations

- All schema changes go through migration files in `supabase/migrations/`. Never modify the schema via the dashboard in production or manually in development without a corresponding migration.
- Name migrations clearly: `001_initial_schema.sql`, `002_add_shares_table.sql`.
- Run `supabase db reset` locally after adding a migration to verify it applies cleanly from scratch.
- Always include `down` logic in migrations (or document why it's irreversible).

## Row Level Security (RLS)

- Enable RLS on every table that stores user data — this is not optional.
- Default to deny-all, then add permissive policies explicitly.
- Use `auth.uid()` to scope policies to the authenticated user.
- Test RLS policies by querying as an authenticated user (not the service role).
- Never disable RLS to make a query work — fix the policy instead.

## Authentication

- Use `supabase.auth.getUser()` (not `getSession()`) in server-side / Edge Function code to verify the user — `getSession()` trusts the client token without re-verifying.
- In Edge Functions, extract the JWT from the `Authorization` header and create a per-request Supabase client with it:
  ```ts
  const supabase = createClient(SUPABASE_URL, SUPABASE_ANON_KEY, {
    global: { headers: { Authorization: req.headers.get('Authorization')! } }
  })
  ```
- Never use the service role key in Edge Functions unless absolutely necessary for a privileged operation.

## Edge Functions

- Edge Functions are the correct place to proxy privileged API calls (e.g., Anthropic, Stripe) — never expose secret keys to the frontend.
- Pass the user's JWT from the frontend to the Edge Function and verify it inside.
- Keep Edge Functions small and focused on one concern — don't build a monolith.
- Use `supabase/functions/[function-name]/index.ts` convention.

## Supabase client

- Create a single shared client in `src/lib/supabase.ts` using the anon key. Import it everywhere — don't instantiate multiple clients.
- The anon key is safe to expose in the browser only when RLS is properly configured.

## Storage

- Use separate buckets per concern (e.g., `photos`, `avatars`) — don't put everything in one bucket.
- Define storage bucket policies (RLS equivalent) explicitly — default is deny.
- Store public URLs in the database after upload; don't reconstruct them dynamically from paths.
- Compress and resize images client-side before upload to control storage costs and performance.

## TypeScript types

- Generate TypeScript types from the local database schema after every migration:
  ```bash
  supabase gen types typescript --local > src/types/database.ts
  ```
- Import the generated `Database` type and use it to type the Supabase client:
  ```ts
  import { createClient } from '@supabase/supabase-js'
  import type { Database } from '@/types/database'

  export const supabase = createClient<Database>(SUPABASE_URL, SUPABASE_ANON_KEY)
  ```
- With a typed client, query results are fully typed — no `any` in DB access code.
- Commit `src/types/database.ts` to the repo; regenerate it as part of the migration workflow.

## Local development

- Run `supabase start` to get a full local Supabase stack (Postgres, Auth, Storage, Edge Functions, Studio).
- Use `supabase db reset` to apply all migrations from scratch — do this after schema changes.
- Seed data goes in `supabase/seed.sql`.
- Never commit `.env` files containing `SUPABASE_SERVICE_ROLE_KEY`.
