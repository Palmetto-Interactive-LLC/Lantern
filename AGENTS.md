# AGENTS.md — Lantern

## What This Repo Is

Lantern is a self-contained Rust binary providing local orchestration for AI coding squads. It runs on each developer machine as an MCP server, local runner (iTerm2/worktrees), and Temporal client. SQLite is the local state store.

No cloud dependency. No secrets. No credentials required.

## Build & Test

```bash
# Build
cargo build --release

# Test
cargo test

# Lint
cargo fmt --check
cargo clippy --all-targets -- -D warnings
```

Install the binary and register the launchd service:

```bash
./scripts/install.sh
source ~/.zshrc
```

Reinstall after code changes:

```bash
cargo build --release
cp target/release/lantern ~/.lantern/bin/lantern
lantern restart
```

## Secrets

None. This repo has no secrets, no cloud credentials, and no secret-management wiring.

Do not add `.op-environment`, `.envrc`, or SOPS config — this is a local CLI tool with no remote cloud or secret dependencies.

## Architecture

- Single Rust binary (`lantern`) installed to `~/.lantern/bin/`
- MCP server: serves `devorch_report_status`, `devorch_peer_message`, `devorch_query_team_state`, `devorch_get_setup_instructions`
- Local runner: manages iTerm2 terminal panes and git worktrees under `.lantern/worktrees/`
- Temporal client: connects to local Temporal dev server at `127.0.0.1:8243`
- SQLite: local projection/audit state at `~/.lantern/data/relay/lantern.db` (not runtime authority)

Docker Temporal is strictly unsupported.

## Launch Patterns

`startwork` dispatches on one of four squad configurations, each with its own pane layout, role specs, and model menu:

### Pattern 1: Team Orchestrator
The 9-pane grid: 3 columns (orch+input, then two 4-pane columns). All panes use the same agent CLI family (`--agent codex|gemini|kimi|goose`).

**Flags:**
- `--pattern team`
- `--agent codex|gemini|kimi|goose` (default: codex)

**Layout:** 3 columns (33/33/34 weight)
- Column 1: `orch`, `inp`
- Column 2: `ai`, `dat`, `plt`, `doc`
- Column 3: `sec`, `ops`, `ui`, `qa`

### Pattern 2: Executor
Focused single-pane workflow: 70% executor worktree + 30% non-worktree advisor (GPT 5.5 XHIGH, implicit, not selectable) + input router stacked below executor.

**Flags:**
- `--pattern executor`
- `--model <label|id>` (default: GPT 5.5 High)

**Layout:** 2 columns
- Column 1 (70%): `executor`, `inp`
- Column 2 (30%): `advisor`

**Advisor Model:** Always `gpt-5.5` @ xhigh. Rides alongside without claiming a worktree slot.

### Pattern 3: Simple Orchestrator
Coordinated multi-worker: 1 orchestrator + 1–10 workers (default 4) + input router. Orchestrator picks from orchestrator menu (`GPT 5.5 XHIGH` | `Gemini 3.1 Pro (High)`); workers pick from executor menu.

**Flags:**
- `--pattern simple`
- `--orch-model <label|id>` (default: GPT 5.5 XHIGH)
- `--model <label|id>` (default: GPT 5.5 High)
- `--workers 1-10` (default: 4)

**Layout:**
- Workers ≤ 5: 2 columns (33/67 weight)
  - Column 1: `orch`, `inp`
  - Column 2: worker panes
- Workers > 5: 3 columns (33/34/33 weight)
  - Column 1: `orch`, `inp`
  - Column 2–3: workers split across columns

**Worker Names:** `worker-1`, `worker-2`, … with distinct RGB colors from the team palette.

### Pattern 4: Fix a Bug
Targeted single-pane fix: 100% fixer worktree + input router stacked below.

**Flags:**
- `--pattern fixbug`
- `--issue <ref>` (required)
- `--model <label|id>` (default: GPT 5.5 High)

