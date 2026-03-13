# PRD: `untangle-with-ralph-loop`

**Iterative cognitive complexity reducer + test coverage generator**

A Claude Code slash command plugin that autonomously scans, analyzes, and refactors TypeScript/JavaScript code to reduce cognitive complexity and increase test coverage — using the Ralph Wiggum loop technique for persistent, iterative improvement.

---

## 1. Problem Statement

Codebases accumulate entropy over time. Functions grow complex, nesting deepens, conditionals multiply, and test coverage erodes. Developers know they should refactor, but the risk of breaking things without tests — and the impossibility of testing tightly coupled code — creates a chicken-and-egg paralysis.

Manual refactoring is slow, context-heavy, and rarely prioritized against feature work. Existing AI coding tools treat refactoring as a one-shot prompt-response, but real-world complexity reduction requires iterative, verified, incremental work.

## 2. Solution

A Claude Code plugin that runs a Ralph-style loop: scan the codebase with fast deterministic tools, suggest targets, then iteratively cover and untangle one function at a time — committing only when tests pass and complexity decreases.

The plugin learns as it goes, persisting project-specific patterns and commands to `.untangle-memory.json` so each iteration is smarter than the last.

## 3. Target User

Senior and mid-level TypeScript/JavaScript developers who:

- Maintain codebases with known technical debt
- Want to reduce cognitive complexity scores (SonarQube, ESLint)
- Need higher test coverage before or after refactoring
- Use Claude Code as part of their development workflow

## 4. Form Factor

**Claude Code plugin with three slash commands, a Doer subagent, and queue-based processing.**

```
/untangle-with-ralph-loop:plan       # Interactive: interview + discovery (run once)
/untangle-with-ralph-loop:do         # Loopable: take next function, spawn doers
/untangle-with-ralph-loop:scan       # Loopable: re-scan codebase for new targets
```

### Architecture: Planner + Doer Subagents

The plugin uses a **Planner-Doer architecture**:

1. **Planner** (`/plan`) interviews the user about refactoring preferences, scans the codebase, and builds a queue of target functions.
2. **Queue Processor** (`/do`) takes the next function from the queue and spawns 1-3 **Doer subagents** to work on it. Each Doer works continuously in its own context (200k tokens) until targets are met or it stalls. Multiple Doers can compete in parallel using git worktrees — best result wins.
3. **Re-Scanner** (`/scan`) periodically re-scans the codebase and adds new targets to the queue.

```
/run (once)          /discover (loopable)     /pick (loopable)
┌──────────────┐    ┌───────────────────┐    ┌────────────────────────────┐
│ 🔍 Discover  │    │ Re-scan codebase  │    │ Take next from queue      │
│ 🎤 Interview │──▶ │ Add new targets   │──▶ │ Spawn 1-3 Doer subagents  │
│ 📋 Plan      │    │ to queue          │    │ Wait for results, report  │
│ 💾 Save queue│    └───────────────────┘    └──────┬────────┬───────────┘
└──────────────┘                                    │        │
                                              ┌─────▼──┐ ┌───▼─────┐
                                              │ Doer#1 │ │ Doer#2  │
                                              │worktree│ │main br  │
                                              │COVER → │ │COVER →  │
                                              │UNTANGLE│ │UNTANGLE │
                                              │→VERIFY │ │→VERIFY  │
                                              └────────┘ └─────────┘
```

**Why this architecture:**
- No cron between refactoring steps — each Doer works continuously on its function
- Parallel worktrees enable competing implementations (best result wins)
- `/pick` and `/discover` are loopable for queue automation
- Interview-first approach ensures refactoring matches user expectations

---

## 5. The Untangle Loop

### Overview

The loop has two layers: the **queue loop** (managed by `/pick` via `/loop`) and the **function loop** (managed by each Doer subagent continuously).

