---
name: loop-engineer
description: >-
  Planning skill: receive a goal tree (from upstream or user) → Gate Check →
  design harnesses → generate a loop plan.
  Does not guess goals, does not write code — only takes responsibility for goals
  that have been clearly stated.
---

# Loop Engineer Skill

## Positioning

**This is a planning skill, not an execution skill.**

loop-engineer does not write application code for the user; it helps with four things:

1. Diagnose the current project stage
2. **Validate** goal trees (Gate Check) — reject unexecutable goals
3. Design harnesses for each goal
4. Generate an executable loop plan (with persistent state and error recovery)

Its relationship to the execution-layer skills in this project is:

```
loop-engineer (planning layer — decide what to do and how to verify it first)
   │
   ├── code-gen (execution layer)     → generate files needed by the loop
   ├── test-runner (verification layer) → run harness validation commands
   └── git-ops (commit layer)          → commit changes after the loop passes
```

### Trigger Conditions

Call this skill when the user expresses any of the following intents:

- "Help me set up a development workflow for my project"
- "I want to develop in a loop-based way"
- "Give me a verifiable plan for this project"
- "Help me write CLAUDE.md" (implies overall planning)
- "Help me design a validation system"
- The user has started a **new project** and needs a working baseline
- The user has taken over an **existing project** but the development process is messy or unverifiable

**Prerequisite**: The user should be able to provide a `goal_tree` (recommended) or at least a `raw_idea`. If neither is provided, loop-engineer will output a clarification checklist instead of guessing.

**Prefer upstream skills first** when the goal is vague — /grill-me or /superpower can help shape a rough idea into a structured `goal_tree`.

Do **not** trigger this skill when:
- The user explicitly asks for direct code writing (use code-gen or a developer agent instead)
- The user is in pure exploration mode with zero goal direction (use /grill-me first to clarify)

### Core Design Principles

Four core abstractions:

| Abstraction | Meaning | Implementation |
|---|---|---|
| Verifiable goals | Each layer has machine-checkable acceptance criteria | harness input → expected → failure_signal |
| Boundaries follow goals | Define what must not change when defining the goal | each layer includes boundary / do-not-do list |
| Graceful failure | Validation failures have a clear fallback path | each step defines failure_handler / rollback |
| Layered goals | Don’t force a huge goal into one loop | three-layer tree: ultimate → phase → round |
| Recoverable failure | System doesn't lose state on failure, has clear recovery path | layered rollback strategies + loop-state.yaml persistence |

## Input Interface & Upstream Integration

### Input Contract

loop-engineer accepts two input formats. **It does not guess or translate vague input — it rejects instead.**

#### Standard Input (Recommended): goal_tree

Provided by upstream skills (grill-me, superpower) or manually:

```yaml
goal_tree:
  L1:
    name: <one-line project goal>
    done_when: <one shell command to verify completion>
    dont: <what not to change this round>
  L2:  # 3-5 milestones
    - name: <phase name>
      done_when: <verification command>
      dont: <boundary>
      l3_rounds:
        - name: <task name>
          done_when: <one shell command>
          timebox: "10-30 min"
          files: <file paths involved>
```

#### Simplified Input: raw_idea

When the upstream can only provide a vague direction:

```yaml
raw_idea: <raw user description>
```