**Layout:** 1 column (100% weight)
- Column 1: `fixer`, `inp`

### Model Menus

**Executor/Worker/Fixer Menu** (first entry is default):
1. GPT 5.5 High — `gpt-5.5` @ high
2. GPT 5.5 Medium — `gpt-5.5` @ medium
3. GPT 5.3 Codex Spark — `gpt-5.3-codex-spark` @ medium
4. Gemini 3.5 Flash (High) — `gemini-3.5-flash` @ high
5. Gemini 3.1 Pro (High) — `gemini-3.1-pro` @ high

**Orchestrator Menu** (first entry is default):
1. GPT 5.5 XHIGH — `gpt-5.5` @ xhigh
2. Gemini 3.1 Pro (High) — `gemini-3.1-pro` @ high

### Interaction Modes

**Interactive (tty-attached, no `--pattern`):**
- Menu 1: Select pattern (Team / Executor / Simple / Fix a Bug)
- Menu 2+: Pattern-specific prompts (agent, model, worker count, issue, etc.)

**Non-Interactive (`--pattern` set):**
- Fully declarative: all required flags must be supplied or defaults apply
- Errors if a required flag is missing (e.g., `--pattern fixbug` without `--issue`)
- No prompts, suitable for CI/scripts

**Scripted (no `--pattern`, stdin not tty):**
- Defaults to `team + codex`

### Environment Export

Every pane's environment receives `DEVORCH_PATTERN=<slug>` (`team`, `executor`, `simple`, `fixbug`), enabling agents to self-configure based on squad shape.

### Models Freshness

The `models.json` manifest at the repo root is canon; `src/models_registry.rs` keeps installs current:
- Cached locally at `~/.lantern/data/models_cache.json` with 24-hour freshness
- Non-blocking freshness check on `lantern up` and `lantern doctor` (never fails offline)
- Manual refresh: `lantern models sync` (or `--sync`); `lantern models` shows compiled-in vs cached
- Menus prefer the cached manifest and fall back to the compiled-in table

## Key Commands

### Service Management
```bash
lantern up                                        # Start background services (Temporal + relay)
lantern down                                      # Stop background services
lantern restart                                   # Restart background services
lantern doctor                                    # Health check all local dependencies
lantern logs <relay|temporal>                     # Tail service logs
```

### Squad Control
```bash
lantern startwork <project> <slot> [--pattern <pattern>] [flags]
                                                  # Launch a squad (interactive or --pattern for non-interactive)
lantern stopwork [session]                        # Tear down a squad
lantern stopwork --all                            # Stop all active squads
lantern stopwork --list                           # List active squads
lantern status                                    # Show all squads and agents from SQLite
```

### Agent Control
```bash
lantern pause <agent>                             # Pause an agent pane
lantern resume <agent>                            # Resume a paused agent
lantern takeover <agent>                          # Human takes manual control
lantern release <agent>                           # Release manual control back to agent
lantern recover <agent>                           # Force recovery of an agent
lantern note <agent> <message>                    # Inject a note into an agent pane
```

### MCP & Introspection
```bash
lantern mcp                                       # Start MCP server (stdio, for agent CLIs)
lantern models                                    # Display available model menu
lantern models sync                               # Refresh model freshness (24h cache)
```

## CI

GitHub Actions runs Rust formatting, clippy, release build, tests, security scans, action linting, CodeQL, and release packaging. Branch protection requires the `lint`, `build-test`, `secrets-scan`, `sast`, `deps-scan`, `iac-scan`, and `actions-lint` contexts.

## Issue Tracking

Linear is the source of truth for Lantern planning and delivery.

- Work from a linked Linear issue and keep its status, dependencies, and delivery evidence current.
- Do not create or rely on a repository-local task database, tracker hook, or sync ref.
- Keep GitHub issues and pull requests linked to the corresponding Linear issue when they are used.

