# Codex Implementation Guide

How to set up OpenAI Codex as the agent runner for Symphony.

## Overview

Codex is the reference agent for Symphony. The orchestrator launches `codex app-server` as a subprocess and communicates via JSON-RPC over stdio.

## Agent Runner Setup

### Command Configuration

```yaml
codex:
  command: codex app-server
```

The command is launched via `bash -lc <codex.command>` in the workspace directory.

### Approval Policies (`AskForApproval` values)

The approval policy controls what the agent can do without human confirmation:

| Value | Behavior |
|-------|----------|
| `never` | Auto-approve everything (highest trust) |
| `on-failure` | Auto-approve unless a command fails |
| `unless-allow-listed` | Auto-approve only allow-listed commands |
| `always` | Always ask (not suitable for unattended Symphony) |

For unattended Symphony operation, use `never` or `on-failure`.

```yaml
codex:
  approval_policy: never
```

### Sandbox Modes (`SandboxMode` values)

Controls process isolation for the agent session:

| Value | Behavior |
|-------|----------|
| `none` | No sandbox |
| `container` | Container-based isolation |

```yaml
codex:
  thread_sandbox: none
```

### Sandbox Policies (`SandboxPolicy` values)

Per-turn sandbox policy:

```yaml
codex:
  turn_sandbox_policy:
    type: none
```

### Timeouts

```yaml
codex:
  turn_timeout_ms: 3600000      # 1 hour per turn
  read_timeout_ms: 5000          # 5s for startup/sync requests
  stall_timeout_ms: 300000       # 5 min inactivity detection (<=0 disables)
```

## JSON-RPC Protocol

The orchestrator communicates with `codex app-server` via line-delimited JSON-RPC on stdio.

### Startup Handshake

```json
{"id":1,"method":"initialize","params":{"clientInfo":{"name":"symphony","version":"1.0"},"capabilities":{}}}
{"method":"initialized","params":{}}
{"id":2,"method":"thread/start","params":{"approvalPolicy":"never","sandbox":"none","cwd":"/workspace/ABC-123"}}
{"id":3,"method":"turn/start","params":{"threadId":"<thread-id>","input":[{"type":"text","text":"<prompt>"}],"cwd":"/workspace/ABC-123","title":"ABC-123: Fix login bug","approvalPolicy":"never","sandboxPolicy":{"type":"none"}}}
```

### Session Flow

1. `initialize` → wait for response (read_timeout_ms)
2. `initialized` notification
3. `thread/start` → extract `result.thread.id`
4. `turn/start` → extract `result.turn.id`, stream events
5. Wait for `turn/completed`, `turn/failed`, `turn/cancelled`, or timeout
6. For continuation: send another `turn/start` on same `threadId`
7. When done: kill the subprocess

### Schema Discovery

To inspect the exact Codex protocol schema:

```bash
codex app-server generate-json-schema --out ./schema/
# Then inspect ThreadStartParams.json and TurnStartParams.json
```

## Example WORKFLOW.md (Codex)

```markdown
---
tracker:
  kind: linear
  api_key: $LINEAR_API_KEY
  project_slug: my-project
  active_states: [Todo, In Progress]
  terminal_states: [Closed, Cancelled, Done]

polling:
  interval_ms: 30000

workspace:
  root: ~/symphony_workspaces

hooks:
  after_create: |
    git clone git@github.com:myorg/myrepo.git .
    npm install
  before_run: |
    git fetch origin main
    git checkout main
    git pull origin main
    git checkout -b agent/{{ issue.identifier | downcase }}
    npm install
  after_run: |
    echo "Run complete for {{ issue.identifier }}"
  timeout_ms: 120000

agent:
  max_concurrent_agents: 5
  max_turns: 15
  max_retry_backoff_ms: 300000

codex:
  command: codex app-server
  approval_policy: never
  thread_sandbox: none
  turn_sandbox_policy:
    type: none
  turn_timeout_ms: 3600000
  read_timeout_ms: 5000
  stall_timeout_ms: 300000
---

You are working on issue {{ issue.identifier }}: {{ issue.title }}

## Issue Details

{{ issue.description }}

## Instructions

1. Read the codebase to understand the relevant files
2. Implement the changes described in the issue
3. Write or update tests
4. Create a pull request with a clear description
5. Move the issue to "In Review" state

{% if attempt %}
This is continuation attempt {{ attempt }}. Check what was already done in this workspace before starting new work.
{% endif %}

## Constraints

- Follow existing code patterns and conventions
- Do not modify unrelated files
- Ensure all tests pass before creating the PR
- Keep changes focused on the issue scope
```

## Troubleshooting

### Common Issues

1. **`codex` not found**: Ensure Codex CLI is installed and in PATH
2. **Handshake timeout**: Increase `read_timeout_ms`; check Codex version compatibility
3. **Stall detection kills sessions**: Increase `stall_timeout_ms` or set to `0` to disable
4. **Permission denied in workspace**: Check workspace root permissions and hooks
5. **Rate limiting**: The orchestrator tracks rate-limit payloads from agent events; reduce `max_concurrent_agents`
