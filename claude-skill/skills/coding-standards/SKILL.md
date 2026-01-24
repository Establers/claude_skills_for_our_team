---
name: coding-standards
description: Embedded C coding standards and best practices for firmware, drivers, and bare-metal systems. Use when writing or reviewing C/C++ firmware, HAL/driver code, or ISR/main-loop logic.
---

# Coding Standards & Best Practices (Embedded C)

## Code Quality Principles

### 1. Readability First
- Code is read more than written
- Clear names for registers, pins, and peripherals
- Consistent formatting across modules
- Prefer explicit over clever

### 2. KISS (Keep It Simple)
- Small, testable functions
- Avoid complex macros
- No premature optimization

### 3. DRY (Don't Repeat Yourself)
- Extract common HAL utilities
- Share peripheral helpers across modules
- Avoid copy-paste register sequences

### 4. YAGNI
- Don't implement features until needed
- Avoid speculative abstraction layers

## Embedded C Standards

### Naming

```c
// GOOD: descriptive, consistent
static status_t adc_calibrate(adc_handle_t *adc);
static void uart_rx_isr(void);

// BAD: unclear
void do_it(void);
int f(int x);
```

### Braces Style (Team Rule)

```c
// REQUIRED
if (condition)
{
  do_work();
}

// NOT ALLOWED
if (condition) {
  do_work();
}
```

### Fixed-Width Types

```c
// GOOD
uint32_t ticks;
int16_t temperature_c;
size_t length;

// BAD
int ticks;
long temperature;
```

### Header Guards + Module Structure

```c
// module.h
#ifndef MODULE_H
#define MODULE_H

status_t module_init(void);
status_t module_start(void);
status_t module_stop(void);

#endif
```

### Const + Volatile

```c
// GOOD: const input, volatile for registers only
status_t spi_write(const uint8_t *data, size_t len);
volatile uint32_t * const UART_DR = (uint32_t *)0x40004000U;
```

### Error Handling

```c
status_t i2c_read(i2c_handle_t *i2c, uint8_t addr, uint8_t *out, size_t len) {
  if ((i2c == NULL) || (out == NULL) || (len == 0U)) {
    return STATUS_INVALID_ARG;
  }
  return i2c_hw_read(i2c, addr, out, len);
}
```

### Memory Safety

```c
// GOOD: bounds-checked copy
if (len <= sizeof(dst)) {
  memcpy(dst, src, len);
}

// BAD: unsafe APIs
strcpy(dst, src);
sprintf(buf, "%s", src);
```

## Bare-Metal Guidelines

- ISRs should do minimal work
- Defer processing to main loop via flags/ring buffers
- Avoid blocking calls in ISRs
- Verify stack usage and interrupt nesting
- Prefer static allocation and fixed-size buffers
- Static variables must have explicit **clear/init** location **and** the init function must be called (team rule)

## File Organization

```
app/
  app_main.c
  app_state.c
  app_isr.c
bsp/
  board_init.c
hal/
  hal_gpio.c
  hal_uart.c
drivers/
  sensor_xyz.c
  sensor_xyz.h
```

## Comments & Documentation

Explain **why**, not **what**:

```c
// Use exponential backoff to avoid saturating the I2C bus after faults
retry_delay_ms = MIN(retry_delay_ms * 2U, 1000U);
```

## Code Smells to Avoid

- Deep nesting (>4 levels)
- Large functions (>60 lines)
- Recursion or VLAs in firmware
- Hidden heap allocation
- Magic numbers without named constants

**Remember**: Clarity and determinism are priorities in embedded systems.
