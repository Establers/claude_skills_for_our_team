---
name: project-guidelines-example
description: Example project guidelines for an embedded C bare-metal firmware codebase (Renesas MCU). Use as a template for firmware repo structure, build, test, and release practices.
---

# Project Guidelines (Embedded C Bare-Metal Example)

This is a **template**. Replace MCU/toolchain/build/debug/test details when the real product codebase is available.

## Tech Stack
- **MCU**: Renesas RA/RX series
- **Runtime**: Bare-metal (no RTOS)
- **HAL/BSP**: Renesas FSP
- **Toolchain**: GCC (arm-none-eabi) or IAR
- **Build**: IDE-only (e2 studio / IAR / Keil)
- **Debug**: J-Link / OpenOCD
- **Testing**: Unity/CMock/Ceedling + host builds (if available)

## Architecture Overview

```
+-------------------+
|   Application     |
|  main loop, ISR   |
+-------------------+
         |
         v
+-------------------+
|     Drivers       |
|  sensor, comms    |
+-------------------+
         |
         v
+-------------------+
|      HAL/BSP      |
| clocks, GPIO, SPI |
+-------------------+
         |
         v
+-------------------+
|   Hardware MCU    |
+-------------------+
```

## Repository Structure

```
app/
  app_main.c
  app_state.c
  app_isr.c
bsp/
  board_init.c
  clock_config.c
drivers/
  sensor_xyz.c
  sensor_xyz.h
  uart_framing.c
hal/
  hal_gpio.c
  hal_spi.c
interrupts/
  vector_table.c
  isr_handlers.c
tests/
  test_crc16.c
  test_ringbuf.c
```

## Build & Test

- Build using IDE (e2 studio / IAR / Keil)
- Export or copy build logs when errors occur

## Flash & Debug

```bash
# Example: OpenOCD
openocd -f interface/jlink.cfg -f target/renesas_ra.cfg

# Example: GDB
arm-none-eabi-gdb build/firmware.elf
```

## Quality Gates

- [ ] Build succeeds (IDE build)
- [ ] Manual verification complete (logs/evidence)
- [ ] Unit tests pass (if automation available)
- [ ] Static analysis clean (clang-tidy/cppcheck)
- [ ] No unsafe APIs (strcpy/sprintf/strcat/gets)
- [ ] No dynamic allocation in hot paths

## Related Skills

- `coding-standards/SKILL.md` - Embedded C standards
- `embedded-patterns/SKILL.md` - Firmware patterns
- `tdd-workflow/SKILL.md` - Spec-first guidance (manual verification)
- `security-review/SKILL.md` - Firmware security checklist
- `diff-impact-tc/SKILL.md` - Diff impact analysis
