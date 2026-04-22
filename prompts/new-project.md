---
description: Initialize a new project — guided setup covering stack, models, flows, and documentation
---

Help me initialize a new software project. Guide me through the decisions below, asking questions where I haven't provided enough detail, and making reasoned recommendations where I don't have a strong preference. Where you make a recommendation, explain the tradeoff briefly so I can push back.

When we've worked through everything, produce the following files in the root of the project:
- `PROJECT.md` — purpose, goals, users, non-goals, milestones
- `STACK.md` — every technology choice with rationale, local dev setup, env vars, CI/CD
- `MODELS.md` — all data models with attributes, types, constraints, relationships, and design rationale
- `FLOWS.md` — user-facing flows as step-by-step narratives with edge cases
- `TODO.md` — phased development task list derived from everything above

---

## 1. Project Purpose & Users

- What is this app for, in one or two sentences?
- Who are the primary users? Are there meaningfully different user types or personas with different needs?
- What is the single most important action a user takes? (The core loop.)
- What are the constraints users operate under? (e.g. on mobile, in a hurry, low connectivity, accessibility needs)
- What are the explicit non-goals — things this app will not do?

---

## 2. Application Framework & Language

- What language(s)? Is TypeScript a given, or is there a reason to consider something else?
- What framework? Consider: rendering model (SSR, SPA, hybrid), routing needs, and whether most pages are read-heavy or interaction-heavy.
- Build tool, test runner, linting, formatting — are any of these already decided?
- What is the package manager preference?
- Does this need to be a PWA? Offline support?

---

## 3. Styling & Components

- Utility-first (Tailwind/UnoCSS) vs writing CSS vs CSS-in-JS?
- Component library or build from scratch? If a library, which one — and how much do we care about swappability later?
- If swappability matters: define the abstraction strategy (where does library code live, what do feature components import, where do design tokens live).

---

## 4. Data & Persistence

- What kind of database? (Relational, document, key-value, edge/SQLite)
- Specific preference (PostgreSQL, MySQL, SQLite, Firestore, etc.)?
- ORM or query builder — or raw SQL? What are the tradeoffs given the schema complexity?
- Local dev database strategy — how does a developer get a running DB on a fresh checkout?
- What are the schema evolution / migration requirements?

---

## 5. Authentication & Authorization

- Is auth required?
- What sign-in methods? (OAuth providers, magic link, username/password, passkeys)
- Is there a roles / permissions model? (e.g. admin vs member, ownership of records)
- Session strategy — JWT, server sessions, or delegated to a managed auth service?
- Are there any row-level or record-level access control requirements?

---

## 6. Hosting & Infrastructure

- Where does the app run? Any existing accounts or platform preferences?
- Any infrastructure that's off-limits or already decided?
- What are the operational complexity tolerance and cost sensitivity?
- Background jobs, cron tasks, queues — are any needed now or likely soon?
- What does the deployment pipeline look like (manual, CI/CD, preview environments)?

---

## 7. Data Models

Work through the domain entities together:

- What are the primary nouns in this domain? (These become models.)
- For each model: what attributes does it have, what are the types and constraints, what are the defaults?
- What are the relationships between models? (one-to-many, many-to-many, self-referential, polymorphic)
- Are there any models that need to be flexible or extensible in ways that affect schema design?
- What indexes are obviously needed given the access patterns?
- Are there any audit, history, or soft-delete requirements?
- What models are v1 vs future?

---

## 8. User Flows

For each meaningful user action, define the flow:

- What triggers it?
- What are the steps, including branching paths?
- What does success look like?
- What are the edge cases and how should the app handle them?
- Are there any flows that need to be especially fast or low-friction?
- Are there flows involving multiple users or coordination between users?

Cover at minimum: onboarding, the core loop, any permission/delegation flows, settings/account management.

---

## 9. Future Considerations

- What features are explicitly deferred to a later phase?
- Are there any third-party integrations planned (APIs, webhooks, OAuth services)?
- Is there anything about the data model or architecture today that should account for those future needs without over-building?

---

## 10. Documentation & Repo Setup

- Any specific documentation files beyond the five listed above?
- CI requirements — what must pass before a PR can merge?
- Contribution guidelines or agent behavior rules to codify?
- Are there existing files in the repo (README, AGENTS.md, etc.) to read before starting?
