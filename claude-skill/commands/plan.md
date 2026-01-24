---
description: Restate requirements, assess risks, and create step-by-step implementation plan. WAIT for user CONFIRM before touching any code.
---

# Plan Command

This command invokes the **planner** agent to create a comprehensive implementation plan before writing any code.

## What This Command Does

1. **Restate Requirements** - Clarify what needs to be built
2. **Identify Risks** - Surface potential issues and blockers
3. **Create Step Plan** - Break down implementation into phases
4. **Wait for Confirmation** - MUST receive user approval before proceeding

## When to Use

Use `/plan` when:
- Starting a new feature
- Making significant architectural changes
- Working on complex refactoring
- Multiple files/modules will be affected
- Requirements are unclear or ambiguous

## How It Works

The planner agent will:

1. **Analyze the request** and restate requirements in clear terms
2. **Break down into phases** with specific, actionable steps
3. **Identify dependencies** between modules/drivers/interrupts
4. **Assess risks** and potential blockers
5. **Estimate complexity** (High/Medium/Low)
6. **Present the plan** and WAIT for your explicit confirmation

## Example Usage

```
User: /plan Add a timer-based SPI sensor sampler at 100 Hz and publish over UART

Agent (planner):
# Implementation Plan: SPI Sensor Sampler + UART Publisher (Bare-Metal)

## Requirements Restatement
- Add SPI driver wrapper for the target sensor
- Use a hardware timer ISR to trigger 100 Hz sampling
- Publish samples over UART with framing and CRC
- Handle errors and timeouts safely

## Implementation Phases

### Phase 1: Driver Bring-up
- Add SPI init and chip-select control in HAL
- Implement sensor reset and ID verification
- Verify read/write register functions with unit tests or mock

### Phase 2: ISR + Main Loop Buffering
- Configure timer ISR for 100 Hz tick
- In ISR, capture minimal data and push to ring buffer
- In main loop, drain buffer and process samples

### Phase 3: UART Framing
- Define frame format (header, payload, CRC)
- Implement encoder/decoder with bounds checks
- Add UART TX using DMA or non-blocking polling

### Phase 4: Integration + Tests
- Integrate in main/app init
- Add host-based tests for framing and CRC
- Add hardware test to verify timing and data integrity

## Dependencies
- SPI HAL (Renesas FSP)
- Timer/interrupt configuration
- UART driver and DMA (optional)

## Risks
- HIGH: Timing jitter at 100 Hz if UART blocks
- MEDIUM: SPI bus contention with other peripherals
- MEDIUM: ISR overrun if sampling work is too heavy
- LOW: CRC mismatch due to endianness

## Estimated Complexity: MEDIUM
- Driver: 2-4 hours
- ISR/buffering: 2-3 hours
- Framing/CRC: 2-3 hours
- Tests: 2-4 hours
- Total: 8-14 hours

**WAITING FOR CONFIRMATION**: Proceed with this plan? (yes/no/modify)
```

## Important Notes

**CRITICAL**: The planner agent will **NOT** write any code until you explicitly confirm the plan with "yes" or "proceed" or similar affirmative response.

If you want changes, respond with:
- "modify: [your changes]"
- "different approach: [alternative]"
- "skip phase 2 and do phase 3 first"

## Integration with Other Commands

After planning:
- Use `/tdd` to implement with spec-first manual verification
- Use `/build-and-fix` if build errors occur
- Use `/code-review` to review completed implementation

## Related Agents

This command invokes the `planner` agent located at:
`~/.claude/agents/planner.md`
