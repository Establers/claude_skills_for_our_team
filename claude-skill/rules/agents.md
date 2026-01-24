# Agent Orchestration

## Available Agents

Located in `~/.claude/agents/`:

| Agent | Purpose | When to Use |
|-------|---------|-------------|
| planner | Implementation planning | Complex firmware features, refactoring |
| architect | System design | Interrupt/main-loop or driver architecture decisions |
| tdd-guide | Test-driven development | New firmware logic, bug fixes |
| code-reviewer | Code review | After writing code |
| security-reviewer | Security analysis | Before commits, when handling external inputs or secrets |
| build-error-resolver | Fix build errors | When build fails |
| refactor-cleaner | Dead code cleanup | Firmware maintenance |
| doc-updater | Documentation | Updating codemaps and module docs |

## Immediate Agent Usage

No user prompt needed:
1. Complex feature requests - Use **planner** agent
2. Code just written/modified - Use **code-reviewer** agent
3. Bug fix or new feature - Use **tdd-guide** agent
4. Architectural decision - Use **architect** agent

## Parallel Task Execution

ALWAYS use parallel Task execution for independent operations:

```markdown
# GOOD: Parallel execution
Launch 3 agents in parallel:
1. Agent 1: Security analysis of protocol parser
2. Agent 2: Performance review of ISR path
3. Agent 3: Stack usage review of ISRs/main loop
```

## Multi-Perspective Analysis

For complex problems, use split role sub-agents:
- Factual reviewer
- Senior engineer
- Security expert
- Consistency reviewer
- Redundancy checker
