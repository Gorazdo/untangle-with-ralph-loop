# PRD: `untangle-with-ralph-loop`

**Iterative cognitive complexity reducer + test coverage generator**

A Claude Code slash command plugin that autonomously scans a TypeScript/JavaScript codebase, identifies high-complexity functions, writes test coverage as a safety net, then iteratively refactors them to reduce cognitive complexity — learning from each iteration.

**Version:** v1 (this document)
**Form factor:** Claude Code slash command plugin
**Language support:** TypeScript / JavaScript (v1)

---

## 1. Problem Statement

Codebases accumulate cognitive complexity over time. Functions grow nested, conditionals multiply, and coupling increases — a natural entropy that makes code harder to read, test, and maintain. Existing tools can *measure* this complexity but don't *fix* it.

Manual refactoring is expensive: developers must understand the function deeply, write tests if none exist, refactor carefully, and verify nothing broke. This process is perfect for an iterative AI loop — each step is verifiable, each improvement is small and committable, and the backpressure (tests, lints, builds) is deterministic.

**The chicken-and-egg problem:** The most complex functions are often the hardest to test *because* they're complex. You can't safely refactor without tests, but you can't easily write tests without some refactoring. This plugin addresses this directly with surgical pre-simplification and temporal test scaffolding.

---

## 2. Core Philosophy

### The Ralph Wiggum Technique

This plugin implements the Ralph Wiggum iterative AI coding methodology: a persistent loop where an AI agent works autonomously, using deterministic feedback (tests, lints, builds) as backpressure gates. Each iteration is small, verifiable, and committable. The loop persists until the goal is met or progress stalls.

### Design Principles

1. **Small iterations over one-shot rewrites.** Multiple passes over time is always preferable to marking a file "done" in one shot. Each commit should be a single, reviewable, reversible change.

2. **Cover first, then untangle.** Tests are the safety net. Never refactor without them. If the code is too coupled to test, perform surgical simplification first.

3. **Fully autonomous target selection.** The plugin scans the codebase, ranks functions by complexity × isolatability, and picks its own targets. The user sets constraints (thresholds, iteration caps), not individual targets.

4. **Self-learning mechanism.** The plugin persists learnings between iterations and across runs: project patterns, refactoring techniques that worked, gotchas that caused failures. It accumulates a pattern registry and can promote recurring extracted logic to shared utilities.

5. **Right model for the right job.** Haiku handles fast deterministic scanning and simple analysis. Sonnet handles refactoring and test writing. Opus is called for deeply entangled, high-risk problems.

6. **Refactoring is situational.** The plugin employs different refactoring strategies depending on context: semantic (understanding intent), project-aware (following existing conventions), situational (reading coupling and risk), and surgical (minimal deterministic line-level changes).

---

## 3. User Journey

### 3.1 First Run: Onboarding / Calibration Phase

On first invocation, the plugin enters **calibration mode** — a dry-run that learns the user's refactoring taste before going autonomous.

**Flow:**

1. Plugin scans the codebase using AST tooling (fast, deterministic).
2. Plugin selects candidate functions and generates **a batch of 7 proposed refactorings** as diffs (not applied to code).
3. User reviews each proposed diff and responds with one of three options:
   - **[Yes, exactly]** — this is the kind of refactoring I want.
   - **[No, not like this]** — I don't want this kind of change.
   - **[Comment]** — free-text feedback on what's wrong or what they'd prefer.
4. Plugin processes feedback, adjusts its refactoring bias, and generates a **new batch of 7**.
5. Repeat until user responses are predominantly [Yes].
6. Plugin saves calibration learnings to `.untangle-memory.json` as style preferences AND embeds them in its prompt context for future loops.

**Purpose:** This is analogous to fine-tuning — it biases the plugin toward the user's preferred refactoring style (aggressive vs. conservative, extract-heavy vs. inline-heavy, naming conventions, etc.) before granting it autonomy.

### 3.2 Autonomous Mode

