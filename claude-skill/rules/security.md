# Security Guidelines

## Mandatory Security Checks

Before ANY commit:
- [ ] No hardcoded secrets (device keys, certificates, tokens)
- [ ] Bounds checks on all buffers and lengths
- [ ] No unsafe string APIs (strcpy/sprintf/strcat/gets)
- [ ] Integer overflow/underflow guarded on size/offset math
- [ ] ISR/task concurrency safe (critical sections, atomics)
- [ ] Stack usage verified for each task
- [ ] Firmware update path authenticated (signature/CRC)
- [ ] Debug interfaces locked down for production

## Secret Management (Embedded)

```c
// NEVER: Hardcoded keys in source
static const uint8_t device_key[16] = { 0x12, 0x34, 0x56 };

// ALWAYS: Load from secure storage / OTP / secure element
bool load_device_key(uint8_t *out, size_t len) {
  if (len < DEVICE_KEY_LEN) {
    return false;
  }
  return secure_storage_read(DEVICE_KEY_SLOT, out, DEVICE_KEY_LEN);
}
```

## Input Validation (Protocols/Frames)

```c
bool parse_frame(const uint8_t *buf, size_t len, frame_t *out) {
  if ((buf == NULL) || (out == NULL) || (len < FRAME_MIN_LEN)) {
    return false;
  }

  uint16_t payload_len = (uint16_t)buf[PAYLOAD_LEN_OFFSET];
  if (payload_len > FRAME_MAX_PAYLOAD) {
    return false;
  }

  if ((payload_len + FRAME_HEADER_LEN) > len) {
    return false;
  }

  // Safe to parse now
  return true;
}
```

## Security Response Protocol

If security issue found:
1. STOP immediately
2. Use **security-reviewer** agent
3. Fix CRITICAL issues before continuing
4. Rotate any exposed secrets (if applicable)
5. Review entire codebase for similar issues
