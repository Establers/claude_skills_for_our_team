---
name: refactor-suggestions
description: Suggest safe refactoring steps for messy or hard-to-read embedded C firmware code while preserving behavior. Use when the user asks to clean up, simplify, reduce duplication, improve readability, or propose a refactor plan after code review.
---

# Refactor Suggestions (Embedded C)

## Quick Start
1. Identify code smells and fragile areas.
2. Propose small, behavior-preserving refactors in a safe order.
3. Provide a manual verification checklist (IDE/CS+ rebuild + runtime checks).

## Guardrails
- Preserve observable behavior, register access order, and error handling.
- Do not change ISR latency or timing-critical loops without explicit approval.
- Keep static allocation; avoid heap usage.
- Respect volatile, critical sections, and hardware sequencing.

## Common Refactor Moves
- Extract small helper functions from long procedures.
- Split responsibilities (app / hal / driver).
- Replace magic numbers with named constants or enums.
- De-duplicate register configuration blocks.
- Normalize return codes and error paths.
- Wrap protocol parsing or ring buffer logic behind a small API.

## Output Format
1. **Smells Found**
2. **Refactor Plan** (ordered steps)
3. **Suggested Edits** (minimal patch snippets)
4. **Manual Verification** (build/rebuild + runtime observations)

## Minimal Example

```c
// before
void adc_task(void) {
  if (adc_ready()) {
    uint16_t v = adc_read();
    if (v > 4095) v = 4095;
    log_value(v);
  }
}

// after (extract helper, keep behavior)
static uint16_t clamp_adc(uint16_t v) {
  return (v > 4095U) ? 4095U : v;
}
void adc_task(void) {
  if (adc_ready()) {
    uint16_t v = clamp_adc(adc_read());
    log_value(v);
  }
}
```
