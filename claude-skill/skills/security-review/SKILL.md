---
name: security-review
description: Use this skill when handling firmware security: input validation, buffer safety, cryptographic material, secure boot/updates, or production hardening. Provides embedded-focused security checklist and patterns.
---

# Firmware Security Review

## When to Use
- Adding protocol parsers (UART/CAN/SPI/Network)
- Handling secrets/keys/certificates
- Implementing firmware updates or bootloaders
- Exposing debug or diagnostic interfaces

## Core Checklist

### 1. Memory Safety
- [ ] All buffer lengths validated before use
- [ ] No unsafe APIs (strcpy/sprintf/strcat/gets)
- [ ] memcpy/memmove guarded with bounds checks
- [ ] Integer overflow checks for size math

### 2. Concurrency Safety
- [ ] ISR/task shared data protected (critical section/atomic)
- [ ] No blocking calls in ISR
- [ ] Stack sizes validated

### 3. Secrets & Keys
- [ ] No hardcoded secrets
- [ ] Keys stored in secure element/OTP
- [ ] Secrets not logged

### 4. Boot & Update
- [ ] Firmware images authenticated (signature)
- [ ] CRC/hash validated before boot
- [ ] Rollback protection if applicable

### 5. Debug/Production Hardening
- [ ] JTAG/SWD locked or disabled in production
- [ ] Debug UART disabled or authenticated

## Example: Safe Frame Parsing

```c
bool parse_frame(const uint8_t *buf, size_t len, frame_t *out) {
  if ((buf == NULL) || (out == NULL) || (len < FRAME_MIN_LEN)) {
    return false;
  }
  uint16_t payload_len = buf[PAYLOAD_LEN_OFFSET];
  if (payload_len > FRAME_MAX_PAYLOAD) {
    return false;
  }
  if ((payload_len + FRAME_HEADER_LEN) > len) {
    return false;
  }
  return true;
}
```

## Response Protocol

If a security issue is found:
1. STOP immediately
2. Fix CRITICAL issues first
3. Review similar code paths for the same class of bug
4. Document fixes and add regression tests