After calibration (or on subsequent runs where calibration is already saved), the plugin enters the autonomous loop.

```
/untangle-with-ralph-loop
/untangle-with-ralph-loop --dry-run
```

---

## 4. The Untangle Loop

### 4.1 Loop Architecture

```
OUTER LOOP (iteration-capped / time-boxed)
│
├─ 1. SCAN ──── Fast deterministic AST scan
│               Find all functions exceeding complexity threshold
│               Rank by: cognitive complexity × isolatability
│               (fewer dependencies = higher rank = easier win)
│
├─ 2. PICK ──── Select highest-ranked target
│               High probability of success
│               Isolatable, not deeply coupled
│
├─ 3. ANALYZE ─ Deep analysis (Sonnet or Opus)
│               What makes this function complex?
│               What refactoring strategy fits?
│               Assess: can this be tested as-is?
│
├─ 4. COVER ─── Write tests as safety net
│  │            Creative: edge cases, regressions, happy paths
│  │            If untestable → go to 4a first
│  │
│  ├─ 4a. SURGICAL SIMPLIFY (if needed)
│  │       Deterministic, line-level, low-risk changes
│  │       Extract pure expression, invert condition, split parameter
│  │       Goal: make the function testable, not "better"
│  │
│  └─ 4b. TEMPORAL TESTS (if 4a was needed)
│          Scaffolding tests marked: // TEMPORAL — review after isolation
│          Cover the surgically simplified code
│          These will be replaced after the full untangle
│
├─ 5. UNTANGLE ─ Refactor for reduced cognitive complexity
│               Structural: nesting, flow, extraction
│               NOT cosmetic (variable names, formatting)
│               Adaptive batching: Claude judges granularity
│               based on function size and risk
│
├─ 6. VERIFY ── Run all tests
│               Confirm: complexity decreased
│               Confirm: coverage held or improved
│               Confirm: no behavioral changes
│               If fail → revert, try different approach
│
├─ 7. REMEMBER ─ Persist learnings to plugin memory
│               Project patterns (test commands, conventions)
│               Refactoring patterns (what worked on similar code)
│               Gotchas (things that broke and why)
│               Pattern registry (extracted helpers, potential promotions)
│
└─ 8. COMMIT ── Atomic commit with descriptive message
                Loop back to step 1
```

### 4.2 Temporal Tests Lifecycle

When a function is too coupled to test directly:

1. **Surgical simplification** — deterministic, mechanical, line-level changes to make the function reachable by tests. This is not creative refactoring — it's minimal restructuring for testability.
2. **Temporal test creation** — tests written against the surgically simplified code, explicitly marked as scaffolding:
   ```typescript
   // TEMPORAL — review after isolation
   it('handles the parsed config fallback path', () => { ... });
   ```
3. **Full untangle** — with the temporal tests as a safety net, perform the real creative refactoring.
4. **Temporal test replacement** — after untangling, the temporal tests must be promoted to proper tests or rewritten against the final clean code. **Hard exit gate:** the loop cannot mark a function as complete if temporal tests remain.

### 4.3 Refactoring Modes

The plugin selects the appropriate refactoring approach based on context:

| Mode | When | Example |
|------|------|---------|
| **Surgical** | Pre-test simplification, untestable code | Extract pure expression, invert guard clause |
| **Semantic** | Understanding intent to restructure | Replace flag-driven branching with strategy pattern |
| **Project-aware** | Following existing codebase conventions | Use the project's existing error handling pattern |
| **Situational** | Reading coupling and risk level | Light touch on highly-coupled code, aggressive on isolated code |

### 4.4 Adaptive Batching

Rather than a fixed rule, Claude judges refactoring granularity per iteration based on:

- **Function size** — larger functions get one move at a time; small functions may get 2–3.
- **Risk level** — highly coupled or side-effect-heavy code gets single moves; pure logic gets batched.
- **Confidence** — if previous iterations on this function all passed, Claude may batch more aggressively.

### 4.5 Exit Conditions

