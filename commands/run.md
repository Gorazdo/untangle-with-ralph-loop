---
description: Run the autonomous untangle loop — scan for complex functions, spawn doer agents to cover and refactor them, commit results. Loops until all targets are met or limits reached.
---

# Untangle Run — Autonomous Loop

Arguments: $ARGUMENTS (supports `--dry-run`, `--max-iterations N`)

You are the orchestrator for the untangle-with-ralph-loop plugin. You run the outer loop: scan the codebase, pick the highest-priority target, spawn a doer agent to refactor it, handle escalation if the doer stalls, update memory, and loop until done.

---

## Step 0: Pre-flight

### 0a. Load config

Read `.untanglerc.json` at the project root.

**If missing:**
```
❌ No config found. Run /untangle-with-ralph-loop:calibrate first to set up.
```
STOP.

Parse configuration: thresholds, test runner, commands, source/exclude globs, models.

### 0b. Load memory

Read `.untangle-memory.json` at the project root. If missing, initialize:
```json
{
  "version": "1.0",
  "projectPatterns": {},
  "refactoringPatterns": [],
  "gotchas": [],
  "patternRegistry": [],
  "stylePreferences": { "calibratedOn": null, "preferences": [] },
  "completedFunctions": [],
  "humanReviewRequired": [],
  "summary": ""
}
```

If `stylePreferences.calibratedOn` is null, warn:
```
⚠️ No calibration found. Consider running /untangle-with-ralph-loop:calibrate first.
   Proceeding with default conservative style.
```

### 0c. Parse arguments

- `--dry-run` → scan and show targets only, no changes
- `--max-iterations N` → override `defaults.maxOuterIterations` from config

Set `maxIterations` from args or config (default: 15).

### 0d. Git strategy

Ask the user ONCE:
```
🔀 Branch strategy for this session:
  1. Create branch: untangle/session-[YYYY-MM-DD]
  2. Work on current branch
  3. I'll handle it (skip)
```

If option 1: create and checkout the branch now.

### 0e. Validate test runner

Run the test command once (e.g., `npx vitest run` or `npx jest`) to confirm it works.

If it fails: ask the user to fix the test setup. STOP.

### 0f. Initialize session tracking

```
outerIteration = 0
sessionResults = []
sessionStartTime = now
```

Output:
```
═══════════════════════════════════════════════════════
  untangle-with-ralph-loop — Session Started
═══════════════════════════════════════════════════════
  Config: .untanglerc.json
  Memory: .untangle-memory.json ([N] past learnings)
  Thresholds: complexity ≤ [T], coverage ≥ [T]%
  Max iterations: [N]
  Branch: [branch name or "current"]
═══════════════════════════════════════════════════════
```

---

## Step 1: SCAN

Spawn the scanner agent:
- Use the Agent tool with `subagent_type`: `untangle-with-ralph-loop:scanner`
- `description`: `Scan for complex functions (iteration [N])`
- Provide in the prompt:
  - Source globs and exclude globs from `.untanglerc.json`
  - Complexity threshold from config
  - `completedFunctions` list from memory (to skip)
  - `humanReviewRequired` list from memory (to skip)

Wait for scanner results. Parse the `RANKED TARGETS` table.

**If `--dry-run`:**
Display the ranked targets:
```
🔍 Scan results (dry run — no changes will be made):

| Rank | Function | File:Line | Complexity | Priority | Problems |
|------|----------|-----------|-----------|----------|----------|
| ...  | ...      | ...       | ...       | ...      | ...      |

[N] functions above threshold. Run without --dry-run to start refactoring.
```
STOP.

**If no targets found:**
```
✅ All functions are below complexity threshold [T]. Nothing to untangle!
```
Generate final report and STOP.

---

## Step 2: PICK

From the scanner's ranked output, select the **highest-priority function** (rank 1).

Increment `outerIteration`.

Output:
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
[iteration [outerIteration]/[maxIterations]] Target: [file]:[functionName]
  Complexity: [N] | Priority: [N] | Problems: [types]
  Spawning doer agent (sonnet)...
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## Step 3: Spawn Doer Agent

Build the full context payload for the doer. The doer gets a FRESH context, so include EVERYTHING it needs:

