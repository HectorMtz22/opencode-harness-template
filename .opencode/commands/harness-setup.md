---
description: Choose the issue tracker (default Obsidian Kanban) and write .opencode/tracker.md
---

# /harness-setup — configure the tracker

One-time, **offline** setup. Asks which tracker the harness should use and writes
`.opencode/tracker.md`. Makes no network/MCP calls — run `/harness-bootstrap` after
this to provision it.

## Steps

1. **Ask which tracker** (default **Obsidian Kanban**):
   `[Obsidian Kanban]` / `Plane` / `Linear` / `GitHub Issues` / `other`.

2. **Map the choice** to defaults:
   | Tracker | `tracker` | `mcp_prefix` | `has_cycles` |
   |---|---|---|---|
   | Obsidian Kanban | `obsidian-kanban` | `none` (plain files) | `false` (the board lanes are the workflow) |
   | Plane | `plane` | `plane` | `true` |
   | Linear | `linear` | `linear` (or the connected server's name) | `true` |
   | GitHub Issues | `github` | `gh` CLI / MCP server name | `false` (uses milestones) |
   | other | ask the user | ask the user | ask the user |

3. **Ask the tracker-specific fields** (accept defaults unless overridden):
   - `project_code` — short identifier used in issue ids (e.g. `PROJ`).
   - **Obsidian Kanban:**
     - `vault_root` — the Obsidian vault (default `~/tracker`).
     - `project_id` — the issues folder (default
       `<vault_root>/issues/<repo name>`). It must be inside `vault_root`, or
       Obsidian won't show it.
     - `board` — the board file in that folder (default
       `<Repo name capitalized>.md`).
     - `id_start` — first id when the folder is empty (default `100`, or one
       past the highest id the repo used in a previous tracker).
   - **MCP trackers:** `project_id` — workspace/project id or slug, if the MCP
     server needs one (Plane does; confirm with the user or look it up if
     already authenticated). Confirm `cycle_length` (`1w`) and `cycle_anchor`
     (`monday`).

4. **Write `.opencode/tracker.md`** with the chosen values, using the committed
   example as the template (same key set). For **Obsidian Kanban**, keep its
   *Issue notes*, *The board*, and *Done ← merged* sections and substitute
   `project_code`, the folder, and the board name into them (including the
   settings block's `new-note-folder`: `project_id` relative to `vault_root`).
   The other commands follow those sections literally. For an **MCP tracker**,
   drop those three sections. Overwrite if the file exists.

5. **Report** the written values and tell the user to run `/harness-bootstrap`
   next.

## Guardrails

- No live/MCP calls here — this command only writes the local config file.
- Keep the exact key set so `/harness-bootstrap`, `/task-init`, `/issues-init`,
  `/task-implement`, and `/task-run` can read it.
- Switching trackers doesn't migrate existing issues; say so.