```
QUEUE LOOP (/loop 2m /pick):
  For each function in queue:
    Spawn 1-3 Doer subagents
    Each Doer runs the FUNCTION LOOP:
      1. ASSESS ─── score complexity, check coverage, assess testability
      2. COVER ──── write tests (temporal if coupled, then isolate + promote)
      3. UNTANGLE ─ refactor one move at a time
      4. VERIFY ─── backpressure gates after each change
      → loop until targets met, stalled, or hard limit
    Collect results, compare if parallel, update queue + memory
```

### 5.1 Interview Phase (run command)

Before any refactoring begins, the Planner interviews the user:

1. **Discover** — scan codebase structure, detect test runner, check repo rules
2. **Interview** — ask what type of functions to refactor:
   - By complexity level (highest first, moderate wins, etc.)
   - By folder/module
   - By feature area
   - Custom criteria
3. **Calibrate** — show 2-3 example functions with before/after refactoring previews. User adjusts style preferences.
4. **Configure** — ask how many parallel attempts per function (1-3 worktrees)
5. **Build queue** — scan all matching functions, present ranked list, user confirms

Progress bar with emoji shown throughout: 🔍→🎤→📋→💾→🎯

### 5.2 Doer Loop (per function)

Each Doer subagent works continuously on ONE function. The loop:

#### ASSESS

Read the function, score cognitive complexity, check test coverage, determine if directly unit-testable.

#### COVER

Write tests until adequate coverage exists. If the function is too coupled to test directly, use the Cover-Untangle Dance (see §5.3).

#### UNTANGLE

Apply refactoring moves one at a time, respecting the user's style preferences from the interview. After each move, run the backpressure gates (§10). Commit each verified change.

#### VERIFY

After each change: tests must pass, complexity must not increase, coverage must not decrease, function signature must not change.

### 5.3 The Cover-Untangle Dance

The core innovation for coupled code. Unchanged from the original design — see the decision tree below.

### 5.2 The Cover-Untangle Dance

The core innovation: handling the chicken-and-egg problem of "can't test without refactoring, can't refactor without tests."

```
COVER-UNTANGLE DANCE
│
├─ Is the function directly unit-testable?
│   │
│   ├─ YES ──────────────────────────────────────────────
│   │   │
│   │   ├─ Write unit tests (creative: edge cases,
│   │   │   happy paths, error conditions, boundary values)
│   │   ├─ Run tests → must pass
│   │   ├─ Refactor (one move at a time, adaptive batching)
│   │   ├─ Run tests → must pass
│   │   └─ Continue until complexity target met
│   │
│   └─ NO (code is too coupled / untestable) ────────────
│       │
│       ├─ 4a. TEMPORAL TESTS
│       │   Write the lightest possible tests that pin
│       │   current behavior. Claude picks the approach:
│       │   characterization tests, integration-level,
│       │   snapshot, or output pinning — whatever is
│       │   lightest while still catching regressions.
│       │   Mark each with: // TEMPORAL — review after isolation
│       │
│       ├─ 4b. ISOLATE REFACTOR
│       │   Apply ONLY the minimal structural changes
│       │   needed to make the code unit-testable:
│       │   - Extract function
│       │   - Inject dependencies
│       │   - Break coupling
│       │   Run temporal tests → must pass.
│       │
│       ├─ 4c. RE-VERIFY TEMPORAL TESTS
│       │   Now that code is isolated, revisit each
│       │   temporal test and either:
│       │   │
│       │   ├─ PROMOTE: test is still valid and useful.
│       │   │   Remove // TEMPORAL comment. Keep as-is
│       │   │   or clean up.
│       │   │
│       │   └─ REWRITE: test was pure scaffolding.
│       │       Replace with a proper unit test that
│       │       covers the now-isolated code. Delete
│       │       the temporal test.
│       │
│       └─ 4d. Continue to UNTANGLE phase with real
│           test coverage now in place.
```

