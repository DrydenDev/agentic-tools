Review the current branch against main, including all commits and the full diff.

1. Run `git log main..HEAD --oneline` to see all commits on this branch
2. Run `git diff main...HEAD` to see the full diff
3. If a GitHub PR is open for this branch, run `gh pr view` to read it and `gh pr checks` to get CI status

Produce a structured review:

**Summary** — what this branch does in 2-3 sentences

**Commits** — are they small, focused, and conventionally named? Flag anything that should be split or renamed.

**Code quality** — naming, structure, SRP, readability. Flag anything that would warrant a correction in a real review. Be direct; don't pad with praise.

**Tests** — are the changes tested? Are tests covering behavior or implementation details?

**Observability** — does the change include appropriate logging or error handling at boundaries?

**Concerns** — anything that should be addressed before merge, ranked by severity. Include any failing CI checks if `gh pr checks` returned failures.

Do not make any changes.
