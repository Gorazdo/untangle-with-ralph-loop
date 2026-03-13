# untangle-with-ralph-loop

Iterative cognitive complexity reducer and test coverage generator for TypeScript/JavaScript. Calibrates to your refactoring style, then autonomously scans, covers, and untangles functions — learning from each iteration.

## How It Works

```
/calibrate (interactive, once)      /run (autonomous loop)
┌───────────────────────────┐      ┌───────────────────────────────────┐
│ 1. Bootstrap config       │      │ OUTER LOOP:                       │
│ 2. Scan codebase          │      │  1. SCAN (scanner agent)          │
│ 3. Generate 7 proposed    │      │  2. PICK highest-priority target  │
│    refactorings as diffs  │      │  3. Spawn doer agent (sonnet)     │
│ 4. User: Yes/No/Comment   │      │     ANALYZE → COVER → UNTANGLE → │
│ 5. Iterate until style    │      │     VERIFY (inner loop)           │
│    preferences converge   │      │  4. If stalled → escalate (opus)  │
│ 6. Save preferences       │      │  5. Update memory with learnings  │
└───────────────────────────┘      │  6. Re-scan, loop back            │
                                   │  7. Final report on exit          │
                                   └───────────────────────────────────┘
```

## Quick Start

```bash
# Load the plugin
claude --plugin-dir /path/to/untangle-with-ralph-loop

# 1. Calibrate (interactive, run once per project)
/untangle-with-ralph-loop:calibrate

# 2. Run autonomous refactoring loop
/untangle-with-ralph-loop:run

# Dry run — scan and show targets only
/untangle-with-ralph-loop:run --dry-run
```

## Commands

### `/untangle-with-ralph-loop:calibrate [--dry-run]`

Interactive calibration session. Run once per project:

1. **Bootstrap** — auto-detects test runner, complexity tools, source patterns
2. **Scan** — finds all functions above complexity threshold
3. **Propose** — generates 7 refactoring proposals as before/after diffs (no files modified)
4. **Review** — you rate each: Yes / No / Comment
5. **Iterate** — adjusts style and generates new proposals until 5/7 approved
6. **Save** — writes preferences to `.untangle-memory.json`

Use `--dry-run` to preview without saving.

### `/untangle-with-ralph-loop:run [--dry-run] [--max-iterations N]`

Autonomous refactoring loop. Each iteration:

1. **SCAN** — spawns scanner agent to find and rank complex functions
2. **PICK** — selects highest-priority target (complexity x isolatability)
3. **DOER** — spawns doer agent that works continuously on one function:
   - ANALYZE — deep analysis, strategy selection
   - COVER — write tests (temporal if coupled, then isolate and promote)
   - UNTANGLE — refactor one move at a time with backpressure gates
   - VERIFY — tests pass, complexity down, coverage held, signature unchanged
4. **ESCALATE** — if doer stalls on sonnet, re-spawn with opus context
5. **REMEMBER** — persist learnings to memory
6. **LOOP** — re-scan and repeat until all targets met or limit reached

## Multi-Model Architecture

| Task | Model | Rationale |
|------|-------|-----------|
| Codebase scanning, function scoring | Haiku | Fast, cheap, deterministic |
| Complexity analysis, test writing, refactoring | Sonnet | Quality + speed balance |
| Deeply entangled functions, hard problems | Opus | Maximum reasoning for high-risk |

Escalation: Sonnet stalls (2+ iterations no progress) -> Opus. Opus stalls -> human review.

## Backpressure Gates

Every change must satisfy ALL of:
- All tests pass
- Coverage did not decrease
- Complexity did not increase (hold acceptable if coverage improved)
- Function signature unchanged
- Zero `// TEMPORAL` markers at exit

If any gate fails: revert, try different approach.

## Config Files

```
Project root:
├── .untanglerc.json          # Thresholds, test runner, commands, model preferences
└── .untangle-memory.json     # Learnings: techniques, gotchas, patterns, style prefs
```

## Exit Conditions

| Condition | Trigger |
|-----------|---------|
| Success | Complexity <= 10 AND coverage >= 80% AND zero temporal markers |
| Stalled | 3 consecutive iterations with no improvement + no ideas |
| Hard limit | Max iterations reached (default: 15) |
| Human review | Both Sonnet and Opus stalled |

## Language Support

v1: TypeScript / JavaScript (`.ts`, `.tsx`, `.js`, `.jsx`)

## Author

gorazdo
