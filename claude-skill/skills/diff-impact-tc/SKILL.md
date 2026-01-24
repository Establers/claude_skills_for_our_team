---
name: diff-impact-tc
description: Analyze code diffs to identify impact scope and list candidate test cases to update or rerun. Use when the user provides diffs, commit ranges, or file change lists.
---

# Diff to Impact + TC Candidates

## Quick Start

1. Ask for the diff (patch, commit range, or file list).
2. Ask for a module-to-test mapping file if available.
3. Classify the change scope (HAL, driver, interrupts/timers, protocol, boot, security).
4. Output impact scope and candidate TC list with reasons.

## Inputs to Request

- Diff or list of changed files
- Optional: module/test mapping (CSV/JSON/JSONL)
- Optional: test inventory (TC IDs + titles)

## Impact Classification Heuristics

- `hal/`, `bsp/`, `startup/` -> board/bring-up risk
- `drivers/` -> peripheral functional risk
- `interrupts/`, `isr`, `timer` -> latency/jitter risk
- `protocol/`, `comms/` -> parsing/CRC/buffer risk
- `boot/`, `update/` -> firmware update/security risk

## Output Structure

1. **Impact Scope**
   - Modules and subsystems touched
   - Risk level (Low/Medium/High) with rationale
2. **Candidate TC Updates**
   - TC IDs or titles to update
   - Reason for inclusion
3. **Regression Run List**
   - Minimal set of existing tests to rerun
4. **New TC Suggestions**
   - Only if changes introduce new behavior

## Mapping File Guidance

If mapping exists:
- Load mapping file and match changed files to TC IDs.
- Prefer direct mappings over heuristics.

If mapping does not exist:
- Use path and keyword heuristics.
- Ask user to confirm or provide mapping for future runs.

## Output Rules

- Do not claim tests were executed.
- Provide traceability from change -> impacted TC.
- Flag safety/security sensitive changes explicitly.
