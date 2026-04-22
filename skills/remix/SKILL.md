---
name: remix
description: This skill should be loaded when working on a Remix application — writing route files, loaders, actions, form handling, nested layouts, error boundaries, fetchers, or when the user asks about Remix patterns, data loading, mutations, or Remix-specific conventions.
version: 0.1.0
user-invocable: false
---

# Remix Conventions

Apply these conventions when working on a Remix application.

## Route file structure

- Routes live in `app/routes/` — the filename determines the URL.
- Use dot notation for nested segments: `app/routes/projects.$id.tsx` → `/projects/:id`.
- Use `_layout.tsx` for pathless layout routes (shared UI without adding a URL segment).
- Use `_index.tsx` for the index route of a segment.
- Collocate route-specific components and logic in the route file unless they're shared.

## Loaders

- `loader` functions run on the server — use them for data fetching and auth checks.
- Always return a `Response` or use Remix's `json()` / `redirect()` helpers.
- Handle auth in the loader — redirect to login if the user isn't authenticated:
  ```ts
  export const loader = async ({ request }: LoaderFunctionArgs) => {
    const user = await requireUser(request) // throws redirect if not authed
    return json({ user })
  }
  ```
- Use `useLoaderData<typeof loader>()` for type-safe access to loader data in the component.
- Don't fetch data in components — that's what loaders are for.

## Actions

- `action` functions handle form submissions and mutations — they run on the server.
- Validate input in the action and return errors back to the form:
  ```ts
  export const action = async ({ request }: ActionFunctionArgs) => {
    const form = await request.formData()
    const title = form.get('title')
    if (!title) return json({ error: 'Title is required' }, { status: 400 })
    await createPost({ title: String(title) })
    return redirect('/posts')
  }
  ```
- Use `useActionData<typeof action>()` to access action errors in the component.

## Forms

- Use Remix's `<Form>` component (not HTML `<form>`) for actions that should use the loader/action cycle.
- `method="post"` for mutations; `method="get"` for search/filter (updates the URL).
- Use `useNavigation()` to show pending states while a form is submitting.
- For non-navigating mutations (like liking a post), use `useFetcher()`.

## Error boundaries

- Define a `ErrorBoundary` export in route files to handle errors at the route level.
- Use `useRouteError()` to access the thrown error or response.
- Nest error boundaries so a broken sub-route doesn't break the entire page.

## Nested layouts

- Parent route components render `<Outlet />` where child routes should appear.
- Parent loaders run before child loaders — use this for shared data (e.g., current user).
- Each route has its own loader and action — don't prop-drill between parent and child routes, have each route fetch what it needs.

## `defer` and streaming

- Use `defer()` to stream slow data to the client without blocking the initial render.
- Wrap deferred values with `<Await>` and `<Suspense>` in the component.
- Only defer data that is slow and not critical for the initial render.

## Meta and headers

- Export `meta` from route files to set page title and meta tags per-route.
- Export `headers` to set HTTP response headers (caching, CSP) per-route.

## File conventions summary

```
app/
  root.tsx              — root layout, global error boundary
  routes/
    _index.tsx          — /
    projects._index.tsx — /projects (index)
    projects.$id.tsx    — /projects/:id
    projects.$id.edit.tsx — /projects/:id/edit
    _auth.login.tsx     — /login (using _auth pathless layout)
  components/           — shared components
  lib/                  — utilities, API clients
  styles/               — global CSS
```
