---
name: write-issue
description: This skill should be used when the user says "write a GitHub issue", "create an issue for", "write up this bug", "write a feature request", "log this as an issue", "open an issue for", "file a ticket", "write a spec", "write a pitch", or "write an RFC". Produces well-structured GitHub issues optimized for agentic (AI-driven) implementation.
version: 0.2.0
tools: WebSearch, Bash, Read, Glob
---

# Write Issue

Produce a well-structured GitHub issue. The primary audience is an **AI coding agent** that will read this issue and implement it without further clarification. Every ambiguity becomes a gap in the implementation. Every vague criterion becomes a guessed decision.

---

## Phase 1 — Classify and select a format

First, determine issue type and scope. Use this to select the right format:

| Issue type | Best format |
|---|---|
| Bug | Bug Report |
| Small–medium feature | User Story + Gherkin AC |
| Large feature / product initiative | Shape Up Pitch |
| Architecture decision | RFC (mini) |
| Chore / refactor / dependency update | Chore |

Ask the user if the type isn't clear. One question is fine: "Is this a bug, feature, refactor, or architecture decision?"

If relevant files or code are mentioned, read them before writing — accurate file paths and function names matter far more than polished prose.

---

## Phase 2 — Gather what's missing

Batch any clarifying questions (never ask one at a time):

- **Bug**: What happened? What was expected? Steps to reproduce? How reproducible? Environment?
- **Feature**: What problem does this solve? Who is the user? What does done look like? Any explicit non-goals?
- **Refactor**: Why now? What's the measurable outcome? What's the blast radius?
- **RFC**: What's the current state? What options were considered? What's the deadline for a decision?

---

## Phase 3 — Write the issue

### Bug report

```markdown
## Bug: [Concise description — what is wrong, not what should happen]

### Summary
[1-2 sentences: what is broken and what the user impact is]

### Environment
- OS / Platform:
- Browser / Runtime version:
- App version / commit SHA:

### Steps to reproduce
1. [Literal step — no paraphrasing]
2. [Literal step]
3. [Literal step]

### Expected behavior
[Observable outcome that should occur]

### Actual behavior
[What actually happens — include error messages verbatim, stack traces, console output]

### Relevant code / files
- `src/path/to/file.ts:42` — [what this is and why it's relevant]
- `src/path/to/other.ts` — [what role it plays]

### Acceptance criteria

**Scenario: Bug is fixed**
```gherkin
Given [the precondition that previously triggered the bug]
When [the action that triggered it]
Then [the correct behavior that should now occur]
```

**Scenario: Regression test**
```gherkin
Given [same precondition]
When [same action]
Then [same correct outcome]
And a test exists that would catch this regression
```

### Definition of done
- [ ] Bug no longer reproducible via steps above
- [ ] Regression test added (unit or integration)
- [ ] No new TypeScript/lint errors introduced
- [ ] Existing tests still pass
```

---

### Feature — User Story + Gherkin acceptance criteria

Use this for features that fit in 1–5 days of work. Use Shape Up Pitch (below) for larger initiatives.

```markdown
## Feature: [Capability in present tense — what the system can do when this is done]

### User story
As a [specific persona — not "user"],
I want [action or capability],
So that [outcome or benefit — measurable if possible].

### Background / why
[The problem this solves. What the user does today (workaround). Why that's insufficient.
Link to related issues if relevant.]

### Acceptance criteria

Use Given/When/Then. Each scenario is one independently verifiable criterion.

**Rules:**
- Test the *what*, not the *how* — never reference UI implementation details ("click the dropdown")
- One assertion per scenario — if you need "And", consider a separate scenario
- Use concrete values in examples, not placeholders
- Keep scenarios under 5 lines; use `Scenario Outline` + `Examples` for data-driven cases

```gherkin
Rule: [Business rule this group of scenarios expresses]

  Background:
    Given [shared precondition for all scenarios in this rule]

  Scenario: [Happy path — most important case first]
    Given [precondition]
    When [action]
    Then [observable outcome]

  Scenario: [Edge case or error path]
    Given [precondition]
    When [action]
    Then [observable outcome]

  Scenario Outline: [Data-driven case]
    Given [precondition with <variable>]
    When [action with <variable>]
    Then [outcome with <expected>]

    Examples:
      | variable | expected |
      | value1   | result1  |
      | value2   | result2  |
```

### Out of scope (explicit non-goals)
- [Thing that could be confused as in-scope but isn't]
- [Future enhancement that should NOT be built now]

### Technical context
[What an implementer needs to know. Be specific — file paths, function names, table names, API shapes, constraints.]

- `src/path/to/file.ts` — [what's there and why it matters]
- DB table `table_name` — [relevant columns, constraints]
- External API: `POST /endpoint` — [what it accepts/returns]

### Definition of done
- [ ] All Gherkin scenarios pass (manually or automated)
- [ ] [Specific tests required, e.g., "unit tests for the validation logic"]
- [ ] No regressions in [related area]
- [ ] [Any documentation or type definition to update]
```

**Gherkin anti-patterns to avoid:**
- UI step-by-step instructions ("click the button", "scroll to the bottom") — describe outcomes, not mechanics
- Multiple assertions in one `Then` — split into separate scenarios
- Vague outcomes ("Then it works", "Then the user is happy") — name the observable state
- Scenarios longer than 5 lines — split or use Background/Scenario Outline
- Nested `And And And` chains — each `And` that could stand alone should be its own scenario or assertion