**Inner loop (per function):**

| Condition | Type | Behavior |
|-----------|------|----------|
| Complexity ≤ threshold AND coverage ≥ threshold | **Success** | Commit, move to next function |
| One target met, not both | **Partial** | Report what's left, move on |
| No metric improved + Claude reports no further ideas | **Stall** | Stop work on this function, report findings |
| Max inner iterations reached | **Hard limit** | Stop, report current state |
| Temporal tests still present | **Blocked** | Cannot exit — must promote or rewrite them |

**Outer loop (across functions):**

| Condition | Type | Behavior |
|-----------|------|----------|
| Max outer iterations reached | **Hard limit** | Stop, generate final report |
| Time box exceeded | **Hard limit** | Stop, generate final report |
| All scanned functions below threshold | **Success** | Done — generate final report |

### 4.6 Backpressure Gates

Every commit must satisfy ALL of:

- [ ] All tests pass (non-negotiable)
- [ ] Test coverage did not decrease
- [ ] Cognitive complexity score decreased (or held, if coverage improved)
- [ ] No behavioral changes — function signatures and return values unchanged
- [ ] No temporal tests left unresolved at function exit

---

## 5. Multi-Model Architecture

The plugin uses different Claude models for different tasks to optimize cost and quality:

| Task | Model | Rationale |
|------|-------|-----------|
| AST scanning, file discovery, simple pattern matching | **Haiku** | Fast, cheap, deterministic tasks |
| Complexity analysis, test writing, standard refactoring | **Sonnet** | Good balance of quality and speed |
| Deeply entangled functions, architectural decisions, hard problems | **Opus** | Maximum reasoning for high-risk work |

**Escalation rule:** If Sonnet stalls on a function (2 iterations with no progress), escalate to Opus for analysis and strategy. If Opus also stalls, mark the function as requiring human review.

---

## 6. Self-Learning Memory System

### 6.1 Storage

Dual-format persistence:

- **`.untangle-memory.json`** — structured, queryable by the plugin
- **Human-readable summary** — appended to the JSON as a `summary` field, readable by developers

### 6.2 Memory Categories

```json
{
  "version": "1.0",
  "projectPatterns": {
    "testCommand": "npx vitest run",
    "testFilePattern": "src/**/__tests__/*.test.ts",
    "testRunner": "vitest",
    "conventions": [
      "Error handling uses Result<T, E> pattern",
      "Utility functions live in src/lib/"
    ]
  },
  "refactoringPatterns": [
    {
      "id": "pattern-001",
      "description": "Extract guard clause with early return",
      "appliedTo": ["src/api/handler.ts:processRequest"],
      "complexityReduction": 6,
      "success": true
    }
  ],
  "gotchas": [
    {
      "description": "Mocking the database client requires factory pattern — direct mock breaks transaction tests",
      "encounteredIn": "src/db/queries.ts:fetchUser",
      "date": "2026-03-13"
    }
  ],
  "patternRegistry": [
    {
      "id": "candidate-001",
      "description": "Retry with exponential backoff",
      "encounters": [
        { "source": "src/api/client.ts:fetchWithRetry", "date": "2026-03-13" },
        { "source": "src/queue/worker.ts:processJob", "date": "2026-03-13" }
      ],
      "status": "candidate",
      "promotedTo": null
    }
  ],
  "stylePreferences": {
    "calibratedOn": "2026-03-13",
    "preferences": [
      { "type": "approved", "description": "Extract guard clauses with early return" },
      { "type": "rejected", "description": "Replace if/else with ternary — user finds ternaries less readable" },
      { "type": "comment", "description": "When extracting helpers, keep them in the same file unless they're generic" }
    ]
  },
  "summary": "This project uses Vitest with a Result pattern for errors. Guard clause extraction works well. Avoid ternaries — user prefers explicit if/else. DB mocking requires factory pattern. Two instances of retry-with-backoff found — candidate for shared utility."
}
```

### 6.3 Pattern Promotion

