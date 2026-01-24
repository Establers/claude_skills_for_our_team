# Refactor Clean

Safely identify and remove dead code with test verification:

1. Run dead code analysis:
   - Review linker map (`.map`) for unused sections
   - Use `nm`/`objdump` to find unreferenced symbols
   - Use `rg` to find unused static functions

2. Generate comprehensive report in .reports/dead-code-analysis.md

3. Categorize findings by severity:
   - SAFE: Unused static helpers, test-only utilities
   - CAUTION: Drivers, HAL, interrupt handlers
   - DANGER: Startup code, interrupt vectors, linker scripts

4. Propose safe deletions only

5. Before each deletion:
   - Run full test suite
   - Verify tests pass
   - Apply change
   - Re-run tests
   - Rollback if tests fail

6. Show summary of cleaned items

Never delete code without running tests first!