---

### Shape Up pitch

Use for larger features or product initiatives (multi-week work, multiple concerns). Based on Basecamp's Shape Up methodology.

```markdown
## Pitch: [Feature or initiative name]

### Problem
[Specific story showing why the status quo fails. Not an abstract complaint — a concrete scenario.
Example: "When a user uploads a photo, there's no feedback during processing. Sarah (beta tester)
thought the app was frozen and submitted three times, creating duplicates."]

### Appetite
[How much time this is worth: "1 week", "2 weeks", "6 weeks". This constrains scope.
If the solution takes longer, we descope — we don't extend the timeline.]

### Solution
[Core elements of the solution. Use breadboard-level descriptions (schematic, not pixel-perfect).
Focus on the key interactions, not the visual design.]

Key flows:
1. [Flow 1: what happens, from the user's perspective]
2. [Flow 2]

Rough shape:
[ASCII sketch or description of the key screens/interactions, e.g.:
  [ Upload button ] → [ Progress indicator ] → [ Success: "Photo ready" ]
  Error path: [ Upload button ] → [ Retry toast: "Upload failed, tap to retry" ]
]

### Rabbit holes
[Risky unknowns that could derail the work. Acknowledge them, don't solve them in the pitch.]
- [Risk 1: why it's risky, what we're NOT going to do about it in this cycle]
- [Risk 2]

### No-gos
[What this explicitly does NOT include. Forces scope discipline.]
- [Thing that sounds related but is out of scope]
- [Future enhancement deferred to a later cycle]

### Acceptance criteria
[High-level verification that the pitch delivered its value. Use Gherkin for specifics.]

- [ ] [Measurable outcome 1]
- [ ] [Measurable outcome 2]
- [ ] [User can accomplish the core task described in the problem]
```

---

### RFC (mini) — architecture decision

Use when proposing a significant technical direction: new library, new pattern, major refactor strategy, API design.

```markdown
## RFC: [Decision being made]

### Status
`Proposed` | `In Review` | `Accepted` | `Superseded by #[issue]`

### Summary
[1-2 paragraphs: what is being proposed and why]

### Background / motivation
[Current state and why it's insufficient. Include concrete pain points — numbers and examples beat adjectives.
"We make 8 API calls to render a profile page, causing 500ms latency on mobile" beats "performance is bad".]

### Proposal
[What you're proposing. Enough detail to evaluate, not enough to be a design doc.
Include a concrete code example or API shape if it clarifies the direction.]

### Pros
- [Specific advantage]
- [Specific advantage]

### Cons
- [Specific disadvantage or cost]
- [Specific disadvantage or cost]

### Alternatives considered
1. **[Alternative 1]** — [why it was ruled out]
2. **[Alternative 2]** — [why it was ruled out]

### Open questions
- [Thing that needs a decision before this can be accepted]
- [Thing that needs a decision]

### Decision
*(Fill in once accepted)* What was decided, what was explicitly deferred, and any constraints placed on the implementation.

### Participants
- Author: [name]
- Reviewers needed: [who should weigh in]
- Deadline for feedback: [date]
```

---

### Chore / refactor / dependency update

```markdown
## Chore: [What is changing and why]

### Motivation
[Why this needs to happen now. Technical debt? Security vulnerability? Performance bottleneck?
Specific cost of not doing it: "Our bundle is 2.3MB; removing lodash saves 70kB unzipped."]

### Scope
[Files, modules, or layers affected. What is changing vs. what is staying the same.]

- Changes: [what]
- No changes to: [what is explicitly preserved]

### Success criteria
- [ ] [Measurable outcome — "bundle size < 200kB", "no more than 1 DB query per page load"]
- [ ] All existing tests pass
- [ ] No functional behavior changes visible to users

### Out of scope
[What this task explicitly does NOT include]
```

---

## Rules for agentic-ready issues (apply to every format)

These apply regardless of which template is used:

1. **File paths over descriptions** — `src/hooks/useAuth.ts:42` beats "the auth hook"
2. **No undefined pronouns** — "it", "this", "that" must always have an explicit noun nearby
3. **Observable outcomes only** — "it works" is not a criterion. "Given a valid email, when the form submits, then the user is redirected to `/dashboard` and a success toast appears" is.
4. **Measurable non-functional requirements** — "fast" → "< 200ms p95"; "small" → "< 5kB gzipped"
5. **Explicit non-goals** — if you don't say what's out of scope, an agent will guess
6. **State the invariants** — what must remain true? (existing tests pass, no schema breakage, no API contract changes)
7. **No ambiguous quantities** — "a few", "some", "several" must become exact numbers
8. **Three-tier constraints for large issues** — for features involving significant implementation freedom, add:
   ```
   ✅ Always do: [non-negotiable practices]
   ⚠️ Ask first: [things requiring review before proceeding]
   🚫 Never do: [absolute prohibitions]
   ```

---

## Phase 4 — Post to GitHub (optional)

After producing the issue, ask:

> Want me to post this to GitHub? I'll run `gh issue create` — just confirm the repo (or I'll use the current directory's remote).

If confirmed:
```bash
gh issue create --title "[title]" --body "[body]" --label "[bug|enhancement|chore]"
```
