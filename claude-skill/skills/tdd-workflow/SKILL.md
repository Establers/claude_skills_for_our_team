---
name: tdd-workflow
description: Spec-first workflow for embedded C/bare-metal when automated tests cannot run. Use when adding drivers, interrupt handlers, protocol parsers, or safety-critical logic.
---

# Spec-First Workflow (Testless)

## Quick Start

1. Define the API (header + prototypes)
2. Write a manual test plan (cases + expected results)
3. Implement minimal code
4. Record verification evidence (IDE build + logs)
5. Add TODOs for future automated tests

## Test Levels (Manual)

### Unit-Level Checks
- Known vectors (CRC, parsers, ring buffers)
- Boundary values and error paths

### Integration Checks
- HAL/driver behavior on target
- ISR/main-loop interactions

### HIL Checks
- Timing/latency on real hardware
- Power/reset behavior

## Example: Ring Buffer Manual Plan

```c
// ringbuf.h
ringbuf_t ringbuf_init(uint8_t *buf, size_t size);
```

Test vectors should include:
- Push/pop basic
- Full buffer handling
- Empty buffer handling

## Evidence Checklist

- IDE build log (no errors)
- Serial log or scope trace
- Manual test checklist filled

## Notes

- Prefer static allocation in tests as well
- If a module touches hardware, split logic from HAL to enable future unit tests
