# Zsh Code Agent — n8n Workflow

An n8n workflow that turns a chatbot task description into working code. It runs the request through an architecture review and an implementation plan, hands the resulting prompt to [Claude Code](https://docs.claude.com/en/docs/claude-code) over SSH to write the code, then parses the CI/build output and replies to the caller with a summary.

![Workflow overview](./Screenshot%202026-08-01%20at%208.09.27%E2%80%AFPM.png)

## Pipeline

```
Webhook1 → Architecture Agent → Planning Agent1 → Build Claude Prompt1
  → AI Agent Developer (SSH → Claude Code) → Parse CI Result1 → Respond to Webhook1
```

Both `Architecture Agent` and `Planning Agent1` share a single `OpenAI Chat Model` node (`gpt-5-mini`) as their LLM.

## Nodes

### 1. Webhook1
- **Type:** `n8n-nodes-base.webhook` (POST, `responseMode: responseNode`)
- Entry point called by the chatbot application.
- Expected JSON body:
  | Field | Required | Description |
  |---|---|---|
  | `description` / `chatInput` | yes | The task to implement |
  | `acceptanceCriteria` | no | Acceptance criteria text |
  | `definitionOfDone` | no | Definition of done text |

### 2. Architecture Agent
- **Type:** LangChain Agent, model: OpenAI Chat Model
- Acts as a senior software architect performing a design review before implementation.
- Assesses feasibility, recommends an approach (patterns, affected modules, data/API changes), flags non-functional concerns (security, performance, scalability, error handling, backward compatibility), lists risks/edge cases, proposes revised acceptance criteria, and states whether a CI pass is required.
- Output format (strict markdown):
  ```
  ## Architecture Review
  ### Feasibility
  ### Recommended Approach
  ### Non-Functional Considerations
  ### Risks & Edge Cases
  ### Additional / Revised Acceptance Criteria
  ### CI Requirements
  ```

### 3. Planning Agent1
- **Type:** LangChain Agent, model: OpenAI Chat Model
- Acts as a technical delivery planner. Takes the original task + the Architecture Review and produces an actionable implementation plan for Claude Code.
- States whether `.claude/agents/ci-agent.md` needs to be created (assume yes if missing) and what it must check: build, security scan, code review against acceptance criteria. Also states whether new `.claude/skills/` entries are needed.
- Output format (strict markdown):
  ```
  ## Implementation Plan
  ### Ordered Steps
  ### Files / Modules Likely Touched
  ### Tests To Add / Update
  ### CI Agent & Skills Setup Required
  ### Definition of Done Checklist
  ```

### 4. Build Claude Prompt1
- **Type:** Code node (JavaScript)
- Assembles the original request, architecture review, and implementation plan into one prompt for Claude Code, plus explicit execution instructions:
  - Implement the task directly in the repo.
  - Create `.claude/agents/ci-agent.md` if it doesn't already exist (build + security scan + acceptance-criteria review subagent).
  - Create a matching `.claude/skills/` entry if this class of task doesn't have one yet.
  - After implementing, invoke the `ci-agent` subagent and fix anything it flags.
  - Report files changed, test results, CI findings, and Definition-of-Done status.
- Base64-encodes the full prompt (`base64Prompt`) and tags the run with `runId` (the n8n execution ID) so it can be written safely to a file over SSH.

### 5. AI Agent Developer
- **Type:** SSH node
- Runs on the target dev machine:
  1. Writes the decoded prompt to `/tmp/n8n_claude_runs/task_<runId>.md`.
  2. Ensures `.claude/agents/` and `.claude/skills/` exist in the target repo, and writes/overwrites `.claude/agents/ci-agent.md` with a fixed template covering Build, Security Scan, Code Review, and an Overall merge verdict.
  3. Pipes the task file into `claude --dangerously-skip-permissions --output-format stream-json --verbose`, tee'ing the full JSONL stream to `/tmp/n8n_claude_runs/task_<runId>.jsonl` and returning the last line (the final result envelope).
- **Note:** the repo path is currently hardcoded (`/Volumes/ZshSpace/Cursor_project`). Update this to your target repo before reusing the workflow elsewhere.
- Requires an SSH credential with access to a machine that has the `claude` CLI installed and authenticated.

### 6. Parse CI Result1
- **Type:** Code node (JavaScript)
- Parses Claude Code's JSON result envelope (`result`, `is_error`, `duration_ms`, `total_cost_usd`, `num_turns`, `session_id`, `usage`).
- Extracts pass/fail signals from the result text via regex: build status, Bandit findings, code review verdict, tests passed/total, files created.
- Produces a formatted markdown summary (✅/❌ header, execution stats table, validation checklist, statistics) plus structured fields (`success`, `statistics`, `costUsd`, `durationMs`, `turns`, etc.).

### 7. Respond to Webhook1
- **Type:** Respond to Webhook
- Returns the parsed result (summary + CI pipeline status) to the original caller.

## Sticky notes

The workflow includes on-canvas documentation (sticky notes) mirroring each agent's role — useful as an at-a-glance reference in the n8n editor:
- **Webhook Agent** (blue) — purpose/input/output of the entry webhook.
- **Architecture Agent** (indigo) — full responsibilities and output format.
- **Planning Agent** (purple) — full responsibilities and output format.
- **Claude Code Developer** (green) — writes code from the given prompt.
- **Response back to bot** (indigo) — short project summary + CI pipeline summary.

## Setup

1. Import `Zsh Code Agent.json` into n8n.
2. Configure credentials:
   - **OpenAI account** for the `OpenAI Chat Model` node (used by both LLM agents).
   - **SSH Password account** for the `AI Agent Developer` node, pointing at a machine with the `claude` CLI installed and logged in.
3. Update the hardcoded repo path in the `AI Agent Developer` SSH command (`/Volumes/ZshSpace/Cursor_project`) to your target project.
4. Activate the workflow and note the generated webhook URL (path: `ba919c1a-bdca-4232-aae8-225eaaae5a1d`).
5. POST a task to the webhook:
   ```bash
   curl -X POST <n8n-webhook-url> \
     -H "Content-Type: application/json" \
     -d '{
       "description": "Add input validation to the /users endpoint",
       "acceptanceCriteria": "Reject empty email/name with 400",
       "definitionOfDone": "Unit tests pass; CI green"
     }'
   ```

## Security notes

- `AI Agent Developer` runs Claude Code with `--dangerously-skip-permissions` over SSH, meaning any task submitted through the webhook can execute arbitrary file/shell operations in the target repo without per-action confirmation. Restrict access to the webhook endpoint accordingly.
- The webhook has no visible authentication in this export — add header/auth validation before exposing it beyond trusted internal callers.