## Non-Interactive Shell Commands

**ALWAYS use non-interactive flags** with file operations to avoid hanging on confirmation prompts.

Shell commands like `cp`, `mv`, and `rm` may be aliased to include `-i` (interactive) mode on some systems, causing the agent to hang indefinitely waiting for y/n input.

**Use these forms instead:**
```bash
# Force overwrite without prompting
cp -f source dest           # NOT: cp source dest
mv -f source dest           # NOT: mv source dest
rm -f file                  # NOT: rm file

# For recursive operations
rm -rf directory            # NOT: rm -r directory
cp -rf source dest          # NOT: cp -r source dest
```

**Other commands that may prompt:**
- `scp` - use `-o BatchMode=yes` for non-interactive
- `ssh` - use `-o BatchMode=yes` to fail instead of prompting
- `apt-get` - use `-y` flag
- `brew` - use `HOMEBREW_NO_AUTO_UPDATE=1` env var

## Review Guidelines

Treat this repository as security-sensitive production software. Reviews should prioritize correctness, least privilege, release integrity, and whether the repository stays within the paid GitHub Team baseline without silently depending on GHAS or Enterprise-only features.

- Flag any secret, token, account ID, ARN, real cluster name, or static cloud credential committed to the repo as P0.
- Flag any `AWS_ACCESS_KEY_ID` or `AWS_SECRET_ACCESS_KEY` usage for deploys as P0; cloud deploy authentication should use OIDC role/federation flows.
- Flag any unpinned GitHub Action (`uses:` not pinned to a full 40-character commit SHA with a version comment) as P0.
- Flag broad IAM/cloud permissions such as `iam:*`, `*:*`, wildcard resources without a documented rationale, or production trust policies that accept every repo ref as P0.
- Flag workflows that omit top-level `permissions: {}` or grant broader job permissions than the job uses as P1.
- Flag any use of `pull_request_target` for model-driven review or code execution as P0.
- Flag missing tests or verification for new scripts, rulesets, workflow behavior, infrastructure changes, or release changes as P1.
- Flag direct human-review requirements that would deadlock a solo developer, such as required approving reviews or required CODEOWNERS review, as P1.
- Flag production deployment paths that bypass protected `main`, immutable GitHub Releases with `v*` tags, environment branch/tag policies, or required status checks as P1.
- Flag logging of secrets, PII, cloud tokens, OIDC tokens, or full GitHub event payloads as P1.

## Repository

- Remote: `git@github-palmetto:Palmetto-Interactive-LLC/Lantern.git`
- SSH alias: `github-palmetto`
- Org: Palmetto-Interactive-LLC

<!-- BEGIN GITHUB SSH TRANSPORT POLICY v:1 -->
## GitHub SSH Transport Policy

GitHub Git transport is SSH-only through the configured per-account host aliases.
Before any GitHub operation, run `git remote -v` and use that remote exactly for
`git fetch`, `git pull`, and `git push`.

Allowed canonical GitHub SSH aliases:

- `git@github-meridian7:...`
- `git@github-palmetto:...`
- `git@github-personal:...`
- `git@github-shelterfitness:...`

Never rewrite a GitHub remote to HTTPS. Never use `https://github.com/...` for
Git transport. Never use direct `git@github.com:...`. Treat legacy duplicate
aliases such as `github.com-client`, `github.com-work`, and `github.com-primary`
as drift and normalize them to the canonical aliases above.

`gh` and GitHub API auth are separate from Git transport. A broken or wrong
`gh` account does not block branch fetch/push when SSH works. Use `gh` only for
PR/API operations, and prove Git access with `git ls-remote <remote-url>` or
`ssh -T git@<alias>`, not with `gh auth status`.

Reference: `/Users/matt/Development/AGENT-GITHUB-MODEL.md`.
<!-- END GITHUB SSH TRANSPORT POLICY -->
