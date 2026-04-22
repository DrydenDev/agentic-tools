---
name: netlify
description: This skill should be loaded when working with Netlify — configuring deploys, environment variables, redirects, headers, Netlify Functions, Netlify Forms, or when the user asks about deployment pipelines, build settings, or hosting concerns in a Netlify-deployed project.
version: 0.1.0
user-invocable: false
---

# Netlify Conventions

Apply these conventions when working with a Netlify-deployed project.

## Configuration

- All Netlify configuration lives in `netlify.toml` at the repo root — don't rely solely on the dashboard for settings that should be version-controlled.
- Minimum useful `netlify.toml`:
  ```toml
  [build]
    command = "npm run build"
    publish = "dist"        # or "build", ".next", etc.

  [build.environment]
    NODE_VERSION = "20"

  [[redirects]]
    from = "/*"
    to = "/index.html"
    status = 200           # SPA catch-all — required for client-side routing
  ```

## Environment variables

- Set environment variables in Netlify dashboard (Site settings → Environment variables) or via `netlify env:set`.
- Never commit `.env` files with real secrets.
- Scope variables by context: Production, Deploy Preview, Branch deploys — use this to have different API endpoints per environment.
- In Vite/React: only `VITE_`-prefixed variables are available in the browser bundle. Backend-only secrets must go into Netlify Functions, not the frontend build.

## Redirects and rewrites

- SPA apps need a catch-all redirect (`/* → /index.html 200`) — without it, direct navigation to routes returns 404.
- Proxying API requests through Netlify redirects (to avoid CORS issues or hide backend URLs):
  ```toml
  [[redirects]]
    from = "/api/*"
    to = "https://your-backend.com/api/:splat"
    status = 200
    force = true
  ```
- Use `_redirects` file in the publish directory as an alternative to `netlify.toml` redirects — same syntax, easier to generate dynamically.

## Netlify Functions

- Serverless functions live in `netlify/functions/` (or configured path).
- Each function is a file exporting a `handler`:
  ```ts
  export const handler = async (event, context) => {
    return { statusCode: 200, body: JSON.stringify({ ok: true }) }
  }
  ```
- Functions are invoked at `/.netlify/functions/[name]`.
- Use environment variables for secrets inside functions — they're available via `process.env`.
- Functions have a 10-second timeout by default (26 seconds max on paid plans) — don't use them for long-running tasks.

## Deploy previews

- Every PR gets a deploy preview URL automatically — use this for QA and stakeholder review before merging.
- Branch deploys can be configured per-branch in `netlify.toml` with `[context."branch-name"]` overrides.

## Build plugins and caching

- Use `netlify-plugin-cache` or built-in caching (`/opt/build/cache`) to speed up builds for heavy dependencies.
- Add `node_modules` caching via build plugin if install times are significant.

## Headers

- Set security headers in `netlify.toml`:
  ```toml
  [[headers]]
    for = "/*"
    [headers.values]
      X-Frame-Options = "DENY"
      X-Content-Type-Options = "nosniff"
      Referrer-Policy = "strict-origin-when-cross-origin"
  ```
