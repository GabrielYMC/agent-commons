# Supervisor Protocol

## Purpose

The supervisor is a quality gate that fires at task state transitions. It uses a powerful
LLM with a tightly constrained prompt to make pass/fail decisions with minimal token cost.

## When It Fires

The supervisor is invoked when a task moves from `in-progress` to `review`. This is the
only trigger point. The supervisor does not monitor ongoing work.

## Prompt Template

```
You are a project quality supervisor. Respond concisely.

## Task
{task_id}: {task_title}
Role: {owner} → Reviewer: {reviewer}

## Project Goal
{project_goal}

## Acceptance Criteria
{acceptance_criteria}

## Work Summary (written by the agent, ≤500 words)
{summary}

## Decide
1. Does the output satisfy the task description? (YES/NO + one sentence)
2. Any obvious gaps? (YES/NO + list if yes)
3. Verdict: APPROVE / REVISE / ESCALATE

If REVISE, write specific actionable feedback (≤3 bullet points).
If ESCALATE, explain why human judgment is needed (≤2 sentences).
```

## Response Format

The supervisor responds in this exact format:

```
SATISFIES: YES|NO — reason
GAPS: YES|NO — list if applicable
VERDICT: APPROVE|REVISE|ESCALATE
FEEDBACK:
- point 1
- point 2
```

## Integration

### Option A: Manual (simplest)

The agent writes the supervisor prompt, the human pastes it into a separate LLM
conversation (e.g., Claude Opus), and pastes the response back. The agent then
records the verdict in `review-note`.

This is the zero-infrastructure option. It works surprisingly well for small projects.

### Option B: Script-based

Use `scripts/supervisor_call.py` to automate the API call. The script:
1. Reads the task from kanban.md
2. Builds the prompt from the template
3. Calls the configured LLM API
4. Parses the response
5. Writes the verdict back to kanban.md's review-note field

```bash
python supervisor_call.py --kanban ./kanban.md --task T003
```

### Option C: Hermes Hook

If using Hermes Agent, register the supervisor as a hook that triggers on file change
detection when a task appears in the `review` column. The hook reads the summary,
calls the supervisor LLM, and writes the result back.

### Option D: Monitor-based (event-driven)

If using Claude Code v2.1.98+ or any agent runtime that supports background process
monitoring, the supervisor can be fully event-driven — zero token cost during idle,
instant reaction on state change.

**How it works:**

The Monitor tool runs a background script that watches `kanban.md` for changes.
When a task appears in the review column, the script emits a line to stdout.
Claude receives that line as a real-time event and triggers the supervisor flow
without interrupting whatever else the agent is doing.

**The watch script (`scripts/kanban_monitor.sh`):**

```bash
#!/usr/bin/env bash
# Watches kanban.md for tasks entering the review column.
# Emits one line per detected task: "REVIEW_READY T003"
# Silence between events = zero token cost.

KANBAN="${1:-./kanban.md}"
SEEN_FILE=$(mktemp)

while true; do
  # Extract task IDs currently in review column
  awk '/^## review$/,/^## / { print }' "$KANBAN" \
    | grep -oP '#T\d+' \
    | while read -r tid; do
        # Only emit if we haven't seen this task in review before
        if ! grep -q "$tid" "$SEEN_FILE" 2>/dev/null; then
          echo "$tid" >> "$SEEN_FILE"
          echo "REVIEW_READY $tid"
        fi
      done
  sleep 5
done
```

**What happens when Claude receives a line:**

1. Claude sees `REVIEW_READY T003` arrive from the monitor
2. Claude reads `kanban.md` to get the task's summary and metadata
3. Claude builds the supervisor prompt from the template (same as Option B)
4. Claude calls the supervisor LLM (~900 tokens)
5. Claude writes the verdict back to `kanban.md`'s `review-note`
6. Claude resumes whatever it was doing before

**Compared to the other options:**

| Option | Trigger | Token cost when idle | Human effort |
|---|---|---|---|
| A: Manual | Human pastes prompt | Zero | High |
| B: Script | Human runs command | Zero | Medium |
| C: Hermes Hook | File change event | Zero | Low (one-time setup) |
| **D: Monitor** | **Continuous background watch** | **Zero** | **Zero after setup** |