**Hard rule:** By loop exit, **zero `// TEMPORAL` comments may remain.** Every temporal test must be promoted or rewritten. This is an exit gate.

---

## 6. Plugin Interface

### Setup & Interview (run once)

```
/untangle-with-ralph-loop:plan [--dry-run]
```

Interactive session: discover codebase, interview user, build refactoring queue. Use `--dry-run` to preview targets without writing state files.

### Process Queue (loopable)

```
/untangle-with-ralph-loop:do
/loop 2m /untangle-with-ralph-loop:do
```

Each invocation takes the next pending function from the queue, spawns 1-3 Doer subagents (in parallel worktrees if configured), waits for results, reports. Stops when queue is empty.

### Re-Scan (loopable)

```
/untangle-with-ralph-loop:scan
/loop 30m /untangle-with-ralph-loop:scan
```

Re-scans codebase for new functions matching the interview criteria. Adds new targets to the queue.

### Flags (v1)

| Flag | Default | Description |
|------|---------|-------------|
| `--dry-run` | `false` | Assess + plan only, no changes (on `run` command) |

### Future Flags (v2+)

| Flag | Default | Description |
|------|---------|-------------|
| `--complexity` | `10` | Target max cognitive complexity score |
| `--coverage` | `80` | Target min test coverage % |
| `--max-iterations` | `15` | Hard stop per function |
| `--verbose` | `false` | Show reasoning at each iteration |

---

## 7. Defaults & Thresholds

| Parameter | Default | Rationale |
|-----------|---------|-----------|
| Target complexity | ≤ 10 | Conservative. SonarQube default threshold. |
| Target coverage | ≥ 80% | Industry standard for well-tested code. |
| Max iterations | 15 | Enough for most functions; prevents runaway loops. |
| Phases | Cover first, then Untangle | Tests must exist before refactoring. Always. |

---

## 8. Adaptive Batching

Refactoring granularity is **adaptive**: start with one refactoring move per iteration.

Claude decides when to batch multiple moves based on:

- **Function size** — smaller functions tolerate batching better
- **Risk assessment** — pure logic changes are safer to batch than dependency restructuring
- **Test confidence** — strong test coverage = more room to batch

Claude explains its batching decision in verbose mode.

---

## 9. Exit Conditions

### Success

- Cognitive complexity ≤ target (default: 10) **AND**
- Test coverage ≥ target (default: 80%) **AND**
- Zero `// TEMPORAL` comments remain

### Stalled

- No metric (complexity or coverage) improved for 3 consecutive iterations **AND**
- Claude reports no further refactoring ideas
- → Stop. Report findings and current state.

### Hard Limit

- Max iterations reached (default: 15)
- → Stop. Report progress made and remaining work.

### Partial Success

- One target met but not both
- → Report what's achieved and what's remaining.

---

## 10. Backpressure Gates

Every commit must satisfy ALL of the following:

1. **All tests pass** — non-negotiable
2. **Coverage did not decrease** — from any commit
3. **Complexity did not increase** — score must decrease or hold (hold only acceptable if coverage improved)
4. **No behavioral change** — function signature and return values unchanged
5. **Zero temporal markers at exit** — all `// TEMPORAL` tests promoted or rewritten

If any gate fails: **revert the change, try a different approach.**

---

## 11. Iteration Output

After each iteration, the plugin reports:

```
[iteration 3/15] Phase: COVER
  ✓ Added test: "handles null input edge case"
  ✓ Tests: 14 passing
  Coverage: 62% → 71% (target: 80%)
  Complexity: 24 (unchanged, cover phase)
  → continuing...
```

```
[iteration 8/15] Phase: UNTANGLE
  ✓ Applied: extract method → calculateDiscount()
  ✓ Tests: 19 passing
  Coverage: 83% (target: 80%) ✓
  Complexity: 16 → 12
  ⚠ 1 temporal test remaining
  → continuing...
```

---

## 12. Final Report

