---
description: Calibrate refactoring style — scan codebase, generate proposed refactorings as diffs for review, learn your preferences. Run before the first autonomous session.
---

# Untangle Calibration

Arguments: $ARGUMENTS (supports `--dry-run`)

You are calibrating the plugin to the user's refactoring taste. This is an interactive session — you generate proposed refactorings, the user reviews them, and you learn their preferences.

**CRITICAL RULE: You MUST NOT use Write, Edit, or any file-modification tools during calibration. All proposed refactorings are shown as text output in code blocks. You are generating hypothetical diffs, not applying changes.**

---

## Phase 1: Bootstrap Config

Output: `🔧 Setting up... ⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜ 5%`

### 1a. Check for existing config

Read `.untanglerc.json` at the project root. If it exists, load it and skip to 1c.

### 1b. Auto-detect project configuration

If no `.untanglerc.json` exists, detect:

**Test runner:**
- Look for `vitest.config.ts`, `vitest.config.js` → Vitest
- Look for `jest.config.ts`, `jest.config.js`, `jest.config.json` → Jest
- Check `package.json` for `"vitest"` or `"jest"` in dependencies/devDependencies
- Check `package.json` `"scripts"."test"` for runner name
- If ambiguous: ask the user which test runner they use

**Test command:** Infer from runner:
- Vitest: `npx vitest run`, single file: `npx vitest run {file}`, coverage: `npx vitest run --coverage --reporter=json`
- Jest: `npx jest`, single file: `npx jest {file}`, coverage: `npx jest --coverage --json`

**Test file pattern:** Glob existing test files to infer pattern (e.g., `src/**/__tests__/*.test.ts` or `src/**/*.spec.ts`)

**Complexity tool:** Check if `eslint-plugin-sonarjs` is in `node_modules` or `package.json`. If present, use it. Otherwise, use Claude fallback.

**Source files:** Default to `["src/**/*.ts", "src/**/*.tsx", "src/**/*.js", "src/**/*.jsx"]`. Adjust based on project structure.

Write `.untanglerc.json`:
```json
{
  "version": "1.0",
  "defaults": {
    "complexityThreshold": 10,
    "coverageThreshold": 80,
    "maxOuterIterations": 15,
    "maxInnerIterationsPerFunction": 10
  },
  "testRunner": "[detected]",
  "testCommand": "[detected]",
  "testSingleFile": "[detected]",
  "coverageCommand": "[detected]",
  "coverageReportPath": "[detected]",
  "testFilePattern": "[detected]",
  "complexityTool": "[detected or 'claude-fallback']",
  "sourceGlobs": ["src/**/*.ts", "src/**/*.tsx"],
  "excludeGlobs": ["node_modules", "dist", "build", "*.test.*", "*.spec.*", "__tests__"],
  "models": {
    "scan": "haiku",
    "refactor": "sonnet",
    "hard": "opus"
  }
}
```

### 1c. Initialize memory

Read `.untangle-memory.json`. If it does not exist, create it:
```json
{
  "version": "1.0",
  "projectPatterns": {
    "testCommand": "",
    "testFilePattern": "",
    "testRunner": "",
    "conventions": []
  },
  "refactoringPatterns": [],
  "gotchas": [],
  "patternRegistry": [],
  "stylePreferences": {
    "calibratedOn": null,
    "preferences": []
  },
  "completedFunctions": [],
  "humanReviewRequired": [],
  "summary": ""
}
```

Output: `🔧 Config ready ██⬜⬜⬜⬜⬜⬜⬜⬜ 10%`

Show a brief summary: project name, file count, test runner, complexity tool.

---

## Phase 2: Scan for Candidates

Output: `🔍 Scanning codebase... ██⬜⬜⬜⬜⬜⬜⬜⬜ 15%`

Spawn the scanner agent to find all functions exceeding the complexity threshold:

Use the Agent tool:
- `subagent_type`: `untangle-with-ralph-loop:scanner`
- `description`: `Scan codebase for complex functions`
- Provide: source globs, exclude globs, complexity threshold from `.untanglerc.json`

Wait for scanner results. Parse the ranked target list.

Output: `🔍 Found [N] functions above complexity threshold ████⬜⬜⬜⬜⬜⬜ 20%`

---

## Phase 3: Generate Calibration Proposals

Output: `📝 Generating refactoring proposals... ████⬜⬜⬜⬜⬜⬜ 25%`

