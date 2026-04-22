---
name: nodejs
description: This skill should be loaded when working on Node.js code — writing server-side JavaScript or TypeScript, working with npm, package.json, CommonJS or ESM modules, streams, the Node.js standard library, Express, or when the user asks about Node.js patterns, async code, or server-side JS conventions.
version: 0.1.0
user-invocable: false
---

# Node.js Conventions

Apply these conventions when writing Node.js code.

## Module system

- Prefer **ESM** (`import`/`export`) for new projects — set `"type": "module"` in `package.json`.
- Use `.mjs` / `.cjs` extensions explicitly only when mixing module systems (avoid mixing when possible).
- In TypeScript projects, compile to ESM: `"module": "NodeNext"` and `"moduleResolution": "NodeNext"` in `tsconfig.json`.

## Async patterns

- Use `async/await` — never mix callbacks and promises in the same module.
- Handle errors explicitly: `try/catch` around awaited calls, or propagate via `throw`.
- Avoid unhandled promise rejections — always attach `.catch()` or `await` in a try/catch when you can't use async/await (event listeners, etc.).
- For parallel work: `Promise.all()` for concurrent independent tasks; `Promise.allSettled()` when you need all results regardless of failure.

## Error handling

- Create domain-specific error classes that extend `Error` for structured error handling.
- Always include a `cause` when rethrowing: `throw new Error('Context message', { cause: originalError })`.
- Distinguish operational errors (bad input, network failure — recoverable) from programmer errors (bugs — should crash loudly).

## Environment and configuration

- Use `process.env` for configuration — never hardcode credentials or environment-specific values.
- Validate required env vars at startup:
  ```ts
  const REQUIRED_ENV = ['DATABASE_URL', 'API_KEY']
  for (const key of REQUIRED_ENV) {
    if (!process.env[key]) throw new Error(`Missing required env var: ${key}`)
  }
  ```
- Use a `.env` file with `dotenv` for local development. Never commit it.

## Package management

- Commit `package-lock.json` (npm) or `yarn.lock` / `pnpm-lock.yaml` — use the same package manager consistently across the project.
- Pin devDependencies to minor version (`~1.2.0`); be deliberate with `^` for runtime deps.
- Regularly audit: `npm audit` — fix high-severity issues before shipping.
- Scripts in `package.json` are the canonical way to run project tasks (`npm run dev`, `npm run build`, `npm test`).

## File structure

```
src/
  index.ts       — entry point
  routes/        — HTTP route handlers
  services/      — business logic
  lib/           — utilities, clients, helpers
  types/         — TypeScript interfaces
```

## TypeScript in Node.js

- Use `tsx` or `ts-node` for development execution; compile to JS for production.
- Set `"strict": true` in `tsconfig.json` — don't disable strict mode to silence errors.
- Use `zod` for runtime validation of external data (API responses, request bodies, env vars).

## Performance

- Avoid blocking the event loop — CPU-intensive work belongs in a Worker thread or a separate process.
- Prefer streams over loading large files into memory.
- Use `--max-old-space-size` when processing large data; don't let the default 1.5GB heap limit surprise you in production.

## New Project Checklist

**Frontend / fullstack (Vite-based):**
- [ ] Initialize with Vite (or the appropriate framework CLI, e.g. `remix`, `create-react-app`)
- [ ] Configure TypeScript (`tsconfig.json` with `"strict": true`)
- [ ] Configure ESLint (with TypeScript rules)
- [ ] Configure Prettier (with ESLint integration)
- [ ] Configure Vitest
- [ ] Write at least one test before considering setup complete
- [ ] Add `lint`, `format`, `typecheck`, and `test` scripts to `package.json`
- [ ] Add CI step that runs lint and tests

**Node.js server (no Vite):**
- [ ] Initialize package with `npm init` and set `"type": "module"` for ESM
- [ ] Configure TypeScript (`tsconfig.json` with `"strict": true`, `"module": "NodeNext"`)
- [ ] Use `tsx` for development (`tsx watch src/index.ts`), `tsc` for production build
- [ ] Configure ESLint (with TypeScript rules)
- [ ] Configure Prettier
- [ ] Configure Vitest
- [ ] Write at least one test before considering setup complete
- [ ] Add `dev`, `build`, `lint`, and `test` scripts to `package.json`
- [ ] Add CI step that runs lint and tests