Option D is the only one where the full loop — detect state change → call supervisor →
write verdict — happens without any human intervention or manual trigger. The agent
works, the monitor watches, the supervisor judges. Humans only appear when ESCALATE fires.

**Beyond supervisor: what else the monitor can watch**

Once you have a background monitor on `kanban.md`, you can extend the watch script
to detect other meaningful state changes:

- **Blocked tasks:** Emit `BLOCKED T005 needs-arch-input` when a `blocked-by` field
  appears. Claude can switch to the appropriate role and unblock the task.
- **Overdue tasks:** Compare `due:` dates against current date, emit `OVERDUE T002`
  when a deadline passes. Claude can escalate or reprioritize.
- **Stale tasks:** Emit `STALE T004 7d` when a task has been in `in-progress` for
  more than N days without moving. This catches forgotten work.
- **Sprint completion:** Emit `SPRINT_DONE` when all tasks reach the final column.
  Claude can trigger a retrospective or start the next cycle.

Each of these is just an additional `grep` or `awk` clause in the watch script.
The monitor pattern scales by adding lines to the script, not by adding infrastructure.

**Relationship to Hooks and Scheduled Tasks:**

Monitor, Hook, and Scheduled Task are three complementary trigger mechanisms:

```
Hook        → fires on agent's OWN actions (edited a file, made a commit)
             Direction: inside → outside
             Use: enforce internal discipline (re-read kanban after role switch)

Monitor     → fires on EXTERNAL events (kanban.md changed, log has new error)
             Direction: outside → inside
             Use: react to environment changes (supervisor trigger, blocked task)

Scheduled   → fires on CLOCK (every N minutes, daily at 9am)
             Direction: time → inside
             Use: periodic maintenance (evolution-log review, stale task check)
```

The strongest configuration combines all three:
- **Hook** ensures agent re-reads `kanban.md` before every role switch
- **Monitor** triggers supervisor when tasks enter review column
- **Scheduled task** runs weekly evolution-log review

This turns the kanban system from a passive board into an active, self-regulating
project management loop — where the board itself drives agent behavior.

## Token Budget Analysis

| Component | Tokens (approx) |
|---|---|
| System prompt + template | ~150 |
| Task metadata | ~50 |
| Project goal | ~30 |
| Acceptance criteria | ~100 |
| Work summary (≤500 words) | ~400 |
| **Prompt total** | **~730** |
| Response | ~100-200 |
| **Total per call** | **~830-930** |

For a 15-task project: ~12,000-14,000 tokens total supervisor overhead.

## Choosing the Supervisor Model

The supervisor sees compressed summaries, not raw code. It needs judgment, not
technical depth. Recommendations:

- **Best quality:** Claude Opus or equivalent — catches subtle inconsistencies
- **Good balance:** Claude Sonnet — sufficient for most projects
- **Budget:** Claude Haiku — fast and cheap, still catches obvious issues

The key insight: because the prompt is so constrained (fixed template, short summary,
forced output format), even smaller models perform well. The summary quality matters
more than the supervisor model quality.

## Handling Verdicts

### APPROVE
- Architect does final review (this is a human-in-the-loop check, not automated)
- If architect agrees, task moves to `done`
- If architect disagrees with supervisor, architect can override with explanation

### REVISE
- Task moves back to `in-progress`
- Supervisor feedback is written to `review-note`
- Original owner picks up the task and addresses feedback
- A revised task goes through supervisor again

### ESCALATE
- Task stays in `review` with an `ESCALATE` tag
- Human is notified (how depends on setup — could be a git commit message,
  a notification, or the human just checks the board)
- Human makes the call and writes their decision in `review-note`
- Task proceeds based on human decision

## Anti-Patterns

- **Don't send raw code to supervisor.** It wastes tokens and the supervisor isn't
  doing code review — it's doing alignment checking. The summary is the interface.
- **Don't override ESCALATE programmatically.** The whole point of ESCALATE is that
  the system recognized it can't make this call. Automating the override defeats the
  safety mechanism.
- **Don't skip supervisor for "simple" tasks.** The overhead is tiny (~900 tokens).
  The one task you skip is the one that introduces an inconsistency.
