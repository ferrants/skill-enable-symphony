# WORKFLOW.md Template

Copy this file to your repo root as `WORKFLOW.md` and customize.

---

## Template

````markdown
---
# =============================================================================
# Symphony WORKFLOW.md
# This file defines the agent orchestration policy for your repository.
# YAML front matter = runtime config. Markdown body = prompt template.
# =============================================================================

# --- Tracker Configuration ---
tracker:
  # Supported: "linear", "github" (if adapter implemented)
  kind: linear

  # API key — use $VAR indirection, never hardcode secrets
  # For Linear: set LINEAR_API_KEY in environment
  # For GitHub: set GITHUB_TOKEN in environment
  api_key: $LINEAR_API_KEY

  # For Linear: the project slugId
  # For GitHub: "owner/repo"
  project_slug: YOUR_PROJECT_SLUG

  # Issue states that trigger agent work
  active_states:
    - Todo
    - In Progress

  # Issue states that indicate work is complete (triggers workspace cleanup)
  terminal_states:
    - Closed
    - Cancelled
    - Done

  # Optional: custom endpoint (defaults to Linear's GraphQL API)
  # endpoint: https://api.linear.app/graphql

# --- Polling Configuration ---
polling:
  # How often to check for new issues (milliseconds)
  # Default: 30000 (30 seconds)
  interval_ms: 30000

# --- Workspace Configuration ---
workspace:
  # Where to create per-issue workspace directories
  # Supports ~, $VAR expansion
  # Default: <system-temp>/symphony_workspaces
  root: ~/symphony_workspaces

# --- Lifecycle Hooks ---
# Shell scripts run at workspace lifecycle events.
# All hooks run with the workspace directory as cwd.
hooks:
  # Runs only when a workspace is first created (not on reuse)
  after_create: |
    # Clone your repository into the workspace
    git clone git@github.com:YOUR_ORG/YOUR_REPO.git .

    # Install dependencies
    # npm install
    # pip install -r requirements.txt
    # bundle install

  # Runs before each agent attempt
  before_run: |
    # Sync with latest main branch
    git fetch origin main
    git checkout main
    git pull origin main

    # Create or switch to issue branch
    BRANCH="agent/$(echo '{{ issue.identifier }}' | tr '[:upper:]' '[:lower:]')"
    git checkout -b "$BRANCH" 2>/dev/null || git checkout "$BRANCH"

    # Reinstall deps if needed
    # npm install

  # Runs after each agent attempt (failure logged but ignored)
  after_run: |
    echo "Completed run for {{ issue.identifier }}"

  # Optional: runs before workspace deletion
  # before_remove: |
  #   echo "Cleaning up workspace for {{ issue.identifier }}"

  # Timeout for all hooks (milliseconds). Default: 60000
  timeout_ms: 120000

# --- Agent Configuration ---
agent:
  # Max concurrent agent sessions across all issues
  max_concurrent_agents: 5

  # Max coding-agent turns per worker session
  max_turns: 20

  # Max retry backoff (milliseconds). Default: 300000 (5 min)
  max_retry_backoff_ms: 300000

  # Optional: per-state concurrency limits
  # max_concurrent_agents_by_state:
  #   todo: 2
  #   in progress: 3

# --- Codex Configuration (if using Codex as agent) ---
# Uncomment this section if using OpenAI Codex
# codex:
#   command: codex app-server
#   approval_policy: never
#   thread_sandbox: none
#   turn_sandbox_policy:
#     type: none
#   turn_timeout_ms: 3600000
#   read_timeout_ms: 5000
#   stall_timeout_ms: 300000

# --- Claude Code Configuration (if using Claude Code as agent) ---
# These are custom keys used by a Claude Code orchestrator script
# claude_code:
#   max_turns: 20
#   max_budget_usd: 10.00
#   skip_permissions: true
#   output_format: json

# --- Optional: HTTP Status Server ---
# server:
#   port: 8080
---

# Agent Prompt Template

You are an autonomous coding agent working on issue **{{ issue.identifier }}**: {{ issue.title }}

## Issue Details

{{ issue.description }}

{% if issue.labels.size > 0 %}
**Labels:** {{ issue.labels | join: ", " }}
{% endif %}

{% if issue.priority %}
**Priority:** {{ issue.priority }}
{% endif %}

## Your Task

1. **Understand** — Read the relevant code and understand the current behavior
2. **Plan** — Determine the minimal set of changes needed
3. **Implement** — Make the changes following existing code patterns
4. **Test** — Run existing tests and add/update tests for your changes
5. **Submit** — Create a pull request with a clear description

## Branch & PR Convention

- Branch name: `agent/{{ issue.identifier | downcase }}`
- PR title: `{{ issue.identifier }}: {{ issue.title }}`
- PR body: Reference the issue and summarize changes

## Retry Context

{% if attempt %}
This is attempt **{{ attempt }}** (continuation or retry). Before starting:
1. Check `git log` and `git diff` for any previous work
2. Review test results from prior attempts
3. Build on existing progress rather than starting over
{% else %}
This is the first attempt. Start fresh.
{% endif %}

## Constraints

- Follow existing code style and patterns
- Only modify files relevant to the issue
- All tests must pass before creating a PR
- Do not introduce new dependencies without justification
- Keep changes focused — do not refactor unrelated code
- If blocked, leave a comment on the issue explaining the blocker
````

---

## Customization Checklist

After copying this template:

1. [ ] Replace `YOUR_ORG/YOUR_REPO` with your actual repository
2. [ ] Replace `YOUR_PROJECT_SLUG` with your tracker project identifier
3. [ ] Set `tracker.kind` to your tracker (`linear` or `github`)
4. [ ] Set `tracker.api_key` to the right `$VAR` for your tracker
5. [ ] Adjust `hooks.after_create` for your dependency management (npm, pip, bundle, etc.)
6. [ ] Adjust `hooks.before_run` for your branching strategy
7. [ ] Uncomment the `codex` or `claude_code` section depending on your agent
8. [ ] Tune `agent.max_concurrent_agents` for your infrastructure
9. [ ] Customize the prompt template for your project's conventions
10. [ ] Set environment variables: `LINEAR_API_KEY` or `GITHUB_TOKEN`
