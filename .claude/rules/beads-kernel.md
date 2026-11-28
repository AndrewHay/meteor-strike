<!-- Generated for Claude Code by semantic-memory from semantic-memory/assets/rules/beads-kernel.mdc.
     Edit the source and re-run the semantic-memory install; local edits
     here are overwritten. -->

# Beads Kernel

This project uses **bd (beads)** for durable work tracking. Run `bd prime` when
context is missing or after compaction.

## Orchestrator (main chat)

1. `bd ready` — find unblocked work
2. `bd show <id>` — read acceptance criteria, design, notes
3. `bd update <id> --claim` — take one bead atomically
4. Spawn a role subagent when the bead's stage label calls for it (game
   projects only: see the agent-pipeline and beads-acceptance rules)
5. Close only beads this role is allowed to close; file follow-ups with
   `bd create` + `bd dep add`

## Rules

- Track ALL shared project work in bd — not markdown TODO queues or
  `work-items/WORK_ITEMS.md` for new work
- Do not use TodoWrite or markdown task lists as the source of truth
- Use `bd remember "…"` for durable project memory — not MEMORY.md files
- Do not auto-close beads unless the work and its evidence are complete
- Do not push or `bd dolt push` unless the user explicitly asks
- `.beads` state syncs through Dolt, not git: `bd dolt push` stays manual
- Branches, commits and PRs follow `git-workflow.md`

## Quick reference

```bash
bd prime
bd ready
bd show <id>
bd update <id> --claim
bd create --title="…" --acceptance="…" --type=task
bd dep add <child> <parent>   # child depends on parent (parent blocks child)
bd close <id> --reason="…"
```

Game projects only: for gameplay pipeline stages and fuzzy acceptance, see the
beads-acceptance rule and `PIPELINE.md`.
