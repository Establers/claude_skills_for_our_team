# Update Codemaps

Analyze the firmware codebase structure and update architecture documentation:

1. Scan all source files for includes, module boundaries, and dependencies
2. Generate token-lean codemaps in the following format:
   - codemaps/architecture.md - Overall firmware architecture
   - codemaps/app.md - Application/main loop/ISR
   - codemaps/drivers.md - Drivers/HAL/BSP structure
   - codemaps/interrupts.md - ISR vectors and handlers

3. Calculate diff percentage from previous version
4. If changes > 30%, request user approval before updating
5. Add freshness timestamp to each codemap
6. Save reports to .reports/codemap-diff.txt

Use simple parsing (rg/python) for analysis. Focus on high-level structure, not implementation details.
