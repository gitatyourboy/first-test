# Agent Teams — Master Reference Guide

Source: https://code.claude.com/docs/en/agent-teams  
Requires: `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` | Min version: v2.1.178

---

## Table of Contents

1. [What Are Agent Teams](#1-what-are-agent-teams)
2. [Agent Teams vs Subagents](#2-agent-teams-vs-subagents)
3. [Enable Agent Teams](#3-enable-agent-teams)
4. [Architecture](#4-architecture)
5. [Starting a Team](#5-starting-a-team)
6. [Display Modes](#6-display-modes)
7. [Controlling the Team](#7-controlling-the-team)
8. [Task Management](#8-task-management)
9. [Permissions](#9-permissions)
10. [Subagent Definitions as Teammates](#10-subagent-definitions-as-teammates)
11. [Hooks for Quality Gates](#11-hooks-for-quality-gates)
12. [Token Costs](#12-token-costs)
13. [Best Practices](#13-best-practices)
14. [Troubleshooting](#14-troubleshooting)
15. [Known Limitations](#15-known-limitations)
16. [Use Case Examples](#16-use-case-examples)
17. [Quick Reference Cheat Sheet](#17-quick-reference-cheat-sheet)

---

## 1. What Are Agent Teams

Agent teams coordinate multiple Claude Code instances working together. One session is the **team lead** — it spawns teammates, assigns tasks, and synthesizes results. Each **teammate** is a fully independent Claude Code session with its own context window.

Unlike subagents (which only report back to a single parent), teammates can **message each other directly** and self-coordinate via a shared task list.

### Strongest Use Cases

| Use Case | Why Teams Win |
|---|---|
| Research & review | Multiple teammates investigate different angles simultaneously |
| New modules / features | Each teammate owns a separate piece without file conflicts |
| Debugging with competing hypotheses | Teammates test different theories in parallel |
| Cross-layer changes (frontend + backend + tests) | Each layer owned by a different teammate |

### When NOT to Use Teams

- Sequential tasks (one step depends on the previous)
- Same-file edits (causes overwrites)
- Tasks with many inter-dependencies
- Simple, focused work — a single session or subagent is more cost-effective

---

## 2. Agent Teams vs Subagents

| | Subagents | Agent Teams |
|---|---|---|
| **Context** | Own context window; results return to caller | Own context window; fully independent |
| **Communication** | Report results back to main agent only | Teammates message each other directly |
| **Coordination** | Main agent manages all work | Shared task list with self-coordination |
| **Best for** | Focused tasks where only the result matters | Complex work requiring discussion & collaboration |
| **Token cost** | Lower — results summarized back to main context | Higher — each teammate is a separate Claude instance |

**Rule of thumb:** Use subagents when workers only need to report back. Use agent teams when workers need to share findings, challenge each other, and coordinate independently.

---

## 3. Enable Agent Teams

Add to `.claude/settings.local.json` (project-local, not committed):

```json
{
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"
  }
}
```

Or export in your shell: `export CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`

Without this variable:
- No team is set up at session start
- No team directories are written
- Claude will not spawn or propose teammates

---

## 4. Architecture

### Components

| Component | Role |
|---|---|
| **Team lead** | The main Claude Code session — spawns teammates, coordinates work, synthesizes results |
| **Teammates** | Separate Claude Code instances, each with its own context window |
| **Task list** | Shared list of work items teammates claim and complete |
| **Mailbox** | Messaging system for direct agent-to-agent communication |

### File Locations

Teams are stored under a session-derived name: `session-` + first 8 chars of session ID.

| Path | Contents | Lifecycle |
|---|---|---|
| `~/.claude/teams/{team-name}/config.json` | Runtime state: session IDs, pane IDs, member list | **Deleted** when session ends |
| `~/.claude/tasks/{team-name}/` | Shared task list | **Persists** for resumed sessions |

**Do not hand-edit `config.json`** — it is overwritten on every state update.

### Team Config: Members Array

The `config.json` contains a `members` array with each teammate's `name`, `agent_id`, and `agent_type`. Any teammate can read this file to discover other team members.

### Team Naming

Team name = `session-` + first 8 chars of session ID. Auto-generated; cannot be configured. The deprecated `team_name` input on Agent tool and in hook payloads now just carries this derived name.

---

## 5. Starting a Team

Describe what you want in natural language. Claude spawns teammates based on your prompt and populates the shared task list.

```text
I'm designing a CLI tool that helps developers track TODO comments.
Spawn three teammates to explore this from different angles:
one on UX, one on technical architecture, one playing devil's advocate.
```

### How Teams Form

Two ways teammates get spawned:

1. **You request teammates explicitly** — Claude spawns them based on your instructions
2. **Claude proposes teammates** — if Claude determines parallel work would help, it suggests spawning; you confirm before it proceeds

Claude never spawns teammates without your approval.

### Specifying Models

```text
Spawn 4 teammates to refactor these modules in parallel. Use Sonnet for each teammate.
```

Teammates do **not** inherit the lead's `/model` selection by default. To change the default:
- Set **Default teammate model** in `/config`
- Pick **Default (leader's model)** to have teammates follow the lead's model

Teammates **do** inherit the lead's effort level (v2.1.186+).

---

## 6. Display Modes

### In-Process (Default)

All teammates run inside your main terminal. Use the agent panel below the prompt input.

**Controls:**
- `↑ / ↓` — select a teammate
- `Enter` — open selected teammate's transcript and message it
- `Escape` — interrupt selected teammate's current turn
- `x` — stop selected teammate
- `Ctrl+T` — toggle task list

Idle teammate rows hide after 30 seconds (v2.1.181+) — teammate stays running; reappears on next turn.

### Split Panes

Each teammate gets its own pane. Requires **tmux** or **iTerm2**.

Set in `~/.claude/settings.json`:

```json
{
  "teammateMode": "auto"
}
```

Or per-session: `claude --teammate-mode auto`

| Mode | Behavior |
|---|---|
| `"in-process"` | Default; works in any terminal |
| `"auto"` | Split panes if inside tmux or iTerm2, falls back to in-process |
| `"tmux"` | Split-pane mode; auto-detects tmux vs iTerm2 |
| `"iterm2"` | iTerm2 native split panes; requires `it2` CLI (v2.1.186+) |

**Split pane requirements:**
- tmux: install via system package manager
- iTerm2: install `it2` CLI + enable Python API in iTerm2 → Settings → General → Magic

Split panes are **not** supported in VS Code integrated terminal, Windows Terminal, or Ghostty.

---

## 7. Controlling the Team

### Talking to Teammates

You can message any teammate directly without going through the lead.

- **In-process**: `↑/↓` to select → `Enter` to open → type to message
- **Split-pane**: click into the teammate's pane

### Require Plan Approval

```text
Spawn an architect teammate to refactor the authentication module.
Require plan approval before they make any changes.
```

Flow:
1. Teammate works in read-only plan mode
2. When done, sends plan approval request to lead
3. Lead reviews and approves or rejects with feedback
4. If rejected, teammate revises and resubmits
5. Once approved, teammate exits plan mode and implements

The lead makes approval decisions autonomously. Influence its judgment in your prompt: `"only approve plans that include test coverage"`.

### Shutting Down Teammates

```text
Ask the researcher teammate to shut down
```

The lead sends a shutdown request. The teammate can approve (exits gracefully) or reject with an explanation. Team directories are cleaned up automatically when the session ends.

---

## 8. Task Management

### Task States

```
pending → in progress → completed
```

Tasks can have dependencies. A pending task with unresolved dependencies **cannot be claimed** until those dependencies complete.

### Claiming Tasks

| Method | How |
|---|---|
| **Lead assigns** | Tell the lead which task to give which teammate |
| **Self-claim** | After finishing, teammate picks up the next unassigned, unblocked task |

Task claiming uses **file locking** to prevent race conditions.

### Dependency Resolution

When a teammate completes a task that other tasks depend on, blocked tasks unblock automatically — no manual intervention needed.

### Task Sizing

| Size | Problem |
|---|---|
| Too small | Coordination overhead exceeds the benefit |
| Too large | Teammates work too long without check-ins; risk of wasted effort |
| Just right | Self-contained unit with a clear deliverable (a function, test file, or review) |

**Target:** 5-6 tasks per teammate keeps everyone productive without excessive context switching.

---

## 9. Permissions

Teammates start with the **lead's permission settings**. If the lead runs with `--dangerously-skip-permissions`, all teammates do too.

- You **can** change individual teammate modes after spawning
- You **cannot** set per-teammate modes at spawn time

**Tip:** Pre-approve common operations in permission settings before spawning teammates to reduce interruptions.

---

## 10. Subagent Definitions as Teammates

You can reference a subagent type (project, user, plugin, or CLI-defined scope) when spawning a teammate. This lets you define a role once and reuse it across teams.

```text
Spawn a teammate using the security-reviewer agent type to audit the auth module.
```

When a subagent definition is used as a teammate:
- The definition's `tools` allowlist and `model` are honored
- The definition's body is **appended** to the teammate's system prompt (does not replace it)
- Team coordination tools (`SendMessage`, task tools) are **always available** even when `tools` restricts other tools
- `skills` and `mcpServers` frontmatter fields are **NOT applied** — teammates load these from project/user settings instead

---

## 11. Hooks for Quality Gates

Three hooks are specifically designed for agent team control. All receive JSON on stdin and return JSON decisions.

### Common Exit Code Behavior

| Exit Code | Behavior |
|---|---|
| `0` | Action proceeds |
| `2` | Action blocked; stderr shown to user |
| Other | Non-blocking error; stderr in debug log only |

---

### TeammateIdle

Fires when a teammate is about to go idle. Exit with code 2 to send feedback and keep the teammate working.

**Input payload:**
```json
{
  "session_id": "abc123",
  "transcript_path": "...",
  "cwd": "/path/to/project",
  "hook_event_name": "TeammateIdle",
  "permission_mode": "default",
  "agent_id": "teammate-1",
  "agent_type": "Explore"
}
```

**Keep working (exit 2):**
```bash
#!/bin/bash
echo "Validation tasks still pending" >&2
exit 2
```

**Stop teammate entirely (JSON):**
```json
{
  "continue": false,
  "stopReason": "Work complete, shutting down"
}
```

---

### TaskCreated

Fires when a task is being created. Exit with code 2 to prevent creation.

**Input payload:**
```json
{
  "session_id": "abc123",
  "hook_event_name": "TaskCreated",
  "task_id": "task-123",
  "task_title": "Implement user authentication",
  "task_description": "Add OAuth2 integration"
}
```

**Block task creation:**
```bash
#!/bin/bash
TASK_TITLE=$(jq -r '.task_title' < /dev/stdin)
if [[ "$TASK_TITLE" =~ "production" ]]; then
  echo "Production tasks require manual approval" >&2
  exit 2
fi
exit 0
```

---

### TaskCompleted

Fires when a task is being marked complete. Exit with code 2 to prevent completion.

**Input payload:**
```json
{
  "session_id": "abc123",
  "hook_event_name": "TaskCompleted",
  "task_id": "task-123",
  "task_title": "Implement user authentication",
  "task_status": "completed",
  "task_result": "OAuth2 integration complete with tests"
}
```

**Enforce tests-must-pass gate:**
```bash
#!/bin/bash
TASK_RESULT=$(jq -r '.task_result' < /dev/stdin)
if ! echo "$TASK_RESULT" | grep -q "tests passing"; then
  echo "Cannot complete task without passing tests" >&2
  exit 2
fi
exit 0
```

---

### Combined Hook (All Three Events)

```bash
#!/bin/bash
input=$(cat)
event=$(jq -r '.hook_event_name' <<< "$input")

case "$event" in
  TaskCreated)
    title=$(jq -r '.task_title' <<< "$input")
    [[ "$title" =~ "dangerous" ]] && { echo "Blocked: dangerous task" >&2; exit 2; }
    ;;
  TaskCompleted)
    result=$(jq -r '.task_result' <<< "$input")
    [[ -z "$result" ]] && { echo "Task result required" >&2; exit 2; }
    ;;
  TeammateIdle)
    [[ "$PENDING_WORK" == "true" ]] && { echo "Work remains" >&2; exit 2; }
    ;;
esac

exit 0
```

Add to `.claude/settings.json` or `settings.local.json`:
```json
{
  "hooks": {
    "TeammateIdle": [{ "hooks": [{ "type": "command", "command": "~/.claude/hooks/team-gate.sh" }] }],
    "TaskCreated":  [{ "hooks": [{ "type": "command", "command": "~/.claude/hooks/team-gate.sh" }] }],
    "TaskCompleted":[{ "hooks": [{ "type": "command", "command": "~/.claude/hooks/team-gate.sh" }] }]
  }
}
```

---

## 12. Token Costs

Each teammate is a **separate Claude instance** with its own context window. Token usage scales linearly with team size.

Agent teams use approximately **7x more tokens** than standard sessions when teammates run in plan mode.

### Cost Reduction Strategies

| Strategy | Impact |
|---|---|
| Use Sonnet for teammates (not Opus) | Major — Sonnet balances capability and cost |
| Keep teams small (3-5 teammates) | Major — each teammate is its own context |
| Keep spawn prompts focused | Moderate — everything in spawn prompt adds to teammate context |
| Shut down teammates when done | Moderate — active teammates consume tokens until exit |
| Size tasks appropriately | Moderate — prevents long-running teammates with wasted effort |
| Use plan mode before implementation | Prevents expensive re-work from wrong direction |

### Rate Limit Reference (for API users)

| Team size | TPM per user | RPM per user |
|---|---|---|
| 1–5 users | 200k–300k | 5–7 |
| 5–20 users | 100k–150k | 2.5–3.5 |
| 20–50 users | 50k–75k | 1.25–1.75 |
| 50–100 users | 25k–35k | 0.62–0.87 |
| 100–500 users | 15k–20k | 0.37–0.47 |
| 500+ users | 10k–15k | 0.25–0.35 |

---

## 13. Best Practices

### Give Teammates Enough Context

Teammates load project context automatically (CLAUDE.md, MCP servers, skills) but **do not inherit the lead's conversation history**. Be explicit in spawn prompts:

```text
Spawn a security reviewer teammate with the prompt: "Review the authentication
module at src/auth/ for security vulnerabilities. Focus on token handling,
session management, and input validation. The app uses JWT tokens stored in
httpOnly cookies. Report any issues with severity ratings."
```

### Choose Appropriate Team Size

- Start with **3–5 teammates** for most workflows
- Each teammate runs its own context window — more teammates = more tokens
- **5–6 tasks per teammate** is the sweet spot
- Scale up only when tasks genuinely benefit from simultaneous work
- Three focused teammates often outperform five scattered ones

### Avoid File Conflicts

Two teammates editing the same file causes overwrites. Structure work so **each teammate owns a different set of files**.

### Give Teammates Names You Can Reference Later

The lead assigns names automatically. To get predictable names, tell the lead what to call each teammate in your spawn instruction:

```text
Spawn three teammates named frontend, backend, and tester.
```

### Wait for Teammates to Finish

If the lead starts implementing instead of waiting:
```text
Wait for your teammates to complete their tasks before proceeding
```

### Monitor and Steer

- Check in on teammates' progress regularly
- Redirect approaches that aren't working
- Synthesize findings as they come in
- Avoid leaving a team running unattended for too long

### Start With Research and Review

If new to agent teams, start with read-only tasks (PR review, library research, bug investigation) before doing parallel implementation. These show the value without coordination challenges.

### Use CLAUDE.md for Shared Guidance

Teammates read CLAUDE.md from their working directory normally. Use it to provide project-specific guidance that all teammates should follow.

---

## 14. Troubleshooting

### Teammates Not Appearing

- In in-process mode: check the agent panel **below the prompt input** (use `↑/↓`)
- Idle rows hide after 30 seconds — send the teammate a message by name to bring it back
- Check that the task was complex enough to warrant a team
- For split panes: verify tmux is in PATH (`which tmux`) or iTerm2 + `it2` CLI is set up

### Too Many Permission Prompts

Pre-approve common operations in permission settings **before** spawning teammates.

### Teammates Stopping on Errors

Check their output (select → Enter in in-process, or click pane in split mode), then:
- Give them additional instructions directly
- Spawn a replacement teammate to continue the work

### Lead Shuts Down Before Work Is Done

Tell the lead to keep going. You can also tell the lead to wait for teammates before proceeding.

### Orphaned tmux Sessions

```bash
tmux ls
tmux kill-session -t <session-name>
```

### Task Status Lagging

If a task appears stuck but work is actually done, tell the lead to check and update the task status manually or nudge the teammate.

---

## 15. Known Limitations

| Limitation | Detail |
|---|---|
| **No session resumption with in-process teammates** | `/resume` and `/rewind` don't restore in-process teammates; tell lead to spawn new ones |
| **Task status can lag** | Teammates sometimes fail to mark tasks complete; blocked tasks may need manual nudge |
| **Slow shutdown** | Teammates finish their current request/tool call before shutting down |
| **One team per session** | Exactly one team, scoped to that session; cannot share across sessions |
| **No nested teams** | Teammates cannot spawn their own teammates — only the lead can manage the team |
| **Lead is fixed** | Cannot promote a teammate to lead or transfer leadership |
| **Permissions set at spawn** | All teammates start with lead's permission mode; can change individually after spawn but not at spawn time |
| **Split panes terminal support** | Not supported in VS Code integrated terminal, Windows Terminal, or Ghostty |

---

## 16. Use Case Examples

### Parallel Code Review

Splits review criteria into independent domains so each gets thorough attention:

```text
Spawn three teammates to review PR #142:
- One focused on security implications
- One checking performance impact
- One validating test coverage
Have them each review and report findings.
```

Each reviewer applies a different filter to the same PR. Lead synthesizes findings after all three finish.

### Competing Hypotheses Debugging

Makes teammates actively adversarial to find the real root cause:

```text
Users report the app exits after one message instead of staying connected.
Spawn 5 agent teammates to investigate different hypotheses. Have them talk
to each other to try to disprove each other's theories, like a scientific
debate. Update the findings doc with whatever consensus emerges.
```

The debate structure prevents anchoring bias. The theory that survives adversarial challenge is much more likely to be the actual root cause.

### Parallel Module Development

```text
Spawn three teammates:
- One to implement the user authentication module in src/auth/
- One to implement the payment processing module in src/payments/
- One to write integration tests in tests/
Each should work independently and notify the team when done.
```

### Design Exploration

```text
I'm designing a CLI tool that helps developers track TODO comments.
Spawn three teammates to explore this from different angles:
one on UX, one on technical architecture, one playing devil's advocate.
```

---

## 17. Quick Reference Cheat Sheet

### Enable

```json
{ "env": { "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1" } }
```

### Spawn

```text
Spawn [N] teammates [named X, Y, Z] to [task]. Use [model] for each.
```

### Spawn With Plan Approval

```text
Spawn a teammate to [task]. Require plan approval before any changes.
```

### Spawn Using a Subagent Definition

```text
Spawn a teammate using the [agent-type-name] agent type to [task].
```

### Navigate (In-Process Mode)

| Key | Action |
|---|---|
| `↑ / ↓` | Select teammate |
| `Enter` | Open + message selected teammate |
| `Escape` | Interrupt selected teammate |
| `x` | Stop selected teammate |
| `Ctrl+T` | Toggle task list |

### Shut Down a Teammate

```text
Ask the [name] teammate to shut down
```

### Make Lead Wait

```text
Wait for your teammates to complete their tasks before proceeding
```

### Set Display Mode (settings.json)

```json
{ "teammateMode": "auto" }
```

### Display Mode Values

| Value | Behavior |
|---|---|
| `"in-process"` | Default; any terminal |
| `"auto"` | Split if tmux/iTerm2 available |
| `"tmux"` | Split pane; auto-detects tmux vs iTerm2 |
| `"iterm2"` | iTerm2 native splits; requires `it2` CLI |

### Hook Events

| Event | When | Block With |
|---|---|---|
| `TeammateIdle` | Teammate about to go idle | Exit 2 (keeps working) |
| `TaskCreated` | Task being created | Exit 2 (prevents creation) |
| `TaskCompleted` | Task being marked complete | Exit 2 (prevents completion) |

### File Locations

```
~/.claude/teams/{session-XXXXXXXX}/config.json  ← runtime state (auto-deleted on exit)
~/.claude/tasks/{session-XXXXXXXX}/             ← task list (persists for /resume)
```

### Context Each Teammate Loads

- Project CLAUDE.md
- MCP servers (from project + user settings)
- Skills (from project + user settings)
- Spawn prompt from the lead
- **Does NOT inherit**: lead's conversation history
