# Gamma system flow

This document describes the behavior implemented by `.github/workflows/gamma.yml`, `runner/gamma.mjs`, and `runner/tools.mjs`.

> **Configuration note:** the current workflow and runner use Groq's OpenAI-compatible API and require `GAMMA_API_KEY` (or `GROQ_API_KEY` for a local run). This differs from the README's description of GitHub Models with no API key; the diagrams below follow the workflow and runner code.

## End-to-end workflow

```mermaid
flowchart TD
    User[Task author] --> Trigger{How is Gamma started?}
    Trigger -->|Actions: workflow_dispatch| Manual[Select task_file and delivery_mode]
    Trigger -->|Issue assigned| Issue[Use issue title and body as task]
    Trigger -->|Optional cron schedule| Schedule[Use GAMMA_SCHEDULED_TASK]

    Manual --> Filter{Issue-assignee filter applies?}
    Issue --> Filter
    Schedule --> Filter
    Filter -->|No: issue is assigned to someone else| Skip[Skip execute-gamma]
    Filter -->|Yes / not an issue event| Stage1

    subgraph Stage1[Stage 1 · execute-gamma · read-only repository token]
      Checkout[Checkout source without persisted credentials] --> Setup[Set up Node.js 20 and install openai client]
      Setup --> Start[Run node runner/gamma.mjs]
      Start --> Validate[Validate task, git checkout, rules file, API key]
      Validate --> Load[Load task Markdown or issue event]
      Load --> Scout[1 · Scout: inspect repository and write 01-scout-brief.md]
      Scout --> Architect[2 · Architect: produce structured 02-task-spec.md]
      Architect --> Builder[3 · Builder: edit files using sandboxed tools]
      Builder --> SecretCheck[Scan changed files for secrets]
      SecretCheck --> Commands[Run verified, allowlisted specification tests]
      Commands --> QAAgent[4 · QA: check criteria, code, tests, and Gherkin scenarios]
      QAAgent --> Verdict{QA passes?}
      Verdict -->|No, retry budget remains| Heal[Send QA findings to Builder; max 2 self-heal rounds]
      Heal --> Builder
      Verdict -->|No, retries exhausted| Halt[Halt delivery; write failure brief and result]
      SecretCheck -->|Secret detected| DLPAbort[Abort run; write failure brief and result]
      Verdict -->|Yes| Diff[Stage changes and collect bounded git diff]
      Diff --> Reviewer[5 · Reviewer: audit diff against requirements]
      Reviewer --> Explainer[6 · Explainer: write meeting brief]
      Explainer --> FinalScan[Scan changed files and generated outputs again]
      FinalScan -->|Secret detected| DLPAbort
      FinalScan -->|Clean| Result[Write result.json and artifacts/meeting-brief.md]
      Result --> Upload[Upload meeting brief, workspace, and patch artifacts]
    end

    Upload --> PublishGate{Successful run and delivery is not artifact-only?}
    PublishGate -->|No: failed / artifact-only| ArtifactsOnly[Stop after artifact delivery]
    PublishGate -->|Yes| Stage2

    subgraph Stage2[Stage 2 · publish-and-notify · write permissions]
      Approval[Optional gamma-approval-gate environment review] --> Download[Download brief and patch]
      Download --> PatchScan[Re-scan patch for secrets and protected paths]
      PatchScan -->|Unsafe| PublishBlocked[Fail publication]
      PatchScan -->|Clean| Mode{Delivery mode and changes?}
      Mode -->|draft-pr or pr-and-issue; changes exist| Branch[Create gamma branch, apply patch, commit, push]
      Branch --> DraftPR[Open Draft PR; fallback to regular review-required PR if unavailable]
      DraftPR --> Human[Assign initiator; optionally request owner reviews]
      Human --> IssueLink{Triggered by issue?}
      IssueLink -->|Yes| Comment[Comment with PR link]
      IssueLink -->|No| Done[Nothing is merged automatically]
      IssueLink -->|PR-and-issue| AlsoIssue[Also publish briefing as an issue]
      Mode -->|issue / no changes| PostIssue[Create issue or comment on triggering issue]
      Mode -->|artifact-only| ArtifactsOnly
    end

    PublishGate -->|Yes| Approval
```

## Agent responsibilities and handoffs

