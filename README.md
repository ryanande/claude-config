# claude-config

Personal Claude Code configuration for the Chief Architect role at PrePass: prompts, configs, and scheduled routines that produce daily intelligence digests.

## Purpose

Three weekday-morning routines that filter org signal through an architect's lens and write a digest you can read in ~5 minutes:

| Routine | Window | What it scans | Output |
|---|---|---|---|
| PR Intelligence | 24h (72h Mon) | GitHub PRs across watched repos | `digests/pr-intelligence/YYYY-MM-DD.md` |
| Meeting Rundown | prior business day | Microsoft Teams meeting transcripts/recordings | `digests/meeting-rundown/YYYY-MM-DD.md` |
| Chat Surveillance | 24h (72h Mon) | Microsoft Teams channels and group chats | `digests/chat-surveillance/YYYY-MM-DD.md` |

Each routine is the same shape: **prompt** (the lens) + **config** (scope/exclusions) + **runner** (composes them and writes a digest).

## Layout

```
claude-config/
├── README.md
├── architectural-lens.md            # The one-pager every routine references
├── routines/
│   ├── pr-intelligence/             # prompt.md, config.yaml, runner.sh
│   ├── meeting-rundown/
│   └── chat-surveillance/
├── .github/workflows/               # Scheduled cron — stubs for now
└── digests/                         # Archive of daily outputs (committed)
```

## Skills

User-invocable skills under [`skills/`](skills/), deployed by symlinking each into `~/.claude/skills/<name>`.

The research-pipeline skills (`survey-author`, the verify chain, `oq-resolver`, `study-*`) are not here: they live in, and are linked from, `research-skills`.

| Skill | What it does |
|---|---|
| `execution-audit` | Inventory in-flight work across memory, Jira, GitHub, worktrees |
| `retro` | End-of-chunk retrospective + inbox disposition |
| `session-rundown` | Roundup of open Claude Code sessions |
| `iac-gap-analysis` | Hard, critical gap analysis of a Terraform IaC repo against the PrePass Platform Future-State Guide (Four Planes + Rules of the Road, from `arch-platform`) + the Architecture Guiding Principles (live, arch space) + Azure WAF + CIS — stack-ranked good/bad, a seven-dimension gap matrix, optional live-state drift verification, and a critical-path roadmap. Publishes branded under the arch space Research section (page 420872209). |

## How it relates to the wider PrePass tooling

- **[arch-rover](https://github.com/PrePass/arch-rover)** — runs org-wide architectural reports on a schedule and commits Markdown back. This repo borrows its runner pattern (registry → script → report PR). arch-rover is **org signal**; claude-config is **personal lens**.
- **[dx-aicentral](https://github.com/PrePass/dx-aicentral)** — distributes shared skills (`/dev`, `/doc`, `/test`) via APM. If a routine here stabilizes and other architects/leads want it, the prompt graduates to a skill in dx-aicentral; personal config stays here.
- **[dx-prepass-meta](https://github.com/PrePass/dx-prepass-meta)** — the workspace root. Local runners use `bin/dxroot` to resolve sibling repos when needed.

## Running

Fill out [architectural-lens.md](architectural-lens.md) first — without it the digests will be generic.

### Primary path — slash commands inside Claude Code

Each routine is a Claude Code slash command in [.claude/commands/](.claude/commands/). Same auth and MCP servers as your interactive session — no separate API key needed.

```
cd ~/projects/pp/dx-prepass-meta/repos/claude-config
claude
> /pr-intelligence              # today's digest
> /pr-intelligence 2026-05-05   # backfill
> /meeting-rundown
> /chat-surveillance
```

The slash command reads the lens + config + prompt at runtime, generates the digest, writes to `digests/<routine>/YYYY-MM-DD.md`, and commits + pushes for you.

To make slash commands available from anywhere (not just inside this repo), symlink them into user scope:

```
ln -s ~/projects/pp/dx-prepass-meta/repos/claude-config/.claude/commands/pr-intelligence.md ~/.claude/commands/pr-intelligence.md
# (repeat for the other two)
```

### Scheduled path — cloud routines

Once a GitHub MCP connector is configured at [claude.ai/customize/connectors](https://claude.ai/customize/connectors), the routines can run as scheduled remote agents in Anthropic's cloud (weekday mornings MST). See [`docs/cloud-routines.md`](docs/cloud-routines.md) (when present) or run `/schedule list` from inside Claude Code.

### Headless / CI path — bash runners

[routines/*/runner.sh](routines/) compose the same prompt and pipe to `claude --print`. Useful in cron / CI when you have a working `ANTHROPIC_API_KEY` and need a non-interactive run. Not the primary path.

[`.github/workflows/`](.github/workflows/) contains stubs that schedule the runners — currently in dry-run mode pending CI auth setup. See TODO blocks in each workflow.

## What goes where

| Piece | Lives where | Why |
|---|---|---|
| Architectural lens (personal) | this repo | Personal opinion, evolves often |
| Repo / channel / meeting scope | this repo (`config.yaml`) | Personal scope |
| Daily digest archive | this repo (`digests/`) | Searchable history, trend over weeks |
| Generic prompt template (if reused) | promote to dx-aicentral skill | Sharing via APM |
| Org-wide architectural signals | arch-rover | Already there; don't duplicate |