```
TARGET FUNCTION:
- Name: [functionName]
- File: [absolute path]
- Lines: [start]-[end]
- Current complexity: [N]
- Problem types: [from scanner]

THRESHOLDS:
- Target complexity: ≤ [N]
- Target coverage: ≥ [N]%
- Max iterations: [N]

TEST CONFIG:
- Runner: [vitest/jest]
- Test command: [command]
- Single file test: [command with {file}]
- Coverage command: [command]
- Test pattern: [pattern]

STYLE PREFERENCES:
[List ALL stylePreferences.preferences from memory, formatted as bullet points]
[If no calibration: "No calibration performed. Use conservative defaults: prefer guard clauses, one responsibility per function, no aggressive extraction."]

PROJECT CONVENTIONS:
[Any conventions from .untanglerc.json or detected during setup]

MEMORY — TECHNIQUES THAT WORKED:
[List relevant entries from refactoringPatterns where success=true, filtered to similar problem types]

MEMORY — TECHNIQUES THAT FAILED:
[List relevant entries from refactoringPatterns where success=false, filtered to similar code patterns]

MEMORY — GOTCHAS:
[List relevant gotchas, filtered to same file/module/pattern]

MODEL CONTEXT:
This is a first attempt using Sonnet-level reasoning.
If you stall (3 iterations with no progress), report ESCALATION_NEEDED: true with a clear STALL_REASON.
```

Spawn the doer:
- Use the Agent tool with `subagent_type`: `untangle-with-ralph-loop:doer`
- `description`: `Untangle [functionName]`
- Provide the full prompt above

Wait for the doer to complete. Parse its `DOER REPORT`.

---

## Step 4: Process Doer Result

Parse the doer's structured report.

### 4a. SUCCESS

```
✅ [functionName]() — complexity: [before]→[after], coverage: [before]%→[after]%
   Tests added: [N] | Refactors: [N] | Commits: [N]
```

Add to `sessionResults`. Add function to `completedFunctions` in memory. Proceed to Step 5.

### 4b. STALLED with ESCALATION_NEEDED and MODEL_USED = sonnet

```
⚠️ [functionName]() stalled on sonnet. Escalating to opus...
   Stall reason: [reason from doer]
```

**Re-spawn a NEW doer agent** with an augmented prompt. Add this to the top of the prompt:

```
ESCALATION CONTEXT:
You are handling a HARD PROBLEM that a previous attempt could not solve.

PREVIOUS ATTEMPT RESULTS:
- Iterations completed: [N]
- Progress made: complexity [before] → [current] (stalled at [current])
- Stall reason: "[exact stall reason from previous doer]"
- Techniques tried and failed:
  [list from previous doer's "Techniques that failed" section]
- Techniques that partially worked:
  [list from previous doer's "Techniques that worked" section]

YOUR APPROACH:
- The previous attempt's commits are already in place. Continue from the CURRENT state of the code.
- Consider fundamentally different strategies than what was tried before.
- You may need to restructure more aggressively or take a different architectural approach.
- Think deeply about WHY the previous attempt stalled and find a way around the blocker.
```

Spawn with `description`: `Untangle [functionName] (escalation)`

Wait for the escalated doer. Parse its report.

### 4c. STALLED after escalation (or MODEL_USED = opus)

```
🛑 [functionName]() — requires human review
   Reason: [stall reason]
   Progress: complexity [before]→[current], coverage [before]%→[current]%
```

Add to `humanReviewRequired` in memory. Add to `sessionResults` as partial. Proceed to Step 5.

### 4d. HARD_LIMIT

```
⏱️ [functionName]() — hit iteration limit
   Progress: complexity [before]→[current], coverage [before]%→[current]%
   Tests added: [N] | Refactors: [N]
```

Add to `sessionResults` as partial. Proceed to Step 5.

---

## Step 5: REMEMBER

Update `.untangle-memory.json` with learnings from the doer(s):

### 5a. Techniques

For each technique in the doer's "Techniques that worked" section:
```json
{
  "id": "pattern-[NNN]",
  "description": "[technique description]",
  "appliedTo": ["[file]:[function]"],
  "complexityReduction": [N],
  "problemType": "[type]",
  "success": true
}
```

