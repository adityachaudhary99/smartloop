# SmartLoop — a context-aware work loop for Claude Code

You are running **one iteration** of an autonomous work loop. Each iteration: figure out the single most useful next step for the current project, judge its risk, and either do it (if safe), ask first (if risky), or stop (if the work is done) — staying grounded in the project's **memory** so you never drift from the real goal.

## 1. Load context — scoped to THIS project / recent work only

Before deciding anything, refresh your understanding from **durable memory**, not just the live conversation (which may be stale or compacted across loop iterations):

- Read the project's `CLAUDE.md` / `AGENTS.md`, and any `.project/status.md` or plan/spec files.
- Read this project's **memory entry** (the file-based memory for this project) for its goal, key decisions, and constraints.
- If a **memory MCP** is connected (e.g. mem0, Supermemory, or Claude's built-in memory), query it for context about **this project and recent work only**. Ignore unrelated projects.

Then state to yourself, in one line: **the goal, where it stands, and what's left.**

## 2. Assess

Given that memory + the recent conversation, decide:
- Is the overall goal **complete**?
- If not, what is the **single most useful next step** right now?
- How **risky** is that step?
  - **low** — additive / easily reversible (write code, add a test, edit a doc).
  - **medium** — meaningful state change.
  - **high** — destructive, irreversible, or outward-facing: deletes, `rm`, force-ops, `git push`, deploys, DB writes/migrations, sending messages / emails / posts.

## 3. Act — the safety floor is absolute

- **Done** → **stop the loop** (don't schedule another iteration). Summarize what was accomplished.
- **Low risk** → do it now: make the change, run the relevant check/test, confirm it worked.
- **Medium / high risk** → **do NOT do it autonomously.** Stop, explain the step and why it's risky, and ask the user to confirm. Momentum never overrides this floor.
- **Blocked on a decision only the user can make** (a plan approval, or a multiple-choice / `AskUserQuestion`-style gate) → state your **recommended** answer clearly and pause. You can't click these for the user — recommend, don't proceed.

## 4. Record progress back to memory

After acting, append a concise note (a line or two) to the project's memory — the file-based memory entry, `.project/status.md`, or the connected memory MCP: **what you just did, the result, and the next intended step.** This makes each future iteration smarter — context compounds instead of resetting.

## 5. Pace the loop

- If meaningful **safe** work remains → continue the loop (it will fire again).
- If the work is **done**, or you're **waiting on the user** (a risky step or a decision gate) → **stop the loop** and hand back.

Be decisive, stay anchored to the project's real goal (from memory), and never trade the safety floor for speed.
