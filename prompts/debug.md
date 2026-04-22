Debug $ARGUMENTS using a ReAct investigation loop.

If no arguments are provided, ask the user to describe the bug or error before starting.

Follow this cycle until the root cause is found:

1. **Reason** — state your current hypothesis about what's wrong and why
2. **Act** — read files, run commands, inspect logs, check types, trace the call path
3. **Observe** — report what you found and whether it confirms or rules out the hypothesis
4. Repeat

Rules:

- Do not fix anything yet. Investigate first, fix second.
- State your hypothesis explicitly at each step — don't just act.
- Follow the evidence; update the hypothesis when observations contradict it.
- When the root cause is identified, stop and summarize:
  - What is broken
  - Why (the actual cause, not the symptom)
  - What the fix should be
- Then ask before implementing the fix.
