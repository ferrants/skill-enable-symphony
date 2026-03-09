# Claude Code Implementation Guide

How to use Claude Code as the agent runner instead of Codex for Symphony-pattern orchestration.

## Overview

Claude Code can fill the same agent runner role as Codex. Instead of `codex app-server` with JSON-RPC, you use `claude -p` (print/pipe mode) which runs non-interactively and exits when done.

The key difference: Codex uses a persistent app-server subprocess with JSON-RPC; Claude Code uses one-shot `claude -p` invocations (or sessions with `--session-id` / `--resume`).

## Concept Mapping: Codex → Claude Code

| Symphony Concept | Codex | Claude Code |
|-----------------|-------|-------------|
| Agent command | `codex app-server` | `claude -p` |
| Workspace isolation | cwd in JSON-RPC | `cd <workspace> && claude -p` |
| Approval policy | `AskForApproval` values | `--dangerously-skip-permissions` or `--allowedTools` |
| Sandbox | `SandboxMode`/`SandboxPolicy` | Built-in sandbox + `.claude/settings.json` |
| Prompt delivery | JSON-RPC `turn/start` input | Piped via stdin or inline argument |
| System prompt | Part of the turn protocol | `--system-prompt` / `--append-system-prompt` / `--system-prompt-file` |
| Session continuity | Same `threadId` across turns | `--session-id`, `--continue`, `--resume` |
| Structured output | JSON-RPC events | `--output-format json` |
| Budget control | `turn_timeout_ms`, `stall_timeout_ms` | `--max-turns`, `--max-budget-usd` |
| Turn limit | `agent.max_turns` in WORKFLOW.md | `--max-turns N` |

## Claude Code CLI Flags for Symphony

### Essential Flags

```bash
claude -p \
  --output-format json \                    # Structured JSON output
  --max-turns 20 \                          # Limit agent turns
  --dangerously-skip-permissions \          # Unattended mode (auto-approve all)
  "Your prompt here"
```

### Optional Flags

```bash
--session-id "issue-ABC-123"               # Named session for resumption
--continue                                  # Continue most recent session in cwd
--resume "session-id"                       # Resume specific session
--append-system-prompt "extra context"      # Add to system prompt
--system-prompt-file ./system.md            # System prompt from file
--max-budget-usd 5.00                       # Cost cap per session
--add-dir /path/to/other/dir               # Additional directories
--verbose                                   # More detailed output
```

### Piping Prompts

```bash
# Inline prompt
claude -p "Fix the login bug described in issue ABC-123"

# Piped prompt (for longer prompts)
echo "$RENDERED_PROMPT" | claude -p --output-format json

# From file
cat rendered_prompt.md | claude -p --output-format json
```

## Permission Configuration

### `.claude/settings.json` (Project-Level)

Place this in the repo root to control what Claude Code can do:

```json
{
  "permissions": {
    "allow": [
      "Bash(npm test)",
      "Bash(npm run lint)",
      "Bash(git *)",
      "Read",
      "Write",
      "Edit",
      "Glob",
      "Grep"
    ],
    "deny": [
      "Bash(rm -rf /)",
      "Bash(curl * | bash)",
      "Bash(wget *)"
    ]
  }
}
```

### Permission Strategies for Unattended Operation

| Strategy | Command | Risk Level |
|----------|---------|------------|
| Skip all permissions | `--dangerously-skip-permissions` | High trust |
| Allow specific tools | `--allowedTools Read,Write,Edit,Bash` | Medium trust |
| Project settings | `.claude/settings.json` allow/deny | Granular control |

For production Symphony deployments, prefer `.claude/settings.json` with explicit allow/deny over `--dangerously-skip-permissions`.

## Claude Code Hooks (vs Symphony Workspace Hooks)

Claude Code has its own hooks system (in `.claude/settings.json` or global settings). These are **different** from Symphony workspace hooks.

| Hook Type | Symphony Hooks | Claude Code Hooks |
|-----------|---------------|-------------------|
| When | Workspace lifecycle (create, before/after run) | Tool execution (before/after Bash, Edit, etc.) |
| Where | WORKFLOW.md `hooks` section | `.claude/settings.json` `hooks` |
| Purpose | Workspace prep (git clone, deps) | Safety guardrails, notifications |

You may want **both**:
- Symphony hooks for workspace preparation (git clone, branch creation, dependency install)
- Claude Code hooks for runtime guardrails (prevent dangerous commands, notify on file changes)

## Example WORKFLOW.md (Claude Code)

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
    BRANCH="agent/$(echo '{{ issue.identifier }}' | tr '[:upper:]' '[:lower:]')"
    git checkout -b "$BRANCH" 2>/dev/null || git checkout "$BRANCH"
    npm install
  after_run: |
    echo "Run complete for {{ issue.identifier }}"
  timeout_ms: 120000

agent:
  max_concurrent_agents: 5
  max_turns: 15
  max_retry_backoff_ms: 300000

# Claude Code replaces the codex section
# These settings are used by the orchestrator script
claude_code:
  max_turns: 20
  max_budget_usd: 10.00
  skip_permissions: true
  output_format: json
---

You are working on issue {{ issue.identifier }}: {{ issue.title }}

## Issue Details

{{ issue.description }}

## Instructions

1. Read the codebase to understand the relevant files
2. Implement the changes described in the issue
3. Write or update tests
4. Create a pull request with:
   - Branch: agent/{{ issue.identifier | downcase }}
   - Clear PR title and description referencing the issue
5. Move the issue to "In Review" state

