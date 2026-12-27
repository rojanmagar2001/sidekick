---
name: sidekick
description: Front door to the super-board pipeline under this pack's own name. Takes the same five verbs (onboard, lint, status, run, stop) and hands over to the super-board skill. Use when the user types "/sidekick" or says "sidekick run", "sidekick status" or "sidekick stop".
---

# sidekick

`/sidekick <arguments>` means exactly `/super-board <arguments>`.

1. Read `../super-board/SKILL.md` and follow it with the user's arguments unchanged. Paths inside it
   are relative to the `super-board` skill folder, not this one.
2. With no arguments, ask which verb, as super-board does.

Configs, scripts and run state keep their super-board names (`.claude/super-board/`,
`.claude/bin/super-board-*`), so both commands work on the same board.
