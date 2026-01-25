# Coding Style

## Determinism (CRITICAL)

Avoid dynamic allocation in firmware unless explicitly required:

```c
// BAD: Heap allocation in runtime path
uint8_t *buf = malloc(256);

// GOOD: Static or stack allocation
uint8_t buf[256];
```

## Const-Correctness

```c
// GOOD: Inputs are const, outputs explicit
status_t driver_write(const uint8_t *data, size_t len);

// BAD: Mutates inputs implicitly
status_t driver_write(uint8_t *data, size_t len);
```

## File Organization

MANY SMALL FILES > FEW LARGE FILES:
- High cohesion, low coupling
- 200-400 lines typical, 800 max
- One module per file pair: `module.c` + `module.h`
- Keep ISR code minimal; defer work to main loop or deferred handlers

## Error Handling

ALWAYS return explicit status codes:

```c
status_t flash_write(uint32_t addr, const uint8_t *data, size_t len) {
  if ((data == NULL) || (len == 0U)) {
    return STATUS_INVALID_ARG;
  }
  if (!flash_is_aligned(addr, len)) {
    return STATUS_INVALID_ARG;
  }
  return flash_hw_write(addr, data, len);
}
```

## Input Validation

Validate all external inputs (UART/CAN/SPI/Network):

```c
bool parse_packet(const uint8_t *buf, size_t len, packet_t *out) {
  if ((buf == NULL) || (out == NULL) || (len < PACKET_MIN_LEN)) {
    return false;
  }
  if (buf[0] != PACKET_MAGIC) {
    return false;
  }
  return true;
}
```

## Code Quality Checklist

Before marking work complete:
- [ ] Code is readable and well-named
- [ ] Functions are small (<60 lines)
- [ ] Files are focused (<800 lines)
- [ ] No deep nesting (>4 levels)
- [ ] Explicit error handling (status codes)
- [ ] No unsafe string APIs (strcpy/sprintf/strcat/gets)
- [ ] No hidden heap allocation in hot paths
- [ ] Use fixed-width types (`uint32_t`, `int16_t`)
- [ ] Volatile used only for hardware registers or ISR-shared flags
- [ ] No off-by-one errors (bounds, len-1)
- [ ] No array index out-of-bounds risks
- [ ] No assignment-vs-comparison mistakes (`=` vs `==`)
- [ ] No operator precedence pitfalls (use parentheses)
- [ ] No signed/unsigned mixing hazards
- [ ] `sizeof` used on the correct object (array vs pointer)
- [ ] All variables initialized before use
