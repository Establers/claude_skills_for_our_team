---
name: firmware-release-notes
description: Create embedded firmware release notes from diffs, commit messages, or change summaries. Use when preparing a firmware release, hotfix, or internal build note.
---

# Firmware Release Notes

## Quick Start

1. Ask for version, build ID, or date if not provided.
2. Collect change list (diff, commits, or summary).
3. Collect test results if available.
4. Produce structured release notes.

## Inputs to Request

- Version or build identifier
- Change list (diff/commits/summary)
- Optional: test results (unit/integration/HIL)
- Optional: known issues

## Output Template

- **Release**: version, date, target MCU/board
- **Highlights**: top 3-5 changes
- **Fixes**: bug fixes with module names
- **Changes**: behavior or config changes
- **Performance/Memory**: any timing/size impact
- **Compatibility**: breaking changes or migration notes
- **Security**: fixes to safety/security paths
- **Known Issues**: confirmed limitations
- **Test Summary**: only what was provided
- **Upgrade Notes**: flashing steps if changed

## Rules

- Do not claim tests or verification you did not run.
- Flag changes to bootloader, update, or security explicitly.
- Include config/flash/EEPROM migration notes when relevant.
- Keep language concise and operator-friendly.
