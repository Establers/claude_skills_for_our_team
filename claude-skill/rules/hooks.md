# Hooks System

## Hook Types

- **PreToolUse**: Before tool execution (validation, parameter modification)
- **PostToolUse**: After tool execution (auto-format, checks)
- **Stop**: When session ends (final verification)

## Current Hooks (in ~/.claude/settings.json)

### PreToolUse
- **debug server blocker**: Blocks OpenOCD/J-Link/pyOCD servers outside tmux for log access
- **git push review**: Opens editor for review before push
- **doc blocker**: Blocks creation of unnecessary .md/.txt files (SKILL.md allowed; docs/codemaps/.reports/learned paths allowed)

### PostToolUse
- **PR creation**: Logs PR URL and GitHub Actions status
- **clang-format**: Auto-formats C/C++/ASM files after edit
- **dynamic allocation warning**: Warns about malloc/calloc/realloc usage
- **unsafe string warning**: Warns about strcpy/sprintf/strcat/gets usage

### Stop
- **risky API audit**: Checks modified C/C++ files for dynamic allocation and unsafe string APIs
- **session end**: Persists session state
- **continuous learning**: Evaluates session for extractable patterns

## Auto-Accept Permissions

Use with caution:
- Enable for trusted, well-defined plans
- Disable for exploratory work
- Never use dangerously-skip-permissions flag
- Configure `allowedTools` in `~/.claude.json` instead

## TodoWrite Best Practices

Use TodoWrite tool to:
- Track progress on multi-step tasks
- Verify understanding of instructions
- Enable real-time steering
- Show granular implementation steps

Todo list reveals:
- Out of order steps
- Missing items
- Extra unnecessary items
- Wrong granularity
- Misinterpreted requirements
