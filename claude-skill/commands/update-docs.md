# Update Documentation

Sync documentation from source-of-truth:

1. Read build configuration
   - IDE project settings (e2 studio / IAR / Keil)
   - If CS+ CLI is available, document `/bb` (build), `/br` (rebuild), `/bcb` (clean+build), `/bc` (clean)
   - If dependency output is needed, note `/odp` and output folder behavior
   - If present, read `claude-skill/config/csplus.json` for `csplus_exe`, `mtpj_glob`, and default build mode
   - Generate build & flash steps as GUI instructions

2. Read config headers (e.g., config/*.h)
   - Extract compile-time options
   - Document purpose and defaults

3. Generate docs/CONTRIB.md with:
   - Development workflow
   - Build/flash steps
   - Toolchain setup
   - Testing procedures

4. Generate docs/RUNBOOK.md with:
   - Release/flash procedures
   - Debug and recovery steps
   - Common issues and fixes
   - Rollback procedures

5. Identify obsolete documentation:
   - Find docs not modified in 90+ days
   - List for manual review

6. Show diff summary

Single source of truth: build scripts and config headers
