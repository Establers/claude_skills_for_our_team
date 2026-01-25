# Build and Fix

Incrementally fix embedded C build errors:

1. Run build:
   - If CLI build is unavailable, use IDE build (e2 studio / IAR / Keil) and capture the error log.
   - Paste the full compiler/linker output into the session.
   - If CS+ CLI is available, locate the `.mtpj` in the repo and run `/br` (rebuild) for clean builds.
   - Keep CS+ path in `claude-skill/config/csplus.json` and reuse it for builds.
   - Capture the command prompt output as the build log.

2. Parse error output:
   - Group by file
   - Sort by severity (compiler errors, then linker errors)

3. For each error (from the IDE log):
   - Show error context (5 lines before/after)
   - Explain the root cause (include paths, missing prototypes, type mismatch, linker symbols)
   - Propose fix
   - Apply fix
   - Re-run build
   - Verify error resolved

4. Stop if:
   - Fix introduces new errors
   - Same error persists after 3 attempts
   - User requests pause

5. Show summary:
   - Errors fixed
   - Errors remaining
   - New errors introduced

Fix one error at a time for safety!
