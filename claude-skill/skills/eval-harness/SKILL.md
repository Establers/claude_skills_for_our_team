---
name: eval-harness
description: Eval-driven development harness for embedded C/bare-metal work. Use to define capability/regression evals and produce structured evaluation reports from IDE build logs, static analysis, and manual tests.
---

# Eval Harness Skill (Embedded C / Bare-Metal)

A formal evaluation framework for embedded firmware changes, treating evals as the "unit tests of AI development".

## Philosophy

- Define expected behavior **before** implementation
- Use evals to prevent regressions
- Record evidence (IDE build logs, static analysis, HIL results)

## Eval Types

### Capability Evals
Test if a new behavior works:
```markdown
[CAPABILITY EVAL: uart-framing]
Task: UART framing with CRC validation
Success Criteria:
  - [ ] Valid frame accepted
  - [ ] Invalid CRC rejected
  - [ ] Max payload handled without overflow
Expected Output: Pass/fail evidence (log or test trace)
```

### Regression Evals
Ensure existing behavior remains intact:
```markdown
[REGRESSION EVAL: boot-flow]
Baseline: v1.2.3
Tests:
  - boot-to-main: PASS/FAIL
  - gpio-init: PASS/FAIL
  - uart-console: PASS/FAIL
Result: X/Y passed (previously Y/Y)
```

## Grader Types

### 1. Evidence-Based (IDE/Logs)
Use IDE build logs and test traces:
```markdown
Evidence:
- IDE build log (no errors)
- Static analysis: 0 critical warnings
- HIL: 3/3 samples within timing tolerance
```

### 2. Code-Based (Deterministic Checks)
If CLI tools are available, use simple checks:
```bash
# Find unsafe APIs
rg -n "\\b(strcpy|sprintf|strcat|gets)\\b" src/

# Check for ISR flag handling
rg -n "volatile.*flag|ringbuf" src/
```

### 3. Human Grader
Flag for manual review:
```markdown
[HUMAN REVIEW REQUIRED]
Change: Timer ISR refactor
Reason: Timing-critical path
Risk Level: HIGH
```

## Metrics

- pass@1: first-attempt success rate
- pass@3: success within 3 attempts
- pass^3: 3 consecutive successes (critical paths)

## Eval Workflow

### 1. Define (Before Coding)
```markdown
## EVAL DEFINITION: spi-sensor-bringup

Capability Evals:
- [ ] Read sensor ID register
- [ ] Handle invalid ID
- [ ] Recover after timeout

Regression Evals:
- [ ] Boot flow unchanged
- [ ] UART console still works
```

### 2. Implement
Write code to satisfy evals.

### 3. Evaluate
Collect evidence (IDE build logs, static analysis, manual tests).

### 4. Report
```markdown
EVAL REPORT: spi-sensor-bringup
==============================
Capability: 3/3 passed (pass@1: 100%)
Regression: 2/2 passed (pass^2: 100%)
Status: READY FOR REVIEW
Evidence: IDE build log + HIL trace
```

## Eval Storage

```
.claude/
  evals/
    feature-xyz.md
    feature-xyz.log
    baseline.json
```

## Best Practices

1. Define evals **before** implementation
2. Prefer deterministic evidence
3. Flag timing/ISR changes for human review
4. Keep evals small and repeatable