{% if attempt %}
This is continuation attempt {{ attempt }}. Review what was already done before starting new work. Use `git log` and `git diff` to understand prior changes.
{% endif %}

## Constraints

- Follow existing code patterns and conventions
- Do not modify unrelated files
- Ensure all tests pass before creating the PR
- Keep changes focused on the issue scope
```

## Example Orchestrator Script (Mini-Symphony)

A shell script that acts as a simple Symphony orchestrator using Claude Code:

```bash
#!/usr/bin/env bash
set -euo pipefail

# Mini-Symphony orchestrator using Claude Code
# Usage: ./orchestrate.sh

WORKSPACE_ROOT="${SYMPHONY_WORKSPACE_ROOT:-$HOME/symphony_workspaces}"
MAX_CONCURRENT="${SYMPHONY_MAX_CONCURRENT:-3}"
POLL_INTERVAL="${SYMPHONY_POLL_INTERVAL:-30}"
REPO_URL="${SYMPHONY_REPO_URL:?Set SYMPHONY_REPO_URL}"
MAX_TURNS="${SYMPHONY_MAX_TURNS:-20}"

mkdir -p "$WORKSPACE_ROOT"

# Fetch issues from tracker (implement per your tracker)
fetch_issues() {
  # Example: GitHub Issues via gh CLI
  gh issue list --repo "$REPO_URL" --state open --label "agent-ready" --json number,title,body
}

# Process a single issue
process_issue() {
  local issue_number="$1"
  local issue_title="$2"
  local issue_body="$3"
  local workspace="$WORKSPACE_ROOT/issue-${issue_number}"

  # Create workspace if needed
  if [ ! -d "$workspace" ]; then
    git clone "$REPO_URL" "$workspace"
  fi

  cd "$workspace"
  git fetch origin main
  git checkout main && git pull origin main
  git checkout -b "agent/issue-${issue_number}" 2>/dev/null || git checkout "agent/issue-${issue_number}"

  # Build prompt
  local prompt="You are working on issue #${issue_number}: ${issue_title}

## Issue Details
${issue_body}

## Instructions
1. Read the codebase and understand the relevant files
2. Implement the changes described in the issue
3. Write or update tests
4. Ensure all tests pass
5. Create a PR with: gh pr create --title \"Fix #${issue_number}: ${issue_title}\" --body \"Resolves #${issue_number}\"

## Constraints
- Follow existing patterns
- Keep changes focused
- All tests must pass"

  # Run Claude Code
  echo "$prompt" | claude -p \
    --output-format json \
    --max-turns "$MAX_TURNS" \
    --dangerously-skip-permissions \
    2>"$workspace/claude-stderr.log" \
    >"$workspace/claude-output.json"

  local exit_code=$?
  echo "Issue #${issue_number} completed with exit code: ${exit_code}"
  return $exit_code
}

# Main loop
echo "Starting mini-Symphony orchestrator"
echo "Workspace: $WORKSPACE_ROOT"
echo "Max concurrent: $MAX_CONCURRENT"
echo "Poll interval: ${POLL_INTERVAL}s"

while true; do
  echo "$(date -Iseconds) Polling for issues..."

  issues=$(fetch_issues) || { echo "Fetch failed, retrying..."; sleep "$POLL_INTERVAL"; continue; }

  # Process issues with bounded concurrency
  echo "$issues" | jq -c '.[]' | while read -r issue; do
    number=$(echo "$issue" | jq -r '.number')
    title=$(echo "$issue" | jq -r '.title')
    body=$(echo "$issue" | jq -r '.body')

    # Skip if already running (check for PID file)
    if [ -f "$WORKSPACE_ROOT/issue-${number}/.running" ]; then
      continue
    fi

    # Check concurrency limit
    running_count=$(find "$WORKSPACE_ROOT" -name ".running" 2>/dev/null | wc -l)
    if [ "$running_count" -ge "$MAX_CONCURRENT" ]; then
      echo "Concurrency limit reached ($running_count/$MAX_CONCURRENT)"
      break
    fi

    # Launch in background
    (
      touch "$WORKSPACE_ROOT/issue-${number}/.running"
      process_issue "$number" "$title" "$body" || true
      rm -f "$WORKSPACE_ROOT/issue-${number}/.running"
    ) &

  done

  sleep "$POLL_INTERVAL"
done
```

## Differences from Codex Integration

| Aspect | Codex | Claude Code |
|--------|-------|-------------|
| Protocol | JSON-RPC over stdio (persistent process) | One-shot CLI invocation |
| Session mgmt | Thread/turn model in-process | `--session-id` / `--resume` across invocations |
| Event streaming | Real-time JSON-RPC events | JSON output on completion (`--output-format json`) |
| Stall detection | Orchestrator monitors event timestamps | Use `--max-turns` / `--max-budget-usd` as guardrails |
| Approval | Protocol-level approval responses | `--dangerously-skip-permissions` or settings.json |
| Turn continuation | `turn/start` on same thread | Re-invoke with `--continue` or `--resume` |

## Tips

1. **Always use `--output-format json`** for structured results you can parse
2. **Set `--max-turns`** to prevent runaway sessions (equivalent to `agent.max_turns`)
3. **Use `--max-budget-usd`** as a cost safety net
4. **Session continuity**: Use `--session-id "issue-<id>"` so you can `--resume` if the orchestrator restarts
5. **Project settings**: Put `.claude/settings.json` in the repo with explicit allow/deny rules instead of `--dangerously-skip-permissions` in production
6. **CLAUDE.md**: Place agent instructions in `CLAUDE.md` at repo root — Claude Code reads this automatically, reducing prompt size
