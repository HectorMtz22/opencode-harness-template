# Tracker configuration

Single source of truth for this repo's issue tracker. Written by `/harness-setup`
and read by `/harness-bootstrap`, `/task-init`, `/issues-init`, `/task-implement`,
and `/task-run`. Committed on purpose — it's harness config, not a scratch spec.

```yaml
tracker:       obsidian-kanban            # obsidian-kanban | plane | linear | github | other
mcp_prefix:    none                       # obsidian-kanban: none (plain files); else the OpenCode MCP server name, e.g. plane (tools surface as <prefix>_<resource> with an action param)
project_code:  PROJ                       # short id used in issue identifiers (PROJ-100)
project_id:    ~/tracker/issues/proj      # obsidian-kanban: the issues folder; else the tracker's project id/slug
board:         Proj.md                    # obsidian-kanban only: Kanban board file inside project_id
vault_root:    ~/tracker                  # obsidian-kanban only: Obsidian vault root (.obsidian/ lives here)
id_start:      100                        # obsidian-kanban only: first id when the folder is empty
has_cycles:    false                      # true → time-boxed cycles (MCP trackers); false → none/milestones
cycle_length:  none                       # e.g. 1w when has_cycles is true
cycle_anchor:  none                       # e.g. monday when has_cycles is true
```

Run `/harness-setup` to (re)generate this file; run `/harness-bootstrap` to
create the issues folder and board (or, for an MCP tracker, the project, states,
type labels, and cycles).

The sections below describe the **`obsidian-kanban`** tracker and are followed
literally by the commands. For an MCP tracker (`plane`, `linear`, `github`) they
don't apply; `/harness-setup` drops them.

Issues are plain Markdown in an [Obsidian Kanban](https://github.com/mgmeyers/obsidian-kanban)
board, typically synced between machines with Syncthing. Every worktree reaches
the folder by the same absolute path, so state changes are visible to all agents
at once.

## Issue notes

One note per issue: `<project_id>/PROJ-<n>-<slug>.md` (slug = short kebab-case
topic, e.g. `PROJ-100-range-presets.md`).

- **Next id** = highest `PROJ-<n>` among the folder's filenames + 1, or
  `id_start` if there are none. Never keep a counter file — two offline machines
  would both bump it and Syncthing would conflict.
- The note does **not** record state — the board does (below).

```markdown
---
id: PROJ-100
title: "feat(<project>): add page-range presets"
project: <project>           # the sub-project the work touches
type: feat                   # feat | fix | refactor | test | docs | chore | epic
epic: PROJ-99                # optional: parent epic note id
blocked_by: [PROJ-98]        # optional: ids that must be merged first
spec: docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md
branch:                      # set by /task-implement
pr:                          # PR URL, set when opened
created: YYYY-MM-DD
---

## Problem
## Approach
## Code map
## Tests
```

An **epic** is a note with `type: epic` whose body links its children
(`[[PROJ-101-…]]`); it gets no card on the board.

## The board — `<project_id>/<board>`

**The lane a card sits in is the issue's state — the only place state lives.**
Dragging a card in Obsidian and an agent editing the file are the same operation.
Lanes, in order: `Todo`, `In Progress`, `In Review`, `Done`. Format (Kanban plugin
v2 serializer — keep it byte-compatible):

~~~~markdown
---

kanban-plugin: board

---

## Todo

- [ ] [[PROJ-101-range-presets]] #<project> #feat


## In Progress



## In Review

- [ ] [[PROJ-100-tounicode]] #<project> #fix


## Done

**Complete**
- [x] [[PROJ-99-docs]] #<project> #docs




%% kanban:settings
```
{"kanban-plugin":"board","new-note-folder":"issues/proj"}
```
%%
~~~~

- **Card** = `- [ ] [[<note filename without .md>]] #<project> #<type>`; cards in
  `Done` use `- [x]`. New cards go at the bottom of `Todo`.
- **Move a card** = delete its line from the current lane and append it to the
  end of the target lane's list (flip `[ ]`/`[x]` when entering/leaving `Done`).
  Change only that line; leave the frontmatter, headings, blank lines, and the
  `%% kanban:settings %%` block untouched.
- Cards under an `## Archive` heading (after a `***` line) count as `Done`.
- Re-read the board right before each edit — the user may have dragged cards in
  Obsidian, or Syncthing may have synced a change, since the last read.
- If a `<board name>.sync-conflict-*.md` file appears, stop and ask the user to
  merge it; don't guess.
- **Only the parent agent edits the board** — concurrent edits of one file would
  clobber each other.

## Done ← merged

Nothing closes issues on merge automatically. `/task-implement` and `/task-run`
start by syncing: for every `In Review` card whose note has a `pr:`, run
`gh pr view <pr> --json state -q .state`; `MERGED` → move the card to `Done`.