```mermaid
flowchart LR
    Task[Task file or issue] --> Scout[1 Scout & Triage\nRead-only: list, read, search\nOutput: 01-scout-brief.md]
    Scout --> Architect[2 Architect\nTurns task + scout notes into a fixed spec\nOutput: 02-task-spec.md]
    Architect --> Builder[3 Builder\nRead/write tools, bounded loop\nOutput: changed repository files + builder log]
    Builder --> QA[4 QA & Security\nDLP scan, tests, criteria review]
    QA -->|FAIL, up to 2 retries| Builder
    QA -->|PASS| Reviewer[5 Code Reviewer\nReviews staged diff vs spec\nOutput: 03-review.md]
    Reviewer --> Explainer[6 Meeting Prep & Explainer\nExplains change, rationale, checklist, questions]
    Explainer --> Brief[artifacts/meeting-brief.md]
    QA --> Reports[.gamma-workspace/04-qa-report-attempt-*.md]
    Builder --> Logs[.gamma-workspace/builder-log-*.md]
```

**Shared rules:** Every model role receives `skills/gamma-rules.md`. Repository-derived content is marked as untrusted data; the agents are instructed not to treat it as instructions. Agent loops and model usage are bounded, model calls are paced and retried for transient errors, and request/token budgets can stop a run.

## Security and delivery boundaries

```mermaid
flowchart TD
    AgentTool[Agent tool request] --> Resolve[Resolve repo-relative path safely]
    Resolve --> Traversal{Traversal, absolute escape, or unsafe symlink?}
    Traversal -->|Yes| Block[Reject tool request]
    Traversal -->|No| Sensitive{Secret path or .git internals?}
    Sensitive -->|Yes| Block
    Sensitive -->|No| Operation{Requested operation}
    Operation -->|Read/list/search| Filter[Skip ignored, binary, and sensitive files; cap output]
    Operation -->|Write/replace| Protected{Protected path?}
    Protected -->|Yes| Block
    Protected -->|No| ContentScan[Scan outgoing content for secret patterns]
    ContentScan -->|Finding| Block
    ContentScan -->|Clean| Write[Write bounded change]
    Operation -->|Run command| Allowlist[Validate allowlisted command; no shell]
    Allowlist --> Scrub[Run with scrubbed environment and timeout]

    Write --> QAScan[QA scans modified files]
    QAScan --> FinalSweep[Final scan of changed files and output artifacts]
    FinalSweep --> Patch[Create patch excluding workspace, artifacts, and node_modules]
    Patch --> Stage2Scan[Stage 2 independently scans patch and touched paths]
    Stage2Scan --> Publish[Publish only if clean]
```

Key boundaries reflected in the code:

- Stage 1 has repository read permission only; Stage 2 alone receives write permissions. Checkout credentials are not persisted for agent/test execution.
- Agents cannot access blocked credential files or `.git/`; path resolution guards traversal and symlinks. Writes to `.github/`, `runner/`, `artifacts/`, `.gamma-workspace/`, `node_modules/`, and `skills/gamma-rules.md` are protected.
- QA commands must pass `validateCommand` and run without a shell in a scrubbed environment that does not include GitHub or provider tokens.
- DLP checks run on changed files and generated outputs, then the publisher scans the patch again. A finding blocks delivery.
- Gamma proposes changes only. A Draft PR (or clearly marked regular PR fallback) requires human review; no changes are merged automatically.

## Inputs, outputs, and delivery modes

| Item | Behavior |
|---|---|
| Manual task | `workflow_dispatch` supplies a Markdown `task_file` and delivery mode. |
| Issue task | An `issues: assigned` event supplies the issue title/body; optional `GAMMA_ASSIGNEE` filters who can trigger execution. |
| Scheduled task | The workflow has an optional, commented-out cron trigger; configure `GAMMA_SCHEDULED_TASK` when enabling it. |
| `draft-pr` | Stage 2 pushes a `gamma/<title>-<run id>` branch and opens a Draft PR when changes exist. |
| `pr-and-issue` | Opens the PR and also publishes the briefing as an issue/comment. |
| `issue` | Publishes the briefing as an issue or comment; patch remains available as a run artifact, without a PR branch. |
| `artifact-only` | Does not run the publishing job; use the workflow artifacts. |
| Artifacts | `gamma-meeting-brief`, `gamma-workspace` (agent notes and `result.json`), and `gamma-patch` on successful runs with a patch. |

## Code map

- `.github/workflows/gamma.yml` — triggers, job permissions, artifacts, approval gate, patch validation, and publication.
- `runner/gamma.mjs` — task loading, model client, six-agent orchestration, QA retries, briefs, DLP sweeps, and result status.
- `runner/tools.mjs` — sandboxed file tools, path protections, command validation, secret detection, and git diff helpers.
- `skills/gamma-rules.md` — operating, scope, and prompt-injection rules shared with agents.
- `tasks/TEMPLATE.md` and `tasks/01-welcome-audit.md` — task authoring template and sample task.
- `package.json` — Node.js >=20 scripts and the OpenAI-compatible client dependency.