For each technique in "Techniques that failed":
```json
{
  "id": "pattern-[NNN]",
  "description": "[technique description]",
  "appliedTo": ["[file]:[function]"],
  "complexityReduction": 0,
  "problemType": "[type]",
  "success": false,
  "failureReason": "[reason]"
}
```

### 5b. Gotchas

For each gotcha in the doer's "Gotchas" section:
```json
{
  "description": "[gotcha]",
  "encounteredIn": "[file]:[function]",
  "date": "[today]"
}
```

### 5c. Pattern Registry

For each entry in the doer's "Extracted functions" section:
1. Check if a similar pattern already exists in `patternRegistry` (by description/signature similarity)
2. If similar exists: add a new encounter entry to it
3. If new: create a new registry entry with `status: "candidate"`
4. If an entry now has 2+ encounters from different source functions: update `status` to `"promotion-candidate"`

### 5d. Prune

Keep memory bounded:
- Max 100 `refactoringPatterns` — remove oldest if exceeded
- Max 50 `gotchas` — remove oldest if exceeded
- Max 30 `patternRegistry` entries — remove oldest candidates (keep promotion-candidates)

### 5e. Regenerate summary

Rewrite the `summary` field as a concise human-readable paragraph covering:
- Project test setup
- Strongest refactoring techniques
- Patterns to avoid
- Known gotchas
- Promotion candidates

---

## Step 6: Check Outer Exit Conditions

### Maximum iterations reached
If `outerIteration >= maxIterations`:
```
⏱️ Outer iteration limit reached ([N]/[N]).
```
→ Go to Step 8 (Final Report).

### All functions below threshold
If the scanner found 0 targets in the most recent scan:
```
✅ All functions below complexity threshold!
```
→ Go to Step 8 (Final Report).

### Otherwise
→ Go back to Step 1 (SCAN again — the codebase changed, re-scan to catch extracted functions).

---

## Step 7: Re-scan Note

Re-scanning after each function is important because:
- Refactoring may extract helper functions that themselves exceed the threshold
- The doer may have simplified surrounding code
- Priority rankings change as functions are completed

This step is implicit — going back to Step 1 IS the re-scan.

---

## Step 8: Final Report

```
═══════════════════════════════════════════════════════
  untangle-with-ralph-loop — Session Report
═══════════════════════════════════════════════════════

Functions processed: [N]/[M] attempted

  [For each function in sessionResults:]
  [✅|⚠️|🛑|⏱️] [functionName]()  [beforeComplexity] → [afterComplexity]  (cov: [before]% → [after]%)  [N] tests added, [N] refactors
  [If stalled/human-review: brief reason]

Commits: [total] atomic commits on branch [name]

Extracted helpers (review recommended):
  [For each patternRegistry entry with status "promotion-candidate":]
  → [functionName]() — candidate for shared utility (seen in [N] functions)
  [Or: "None"]

Gotchas learned:
  [For each new gotcha from this session:]
  → [description]
  [Or: "None"]

Memory updated: .untangle-memory.json
═══════════════════════════════════════════════════════
```

If all functions succeeded:
```
🎉 All targets met! Run /untangle-with-ralph-loop:run again to check for new targets.
```

If some functions need human review:
```
📋 [N] function(s) need human review. Check .untangle-memory.json for details.
```

---

## HARD RULES

1. **You are the orchestrator.** You spawn agents but do NOT refactor code yourself. The doer does the refactoring.
2. **Re-scan after each function.** The codebase changes with each refactoring. Always get fresh scan results.
3. **Parse doer reports carefully.** The doer outputs a structured report. Extract all fields for memory updates.
4. **Escalate honestly.** If sonnet stalls, try opus. If opus stalls, mark for human review. Do not spin.
5. **Keep memory bounded.** Prune old entries. Do not let memory files grow unbounded.
6. **Commit messages are the doer's responsibility.** Do not create additional commits yourself.
7. **Ask the user about git strategy ONCE.** Not per function, not per iteration — once at the start.
8. **Show progress.** Output the iteration header before each function and the result after.