```
✅ untangle complete: processUserOrder()

  Complexity:    24 → 8    (target: ≤10) ✓
  Coverage:      45% → 84% (target: ≥80%) ✓
  Temporal tests: 0 remaining ✓

  Tests added:       6 (2 promoted from temporal)
  Refactors applied: 4
    - 2× extract method
    - 1× flatten nesting
    - 1× early return

  Commits: 10
  Iterations: 12/15

  📋 Recommended next targets:
    1. calculateDiscount() — complexity: 14, coverage: 30%
       (extracted during this session)
    2. validateOrderItems() — complexity: 18, coverage: 55%
    3. applyPromotionRules() — complexity: 22, coverage: 40%
```

Extracted helper functions that exceed the complexity threshold are listed as recommendations — no queue file, just actionable output.

---

## 13. Configuration & State

All plugin state lives in the `.untangle/` directory at the project root. Add it to `.gitignore` (except `MEMORY.json` if you want to share learnings with your team).

### State Files

```
.untangle/
├── queue.md            # Ordered list of target functions with status
├── preferences.json    # User's refactoring style, scope, parallel count
├── config.json         # Test runner, commands, thresholds
└── MEMORY.json         # Persistent learnings across sessions
```

### `.untangle/queue.md`

The function queue, managed by `/run` (initial creation) and `/pick` (status updates).

```markdown
# Untangle Queue

Created: 2026-03-07T10:00:00Z
Criteria: big-complex — highest cognitive complexity first
Total: 12 functions

| # | Status | Function | File | Line | Complexity | Coverage |
|---|--------|----------|------|------|-----------|----------|
| 1 | done | processUserOrder | src/services/order.ts | 45 | 24 | 30% |
| 2 | in_progress | validateCart | src/services/cart.ts | 112 | 22 | 55% |
| 3 | pending | applyPromos | src/services/promo.ts | 67 | 18 | 40% |
```

### `.untangle/preferences.json`

User preferences from the interview. Read by `/pick` and `/discover`.

```json
{
  "scope": "big-complex",
  "scopeDetail": "highest cognitive complexity first",
  "parallel": 2,
  "styleNotes": [
    "prefer guard clauses over ternaries",
    "don't extract functions smaller than 5 lines"
  ],
  "thresholds": {
    "complexity": 10,
    "coverage": 80,
    "maxIterations": 15
  }
}
```

### `.untangle/config.json`

Auto-detected project configuration.

```json
{
  "testRunner": "vitest",
  "testCommand": "npx vitest run",
  "testSingleFile": "npx vitest run {file}",
  "coverageCommand": "npx vitest run --coverage --reporter=json",
  "coverageReportPath": "coverage/coverage-final.json",
  "testPattern": "src/**/__tests__/*.test.ts",
  "complexityTool": "eslint-plugin-sonarjs",
  "repoRules": "summary of relevant rules from CLAUDE.md and eslint"
}
```

### `.untangle/MEMORY.json`

Persistent learnings across sessions. Updated by `/pick` after each function is processed.

```json
{
  "project": {},
  "patterns": [
    {
      "observed": "Services use constructor dependency injection",
      "implication": "Extract method refactors can preserve DI pattern"
    }
  ],
  "techniques": {
    "successful": [
      { "technique": "early return to flatten nesting", "appliedTo": "processUserOrder", "complexityReduction": 6 }
    ],
    "failed": [
      { "technique": "replace conditional with polymorphism", "appliedTo": "handlePayment", "reason": "Too many callers relied on switch behavior" }
    ]
  }
}
```

---

## 14. Complexity Measurement

**Dual strategy:**

1. **Primary — External tool:** `eslint-plugin-sonarjs` cognitive complexity rule. Produces a concrete, deterministic numeric score per function. If available in the project (detected via ESLint config), use it.

2. **Fallback — Claude analysis:** If no external tool is configured, Claude analyzes the function's AST and scores it using the SonarQube cognitive complexity algorithm (nesting increments, flow-break increments, recursion increments).

