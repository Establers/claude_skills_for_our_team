# Testing Requirements

## Automated Tests Unavailable

This project currently cannot run automated tests from CLI.
Use **manual verification** and **IDE build evidence** instead.

## Verification Expectations

Required where applicable:
1. **IDE Build** - Clean build with full logs captured
2. **Manual Test Plan** - Steps, expected results, and evidence
3. **Static Analysis** - clang-tidy/cppcheck/MISRA checks if available

## Recommended Tooling

- **Unity/CMock/Ceedling** or **CppUTest** (documented for future enablement)
- **Renesas FSP unit test framework** if available in the SDK
- **Manual test logs** (IDE console output, serial logs, oscilloscope traces)

## Troubleshooting Test Failures

1. Use **tdd-guide** agent for spec-first test plans
2. Check timing assumptions and hardware setup
3. Verify mocks/fakes match hardware behavior
4. Fix implementation, not tests (unless tests are wrong)

## Agent Support

- **tdd-guide** - Use PROACTIVELY to write manual test plans and vectors
- **build-error-resolver** - Use when IDE build breaks
