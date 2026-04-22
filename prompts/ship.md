Run a pre-ship checklist on the current changes before committing or pushing.

First, run the project's verification scripts if they exist — report the actual output, don't assume:
- Test suite: `npm test`, `yarn test`, `bundle exec rspec`, or whatever the project uses
- Lint: `npm run lint` (if the script exists)
- Type check: `npm run typecheck` or `tsc --noEmit` (if the project is TypeScript and has no `typecheck` script)

Then check each item and report pass, fail, or not applicable:

**Tests**

- Tests exist for any new or changed behavior
- Test suite passes

**Code quality**

- No `console.log`, `debugger`, `binding.pry`, or other debug artifacts left in
- No hardcoded secrets, API keys, or credentials
- No unaddressed `TODO` or `FIXME` (flag them — don't silently leave them)

**Observability**

- New features have appropriate logging at their boundaries
- Errors are surfaced or propagated, not swallowed

**Git**

- Commits are small, focused, and follow Conventional Commits format
- No unintended files staged

**Repo state**
Close with the repo state:
`Repo state: X files changed, [uncommitted / committed locally, not pushed].`

Flag any failing items clearly. Do not skip items or mark them pass without checking.
