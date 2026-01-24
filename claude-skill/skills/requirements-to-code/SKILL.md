---
name: requirements-to-code
description: Convert firmware requirements into a bare-metal C design and code skeleton. Use when the user provides requirements without existing code and wants proposed functions, modules, and minimal implementation steps.
---

# Requirements to Code (Bare-Metal)

## Quick Start

1. Restate requirements as atomic items.
2. Propose module boundaries (app/hal/drivers/interrupts).
3. Draft C headers and minimal C stubs.
4. Provide a manual verification plan (since tests are unavailable).

## Inputs to Request

- Requirements text (SRS, bullet list, or spec notes)
- Target MCU/board (if known)
- Peripherals involved (UART/SPI/I2C/ADC/GPIO)
- Timing constraints (Hz, latency, jitter)

## Output Structure

1. **Requirements Summary** (REQ-001, REQ-002...)
2. **Module Plan** (files + responsibilities)
3. **API Sketch** (header prototypes)
4. **Minimal Code Skeleton** (C stubs)
5. **Manual Test Plan** (steps + expected results)

## Template (Example)

```c
// app_main.c
int main(void) {
  bsp_init();
  app_init();
  while (1) {
    app_tick();
  }
}

// app.h
void app_init(void);
void app_tick(void);
```

## Rules

- Keep ISRs minimal; defer work to main loop via flags/ring buffers.
- Prefer static allocation and fixed-size buffers.
- Validate all external inputs (lengths, CRC, bounds).
- Avoid unsafe string APIs (strcpy/sprintf/strcat/gets).