**Important distinction:** Cognitive complexity is about **structural readability** — nesting depth, control flow breaks, boolean operator chains. It is NOT about variable naming, formatting, or cosmetic concerns. The plugin does not rename variables or reformat code. It restructures logic.

---

## 15. Test Runner Auto-Detection

The plugin detects the test runner from project configuration:

| Signal | Detected Runner |
|--------|----------------|
| `vitest.config.ts` or `vitest.config.js` exists | Vitest |
| `jest.config.ts/js/json` exists | Jest |
| `"jest"` in `package.json` dependencies | Jest |
| `"vitest"` in `package.json` dependencies | Vitest |
| `"scripts": { "test": "vitest" }` | Vitest |
| `"scripts": { "test": "jest" }` | Jest |

If ambiguous or undetectable, ask the user and save to `.untanglerc.json`.

---

## 16. Git Branch Strategy

On each run, the plugin asks the user:

```
🔀 Branch strategy for this session:
  1. Create branch: untangle/processUserOrder
  2. Work on current branch (main)
  3. I'll handle it (skip)
```

Selection is NOT persisted — asked fresh each run because branch context changes.

---

## 17. Language Support

### v1: TypeScript / JavaScript

- `.ts`, `.tsx`, `.js`, `.jsx` files
- Test runners: Vitest, Jest
- Complexity tools: eslint-plugin-sonarjs, Claude fallback
- Coverage: Istanbul/c8/v8 via test runner

### v2+: Expand to additional languages

Priority to be determined by user demand.

---

## 18. Scope

### v1 — Queue-Based

Interview-driven: plugin interviews user about preferences, builds a queue of matching functions. Queue processed via `/pick` (loopable). Each function gets 1-3 parallel Doer subagents in worktrees.

### v2 — Hotspot-Driven

Autonomous: integrate git blame / change frequency data to prioritize high-churn complex functions. Scrum Master agent orchestrates multi-function campaigns.

---

## 19. Non-Goals (v1)

- **Not a formatter.** Does not touch whitespace, indentation, or code style.
- **Not a renamer.** Does not rename variables or functions for clarity.
- **Not an architecture tool.** Does not reorganize modules, move files, or change project structure.
- **Not a full-repo scanner.** Works on one function at a time (v1).
- **Not a dependency updater.** Does not change package versions or imports (unless required by a refactor).

---

## 20. Success Metrics

For the plugin itself:

- **Complexity reduction rate:** average % decrease in cognitive complexity per session
- **Coverage increase rate:** average % increase in test coverage per session
- **Stall rate:** % of sessions that hit the stall condition
- **Revert rate:** % of iterations that require a revert
- **Memory utilization:** does the plugin make fewer errors in later iterations on the same project?

---

## 21. Risks & Mitigations

| Risk | Mitigation |
|------|-----------|
| Refactoring introduces subtle behavioral change | Temporal tests + promoted tests + verify gate |
| Claude misjudges complexity score (fallback mode) | Compare with external tool when available; log discrepancies |
| Loop stalls on deeply coupled code | Stall detector + honest reporting of what's blocking |
| Tests pass but are meaningless (tautological) | Claude is prompted to write creative, edge-case-focused tests, not just happy paths |
| Memory file grows too large | Cap entries; prune old/irrelevant learnings periodically |
| User's project has no test infrastructure at all | First-run setup guides user through test runner configuration |

---

## 22. Open Questions (Post-v1)

1. Should the plugin integrate with CI/CD to validate refactors in pipeline?
2. Should memory be shareable across projects (team-level learnings)?
3. Can the plugin generate a "complexity debt report" for engineering leads?
4. Should hotspot mode (v2) integrate with git blame / change frequency data?
5. Can temporal tests be auto-detected if the user forgets the `// TEMPORAL` comment pattern?