When the plugin extracts similar helper logic from multiple functions, it accumulates entries in the `patternRegistry`. Promotion is not based on a fixed count — **Claude judges similarity and frequency together** to decide when a pattern is worth promoting.

**Promotion lifecycle:**

1. **Encounter 1:** Helper extracted, logged to registry as `status: "candidate"`.
2. **Encounter N:** Similar logic found again. Claude evaluates: is this genuinely the same pattern? Is it worth a shared utility?
3. **Promotion:** Claude creates the shared utility function but **flags it for user review** before rewriting existing callers. The final report includes the recommendation with the proposed shared function and the list of callers that would benefit.

---

## 7. Configuration

### 7.1 `.untanglerc.json` (project root)

Created on first run. Stores project-specific settings.

```json
{
  "version": "1.0",
  "defaults": {
    "complexityThreshold": 10,
    "coverageThreshold": 80,
    "maxOuterIterations": 15,
    "maxInnerIterationsPerFunction": 10
  },
  "testFilePattern": "src/**/__tests__/*.test.ts",
  "testRunner": "auto",
  "complexityTool": "eslint-plugin-sonarjs",
  "models": {
    "scan": "haiku",
    "refactor": "sonnet",
    "hard": "opus"
  }
}
```

**First-run behavior:** Plugin detects test runner from project config (`package.json`, `vitest.config.ts`, `jest.config.ts`, `tsconfig.json`). Asks the user about test file patterns and saves the answer. Subsequent runs use saved config.

### 7.2 `.untangle-memory.json` (project root)

Created automatically. Persists learnings across runs. See §6.2 for schema.

---

## 8. Plugin Interface

### 8.1 Slash Command

```
/untangle-with-ralph-loop              # Full autonomous run
/untangle-with-ralph-loop --dry-run    # Calibration / assessment only
```

### 8.2 v1 Flags

| Flag | Default | Description |
|------|---------|-------------|
| `--dry-run` | `false` | Run calibration/assessment only. No code changes. |

All other configuration lives in `.untanglerc.json`. Additional CLI flags (e.g., `--complexity`, `--coverage`, `--verbose`, `--commit-style`, `--phase`) are deferred to v2.

### 8.3 Git Strategy

On each run, the plugin **asks the user** whether to:

- Create a new branch (e.g., `untangle/session-2026-03-13`)
- Work on the current branch

This is asked once per run, not per iteration.

### 8.4 Iteration Output

After each inner iteration:

```
[iteration 3/15] Target: src/api/handler.ts:processRequest
  Phase: COVER
  ✓ Added test: "returns 400 when payload missing required field"
  ✓ Tests: 14 passing
  Coverage: 62% → 71% (target: ≥80%)
  Complexity: 24 (unchanged — cover phase)
  → continuing...
```

### 8.5 Final Report

Generated at outer loop exit:

```
═══════════════════════════════════════════════════════
  untangle-with-ralph-loop — Session Report
═══════════════════════════════════════════════════════

Functions untangled: 3/5 attempted

  ✅ processRequest()     24 → 8   (cov: 45% → 87%)  4 tests added, 3 refactors
  ✅ validateConfig()     18 → 6   (cov: 30% → 82%)  5 tests added, 2 refactors
  ⚠️  buildQueryPlan()    31 → 19  (cov: 20% → 65%)  3 tests added — STALLED
  ⏭️  parseTemplate()     15       (skipped — low isolatability)
  ⏭️  orchestrateSync()   42       (skipped — iteration cap reached)

Commits: 22 atomic commits on branch untangle/session-2026-03-13

Extracted helpers (review recommended):
  → retryWithBackoff()  — candidate for shared utility (seen in 2 functions)
  → validateRequiredFields() — extracted from processRequest, reusable

Gotchas learned:
  → DB client mock requires factory pattern (logged to memory)
  → validateConfig has side effect on global state (flagged for future run)

Memory updated: .untangle-memory.json
═══════════════════════════════════════════════════════
```

