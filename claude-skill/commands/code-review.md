# Code Review

Comprehensive security and quality review of uncommitted changes:

1. Get changed files: git diff --name-only HEAD

2. For each changed file, check for:

**Security Issues (CRITICAL):**
- Buffer overflows or unchecked memcpy/memmove/strncpy lengths
- Unsafe string APIs (strcpy/sprintf/strcat/gets)
- Integer overflow/underflow in size/offset math
- Missing bounds checks on external inputs (UART/CAN/SPI/Network)
- Concurrency hazards (ISR/main-loop data races, missing critical sections)
- Hardcoded secrets/keys/certificates

**Code Quality (HIGH):**
- Functions > 60 lines
- Files > 800 lines
- Nesting depth > 4 levels
- Missing error handling / ignored return values
- Misuse of volatile (used for thread safety instead of atomics/critical sections)
- Dynamic allocation in runtime/ISR paths
- Off-by-one errors in loops (bounds, len-1)
- Array index out-of-bounds risks
- Assignment vs comparison mistakes (`=` vs `==`)
- Logic errors (`&&`/`||`) and inverted conditions
- Operator precedence pitfalls (missing parentheses)
- Signed/unsigned mixing causing underflow/overflow
- `sizeof` misuse (pointer vs array)
- Uninitialized variables or stale flags

**Best Practices (MEDIUM):**
- Magic numbers without named constants
- Recursion or VLAs in embedded code
- Blocking calls inside ISRs
- Missing manual verification evidence for new logic
- Logging in tight loops without rate limiting

3. Generate report with:
   - Severity: CRITICAL, HIGH, MEDIUM, LOW
   - File location and line numbers
   - Issue description
   - Suggested fix

4. Block commit if CRITICAL or HIGH issues found

Never approve code with security vulnerabilities!
