# SmartLoop

**Make Claude Code's `/loop` actually think.**

Claude Code's built-in `/loop` just re-runs a prompt on a timer. SmartLoop turns it into a **context-aware work loop**: each iteration it judges what's done, picks the single best next step, does the safe stuff, **stops to ask before anything risky**, and stays grounded in your project's **memory** so it doesn't drift.

It's **one file** — no install, no CLI, no separate process. The model you're already talking to is the judge.

![demo](demo/smartloop.gif)

## Install

```sh
# Global — every /loop becomes smart:
cp loop.md ~/.claude/loop.md

# Or per-project:
cp loop.md /path/to/your/project/.claude/loop.md
```

Then in Claude Code, just run **`/loop`** (self-paced). That's it.

> `loop.md` only overrides the *default* `/loop`. `/loop "rerun the tests every 5m"` still does exactly that literal thing — so you keep plain looping too.

## What it does each iteration

1. **Loads your project's memory** — scoped to *this* project and recent work: `CLAUDE.md` / `AGENTS.md`, `.project/status.md`, the project's memory file, or a connected memory MCP.
2. **Assesses** — is the goal done? what's the next step? how risky is it?
3. **Acts** — safe → does it; risky (`push` / deploy / `rm` / send) → **asks first**; done → **stops**.
4. **Records progress back to memory** — so context compounds across iterations.

## Why memory matters here

A loop drifts because it loses context — over a long session the live conversation gets compacted and the loop forgets the actual goal. SmartLoop **reloads durable project memory every iteration and writes progress back**, so the 10th iteration is as grounded as the first.

It's **memory-source-agnostic**: file-based memory works out of the box, and if you connect a memory MCP — [mem0](https://github.com/mem0ai/mem0), [Supermemory](https://supermemory.ai), or Claude Code's built-in memory — it'll use that too.

## The honest limits

- It **can't auto-click** Claude Code's own plan-approval or multiple-choice (`AskUserQuestion`) gates — no hook or prompt can. SmartLoop **recommends** the answer; you tap once.
- The **safety floor is absolute**: destructive / outward-facing actions always stop for your confirmation, even mid-loop. SmartLoop is autonomous, not reckless.

## How it works

`~/.claude/loop.md` is the prompt Claude Code's `/loop` runs as its instruction. SmartLoop replaces the generic "keep working" default with a **judging + memory + safety** prompt. Because it runs *inside* the session, the model already has full context — so there's no extra setup and no separate tool.

## License

MIT © Aditya Chaudhary
