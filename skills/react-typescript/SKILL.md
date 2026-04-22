---
name: react-typescript
description: This skill should be loaded when working on React or TypeScript code — creating or modifying React components, writing custom hooks, managing client or server state, typing props or data models, working with TanStack Query, Zustand, React Router, or Vite, or when the user asks about React/TypeScript patterns and conventions.
version: 0.1.0
user-invocable: false
---

# React + TypeScript Conventions

Apply these conventions consistently when working on React/TypeScript code.

## State management

- **TanStack Query** for all server state — DB reads, API calls, cache management. Use `useQuery` for reads, `useMutation` for writes. Always invalidate related queries on mutation success via `queryClient.invalidateQueries`.
- **Zustand** for client-only state that doesn't belong in the server cache — UI state, active selections, transient form state, local toggles.
- **Avoid `useState`** for anything that: (a) should survive navigation, (b) is shared across components, or (c) is derived from server data. If in doubt, it belongs in TanStack Query or Zustand.
- Colocate Zustand store slices by feature in `src/store/` — don't build one monolithic store.

## Component patterns

- Keep components focused — if a component is doing data fetching AND rendering complex UI, split it.
- Extract data fetching and business logic into custom hooks in `src/hooks/`. Components should mostly just render.
- Prefer named exports over default exports for components (easier to refactor and IDE-navigate).
- Colocate component-specific types with the component when they're not shared.

## TypeScript

- Define shared interfaces and types in `src/types/index.ts` or domain-specific type files.
- Prefer `interface` for object shapes (extendable), `type` for unions and computed types.
- Never use `any` — use `unknown` when the type is genuinely unknown, then narrow it.
- Use `as const` for fixed literal values (enum-like objects).
- Prefer explicit return types on non-trivial functions.

## File organization

For small apps (1–2 domains), a layered structure is acceptable:

```
src/
  pages/       — route-level page components
  components/  — shared, reusable UI components
  hooks/       — custom hooks (data fetching, auth, domain logic)
  store/       — Zustand stores
  lib/         — utility modules, API clients, helpers
  types/       — shared TypeScript interfaces and constants
```

For medium/large apps, prefer domain grouping — colocate components, hooks, and types by feature rather than by layer:

```
src/
  features/
    billing/   — components, hooks, store slices, types for billing
    auth/      — components, hooks, store slices, types for auth
  components/  — shared UI only (no domain knowledge)
  lib/         — shared utilities, API clients
  types/       — cross-domain interfaces
```

When a feature grows to 3+ files, extract it into `features/<domain>/`.

## React Router v6

- Use `loader` and `action` functions for data loading where appropriate (React Router 6.4+).
- Prefer `<Outlet />` for nested layouts.
- Use `useNavigate` for programmatic navigation, `<Link>` for declarative.

## Vite

- Environment variables must be prefixed `VITE_` to be accessible in the browser.
- Never expose secret keys via `VITE_` env vars — these are public. Route secrets through a backend proxy.
- Use `import.meta.env.VITE_*` to access env vars in code.

## Testing

- Use **Vitest** + **`@testing-library/react`** for component and hook tests.
- Test behavior and observable outcomes, not implementation details. If a refactor that doesn't change behavior would break the test, it's testing the wrong thing.
- Use `userEvent` from `@testing-library/user-event` over `fireEvent` — it simulates real browser input sequences.
- Mock at the module boundary (e.g., mock the API client module), not at the component level.
- Query by role or label text (`getByRole`, `getByLabelText`) — never by class name or test ID unless there's no semantic alternative.
- For hooks: use `renderHook` from `@testing-library/react`.

## Code style

- Use `clsx` or `cn` for conditional className strings.
- Prefer `const` arrow functions for component definitions.
- Keep prop interfaces defined just above the component that uses them (unless shared).