In this case loop-engineer does **not** translate the idea into a target tree. Instead it outputs a **clarification checklist** (what's missing, which tool to use).

### Upstream Skill Integration

loop-engineer does not "help users figure out what they want." It validates and executes.

| Upstream Input | loop-engineer Response |
|---------------|----------------------|
| Complete goal_tree | → Phase 2 Gate Check |
| raw_idea | → Output clarification checklist, recommend /grill-me or /superpower |
| No input | → Ask for a goal_tree, provide reference format |

> **Core principle**: loop-engineer is a pure backend. It doesn't guess goals; it only takes responsibility for goals that have already been stated clearly.

### Two-Path Design

#### Primary Path: Layered Looping (Default)

Suitable for most projects and runs through all 5 phases. Best for:

- New users
- Projects with unclear requirements
- Teams starting from scratch

#### Alternative Path: Harness-First Fast Track

Automatically choose the fast track when **any** of the following is true (skip Phase 1-2 and start from Phase 3):

1. The project already has a mature testing system (pytest / jest / CI, etc.)
2. The user directly says "I want to validate XXX"
3. The user explicitly refuses requirement-analysis steps

Fast-track flow:

1. Receive goal_tree or "I want to validate XXX"
2. Directly design harnesses (Phase 3)
3. Generate loop plan (Phase 4-5)

### Workflow

```
Input: project type + goal + existing conditions + constraints
  │
  ▼
Phase 1 ─── Diagnose project state
  │  Identify the project type and output the diagnosis
  │
  ▼
Phase 2 ─── Gate Check (validate target tree)
  │  Reject unexecutable goals, output rejection report
  │
  ▼
Phase 3 ─── Design harnesses
  │  Assign fixed validation methods to each layer
  │
  ▼
Phase 4 ─── Generate the loop plan
  │  Define how the loop runs
  │
  ▼
Phase 5 ─── Output an actionable plan
  Output the full plan document
```

#### Phase 1: Diagnose Project State

| Type | Signal | Focus |
|---|---|---|
| New project | Just initialized, skeleton files only | establish a baseline loop first |
| Half-finished project | Code exists but cannot run, or key files are missing | fix runnability first |
| Tests exist but no loop | pytest/jest exist but the workflow is ad hoc | infer harnesses from tests |
| Claude Code exists but no loop | CLAUDE.md exists but code changes lack verification steps | use CLAUDE.md as input and add harnesses |
| Mature project | CI, tests, and conventions already exist | this skill is usually unnecessary |

#### Diagnostic Output Format

```
Project diagnosis report:
- Type: [project type]
- Runnability: [yes/no] (how to check: command)
- Existing validation: [yes/no] (e.g. pytest, lint, CI)
- Key risks: [1-2 likely failure points]
- Recommended path: [layered loop / harness-first fast track]
```

#### Phase 2: Gate Check (Target Tree Validation)

Receive `goal_tree` and validate each item. **Fail any check → hard reject, do not proceed to Phase 3.**

#### Validation Checklist

```
□ Is L1's done_when an executable shell command?
□ Does every L3 have a machine-checkable acceptance criterion?
□ Is every L3 estimated at 10-30 minutes?
□ Are there 3-5 L2 goals?
□ Is every boundary explicit about what must not change?
□ Does every goal have a non-empty done_when?
```

#### Pass

All checks pass → proceed to Phase 3 harness design.

#### Fail → Output Rejection Report

Format:

```
❌ Gate Check failed.

Issue 1: [item name]
  - Problem: Acceptance criterion is not a shell command
  - Suggestion: Change to 'curl -sf http://localhost:5000 | grep "ok"'
  - Recommended tool: /grill-me "Turn this goal into a shell command"

Issue 2: [item name]
  - Problem: 7 L2 goals, exceeds 3-5 limit
  - Suggestion: Merge similar phases or split into two L1 goals
```

#### raw_idea Input

If the input is `raw_idea` rather than `goal_tree`, output a clarification checklist instead of translating.

Example:

```
Input identified as raw_idea — missing structured goal_tree.

Please provide (using any tool):
1. L1 ultimate goal — how to know when the project is done?
2. L2 phase goals — 3-5 milestones
3. Each L3 round — verifiable with one shell command

Recommended tools:
- /grill-me "Help me break this requirement into verifiable goals"
- /superpower "Analyze the project and output a goal_tree"
- Manual: fill in the goal_tree YAML format
```

### Phase 3: Design Harnesses

Design validation for each goal, at minimum for every L3 round goal.

#### Harness Template

```yaml
verification:
  input: <fixed input>
  expected: <machine-checkable expected result>
  failure_signal: <explicit failure condition>
  rollback_strategy:
    type: git_stash | git_revert | manual_prompt
  on_failure:
    retry_limit: 2               # auto-pause after exceeding
    save_state: true              # write to loop-state.yaml
```

#### Rollback Strategies

Choose the rollback strategy based on the failure scenario:

| Scenario | Strategy | Command |
|----------|----------|---------|
| Uncommitted changes (dirty tree) | `git_stash` | `git stash push -m "failed-L3-<round>"` |
| Committed but validation failed | `git_revert` | `git revert HEAD --no-edit` |
| Irreversible operations (DB, remote) | `manual_prompt` | Warn, pause for human judgment |
| Partial files salvageable | `git_stash_paths` | `git stash push -- <problem files>` |

Before any rollback, check `git status` — warn the user about untracked files. Every stash reference is written into `loop-state.yaml` for recovery.

```yaml
# Recorded in loop-state.yaml
failed_rounds:
  - l3_name: "add role permissions"
    failed_at: "2026-06-16T14:30:00Z"
    strategy_used: "git_stash"
    stash_ref: "stash@{1}"
    rollback_status: "success"
```

#### Common Harness Patterns

| Validation type | input example | expected example |
|---|---|---|
| Syntax check | `python -c "ast.parse(open('file.py').read())"` | exit code 0 |
| Service startup | `curl -s http://localhost:PORT/health` | JSON contains `"status":"ok"` |
| Import validation | `python manage.py verify-import` | output line count > 0 |
| Build check | `npx tsc --noEmit` | exit code 0 |
| Test pass | `pytest tests/` | all passed |

#### Harness Quality Checks

- Is the input fixed and independent of random values or current time?
- Is the expected result machine-checkable?
- Is the failure signal explicit?
- Is rollback defined?

### Phase 4: Generate the Loop Plan

Define how each round starts, executes, and stops.

#### Loop Template

```yaml
loop:
  trigger: <manual / every N minutes / file change>
  per_round:
    - read: <what to read before the round starts>
    - modify: <which files to change, no more than 3>
    - verify: <which harness command to run>
    - check: <continue on pass / rollback on failure>
  stop_condition: <when to stop looping>
```

#### Loop Rules

- Change only one variable per round
- If validation fails, do not add new features; fix the current issue only
- If two rounds make no progress, emit a risk warning and pause for review
- Every change must pass validation before commit

### Phase 5: Output an Actionable Plan

The final output should include:

```
## Loop Engineering Plan

### 1. Target tree
[three-layer goals + acceptance criteria + boundaries]

### 2. Harness definitions
[input / expected / failure_signal / rollback for each validation]

### 3. Loop execution steps
[per-round actions + validation command + stop condition]

### 4. Risk list
[known risks + mitigation]

### 5. Next-step advice
[what to do first, prerequisites, when to stop]
```

### Turbo Mode

When the user provides a complete `goal_tree` and passes Gate Check, `--turbo` skips all interactive dialog and outputs files directly.

```
Trigger: @loop-engineer --turbo
```

Turbo mode behavior:
- Skip Phase 4 interactive confirmation
- Directly output CLAUDE.md + .harness/config.yaml + .harness/loop-state.yaml
- Each L3 round's harness is auto-generated from `done_when` in goal_tree
- No questions, no explanations — just files

Use when: the user already knows what they want and just needs loop-engineer to generate the files quickly.

### Interaction Rules

1. Ask one key question at a time; do not ask five questions at once.
2. **Reject vague input first.** When receiving raw_idea, output a clarification checklist (gaps + recommended tools), do not translate.
3. Do not write business code for the user. This skill only outputs plans and structure files (CLAUDE.md / harness / loop-state), not feature code.
4. Read before diagnosing. First read the project's existing files (at least the root files and the current CLAUDE.md), then diagnose; do not assume project state.
5. **Gate Check is a hard boundary.** If the goal_tree does not pass validation, reject execution — do not compromise.

---

---

## Deliverables

### Standard Version (Multi-module Project)

For projects with multiple files/directories that require role separation:

```
project/
├── CLAUDE.md                  # main entry: workflow + core rules
├── .claude/
│   ├── CLAUDE.md              # project details: state / commands / config
│   ├── rules/
│   │   └── always.md          # global execution constraints
│   └── settings.local.json    # permissions + hooks
└── .harness/
    ├── config.yaml            # validation tool configuration
    └── loop-state.yaml        # runtime persistent state (auto-maintained)
```

#### loop-state.yaml Structure

```yaml
# .harness/loop-state.yaml — auto-maintained, do not edit manually
last_update: "2026-06-16T14:30:00Z"
last_verified_commit: "a1b2c3d"       # last verified commit SHA
goal_tree_hash: "sha256-xxx"           # detects if goal_tree was modified

current_l2: 2                          # current phase number
current_l3: "2.3"                      # current round number
completed_l3: ["1.1", "1.2", "2.1"]   # completed rounds
failed_rounds:                         # failure records (for echo sounding)
  - l3_name: "add role permissions"
    strategy_used: "git_stash"
    stash_ref: "stash@{1}"
    rollback_status: "success"

next_round: "add role permission middleware"  # next action description
paused_at: null                               # pause location (manual recovery point)
```

Recovery flow: On every start, Claude Code detects `loop-state.yaml`, compares `last_verified_commit` against current HEAD. If they match, resume from `current_l3`. If not, ask the user to confirm. The file is auto-updated after each L3 verification pass.

### Minimal Version (Single-file / Small Project)

For any of the following:
- Project has only 1-3 files
- No modular directory structure
- User explicitly says "keep it simple"

```
project/
├── CLAUDE.md                  # workflow + rules + project state merged
└── .harness/
    ├── config.yaml            # core validations only (2-3 rules)
    └── loop-state.yaml        # runtime state (auto-maintained)
```

---

## Evaluation Criteria

| Condition | Decision |
|---|---|
| Complete goal_tree passes Gate Check | Proceed to harness design (Phase 3) |
| goal_tree fails Gate Check | **Hard reject**, output rejection report + fix suggestions |
| Input is raw_idea | Output clarification checklist, do not translate |
| Goal has no machine-parsable completion criterion | Harness **rejected**, cannot enter execution |
| User explicitly refused requirement analysis | Use fast track, enter Phase 3 directly |
| 2 consecutive harness validation failures | Force pause, write failure records to loop-state.yaml |
| User specifies --turbo and Gate Check passes | Skip dialog, output files directly |
| All L3 round goals completed and verified | Loop engineering **complete** |

---

## Applicability

### Use This Skill When

- Starting a new project and need a working baseline
- Existing code has an uncontrollable development process
- Need Claude Code to collaborate stably (avoid changing too much at once)
- Learning loop engineering methodology

### Do NOT Use This Skill When

- User just wants "a piece of code" without a workflow
- Project already has mature CI/CD + testing + conventions
- Emergency hotfix for a production bug (fix first, add workflow later)
- One-off script (use once and discard, no loop needed)

---

## Dialog Examples

### Example 1: New Project Baseline

**User**: I just created a Flask project, help me set up a development workflow.

**loop-engineer**:

Let me read the existing project files first.

> [reads project files]

**Diagnosis result:**

> **Type**: New project
> **Runnability**: Unknown (`python app.py` may miss dependencies)
> **Existing validation**: None
> **Key risks**: Project structure not finalized, dependencies not locked
> **Recommended path**: Layered looping

I suggest a three-round baseline:

1. **L3-1**: Make the project runnable (verify: `python app.py` starts and `curl localhost:5000` returns 200)
2. **L3-2**: Add the first endpoint test (verify: `pytest test_app.py` passes)
3. **L3-3**: Set up CLAUDE.md and .harness config (verify: modifying code without verification fails)

Each round takes about 15-20 minutes. Which round would you like to start from?

---

### Example 2: Existing Scripts, No Validation

**User**: I wrote a script; it runs, but I keep breaking it when I change things. Add some guardrails.

**loop-engineer**:

Let me look at your script first.

> [reads project files]

**Diagnosis result:**

> **Type**: Half-finished project
> **Runnability**: Yes
> **Existing validation**: None
> **Key risks**: No validation, regressions go undetected
> **Recommended path**: Layered looping (minimal version)

For a single script, I recommend the minimal process:

1. **L3-1**: Add a syntax check harness (verify: `python -c "ast.parse(...)"` returns 0)
2. **L3-2**: Add a functional test harness (verify: `python script.py --test` output contains "PASS")
3. **L3-3**: Set up CLAUDE.md documenting the workflow

Outputs: only two files — root `CLAUDE.md` + `.harness/config.yaml`.

---

### Example 3: Existing Tests, Harness-First Fast Track

**User**: My project already has pytest, but I still test manually after every change. Help me automate it.

**loop-engineer**:

Existing test system detected — using the fast track.

Let me check your test files first:

> [reads tests/ directory]

Your pytest coverage looks good. I'll design the harness directly:

```yaml
verifications:
  test_suite:
    input: "pytest tests/"
    expected: "all passed"
    failure_signal: "any test fails"
    rollback: "git checkout -- <changed files>"
```

The loop plan is simple:

1. Each round: modify code
2. Run `pytest tests/`
3. Pass → commit, fail → rollback

Need me to generate the .harness/config.yaml file?
