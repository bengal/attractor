# Dark Factory Pipeline Specification

A pipeline definition for running an unattended overnight software factory using the [Attractor](./attractor-spec.md) orchestration engine. Humans write specifications during the day; the factory processes them overnight; humans review the results in the morning.

---

## Table of Contents

1. [Overview](#1-overview)
2. [Operating Model](#2-operating-model)
3. [Pipeline Graph](#3-pipeline-graph)
4. [Stage Definitions](#4-stage-definitions)
5. [Directory Structure](#5-directory-structure)
6. [Context and Artifacts](#6-context-and-artifacts)
7. [Error Handling and Robustness](#7-error-handling-and-robustness)
8. [Configuration](#8-configuration)
9. [Incremental Runs](#9-incremental-runs)
10. [Container Execution](#10-container-execution)
11. [Token Budget](#11-token-budget)
12. [Definition of Done](#12-definition-of-done)

---

## 1. Overview

### 1.1 Problem Statement

A small team designs and specifies software during the day. Implementation is bottlenecked by human hours. The team wants to hand off implementation to an automated factory that runs overnight -- unattended, robust, and producing reviewable artifacts by morning.

Attractor provides the orchestration engine (graph traversal, handlers, checkpoints, retries). This spec provides the pipeline -- the actual graph of stages, their purpose, inputs, outputs, and behavior -- that turns that engine into a dark software factory.

### 1.2 Design Principles

**No human-in-the-loop.** The pipeline contains zero `wait.human` nodes. It runs to completion without operator intervention. Human review happens outside the pipeline, before and after each run.

**Quarantine over failure.** When a work item fails after all retries, it is quarantined -- its state is preserved and it is marked for human attention. The pipeline continues processing remaining work items. A single broken spec must never halt the factory.

**Artifacts over side-effects.** The factory produces patches, test results, and reports. It commits to the local repository but does not push to remote repositories, deploy, or modify shared infrastructure. Humans decide what to accept.

**Generous limits.** Token budgets, timeouts, and retry counts are set high. The factory runs overnight -- time is abundant. Premature truncation or tight retry limits waste the available time.

---

## 2. Operating Model

The factory operates on a daily cycle. The pipeline itself covers only the nighttime phase. The daytime phase is a human process outside the scope of this spec.

```
     DAYTIME (humans)                         NIGHTTIME (factory)
     ================                         ===================

     1. Review last night's report            start
     2. Accept/reject commits                   |
     3. Resolve quarantined items             ingest
     4. Write new specs or revise old ones      |
     5. Place specs in specs/ directory       triage & order
     6. Start the factory                       |
                                             [for each item:]
                                             understand → plan → implement
                                               → verify → package → commit
                                               |
                                             report
                                               |
                                             exit

                          (next morning, repeat)
```

### 2.1 Input

The factory reads from a `specs/` directory. Each file is a self-contained specification for one unit of work. Specs are markdown files written by humans during the day.

A spec file should contain:

- **Title:** A short name for the work item.
- **Goal:** What the implementation should achieve.
- **Requirements:** Specific, testable requirements.
- **Constraints:** Boundaries (files not to touch, patterns to follow, dependencies to avoid).
- **Acceptance criteria:** How to verify the implementation is correct.
- **Context:** Any relevant background (related specs, prior decisions, links to existing code).

The more precise the spec, the better the factory's output. Ambiguous specs produce ambiguous results.

### 2.2 Output

The factory writes to an `output/` directory and commits successful work items directly to git. After a run, the project contains:

```
output/
  report.md                          # Morning briefing - start here
  .factory/
    manifest.json                    # SHA-256 checksums for incremental runs
  work-items/
    add-user-search/
      status.json                    # SUCCESS
      understanding.md               # Factory's interpretation
      plan.md                        # Implementation plan
      diff.patch                     # The produced code changes
      verification_result.md         # Test/lint/build output
    fix-login-bug/
      status.json                    # QUARANTINED
      understanding.md
      plan.md
      diagnosis.md                   # Why it failed, what was tried
      verification_result.md
```

Successful work items are committed to the local git repository. Review the commits with `git log`. Quarantined items have artifacts in `output/` for diagnosis but no commit.

---

## 3. Pipeline Graph

### 3.1 DOT Definition (Sequential, Default)

The default pipeline processes work items sequentially. Each item goes through the full understand → plan → implement → verify cycle, and if successful, is committed to git before the next item begins. This ensures each work item can build on the changes made by previous items.

```dot
digraph DarkFactorySequential {
    graph [
        goal="Process all specs sequentially, each building on the previous result",
        label="Dark Factory (Sequential)",
        default_max_retries=5
    ]
    rankdir=TB

    // -- boundary nodes --
    start [shape=Mdiamond, label="Start"]
    exit  [shape=Msquare,  label="Exit"]

    // -- ingestion --
    ingest [shape=parallelogram, type="tool", label="Ingest Specs", timeout=120]

    // -- triage (orders work items by dependency) --
    triage [
        shape=box,
        label="Triage & Order",
        prompt="Analyze the work items in $work_items. For each item, identify which files and modules in the codebase it will likely touch. Determine dependencies between work items. Order them so that each item builds on the results of previous items. Write the ordered list to $triaged_items.",
        timeout=300,
        reasoning_effort="high"
    ]

    // -- sequential loop --
    next_item [shape=diamond, label="More work items?"]

    // -- per-work-item stages --
    understand [
        shape=box,
        label="Understand",
        prompt="You are processing work item $current_item. Read its spec carefully. Examine the existing codebase to understand the current state of the files and modules this spec affects. Write a structured understanding document to $understanding that includes: (1) what exists today, (2) what needs to change, (3) risks and edge cases, (4) acceptance criteria restated as testable assertions.",
        timeout=600,
        fidelity="full",
        reasoning_effort="high"
    ]

    plan [
        shape=box,
        label="Plan",
        prompt="Based on $understanding, create a detailed implementation plan. List every file to create or modify, describe the changes for each file, specify the order of changes, and identify how to verify each change. Write the plan to $plan.",
        timeout=300,
        fidelity="full",
        reasoning_effort="high"
    ]

    implement [
        shape=box,
        label="Implement",
        prompt="Execute the implementation plan in $plan. Make the code changes described. Follow existing code patterns and conventions. Record the list of modified files in $changed_files.",
        timeout=1800,
        fidelity="full",
        max_retries=0
    ]

    verify [shape=parallelogram, type="tool", label="Verify", timeout=600]

    // -- routing --
    check_result [shape=diamond, label="Verification passed?"]

    // -- failure path --
    diagnose [
        shape=box,
        label="Diagnose",
        prompt="Verification failed. Analyze the output in $verification_result. Identify the root cause of each failure. Determine whether the failures are fixable. Write the diagnosis to $diagnosis with a clear fix strategy for each fixable issue.",
        timeout=300,
        fidelity="full",
        reasoning_effort="high"
    ]

    fix [
        shape=box,
        label="Fix",
        prompt="Apply the fixes described in $diagnosis. Only modify files already in $changed_files unless the diagnosis explicitly requires touching new files. Update $changed_files if new files were modified.",
        timeout=900,
        fidelity="full",
        max_retries=5,
        retry_target="diagnose"
    ]

    // -- quarantine, package & commit --
    quarantine [shape=parallelogram, type="tool", label="Quarantine", timeout=120]
    package    [shape=parallelogram, type="tool", label="Package",    timeout=120]
    commit     [shape=parallelogram, type="tool", label="Commit",     timeout=120]

    // -- reporting --
    report [
        shape=box,
        label="Report",
        prompt="Generate the morning report. Include: (1) Executive summary: how many items succeeded, failed, have conflicts. (2) For each successful item: title, summary, files modified. (3) For each quarantined item: title, what was tried, why it failed. (4) Recommendations. Write the report to output/report.md.",
        timeout=300,
        fidelity="compact"
    ]

    // -- edges --
    start -> ingest -> triage -> next_item

    // loop: pick next work item or finish
    next_item -> understand [label="yes", condition="$has_next_item=true"]
    next_item -> report     [label="no",  condition="$has_next_item!=true"]

    // per-item pipeline
    understand -> plan -> implement -> verify -> check_result
    check_result -> package    [label="pass", condition="$verification_passed=true"]
    check_result -> diagnose   [label="fail", condition="$verification_passed!=true"]
    diagnose -> fix
    fix -> verify              [label="retry"]
    fix -> quarantine          [label="retries exhausted", condition="$retries_exhausted=true"]

    // after package, commit then loop back; quarantine skips commit
    package    -> commit -> next_item
    quarantine -> next_item

    report -> exit
}
```

### 3.2 Visual Overview

```
start ─→ ingest ─→ triage ─→ next_item ◄─────────────────┐
                                 │                         │
                          ┌──────┴──────┐                  │
                          │yes          │no                 │
                          ▼             ▼                   │
                     understand       report ─→ exit        │
                          │                                 │
                         plan                               │
                          │                                 │
                      implement                             │
                          │                                 │
                        verify                              │
                          │                                 │
                    ┌─────┴─────┐                           │
                   pass        fail                         │
                    │           │                            │
                 package    diagnose                        │
                    │           │                            │
                  commit       fix ──→ verify (retry)       │
                    │           │                            │
                    │       quarantine (if retries exhausted)│
                    └───────────┴───────────────────────────┘
```

### 3.3 Parallel Pipeline (Alternative)

A parallel pipeline variant is also available. Instead of the sequential `next_item` loop, it uses a `parallel_fanout` node that spawns one branch per work item, processes them concurrently, and joins the results via a `fan_in` node before an `integrate` stage that checks for cross-item conflicts.

The parallel pipeline is suitable for large batches of independent specs that do not share files. However, it cannot commit incrementally (all changes are applied at once) and cannot handle specs that depend on each other's output.

The sequential pipeline is the default because:
- Each item sees the cumulative state of all previously committed items
- Commits happen after each item, providing a clean git history
- Dependencies between specs are handled naturally by processing order
- It is simpler to debug and reason about

---

## 4. Stage Definitions

### 4.1 ingest

**Handler:** `tool` (custom `IngestHandler`)

**Purpose:** Read all spec files from the `specs/` directory and parse them into structured work items. Skips specs that have not changed since the last successful run (see Section 9 for incremental run details).

**Input:** The `specs/` directory containing `.md` files.

**Output:** `$work_items` -- a list of structured work items, each containing:

| Field | Type | Description |
|---|---|---|
| `id` | String | Derived from filename (e.g., `add-user-search`) |
| `title` | String | Human-readable title derived from the filename |
| `source_file` | String | Path to the original spec file |
| `content` | String | Full markdown content of the spec |

**Behavior:** This is a file I/O operation. It reads files, computes SHA-256 checksums, and compares against the manifest to determine which specs need processing. No LLM is needed. Unchanged specs are skipped. The handler also stores pending checksums in context so the commit handler can update the manifest after a successful commit.

**Failure mode:** If the `specs/` directory is empty or missing, the stage writes an empty `$work_items` list and the pipeline proceeds (resulting in an empty report).

### 4.2 triage

**Handler:** `codergen`

**Purpose:** Analyze work items, determine dependencies, and order them for sequential processing.

**Input:** `$work_items`

**Output:** `$triaged_items` -- the same list reordered so that each item builds on the results of previous items. Enriched with:

| Field | Type | Description |
|---|---|---|
| `priority` | Integer | 1 = highest priority |
| `estimated_files` | List[String] | Files this item will likely touch |
| `depends_on` | List[String] | IDs of items that should complete first |

**Behavior:** The LLM examines each spec and the codebase structure to predict which files each item will modify. Items are ordered so that foundational changes come first and dependent items come later.

**Failure mode:** If triage fails, items are processed in filename order. This is safe because the sequential pipeline handles dependencies naturally.

### 4.3 next_item

**Handler:** `tool` (custom `NextItemHandler`)

**Purpose:** Manage the sequential work item queue. Each invocation pops the next item from the queue and sets context variables for routing.

**Input:** `$work_items` (on first invocation) or the internal queue `$_work_item_queue`.

**Output:** Sets context variables:

| Variable | Value | When |
|---|---|---|
| `$current_item` | JSON object for the next work item | Queue has items |
| `$has_next_item` | `"true"` | Queue has items |
| `$has_next_item` | `"false"` | Queue is empty |

**Behavior:** On the first invocation, the handler initializes an internal queue from `$work_items`. On each subsequent invocation, it pops the next item from the queue. When an item is popped, the handler also clears per-item state (`understanding`, `plan`, `changed_files`, `verification_result`, `verification_passed`, `diagnosis`, `retries_exhausted`) to ensure a clean slate for the next work item.

The handler returns `preferred_label="yes"` when an item is available and `preferred_label="no"` when the queue is empty, which drives edge selection at the diamond node.

**Failure mode:** If the queue cannot be parsed, the handler treats it as empty and routes to report.

### 4.4 understand

**Handler:** `codergen`

**Purpose:** Deep analysis of a single spec against the current codebase.

**Input:** `$current_item` (one work item), codebase access.

**Output:** `$understanding` -- a structured document containing:
- Current state of affected files and modules
- What needs to change and why
- Risks and edge cases
- Acceptance criteria restated as testable assertions

**Behavior:** The LLM reads the spec, then examines the relevant parts of the codebase. It produces a document that bridges the gap between "what the human asked for" and "what the code currently looks like." This stage explicitly does NOT plan or implement -- it only builds understanding.

**Fidelity:** `full` -- the thread is reused through plan, implement, diagnose, and fix so the LLM retains context.

### 4.5 plan

**Handler:** `codergen`

**Purpose:** Create a concrete implementation plan from the understanding.

**Input:** `$understanding`

**Output:** `$plan` -- a structured plan containing:
- Ordered list of files to create or modify
- For each file: specific changes to make, described precisely enough to execute
- Verification steps for each change
- Estimated risk per change (low/medium/high)

**Behavior:** The LLM translates understanding into action. The plan must be specific: "Add method `validate_token()` to `auth/token.py` that checks expiry and signature" rather than "update the auth module." Vague plans produce vague implementations.

### 4.6 implement

**Handler:** `codergen`

**Purpose:** Execute the plan by writing code.

**Input:** `$plan`, codebase access.

**Output:** Modified files on disk. `$changed_files` -- list of all files created or modified.

**Behavior:** The LLM follows the plan step by step, making changes to the codebase. It uses the coding agent's tools (file read, file write, shell commands) to implement each step. It follows existing code conventions in the repository. If a `CLAUDE.md` or `AGENTS.md` file is present, the agent reads it for project-specific coding guidance.

**Timeout:** 1800s (30 minutes). This is the longest-running stage. Implementation of complex features needs room.

**Retries:** 0 at this stage. If implementation itself fails (LLM error, timeout), the whole item goes to diagnose/fix rather than re-implementing from scratch.

### 4.7 verify

**Handler:** `tool` (custom `VerifyHandler`)

**Purpose:** Run automated checks against the changes.

**Input:** `$changed_files`

**Output:** `$verification_result` containing full command output. `$verification_passed` set to `"true"` or `"false"`.

**Behavior:** Executes the project's test suite, linter, type checker, and build system as configured in `factory-config.json`. These are concrete shell commands, not LLM tasks. Each command runs with the configured `verify_timeout`. The handler always returns SUCCESS (even on verification failure) so the pipeline continues to the routing diamond.

### 4.8 diagnose

**Handler:** `codergen`

**Purpose:** Analyze why verification failed and produce a fix strategy.

**Input:** `$verification_result`, `$changed_files`, `$plan`, `$understanding`

**Output:** `$diagnosis` containing:
- Root cause for each failure
- Classification: fixable (implementation bug) vs. not fixable (spec issue, environment issue)
- Fix strategy for each fixable issue

**Behavior:** The LLM reads test failures, linter errors, and build errors, then traces them back to specific changes. It determines whether the factory can fix the issue or whether human intervention is needed.

### 4.9 fix

**Handler:** `codergen`

**Purpose:** Apply fixes based on the diagnosis.

**Input:** `$diagnosis`, `$changed_files`

**Output:** Updated files on disk. Updated `$changed_files`.

**Behavior:** The LLM applies the fixes described in the diagnosis. After fixing, control returns to verify to re-check. This cycle repeats up to `max_retries` times (default: 5).

**Retry target:** `diagnose` -- when fix exhausts its retries, control passes to quarantine via the `$retries_exhausted` condition.

### 4.10 quarantine

**Handler:** `tool` (custom `QuarantineHandler`)

**Purpose:** Preserve all state for a failed work item and mark it for human attention.

**Input:** All context for the current work item.

**Output:** Work item directory under `output/work-items/<item-id>/` containing:
- `status.json` with `status: "QUARANTINED"` and failure reason
- Copy of understanding, plan, diagnosis, and verification result

**Behavior:** File I/O only. Copies artifacts to the output directory. Returns SUCCESS so the pipeline continues to the next work item. Does not commit anything to git.

### 4.11 package

**Handler:** `tool` (custom `PackageHandler`)

**Purpose:** Package successful results for human review.

**Input:** `$changed_files`, `$verification_result`, all context.

**Output:** Work item directory under `output/work-items/<item-id>/` containing:
- `status.json` with `status: "SUCCESS"`
- `diff.patch` -- all changes as a unified diff
- Copy of understanding, plan, and verification result

**Behavior:** Generates a patch file from the changed files (via `git diff --cached`), copies artifacts to the output directory.

### 4.12 commit

**Handler:** `tool` (custom `CommitHandler`)

**Purpose:** Commit the current work item's changes to the local git repository.

**Input:** The work item's changed files (staged via `git add -A`).

**Output:** A git commit with the work item's title as the commit message.

**Behavior:** Stages all changes, checks if there is anything to commit, and creates a commit. After a successful commit, updates the spec manifest (Section 9) so the spec is skipped on the next run.

The commit message uses the format:
```
<item title>

Work item: <item-id>
```

If the project has a `CLAUDE.md` specifying a commit message format, the implement stage should follow that format. The commit handler provides a fallback format.

**Failure mode:** If `git commit` fails (e.g., no git repo), the handler returns FAIL. The item's code changes are still on disk but not committed.

### 4.13 report

**Handler:** `codergen`

**Purpose:** Generate the morning briefing.

**Input:** All context: `$work_items`, per-item results, commit history.

**Output:** `output/report.md` containing:

1. **Executive summary:** Total items processed, succeeded, quarantined.
2. **Successful items:** For each -- title, summary of changes, files modified.
3. **Quarantined items:** For each -- title, what was tried, why it failed, recommended next steps.
4. **Recommendations:** Specs that should be revised, items to re-run after fixes, process improvements noticed.

The report is the primary artifact humans interact with. It should be concise, actionable, and well-structured.

---

## 5. Directory Structure

### 5.1 Project Layout

```
project/
  specs/                             # INPUT: human-written specifications
    01-foundation.md
    02-feature-auth.md
    03-bugfix-race-condition.md
  output/                            # OUTPUT: factory-produced artifacts
    report.md
    .factory/
      manifest.json                  # Spec checksums for incremental runs
    work-items/
      01-foundation/
        status.json
        understanding.md
        plan.md
        diff.patch
        verification_result.md
      ...
  factory-config.json                # Project-specific configuration
  CLAUDE.md                          # Optional: coding style / commit conventions
```

### 5.2 Spec File Format

Each spec file in `specs/` follows this structure:

```markdown
# Title

## Goal

What this work item should achieve.

## Requirements

- Requirement 1
- Requirement 2

## Constraints

- Do not modify X
- Follow pattern Y

## Acceptance Criteria

- [ ] Criterion 1
- [ ] Criterion 2

## Context

Any background information, links to related specs, prior decisions.
```

All sections are optional but recommended. The factory degrades gracefully with missing sections -- it just has less to work with.

### 5.3 Spec Ordering

Spec filenames determine default processing order (alphabetical). Use numeric prefixes to express dependencies:

```
specs/
  01-network-api.md        # Foundation: processed first
  02-client-state.md       # Depends on network API
  03-cli-interface.md      # Depends on client state machine
  04-integration-tests.md  # Tests everything
```

The triage stage may reorder items based on dependency analysis, but numeric prefixes provide a reliable fallback.

---

## 6. Context and Artifacts

### 6.1 Context Variables

The pipeline passes data between stages using Attractor's context dictionary. These are the key variables:

| Variable | Set by | Used by | Description |
|---|---|---|---|
| `$work_items` | ingest | triage, next_item | List of parsed work items (JSON) |
| `$_work_item_queue` | next_item | next_item | Internal queue (JSON array) |
| `$current_item` | next_item | understand, plan, implement | The work item for this iteration (JSON) |
| `$has_next_item` | next_item | edge routing | `"true"` or `"false"` |
| `$understanding` | understand | plan, diagnose | Structured analysis of the spec |
| `$plan` | plan | implement, diagnose | Implementation plan |
| `$changed_files` | implement, fix | verify, package | List of modified files |
| `$verification_result` | verify | check_result, diagnose, package | Test/lint/build output |
| `$verification_passed` | verify | check_result edges | `"true"` or `"false"` |
| `$diagnosis` | diagnose | fix | Root cause analysis and fix strategy |
| `$retries_exhausted` | engine | fix edges | Set to `"true"` when fix hits max_retries |
| `$pending_checksums` | ingest | commit | SHA-256 checksums for manifest update |

### 6.2 Thread Fidelity

The understand, plan, implement, diagnose, and fix stages share a single LLM thread (`fidelity="full"`). This means the LLM retains full context of what it understood, planned, implemented, and diagnosed across the entire lifecycle of a work item.

The triage and report stages use `fidelity="compact"` because they operate on aggregated information, not on a single thread of work.

### 6.3 Per-Item State Reset

When `next_item` pops a new work item, it clears all per-item context variables: `understanding`, `plan`, `changed_files`, `verification_result`, `verification_passed`, `diagnosis`, `retries_exhausted`. This ensures each work item starts with a clean slate while the cumulative codebase state (from previous commits) is preserved on disk.

---

## 7. Error Handling and Robustness

### 7.1 Per-Stage Failure Modes

| Stage | On failure | Rationale |
|---|---|---|
| ingest | Write empty `$work_items`, continue | Empty factory run is safe; report will say "nothing to process" |
| triage | Default to filename order | Processing order is a convenience, not a requirement |
| next_item | Route to report | If queue is unparseable, end gracefully |
| understand | Retry up to `default_max_retries` | Understanding is foundational; worth retrying |
| plan | Retry up to `default_max_retries` | Planning is critical; worth retrying |
| implement | Proceed to verify (which will fail) then diagnose/fix | Let the fix loop handle it |
| verify | Report failure, proceed to diagnose | Verification failure is expected and handled |
| diagnose | Quarantine the item | If we can't even diagnose, humans need to look at it |
| fix | After `max_retries`, quarantine | Exhausted all automated options |
| quarantine | Log error, continue to next item | Quarantine itself is a best-effort save |
| package | Log error, proceed to commit | Package artifacts are nice-to-have |
| commit | Log error, proceed to next item | The changes remain on disk even without a commit |
| report | Write minimal report from context | Even a partial report is better than none |

### 7.2 Robustness Principles

- **Never halt on a single item.** The sequential loop isolates items. One item's failure triggers quarantine, then the loop continues to the next item.
- **Preserve all state on failure.** Quarantined items include all artifacts (understanding, plan, diagnosis, verification output) so humans can see what was tried.
- **Degrade gracefully.** If a stage cannot produce its full output, it produces a partial output with warnings rather than failing entirely.
- **Checkpoint after every node.** Attractor's checkpoint mechanism means a factory crash can be resumed from the last completed node, not restarted from scratch.
- **Token budget enforcement.** The factory backend tracks cumulative token usage across all LLM calls and raises `TokenLimitExceeded` when the budget is exhausted, preventing runaway loops from consuming unlimited tokens (Section 11).

---

## 8. Configuration

### 8.1 Project-Specific Configuration

The factory needs to know project-specific details that vary between codebases. These are provided in a `factory-config.json` file:

```json
{
  "specs_dir": "specs/",
  "output_dir": "output/",
  "provider": "anthropic",
  "model": "claude-sonnet-4-5",
  "verify": {
    "test_command": "pytest -x -q",
    "lint_command": "ruff check .",
    "typecheck_command": "mypy --strict src/",
    "build_command": ""
  },
  "limits": {
    "max_retries": 5,
    "implement_timeout": 1800,
    "verify_timeout": 600,
    "total_timeout": 28800,
    "max_tokens": 2000000
  }
}
```

### 8.2 Configuration Fields

| Field | Type | Default | Description |
|---|---|---|---|
| `specs_dir` | String | `"specs"` | Directory containing spec files |
| `output_dir` | String | `"output"` | Directory for factory output artifacts |
| `provider` | String | `"anthropic"` | LLM provider: `"anthropic"`, `"vertex"`, `"openai"`, `"gemini"` |
| `model` | String | `""` | LLM model identifier (e.g., `"claude-sonnet-4-5"`, `"claude-opus-4-6"`) |
| `dotfile` | String | `"pipelines/dark_factory_sequential.dot"` | Path to the pipeline DOT file. Falls back to a built-in default if the file does not exist. |

### 8.3 Verification Commands

| Field | Type | Default | Description |
|---|---|---|---|
| `verify.test_command` | String | `"python -m pytest"` | Command to run tests |
| `verify.lint_command` | String | `""` | Command to run linter |
| `verify.typecheck_command` | String | `""` | Command to run type checker |
| `verify.build_command` | String | `""` | Command to run build |

Empty commands are skipped. If no commands are configured, verification auto-passes.

### 8.4 Resource Limits

| Field | Default | Description |
|---|---|---|
| `limits.max_retries` | 3 | Max verify→diagnose→fix cycles per work item |
| `limits.implement_timeout` | 300 | Seconds before the implement stage is killed |
| `limits.verify_timeout` | 120 | Seconds before each verify command is killed |
| `limits.total_timeout` | 1800 | Seconds before the entire factory run is killed |
| `limits.max_tokens` | 0 | Total LLM token budget (input + output) for the run. 0 = unlimited. |

### 8.5 LLM Provider Configuration

The `provider` field selects the LLM provider. Provider-specific configuration is supplied via environment variables:

**Anthropic (direct API):**
```bash
export ANTHROPIC_API_KEY=sk-ant-...
```

**Vertex AI (Claude via Google Cloud):**
```bash
# Option 1: Service account key
export GOOGLE_APPLICATION_CREDENTIALS=/path/to/service-account-key.json

# Option 2: Application Default Credentials (from gcloud auth application-default login)
# Automatically detected at ~/.config/gcloud/application_default_credentials.json

# Required for Vertex:
export ANTHROPIC_VERTEX_PROJECT_ID=my-project
export CLOUD_ML_REGION=us-east5
```

**OpenAI:**
```bash
export OPENAI_API_KEY=sk-...
```

**Gemini:**
```bash
export GEMINI_API_KEY=...
```

### 8.6 Model Stylesheet

Use Attractor's model stylesheet to configure LLM behavior per stage:

```
.heavy { llm_model: "claude-opus-4-6"; reasoning_effort: "high"; }
.light { llm_model: "claude-sonnet-4-5"; reasoning_effort: "medium"; }
```

Assign classes in the DOT file to control which stages get expensive models (understand, plan, implement) vs. lighter models (triage, report).

---

## 9. Incremental Runs

### 9.1 Manifest

The factory tracks which specs have been successfully processed using a SHA-256 manifest stored at `output/.factory/manifest.json`. The manifest maps spec IDs to their file checksums:

```json
{
  "01-network-api": "a1b2c3d4...",
  "02-client-state": "e5f6a7b8..."
}
```

### 9.2 Skip Logic

On each run, the `ingest` handler computes the SHA-256 checksum of each spec file and compares it against the manifest:

- **Unchanged spec** → skipped (already committed in a previous run)
- **Revised spec** → re-processed; the factory sees the existing code and implements the delta
- **New spec** → processed normally
- **Deleted spec** → ignored (previous commits remain in git history)
- **Quarantined spec** → retried on next run (not recorded in manifest until it succeeds)

### 9.3 Manifest Update

The manifest is updated by the `commit` handler, not the `ingest` handler. This ensures a spec is only marked as processed after its changes have been successfully committed. If the factory is interrupted or a spec is quarantined, the manifest is not updated and the spec will be retried on the next run.

### 9.4 Force Re-Run

To force a full re-run, delete the manifest:

```bash
rm output/.factory/manifest.json
```

---

## 10. Container Execution

### 10.1 Why Containers

The factory executes LLM-generated code. Running it in a sandbox is strongly recommended to prevent accidental damage to the host system.

### 10.2 Container Script

A `run-factory.sh` script builds and runs a Podman container automatically:

```bash
cd /path/to/your-project
ANTHROPIC_API_KEY=sk-ant-... /path/to/software-factory/scripts/run-factory.sh
```

The script:
1. Auto-detects the project type from manifest files
2. Builds a container with the appropriate toolchain
3. Mounts the project directory into the container
4. Passes through API keys and credentials
5. Runs `factory run` inside the container

### 10.3 Project Type Auto-Detection

| Manifest File | Detected Type | Toolchain |
|---|---|---|
| `Cargo.toml` | Rust | rustup + cargo |
| `pyproject.toml` or `setup.py` | Python | Python 3 + pip |
| `go.mod` | Go | Go toolchain |
| `CMakeLists.txt` or `Makefile` | C/C++ | gcc/g++ + cmake + make |

Override with `--preset`:

```bash
/path/to/software-factory/scripts/run-factory.sh --preset rust
```

### 10.4 Custom Container Image

For projects that need specific dependencies, create a `Containerfile.factory` in the project root:

```dockerfile
FROM software-factory-base

RUN dnf install -y gcc dnsmasq iproute && dnf clean all
RUN curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y
ENV PATH="/root/.cargo/bin:${PATH}"
```

The script uses this instead of a preset when it exists.

### 10.5 Credential Passthrough

The container script passes through API credentials:

- **Direct API keys:** Environment variables like `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `GEMINI_API_KEY` are passed through.
- **Service account keys:** `GOOGLE_APPLICATION_CREDENTIALS` is mounted read-only at `/run/secrets/gcloud-key.json`.
- **Application Default Credentials:** If no service account key is set, the script checks for ADC at `~/.config/gcloud/application_default_credentials.json` and mounts it.
- **Vertex AI variables:** `ANTHROPIC_VERTEX_PROJECT_ID`, `CLOUD_ML_REGION`, `GOOGLE_CLOUD_PROJECT`, `GOOGLE_CLOUD_LOCATION` are passed through.

### 10.6 Built-In Pipeline Fallback

Inside the container, the DOT file path configured in `factory-config.json` may not exist. The factory embeds the default sequential pipeline as a constant in the source code and falls back to it when the configured dotfile is not found on disk.

---

## 11. Token Budget

### 11.1 Problem

Without a token budget, a bug in the pipeline (such as an infinite loop or a stuck diagnose/fix cycle) can consume unlimited tokens overnight, resulting in a large and unexpected bill.

### 11.2 Implementation

The factory backend (`FactoryBackend`) tracks cumulative token usage (input + output) across all LLM calls in a single run. Before each LLM call, it checks whether the cumulative usage has reached the configured `max_tokens` limit. If so, it raises `TokenLimitExceeded`, which terminates the pipeline.

```
Before each LLM call:
    IF max_tokens > 0 AND total_tokens >= max_tokens:
        RAISE TokenLimitExceeded

After each LLM call:
    total_input_tokens  += usage.input_tokens
    total_output_tokens += usage.output_tokens
    LOG token usage (node, input, output, cumulative, limit)
```

### 11.3 Recommended Limits

| Project Size | Recommended `max_tokens` | Rationale |
|---|---|---|
| Small (1-3 specs) | 2,000,000 | Typical runs use 200K-500K tokens |
| Medium (4-10 specs) | 5,000,000 | More specs, more context |
| Large (10+ specs) | 10,000,000 | Complex multi-spec runs |
| Unlimited | 0 | No limit (use with caution) |

Setting `max_tokens: 0` disables the budget entirely. This is the default for backwards compatibility but is not recommended for unattended runs.

---

## 12. Definition of Done

An implementation of this pipeline spec is complete when:

1. **Ingestion works.** Placing `.md` files in `specs/` and running the factory produces `$work_items` with correct structure.
2. **Sequential processing works.** Work items are processed one at a time in order. Each item goes through understand → plan → implement → verify.
3. **The verify/fix loop works.** A deliberately broken implementation triggers diagnose, fix, and re-verify.
4. **Quarantine works.** An unfixable item is quarantined after `max_retries` with all state preserved. The pipeline continues to the next item.
5. **Commit works.** Successful items are committed to git with a descriptive message. The commit contains only that item's changes.
6. **Incremental runs work.** Running the factory twice with unchanged specs skips already-processed specs on the second run. Modifying a spec causes it to be re-processed.
7. **The report is generated.** `output/report.md` contains all sections described in Section 4.13.
8. **The pipeline runs unattended.** No prompts, no human gates, no interactive input. Start it and walk away.
9. **The pipeline survives errors.** Kill an LLM call mid-response, corrupt a spec file, provide a spec for a nonexistent module -- the factory continues and reports what happened.
10. **Checkpoint/resume works.** Kill the factory process, restart it, and it resumes from the last checkpoint.
11. **Token budget works.** Setting `max_tokens` to a low value causes the pipeline to stop with `TokenLimitExceeded` rather than running indefinitely.
12. **Container execution works.** The factory runs inside a Podman container with the project mounted, appropriate toolchain installed, and API credentials passed through.