---

## 9. Complexity Measurement

### 9.1 Primary: `eslint-plugin-sonarjs`

The plugin uses `eslint-plugin-sonarjs` cognitive complexity rule as the primary measurement tool. It produces a deterministic, per-function score that aligns with industry-standard cognitive complexity definitions (SonarQube-compatible).

### 9.2 Fallback: Claude Analysis

If `eslint-plugin-sonarjs` is not installed or not configurable in the project, Claude performs its own AST-based analysis and produces a comparable score. The fallback score is clearly marked as estimated in the iteration output.

### 9.3 What Cognitive Complexity Measures (and Doesn't)

**Measures:** Nesting depth, boolean operator chains, control flow breaks (break/continue/goto), recursive calls, nested conditionals, switch/case complexity.

**Does NOT measure:** Variable naming quality, code formatting, comment quality, line count. The plugin explicitly does not optimize for cosmetic changes — it targets structural complexity only.

---

## 10. Target Selection: Complexity × Isolatability

### 10.1 Ranking Heuristic

The AST scan produces two scores per function:

- **Cognitive complexity score** — from eslint-plugin-sonarjs or Claude fallback
- **Isolatability score** — inverse of coupling. Measured by:
  - Number of imports/dependencies the function uses
  - Number of side effects (file I/O, network calls, global state mutations)
  - Number of parameters (higher = more coupled to callers)
  - Whether the function is exported (exported = more callers = higher risk)

**Ranking formula:** `priority = complexity_score × isolatability_score`

High complexity + high isolatability = easy, high-impact win → ranked first.
High complexity + low isolatability = hard, risky → ranked lower (or skipped in v1).

---

## 11. Scope and Boundaries

### 11.1 In Scope (v1)

- TypeScript / JavaScript codebases
- Per-function cognitive complexity reduction
- Per-function test coverage generation
- Autonomous target selection within a single run
- Onboarding calibration with user feedback
- Self-learning memory across runs
- Multi-model task routing (haiku/sonnet/opus)
- Temporal tests with enforced promotion
- Pattern registry with flagged-for-review promotion

### 11.2 Out of Scope (v1)

- Languages other than TS/JS
- Cross-function or cross-module architectural refactoring
- CI/CD integration
- IDE integration (beyond Claude Code)
- Parallel function processing
- Custom ESLint rule authoring
- Automatic PR creation

### 11.3 Future (v2+)

- Hotspot-driven scanning (complexity × git change frequency)
- Multi-function autonomous sessions (no iteration cap, time-boxed overnight runs)
- Auto-queue of extracted functions that exceed complexity threshold
- Additional CLI flags (`--complexity`, `--coverage`, `--verbose`, `--commit-style`, `--phase`)
- Test runner auto-detection improvements
- Language expansion (Python, Go)
- Pattern promotion with automatic caller rewriting (with user approval gate)

---

## 12. Risk and Mitigation

| Risk | Mitigation |
|------|------------|
| Refactoring introduces subtle behavioral change | Tests as hard gate; coverage must hold; function signature unchanged |
| Plugin picks a function it can't untangle | Stall detection (no progress + no ideas → stop); isolatability ranking avoids deeply coupled targets |
| Temporal tests left behind | Hard exit gate: loop cannot mark function complete with temporal tests remaining |
| Calibration doesn't converge | Cap calibration rounds; default to conservative refactoring style |
| Memory file grows unbounded | Periodic pruning: remove patterns older than N runs with no new encounters |
| Opus called too frequently (cost) | Escalation only after Sonnet stalls; haiku handles all scanning |

---

## 13. Success Metrics

For a successful v1:

- Plugin can autonomously reduce cognitive complexity of 3+ functions per session
- Test coverage increases on every function it touches
- Zero regressions introduced (all tests pass after every commit)
- Memory persists useful learnings that improve subsequent runs
- Calibration phase converges within 3 rounds for most users
- Average session completes within 15 outer iterations