# /wrapup — End-of-Session Ritual for Claude Code

> A Claude Code slash command that closes every coding session cleanly —
> so the next one starts with zero friction.

---

## What It Does

`/wrapup` runs a structured end-of-session ritual automatically. Instead of relying on memory or manual updates, it reads your git diff, figures out what changed, and walks you through every closure step in order.

**Total time: 5–10 minutes.**

---

## Installation

```bash
# Generic version — works in any project
mkdir -p ~/.claude/skills/wrapup
cp SKILL.md ~/.claude/skills/wrapup/SKILL.md

# Project-specific version — committed to the repo
mkdir -p .claude/skills/wrapup
cp SKILL.md .claude/skills/wrapup/SKILL.md
```

Invoke from any Claude Code session:

```
/wrapup
```

---

## The Five Steps

### 1 · Brain Dump — *~2 min*

Before touching any files, capture everything while it's fresh.
The command reads your `git diff HEAD` to generate the summary for you.
It then asks: *"Does this capture today's work, or is there anything to add?"*

> **Answer these four questions:**
> - `COMPLETED` → What did I actually finish today?
> - `STATE` → What's in-progress and where is it?
> - `NEXT` → What is the single next action?
> - `DECISIONS` → Any non-obvious choices made?

---

### 2 · Update `CLAUDE.md` — *project memory*

`CLAUDE.md` is Claude Code's context file — read automatically at every session start.
The command proposes specific updates and waits for your confirmation before writing.

Keep it **present-tense and forward-looking**. It's a briefing doc, not a changelog.

Sections updated automatically:
- ✅ Current phase / what's built
- ✅ Immediate next steps ← *the most important line*
- ✅ Active decisions & rationale
- ✅ Known issues / blockers

---

### 3 · Update `DECISIONS.md` — *append-only log*

Any non-obvious architectural choices made today get logged as a new entry.
This file is **append-only** — existing entries are never edited or deleted.

Entry format:

```
### 00N · Decision Title
**Date:** YYYY-MM-DD
**Status:** Finalized

**Decision:** What was chosen.
**Rationale:** Why — the reasoning that would otherwise be lost.
**Rejected alternatives:**
- Option A — why not
- Option B — why not
```

> Six months from now, this file is why things are the way they are.

---

### 4 · Commit to Git — *with a `Next:` line*

The command drafts a conventional commit message from your session summary
and asks for confirmation before running `git commit`.

```
feat(scope): short imperative summary

- Bullet describing what was done
- Another completed item
- Third item if needed

Next: The single immediate next action
```

> The `Next:` line turns your `git log` into a resumption guide.

Stage your files first (`git add <files>` or `git add -p`) — the skill will not stage automatically.

Commit types: `feat` · `fix` · `refactor` · `docs` · `chore` · `test` · `style`

---

### 5 · Update Claude Memory — *cross-session context*

Claude Code cannot update your Claude.ai memory directly.
The command ends with a pre-filled reminder block — copy and paste it into Claude.ai.

```
"Update your memory: today I completed [X].
Current state of [project] is [Y].
Next step is [Z]."
```

---

## File Reference

| File | Location | Purpose |
|---|---|---|
| `CLAUDE.md` | Project root | Auto-read by Claude Code. Present-tense current state + next steps. |
| `DECISIONS.md` | Project root | Append-only architectural decisions log. Never delete entries. |
| Claude Memory | Claude.ai settings | Cross-project context. Update manually via chat after each session. |

---

## Two Versions

| Version | Location | When to use |
|---|---|---|
| **Generic** | `~/.claude/skills/wrapup/SKILL.md` | Any project, works everywhere |
| **Project-specific** | `.claude/skills/wrapup/SKILL.md` | Committed to the repo; customized per project |

The project-specific version adds project-specific context so Claude Code has full awareness when running the ritual.

To adapt for a new project, copy `SKILL.md` to `.claude/skills/wrapup/SKILL.md` in your repo and add a
**Project Context** block directly below the frontmatter — include your stack, key file locations, and
any conventions Claude should know. The skill reads `CLAUDE.md` and `DECISIONS.md` automatically; the
Project Context block gives it that awareness before those files exist.

---

## Why This Matters for AI-Assisted Development

Every Claude Code session starts with a blank context window. Without a ritual:
- Claude re-learns your project from scratch each session
- Architectural decisions live only in your head
- `git log` tells you *what* changed but not *why* or *what's next*

With `/wrapup`, your `CLAUDE.md` becomes a **standing briefing doc** — and each session
picks up exactly where the last one left off.

---

*Built by **Eric Baumel** · [Softcode Systems](https://softcode.com) · [Coding4Docs](https://youtube.com/@coding4docs)*
