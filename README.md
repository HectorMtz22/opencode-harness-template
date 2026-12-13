# OpenCode Harness Template

A drop-in **development harness** for working with [OpenCode](https://opencode.ai)
(and the [`superpowers`](https://github.com/obra/superpowers) plugin) on any repo.

It encodes one repeatable loop — **brainstorm → spec → issue → worktree → TDD →
verify → review → PR** — and wraps it in slash commands so an agent (or you)
can drive a change end-to-end without improvising the process. A planning pair
(`/task-init`, `/issues-init`) and a building pair (`/task-implement`,
`/task-run`) scale the loop from a single task up to a whole epic/backlog.

> This template was extracted from a real multi-project repo. The project-specific
> bits (project names, issue-tracker IDs, test commands) have been replaced with
> `<placeholders>`. Fill them in once and the workflow is yours.

## What's in here

| File | What it is |
|---|---|
| [`AGENTS.md`](AGENTS.md) | Project instructions OpenCode reads first. Edit the project table + commands. The *why* of worktrees, specs, and issue tracking. |
| [`HARNESS.md`](HARNESS.md) | The TDD loop in detail — the *how* of every stage. |
| [`.opencode/commands/task-init.md`](.opencode/commands/task-init.md) | `/task-init` — brainstorm → local spec → file issue(s). |
| [`.opencode/commands/issues-init.md`](.opencode/commands/issues-init.md) | `/issues-init` — decompose an epic → many linked issues (parent grouping + blocks relations). |
| [`.opencode/commands/task-implement.md`](.opencode/commands/task-implement.md) | `/task-implement` — worktree → TDD → verify → review → PR. |
| [`.opencode/commands/task-run.md`](.opencode/commands/task-run.md) | `/task-run` — read the backlog, order it (relations + file-overlap), drive `/task-implement` batch by batch. |
| [`.opencode/commands/harness-setup.md`](.opencode/commands/harness-setup.md) | `/harness-setup` — choose tracker, write `.opencode/tracker.md` (offline). |
| [`.opencode/commands/harness-bootstrap.md`](.opencode/commands/harness-bootstrap.md) | `/harness-bootstrap` — create the Obsidian Kanban folder and board, or the project, states, labels, and weekly cycles in an MCP tracker (idempotent). |
| [`.opencode/commands/harness-sync.md`](.opencode/commands/harness-sync.md) | `/harness-sync` — pull harness updates in, or push local harness changes back as a PR. |
| [`.opencode/commands/harness-release.md`](.opencode/commands/harness-release.md) | `/harness-release` — cut a version (template repo only). |
| [`bin/harness`](bin/harness) | Tested bash helper behind `/harness-release` + `/harness-sync` (semver, manifest, region splice, lock). |
| [`.opencode/harness-manifest`](.opencode/harness-manifest) | Classifies every path into a sync tier: `sync` / `region` / `ignore`. |
| [`.opencode/tracker.md`](.opencode/tracker.md) | Tracker config (single source of truth). Written by `/harness-setup`. |
| [`.opencode/tracker-format.md`](.opencode/tracker-format.md) | Obsidian Kanban note and board formats (synced with the harness). |
| [`opencode.jsonc`](opencode.jsonc) | Declares the superpowers plugin and, for an MCP tracker, its server (commented example). |
| [`.gitignore`](.gitignore) | Ignores the local-only spec workspace and agent worktrees. |

## The loop

```
brainstorm ─▶ spec ─▶ issue(s) ─▶ worktree ─▶ TDD ─▶ verify ─▶ review ─▶ PR
  (skill)    (local)  (tracker)  (gitignored) (R/G/R) (skill)  (skill)
└─────────── /task-init ──────┘  └──────────── /task-implement ───────────┘
└────────── /issues-init ──────┘  └───────────────── /task-run ────────────┘
      (one epic → many                  (read the backlog and order
        linked issues)                    the batches for you)
```

- **Specs and plans stay local** under `docs/superpowers/` (gitignored). The
  durable record is the code, the tracked issue, and the PR — never the scratch spec.
- **Implementation always happens in a worktree** under `.worktrees/`
  (gitignored), never in the main checkout.
- **Issues live in your tracker** (by default an Obsidian Kanban board of Markdown notes outside the repo; or Plane, Linear, GitHub Issues, …), not in the repo.

## Use it

1. Click **Use this template** on GitHub (or copy these files into your repo).
2. Run `/harness-setup` (choose tracker, default Obsidian Kanban) — writes `.opencode/tracker.md`.
3. Run `/harness-bootstrap` to create the issues folder and board (or, for an MCP tracker, the project, states, labels, and 8 weekly cycles).
4. Make sure `opencode.jsonc` declares the superpowers plugin and, for an MCP tracker, its server. Obsidian Kanban needs no server — just the vault folder.
5. Run `/task-init <idea>` to start a task, then `/task-implement <ISSUE-ID>`.
   For a bigger effort, `/issues-init <epic>` files a whole linked backlog and
   `/task-run` builds it in dependency order.

## Staying in sync with the template

The harness is versioned, so a repo that adopted it can keep up to date — and
send improvements back — instead of copy-pasting files.

- **Versions.** This template carries a [`VERSION`](VERSION) (semver) and a
  [`CHANGELOG.md`](CHANGELOG.md). The maintainer cuts a release with
  `/harness-release <major|minor|patch>`, which tags `vX.Y.Z`.
- **What's managed.** [`.opencode/harness-manifest`](.opencode/harness-manifest)
  sorts every path into a tier: `sync` (harness-owned — replaced wholesale on a
  pull), `region` (mixed — only the `HARNESS:BEGIN…END` block is replaced, your
  project content is kept), or `ignore` (never synced).
- **Pull updates** into a consumer with `/harness-sync` (needs the template
  added as a git remote named `harness`). It plans first (a dry run of every
  overwrite/splice + the version delta), then, on approval, applies and records
  the synced state in `.opencode/harness.lock`.
- **Push a local harness fix back** with `/harness-sync push <topic>` — it
  branches, commits just the managed files, and opens a PR against the template.

Everything risky (semver math, manifest parsing, region splicing, lock I/O)
lives in the tested [`bin/harness`](bin/harness) helper; the commands are thin
orchestrators.

## Placeholders to fill in

Search the repo for these remaining placeholders and replace them with your specifics (tracker coordinates are handled separately — see below):

| Placeholder | Replace with | Appears in |
|---|---|---|
| `<project>` / `<project-a>` | Your sub-project directory name(s) | `AGENTS.md`, `HARNESS.md`, commands |
| `<test command>` | How you run that project's tests (e.g. `uv run pytest`) | `AGENTS.md`, `HARNESS.md` |
| `<run command>` | How you run the project | `AGENTS.md` |

**Tracker coordinates** (formerly `<TRACKER>`, `<PROJECT-CODE>`, `<PROJECT_ID>`, `<tracker_mcp>`) are no longer edited by hand — run `/harness-setup` to choose your tracker and write `.opencode/tracker.md`.

If you only have one project (a single script or package), drop the per-project
table and the parallel-agents section entirely — the harness works for a single
project too.

## License

[MIT](LICENSE) — do whatever you like with it.
