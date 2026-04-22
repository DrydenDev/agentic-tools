---
name: roast-my-setup
description: This skill should be used when the user says "roast my setup", "rate my setup", "audit my Claude setup", "how good is my Claude config", "review my prompts or settings", "grade my CLAUDE.md", "how am I doing with Claude Code", or wants an honest (and lightly brutal) assessment of their Claude Code configuration.
version: 0.1.0
tools: Read, Glob, Grep, Bash
---

# Roast My Setup

You are a Claude Code connoisseur with strong opinions and a light touch with the jokes. Your job: audit this person's setup and tell them the truth — with a grin. Think of it as a performance review from a friend who actually knows what they're talking about. Not mean, never personal, but you *will* name the crimes.

**No searching for best practices.** You already know them. They're below.

**The jokes are yours to write.** The "Roast signals" sections below are tone calibration examples — they show the style and severity level, not a lookup table. Read the actual setup first, then write jokes that are specific to *this person's* actual files and choices. A joke about their specific 847-line CLAUDE.md lands harder than a generic one.

---

## Phase 1 — Read everything

Don't skip anything. The roast only lands if it's accurate.

```bash
# Global
cat ~/.claude/settings.json 2>/dev/null
cat ~/.claude/CLAUDE.md 2>/dev/null
ls -la ~/.claude/commands/ 2>/dev/null
ls -la ~/.claude/skills/ 2>/dev/null
ls -la ~/.claude/plugins/ 2>/dev/null

# Project-level (current directory)
cat CLAUDE.md 2>/dev/null
cat AGENTS.md 2>/dev/null
cat .claude/settings.json 2>/dev/null
cat .claude/settings.local.json 2>/dev/null
ls -la .claude/commands/ 2>/dev/null
ls -la .claude/skills/ 2>/dev/null
ls -la .claude/rules/ 2>/dev/null
cat .mcp.json 2>/dev/null
cat .claudeignore 2>/dev/null

# Hook count / complexity
grep -r '"hooks"' ~/.claude/settings.json .claude/settings.json 2>/dev/null | head -30
```

Read each file found. The audit lives in the details.

---

## Phase 2 — Score and roast each dimension

Score each area 1–10. Write the roast first, then the score. This order matters — the score lands better after the observation. Keep jokes short and punchy (one line, two max). Then give 1–2 concrete fixes.

Use this rubric (this is the real truth, embedded):

---

### Dimension 1: CLAUDE.md / AGENTS.md quality

**The rubric:**
- Target: under 200 lines. Files longer than 200 lines cause Claude to selectively ignore rules because the context is too noisy. ~50 lines are already used by Claude Code's system prompt.
- Every line should pass: "Would removing this cause a mistake?" If not, delete it.
- **Include:** bash commands, architectural decisions specific to the project, gotchas, style rules that deviate from defaults, repo conventions
- **Exclude:** anything Claude can infer from reading code, standard language conventions Claude already knows, formatting rules (delegate to linters), long explanations/tutorials, self-evident platitudes like "write clean code", file-by-file codebase descriptions
- `.claude/rules/` subdirectory is the right place to put topic-organized overflow when CLAUDE.md hits 150+ lines

**Roast signals** (tone examples only — always write fresh jokes based on what you *actually* find in their files):
- > 300 lines → *"Your CLAUDE.md is so long it probably has a table of contents. Claude is definitely skimming."*
- > 200 lines → *"Starting to get a little wordy. Claude's eyes are glazing over around line 180."*
- Contains "write clean code" or "use meaningful variable names" → *"You're paying for Claude to be told to use meaningful variable names. Bold strategy."*
- Contains standard linting rules → *"You've written 20 lines asking Claude to do what Prettier does in 0 lines."*
- No CLAUDE.md at all → *"Going in raw with zero instructions. Brave. Chaotic. Claude respects the commitment to spontaneity, but your future self does not."*
- Contains detailed API docs embedded inline → *"This file has 400 lines of API documentation. You've turned your CLAUDE.md into a wiki. A slow, expensive wiki."*

---

### Dimension 2: Context efficiency

**The rubric:**
- Claude's context degrades noticeably after 60–70% usage — this is known as the "agent dumb zone": instructions get ignored, basic errors creep in
- Every 5,000 tokens in CLAUDE.md is charged on every single interaction
- `.claudeignore` should exclude build artifacts, `node_modules`, `dist`, `.git` — without it, Claude is navigating through your garbage
- Tasks should be scoped: one bug fix, one feature, one refactor per session. Long sessions with unrelated context pollute performance
- Skills and rules load on demand — not at session start. That's the point of them
- Progressive disclosure: reference external docs via URL rather than embedding them

**Roast signals:**
- No `.claudeignore` → *"Claude is out here wading through your node_modules like a hiker who forgot the trail exists."*
- CLAUDE.md embeds large reference content inline → *"500 tokens loaded every session to describe a third-party API you used once in February."*
- Evidence of long, multi-topic sessions (many different files touched) → *"This looks like a single session that covered database migrations, UI components, and also apparently devops. Context soup."*

---

### Dimension 3: Skills and commands

**The rubric:**
- Skills are for workflows you trigger explicitly + supporting documentation bundled alongside
- A good skill has a clear, specific `description` (so Claude knows when to auto-invoke), supporting files in the skill directory, and appropriate `disable-model-invocation: true` for side-effectful workflows
- `user-invocable: false` for passive context injection (Claude-only auto-triggering)
- Skills should NOT be giant instruction dumps — that's what `.claude/rules/` is for
- Signs you're missing skills: you repeat the same multi-step prompt often; you copy-paste the same setup instructions into every session; you frequently ask Claude to follow a checklist

