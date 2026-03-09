# Symphony Spec Overview (Condensed Reference)

Source: [OpenAI Symphony SPEC.md](https://github.com/openai/symphony/blob/main/SPEC.md) (Draft v1)

For full details, see:
- [SYMPHONY-SPEC-CONFIG-ORCHESTRATION.md](./SYMPHONY-SPEC-CONFIG-ORCHESTRATION.md) — Sections 1-9 (workflow, config, orchestration, workspace)
- [SYMPHONY-SPEC-AGENT-TRACKER-IMPL.md](./SYMPHONY-SPEC-AGENT-TRACKER-IMPL.md) — Sections 10-18 (agent runner, tracker, observability, implementation)

---

## Problem Statement

Symphony is a long-running daemon that:
1. Polls an issue tracker (Linear in the reference implementation)
2. Creates isolated per-issue workspaces
3. Runs a coding agent session for each issue
4. Manages retries, concurrency, and reconciliation

Key boundary: Symphony is a scheduler/runner and tracker **reader**. Ticket writes (state changes, comments, PRs) are done by the coding agent itself.

## System Architecture (6 Layers)

1. **Policy Layer** — `WORKFLOW.md` prompt body, team rules
2. **Configuration Layer** — Typed getters from YAML front matter, defaults, env var resolution
3. **Coordination Layer** — Orchestrator: polling, eligibility, concurrency, retries, reconciliation
4. **Execution Layer** — Workspace manager + agent subprocess
5. **Integration Layer** — Tracker adapter (Linear, GitHub Issues, etc.)
6. **Observability Layer** — Structured logs + optional status surface

## Main Components

| Component | Responsibility |
|-----------|---------------|
| Workflow Loader | Reads/parses WORKFLOW.md (YAML front matter + prompt body) |
| Config Layer | Typed getters, defaults, `$VAR` env resolution |
| Issue Tracker Client | Fetches candidates, refreshes states, fetches terminal issues |
| Orchestrator | Poll tick, runtime state, dispatch/retry/stop/release decisions |
| Workspace Manager | Maps issues to paths, ensures dirs exist, runs lifecycle hooks |
| Agent Runner | Creates workspace, builds prompt, launches agent, streams events |
| Status Surface | Optional human-readable dashboard |
| Logging | Structured logs to configured sinks |

## Core Domain Model

### Issue (normalized)
Fields: `id`, `identifier` (e.g. ABC-123), `title`, `description`, `priority` (lower=higher), `state`, `branch_name`, `url`, `labels` (lowercase), `blocked_by`, `created_at`, `updated_at`

### Workflow Definition
- `config` — YAML front matter root object
- `prompt_template` — Markdown body after front matter, trimmed

### Workspace
- Path: `<workspace.root>/<sanitized_identifier>`
- Workspace key: replace chars not in `[A-Za-z0-9._-]` with `_`
- Persisted across runs for same issue

### Orchestration States (internal, not tracker states)
`Unclaimed` → `Claimed` → `Running` | `RetryQueued` → `Released`

### Run Attempt Lifecycle
`PreparingWorkspace` → `BuildingPrompt` → `LaunchingAgentProcess` → `InitializingSession` → `StreamingTurn` → `Finishing` → `Succeeded` | `Failed` | `TimedOut` | `Stalled` | `CanceledByReconciliation`

## WORKFLOW.md Format

```markdown
---
tracker:
  kind: linear              # or github, etc.
  api_key: $LINEAR_API_KEY
  project_slug: my-project
  active_states: [Todo, In Progress]
  terminal_states: [Closed, Cancelled, Done]

polling:
  interval_ms: 30000

workspace:
  root: /tmp/symphony_workspaces

hooks:
  after_create: |
    git clone ... .
  before_run: |
    git pull origin main
  after_run: |
    echo "done"
  timeout_ms: 60000

agent:
  max_concurrent_agents: 10
  max_turns: 20
  max_retry_backoff_ms: 300000

codex:
  command: codex app-server
  approval_policy: auto-edit
  turn_timeout_ms: 3600000
  stall_timeout_ms: 300000
---

You are working on issue {{ issue.identifier }}: {{ issue.title }}

{{ issue.description }}

{% if attempt %}
This is retry attempt {{ attempt }}. Check previous work in the workspace.
{% endif %}
```

### Front Matter Schema (Complete)

| Key | Type | Default | Notes |
|-----|------|---------|-------|
| `tracker.kind` | string | required | `linear` supported in reference impl |
| `tracker.endpoint` | string | `https://api.linear.app/graphql` | For Linear |
| `tracker.api_key` | string/`$VAR` | required | Canonical: `$LINEAR_API_KEY` |
| `tracker.project_slug` | string | required (Linear) | Maps to `slugId` |
| `tracker.active_states` | list/string | `Todo, In Progress` | |
| `tracker.terminal_states` | list/string | `Closed, Cancelled, Canceled, Duplicate, Done` | |
| `polling.interval_ms` | integer | `30000` | Dynamic reload |
| `workspace.root` | path/`$VAR` | `<sys-temp>/symphony_workspaces` | `~` expanded |
| `hooks.after_create` | shell script | null | Runs only on new workspace |
| `hooks.before_run` | shell script | null | Failure aborts attempt |
| `hooks.after_run` | shell script | null | Failure logged, ignored |
| `hooks.before_remove` | shell script | null | Failure logged, ignored |
| `hooks.timeout_ms` | integer | `60000` | For all hooks |
| `agent.max_concurrent_agents` | integer | `10` | Dynamic reload |
| `agent.max_turns` | integer | `20` | |
| `agent.max_retry_backoff_ms` | integer | `300000` | Dynamic reload |
| `agent.max_concurrent_agents_by_state` | map | `{}` | State keys normalized |
| `codex.command` | shell command | `codex app-server` | Launched via `bash -lc` |
| `codex.approval_policy` | string | impl-defined | Codex `AskForApproval` value |
| `codex.thread_sandbox` | string | impl-defined | Codex `SandboxMode` value |
| `codex.turn_sandbox_policy` | string | impl-defined | Codex `SandboxPolicy` value |
| `codex.turn_timeout_ms` | integer | `3600000` | 1 hour |
| `codex.read_timeout_ms` | integer | `5000` | Startup/sync timeout |
| `codex.stall_timeout_ms` | integer | `300000` | `<=0` disables stall detection |

### Prompt Template Variables
- `issue` — full normalized issue object (all fields accessible)
- `attempt` — `null` on first run, integer on retry/continuation

## Orchestration State Machine

### Poll-Dispatch Tick
1. Reconcile running issues (stall detection + tracker state refresh)
2. Validate config (skip dispatch if invalid, continue reconciliation)
3. Fetch candidates from tracker
4. Sort by priority (ascending), then created_at (oldest), then identifier
5. Dispatch while slots available

### Candidate Eligibility
All must be true: has id/identifier/title/state, state is active & not terminal, not in running/claimed, global slots available, per-state slots available, blocker rule passes (Todo issues blocked by non-terminal blockers are skipped)

### Retry & Backoff
- Normal exit → continuation retry after 1000ms (attempt=1)
- Abnormal exit → `delay = min(10000 * 2^(attempt-1), max_retry_backoff_ms)`
- On retry timer: re-fetch candidates, dispatch if eligible, release if not found/not active

## Workspace Safety Invariants

1. Agent cwd **must** equal the per-issue workspace path
2. Workspace path **must** be inside workspace root (normalize to absolute, prefix check)
3. Workspace directory name **must** use sanitized identifier only

## Agent Runner Protocol

### Session Startup (JSON-RPC over stdio)
1. Send `initialize` → wait for response
2. Send `initialized` notification
3. Send `thread/start` → get `thread_id`
4. Send `turn/start` → get `turn_id`, start streaming

### Turn Processing
- Read line-delimited JSON from stdout only (stderr is diagnostics)
- Completion: `turn/completed` (success), `turn/failed`, `turn/cancelled`, timeout, process exit
- After successful turn, worker re-checks tracker state; if still active and under max_turns, starts another turn on same thread
- Continuation turns send guidance, not the original prompt

### Approval Policy
- Implementation-defined; must not leave runs stalled indefinitely
- Example high-trust: auto-approve commands + file changes, fail on user-input-required

## Failure Model

| Failure Class | Recovery |
|--------------|----------|
| Config/workflow errors | Skip dispatch, keep service alive, continue reconciliation |
| Worker failures | Exponential backoff retry |
| Tracker fetch failures | Skip tick, retry next tick |
| Reconciliation failures | Keep workers, retry next tick |
| Dashboard/log failures | Do not crash orchestrator |

Restart recovery: no persistent DB needed — startup cleanup + fresh poll + re-dispatch.

## Implementation Checklist (Definition of Done)

Core requirements:
- [ ] WORKFLOW.md loader with YAML + prompt split
- [ ] Typed config with defaults and `$VAR` resolution
- [ ] Dynamic WORKFLOW.md watch/reload
- [ ] Polling orchestrator with single-authority state
- [ ] Tracker client (candidates + state refresh + terminal fetch)
- [ ] Workspace manager with sanitized paths + lifecycle hooks
- [ ] Agent subprocess client with JSON line protocol
- [ ] Strict prompt rendering with `issue` and `attempt`
- [ ] Exponential retry with continuation retries
- [ ] Reconciliation (terminal/non-active stops, stall detection)
- [ ] Workspace cleanup (startup sweep + active transitions)
- [ ] Structured logs with issue/session context

Optional extensions:
- [ ] HTTP server with `/api/v1/state`, `/api/v1/<id>`, `/api/v1/refresh`
- [ ] `linear_graphql` client-side tool
- [ ] Persistent retry queue across restarts
- [ ] Pluggable tracker adapters beyond Linear
