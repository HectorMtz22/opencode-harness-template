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

For `obsidian-kanban`, the note and board formats are in `.opencode/tracker-format.md`
(synced with the harness, so it's not copied here).
