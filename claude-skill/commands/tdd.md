---
description: Spec-first workflow when automated tests cannot run. Capture test plan and verification evidence.
---

# TDD Command (Testless Mode)

This command invokes the **tdd-guide** agent to enforce a **spec-first** workflow when automated tests cannot be executed.

## What This Command Does

1. **Scaffold Interfaces** - Define structs/APIs first
2. **Write Test Plan** - Manual test cases + expected results
3. **Implement Minimal Code** - Smallest change to satisfy requirements
4. **Verification Checklist** - IDE build + static analysis + manual steps
5. **Document Evidence** - Logs/notes for traceability

## When to Use

Use `/tdd` when:
- Implementing new firmware features
- Adding new drivers/modules
- Fixing bugs (document reproduction + manual verification)
- Refactoring existing code
- Building safety-critical logic

## How It Works

The tdd-guide agent will:

1. **Define interfaces** for inputs/outputs
2. **Write a manual test plan** (since tests cannot run)
3. **Implement minimal changes**
4. **Create a verification checklist**
5. **Record evidence** (IDE build logs, serial output, scope traces)

## Spec-First Cycle

```
PLAN -> IMPLEMENT -> VERIFY -> RECORD
```

## Example Usage

```
User: /tdd I need a CRC-16 function for UART frames

Agent (tdd-guide):
# Spec-First Session: CRC-16

## Step 1: Define Interface (SCAFFOLD)

// crc16.h
uint16_t crc16_ccitt(const uint8_t *data, size_t len);

## Step 2: Manual Test Plan
- TC-CRC-001: Known vector 0x3132333435 => 0x31C3
- TC-CRC-002: Empty input => 0xFFFF
- TC-CRC-003: Max length buffer => no overflow

## Step 3: Implement Minimal Code
// crc16.c
uint16_t crc16_ccitt(const uint8_t *data, size_t len) { ... }

## Step 4: Verification Checklist
- IDE build passes
- Static analysis clean (if available)
- Manual verification of TC-CRC-001

## Step 5: Evidence
- IDE build log attached
- UART test log attached
```

## Best Practices

- Write the **test plan first**
- Keep changes small and verifiable
- Record evidence for every claim
- Add TODOs for future automated tests

## Integration with Other Commands

- Use `/plan` first to understand what to build
- Use `/build-and-fix` if IDE build errors occur
- Use `/code-review` to review implementation
- Use `/verification-loop` to finalize

## Related Agents

This command invokes the `tdd-guide` agent located at:
`~/.claude/agents/tdd-guide.md`

And can reference the `tdd-workflow` skill at:
`~/.claude/skills/tdd-workflow/`
