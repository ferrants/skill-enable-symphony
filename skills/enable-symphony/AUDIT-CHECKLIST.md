# Symphony Audit Checklist

Score each dimension 0-5. Output a markdown report to terminal.

## Scoring Rubric

| Score | Meaning |
|-------|---------|
| 0 | Not present, no awareness |
| 1 | Minimal/broken attempt |
| 2 | Partial — key pieces missing |
| 3 | Functional but gaps remain |
| 4 | Solid — minor improvements possible |
| 5 | Fully conformant with spec |

## Dimensions

### 1. Workflow File (0-5)

Check for:
- [ ] `WORKFLOW.md` exists in repo root
- [ ] Has valid YAML front matter (starts with `---`, valid YAML, decodes to map)
- [ ] Has prompt template body after front matter
- [ ] Prompt uses `{{ issue }}` and `{{ attempt }}` variables
- [ ] Front matter includes `tracker` config section
- [ ] File is version-controlled (not gitignored)

Files to scan: `WORKFLOW.md`, `.gitignore`

### 2. Tracker Configuration (0-5)

Check for:
- [ ] `tracker.kind` is set (linear, github, etc.)
- [ ] `tracker.api_key` uses `$VAR` indirection (not hardcoded)
- [ ] `tracker.project_slug` is set (if Linear)
- [ ] `tracker.active_states` defined or defaults acceptable
- [ ] `tracker.terminal_states` defined or defaults acceptable
- [ ] `tracker.endpoint` set if using non-default

Files to scan: `WORKFLOW.md` front matter, `.env`, `.env.example`

### 3. Polling & Orchestration (0-5)

Check for:
- [ ] `polling.interval_ms` configured or default acceptable
- [ ] `agent.max_concurrent_agents` configured
- [ ] `agent.max_turns` configured
- [ ] `agent.max_retry_backoff_ms` configured or default acceptable
- [ ] `agent.max_concurrent_agents_by_state` configured if needed
- [ ] Orchestrator script/service exists (if self-hosted)

Files to scan: `WORKFLOW.md` front matter, CI config, shell scripts

### 4. Workspace Configuration (0-5)

Check for:
- [ ] `workspace.root` configured (not relying on temp default for production)
- [ ] Workspace hooks defined:
  - [ ] `hooks.after_create` (e.g., git clone)
  - [ ] `hooks.before_run` (e.g., git pull, dependency install)
  - [ ] `hooks.after_run` (e.g., cleanup)
- [ ] `hooks.timeout_ms` configured or default acceptable
- [ ] Hook scripts are safe (no hardcoded secrets, proper error handling)

Files to scan: `WORKFLOW.md` front matter

### 5. Agent Integration (0-5)

For **Codex**:
- [ ] `codex.command` configured or default acceptable
- [ ] `codex.approval_policy` set explicitly
- [ ] `codex.thread_sandbox` / `codex.turn_sandbox_policy` set
- [ ] `codex.turn_timeout_ms` configured
- [ ] `codex.stall_timeout_ms` configured

For **Claude Code**:
- [ ] Agent command configured (e.g., `claude -p` with flags)
- [ ] Permission settings in `.claude/settings.json`
- [ ] Allowed/denied tools configured
- [ ] `--max-turns` or `--max-budget-usd` set for budget control
- [ ] `--output-format json` for structured results

Files to scan: `WORKFLOW.md` front matter, `.claude/settings.json`, `.claude/settings.local.json`

### 6. Workspace Safety (0-5)

Check for:
- [ ] Workspace isolation — agent runs only in per-issue workspace path
- [ ] Path containment — workspace path validated under workspace root
- [ ] Identifier sanitization — workspace key uses only `[A-Za-z0-9._-]`
- [ ] No symlink traversal risk in workspace paths
- [ ] Hook scripts don't escape workspace boundaries

Files to scan: `WORKFLOW.md` hooks, orchestrator scripts

### 7. Observability (0-5)

Check for:
- [ ] Structured logging configured (issue_id, identifier, session_id context)
- [ ] Log output destination configured (file, stderr, remote sink)
- [ ] Error/failure visibility for operators
- [ ] Token usage tracking mentioned
- [ ] Optional: HTTP status endpoint configured (`server.port`)

Files to scan: `WORKFLOW.md` front matter, logging config, CI scripts

### 8. Security (0-5)

Check for:
- [ ] Secrets use `$VAR` indirection (no hardcoded tokens)
- [ ] `.env` or equivalent is gitignored
- [ ] Trust boundary documented (what the agent can/cannot do)
- [ ] Approval policy explicitly chosen (not accidentally permissive)
- [ ] Hook scripts reviewed for injection risks
- [ ] Agent sandbox settings documented

Files to scan: `.gitignore`, `.env`, `WORKFLOW.md`, `.claude/settings.json`, `AGENTS.md`, `CLAUDE.md`

### 9. Prompt Quality (0-5)

Check for:
- [ ] Prompt template is clear and actionable
- [ ] Uses `{{ issue.identifier }}`, `{{ issue.title }}`, `{{ issue.description }}`
- [ ] Handles retry/continuation (`{{ attempt }}`)
- [ ] Includes repo-specific context (tech stack, conventions, testing requirements)
- [ ] Defines expected outputs (PR, branch naming, commit message format)
- [ ] Includes guardrails (what NOT to do)

Files to scan: `WORKFLOW.md` prompt body

### 10. CI/CD Integration (0-5)

Check for:
- [ ] Orchestrator can be started via CI or systemd/cron
- [ ] Environment variables documented for CI context
- [ ] Git authentication configured for workspace hooks
- [ ] PR creation workflow documented or automated
- [ ] Health check / monitoring integration

Files to scan: `.github/workflows/`, CI config, shell scripts, documentation

## Overall Score

Calculate: `(sum of dimension scores / 50) * 100` = readiness percentage

| Range | Assessment |
|-------|-----------|
| 0-20% | Not started — needs full implementation |
| 21-40% | Early stage — major gaps |
| 41-60% | Partial — core pieces exist but significant work remains |
| 61-80% | Good foundation — fill specific gaps |
| 81-100% | Production-ready or near-ready |

## Output Format

```markdown
# Symphony Readiness Audit

**Overall Score: XX/100** (Assessment)

| Dimension | Score | Key Findings |
|-----------|-------|-------------|
| Workflow File | X/5 | ... |
| Tracker Config | X/5 | ... |
| Polling & Orchestration | X/5 | ... |
| Workspace Config | X/5 | ... |
| Agent Integration | X/5 | ... |
| Workspace Safety | X/5 | ... |
| Observability | X/5 | ... |
| Security | X/5 | ... |
| Prompt Quality | X/5 | ... |
| CI/CD Integration | X/5 | ... |

## Priority Recommendations

1. [Highest impact item]
2. [Next priority]
3. ...
```