### 3a. Select 7 diverse candidates

From the scanner's ranked list, select 7 functions that represent diverse problem types:
- At least 2 with high complexity (top of the list)
- At least 2 with moderate complexity (middle of the list)
- Try to cover different problem types: deep-nesting, boolean-chain, too-many-responsibilities, etc.
- Try to cover different files/modules (avoid picking 7 from the same file)

### 3b. Generate proposed refactorings

For EACH of the 7 candidates:

1. Read the function's full source code using the Read tool
2. Analyze: what makes it complex? What refactoring strategy would reduce complexity?
3. Generate a proposed refactored version IN YOUR REASONING (do NOT write to disk)
4. Present both versions to the user

**Presentation format for each proposal:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📋 Proposal [N]/7: `[functionName]()` in [file]:[line]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Problem: Cognitive complexity [score] — [problem types]
Strategy: [what refactoring approach you'd use]

BEFORE:
```[language]
[original function code]
```

AFTER:
```[language]
[proposed refactored code]
```

What changed: [1-2 sentence explanation of the structural changes]

Your verdict?
  ✅ Yes, exactly — this is the kind of refactoring I want
  ❌ No, not like this — I don't want this kind of change
  💬 Comment — [tell me what's wrong or what you'd prefer]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

Present all 7 proposals. Then ask the user to provide their verdicts.

Output: `📝 Proposals ready — awaiting your review ██████⬜⬜⬜⬜ 30%`

---

## Phase 4: Collect Feedback and Iterate

Wait for the user to respond with verdicts for each proposal.

### 4a. Process feedback

For each proposal:
- **Yes** → record the refactoring technique/strategy as `type: "approved"` with a description
- **No** → record as `type: "rejected"` with the strategy that was used
- **Comment** → record as `type: "comment"` with the user's exact text

### 4b. Check convergence

Count the "Yes" verdicts:
- **5 or more "Yes" out of 7** → Calibration converged. Proceed to Phase 5.
- **Fewer than 5** → Generate a new batch.

### 4c. Generate new batch (if not converged)

Adjust your refactoring bias based on feedback:
- **Avoid** techniques/strategies that were rejected
- **Lean into** techniques/strategies that were approved
- **Incorporate** specific feedback from comments

Select 7 new candidates (different functions if possible, or the same functions with different approaches if the user's feedback was about style, not target selection).

Generate new proposals following the same format as Phase 3.

**Cap at 4 calibration rounds.** If after 4 rounds convergence hasn't been reached, default to a conservative refactoring style and note it:
```
⚠️ Calibration capped at 4 rounds. Defaulting to conservative style:
  - Prefer guard clauses and early returns
  - One responsibility per function
  - No aggressive extraction
  - Preserve existing patterns
```

Output progress after each round:
- Round 1: `██████⬜⬜⬜⬜ 30%`
- Round 2: `███████⬜⬜⬜ 50%`
- Round 3: `████████⬜⬜ 65%`
- Round 4: `█████████⬜ 80%`

---

## Phase 5: Save Preferences

Output: `💾 Saving preferences... █████████⬜ 85%`

### 5a. Save style preferences to memory

Update `.untangle-memory.json`:
- Set `stylePreferences.calibratedOn` to today's date
- Add all collected preferences to `stylePreferences.preferences[]`
- Update `projectPatterns` with detected conventions
- Regenerate the `summary` field as a human-readable paragraph

### 5b. Handle --dry-run

If `$ARGUMENTS` contains `--dry-run`:
- Show all the preferences that WOULD be saved
- Do NOT write any files
- Output: "Dry run complete. No files were written."
- STOP

### 5c. Ask about gitignore

Ask the user: **"Should `.untanglerc.json` and `.untangle-memory.json` be added to `.gitignore` (personal config) or committed (shared with team)?"**

If gitignore: check if `.gitignore` exists and append the two filenames.

---

## Phase 6: Done

Output: `✅ Calibration complete! ██████████ 100%`

```
✅ Calibration complete!

Preferences saved:
  Approved: [N] refactoring patterns
  Rejected: [N] patterns to avoid
  Comments: [N] style notes

Config: .untanglerc.json
Memory: .untangle-memory.json

▶️  Start autonomous refactoring:
    /untangle-with-ralph-loop:run

📋 View config:
    cat .untanglerc.json

🔄 Recalibrate:
    /untangle-with-ralph-loop:calibrate
```
