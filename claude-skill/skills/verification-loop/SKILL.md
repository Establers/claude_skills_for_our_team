---
name: verification-loop
description: Verification checklist for embedded C/bare-metal changes. Use after completing a feature or refactor to ensure build, safety checks, and diff review are done (IDE-first).
---

# Verification Loop Skill (Embedded C / Bare-Metal)

A comprehensive verification system for firmware changes.

## When to Use

Invoke this skill:
- After completing a feature or significant change
- Before creating a PR
- When you want to ensure quality gates pass

## Verification Phases

### Phase 1: Build Verification (IDE)
- Build using IDE (e2 studio / IAR / Keil)
- Capture compiler/linker output
- If build fails, STOP and fix before continuing
 - If CS+ CLI is available, use `/br` (rebuild) or `/bcb` (clean+build) and capture command output

### Phase 2: Static Analysis
- Run clang-tidy/cppcheck if available
- Record any critical warnings

### Phase 3: Unit Tests (If Available)
- Run Unity/Ceedling or host-based tests
- Report pass/fail counts

### Phase 4: HIL / Manual Tests
- Run critical hardware flows
- Record timing/latency checks
- Capture any anomalous behavior

### Phase 5: Security Scan (Lightweight)
If CLI is available:
```bash
rg -n "\\b(strcpy|sprintf|strcat|gets)\\b" src/
rg -n "\\b(malloc|calloc|realloc)\\b" src/
rg -n "API_KEY|SECRET|TOKEN" src/
```
If not, scan diffs manually for unsafe APIs and secrets.

### Phase 6: Diff Review
- Review changed files for unintended changes
- Verify ISR/main-loop boundaries and buffer sizes
- Check for missing error handling

## Output Format

```
VERIFICATION REPORT
==================

Build:     [PASS/FAIL] (IDE build log)
Static:    [PASS/FAIL] (X warnings)
Tests:     [PASS/FAIL] (X/Y passed)
HIL:       [PASS/FAIL] (notes)
Security:  [PASS/FAIL] (X issues)
Diff:      [X files changed]

Overall:   [READY/NOT READY] for PR

Issues to Fix:
1. ...
2. ...
```

## Best Practices

1. Stop on build failure
2. Flag ISR/timer changes for extra review
3. Document any manual test steps
4. Keep verification notes in the PR
