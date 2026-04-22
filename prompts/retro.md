Run a retrospective on recent work and identify improvements to the development setup.

1. Review recent git history: `git log --oneline -30`
2. Find and read memory files for this project: look in `~/.claude/projects/` for a subdirectory matching the current working directory path, then read its `memory/MEMORY.md` and any files it references
3. Reflect on patterns: what came up repeatedly, what was harder than it should be, what worked well

Produce a report with specific, actionable candidates in each area:

**AGENTS.md updates** — rules or preferences that came up repeatedly that should be codified globally. Include the proposed wording.

**Skill candidates** — workflows or domain knowledge that were invoked or explained more than once and would make a good reusable skill. Name the skill and describe what it would contain.

**Hook candidates** — repetitive checks or automations that should run deterministically rather than relying on instructions. Describe the trigger and the command.

**What worked well** — patterns, prompts, or approaches worth repeating.

**What was harder than it should be** — friction points worth addressing, even if you don't have a fix yet.

Be specific. Name actual files, commands, and patterns involved — don't speak in generalities.