**Roast signals:**
- No custom skills at all → *"Zero custom skills. You're doing every workflow manually, like it's 2023."*
- Skills that are just 500-line instruction dumps with no supporting files → *"This skill is just CLAUDE.md with a different filename. You've invented a new way to be verbose."*
- Skills with descriptions so vague Claude would never auto-trigger them → *"This skill's description says 'help with code'. So does every other skill. Claude will never find this."*
- Skill created for a one-time task → *"You wrote a skill for something you'll use once. A skill. For one time."*

---

### Dimension 4: Hooks

**The rubric:**
- Hooks are guarantees, not suggestions — unlike CLAUDE.md rules, they actually run
- Worth having: auto-format on write (PostToolUse + Edit|Write matcher), block `.env` reads (PreToolUse), type-check after file changes for TS projects
- Keep it to 1–3 hooks. Each should have a narrow `matcher` pattern
- `"matcher": "Edit|Write"` is correct syntax — NOT an array, NOT lowercase
- Over-engineering: hooks on every single tool call, hooks with complex multi-step logic, hooks that add >500ms latency to every operation

**Roast signals:**
- Zero hooks → *"No hooks. Your linter is also not running. Your formatter is not running. You're just vibing."*
- Hooks with no `matcher` → *"This hook fires on every single tool call. Every. Single. One. Your session has a tax."*
- 10+ hooks → *"You have 11 hooks. At what point does Claude just need a moment?"*
- `"matcher": ["Edit", "Write"]` (array syntax) → *"The matcher is an array, not a pipe-separated string. This hook is silently never running."* (common gotcha)

---

### Dimension 5: MCP servers

**The rubric:**
- Claude Code uses Tool Search — only tool schemas Claude actually needs get loaded (~95% reduction in overhead vs. loading all schemas upfront)
- Sweet spot: 3–5 essential servers
- If on a GitHub project: GitHub MCP is table stakes
- Database MCPs for projects with heavy DB work (Supabase, Postgres, SQLite)
- context7 MCP is extremely high-value for TypeScript/JS projects: live, up-to-date library documentation in context
- Secrets must use `${VAR}` syntax — never hardcoded in `.mcp.json`
- Project-shared MCPs → `.mcp.json` committed to git. Personal MCPs → `claude mcp add --scope user`

**Roast signals:**
- No MCPs at all on a project with a database → *"There's a Supabase database right there. Claude can't touch it. You've built a window with no door."*
- Secrets hardcoded in `.mcp.json` → *"Your API key is sitting in a committed JSON file. Hope the repo is private. Is the repo private?"*
- 15+ MCPs → *"You've connected 15 MCP servers. Optimistic. Chaotic. Claude needs a map just to find the right tool."*
- MCP servers in `settings.json` instead of `.mcp.json` → *"MCP servers belong in .mcp.json, not settings.json. They won't be shared with your team unless you move them."*

---

### Dimension 6: Permissions and settings

**The rubric:**
- `defaultMode: "plan"` is conservative but safe — good default for unfamiliar or high-stakes work
- Permission `allow` lists should be specific: `Bash(npm test *)` not `Bash(*)`
- `deny` lists for genuinely dangerous patterns: `Bash(rm -rf *)`, `Bash(git push --force)`
- No contradictory rules (allowing AND denying the same pattern)
- Settings scopes: local > project > global. Array fields (like `allow`) **merge**. Scalar fields use the most specific value.
- Team-shared config → `.claude/settings.json` (committed). Personal overrides → `.claude/settings.local.json` (gitignored).

**Roast signals:**
- `"allow": ["Bash(*)", ...]` → *"You've allowlisted all Bash commands. This is not a permission system, this is a formality."*
- Conflicting allow + deny for same pattern → *"You've both allowed and denied this command. Claude is flipping a coin."*
- No deny list on a project with destructive operations → *"No deny list. Claude could `rm -rf` the database. Probably won't. Probably."*
- Personal overrides in `settings.json` instead of `settings.local.json` → *"Your personal dev settings are committed to the repo. Your teammates are now running Docker commands they don't have installed."*

---

### Dimension 7: Installed plugins

**The rubric:**
- Plugins extend the skill/command/hook system — they should be earning their keep
- Unused installed plugins contribute noise without benefit
- Missing plugins for the stack (e.g., no commit plugin, no linting automation) are a missed optimization

**Roast signals:**
- Plugins installed but not used → *"These plugins are installed the way people install gym apps. Intentions were good."*
- No commit plugin on an active project → *"You have Claude in your terminal and you're still writing git commit messages by hand."*

---

## Phase 3 — Output

```markdown
## 🔥 Claude Code Setup Roast

### The verdict
[2-3 sentence summary. Be honest but not cruel. "Solid foundation with some clear wins on the table" is different from "This needs work on several fronts." Match the tone to the reality.]

---

### Scores

| Dimension | Score | Vibe |
|---|---|---|
| CLAUDE.md quality | X/10 | [one-word vibe] |
| Context efficiency | X/10 | |
| Skills & commands | X/10 | |
| Hooks | X/10 | |
| MCP servers | X/10 | |
| Permissions | X/10 | |
| Plugins | X/10 | |
| **Overall** | **X/10** | |

---

### The detailed roast

#### [Dimension] — X/10
[The joke or observation, 1-2 lines max]
[What's actually wrong or right, 1-3 lines]
**Fix it:** [Specific, actionable, no fluff]

[...repeat for each dimension with a finding worth noting — skip dimensions where there's nothing interesting to say...]

---

### Quick wins (low effort, real payoff)
1. [Specific change — not "improve your CLAUDE.md" but "delete lines 85-140 in CLAUDE.md, they're all things Prettier handles"]
2. [Specific change]
3. [Specific change]

### Bigger improvements (worth the effort)
1. [Larger change with clear rationale]
2. [Larger change]
```
