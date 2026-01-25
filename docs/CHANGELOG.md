# Changelog

## Unreleased
- New: `claude-skill/skills/refactor-suggestions/SKILL.md` (리팩터링 제안 스킬 추가)
- Docs: README의 변경 이력을 `docs/CHANGELOG.md`로 이동

## Embedded C bare-metal 전환 (기존 변경 내역)
- Settings: `claude-skill/settings.json`
  - 디버그 서버(OpenOCD/J-Link/pyOCD 등) tmux 강제
  - CLI 빌드 관련 tmux 리마인더 제거 (IDE 빌드 전제)
  - C/C++/ASM 파일 clang-format 자동 적용
  - 동적 할당(malloc/calloc/realloc) 경고
  - unsafe string API(strcpy/sprintf/strcat/gets) 경고
  - 세션 종료 시 위험 API 감사
- Rules: `claude-skill/rules/coding-style.md`, `claude-skill/rules/testing.md`, `claude-skill/rules/security.md`, `claude-skill/rules/patterns.md`, `claude-skill/rules/hooks.md`, `claude-skill/rules/agents.md`, `claude-skill/rules/git-workflow.md`
  - React/TS 중심 지침 제거
  - 임베디드 안전/결정성/버퍼 검증/ISR-메인루프 분리 중심으로 재작성
  - 테스트 범위 70% 기준(호스트 테스트)로 조정
- Commands: `claude-skill/commands/build-fix.md`, `claude-skill/commands/plan.md`, `claude-skill/commands/tdd.md`, `claude-skill/commands/refactor-clean.md`, `claude-skill/commands/test-coverage.md`, `claude-skill/commands/update-codemaps.md`, `claude-skill/commands/update-docs.md`
  - Node/TS 기반 흐름을 펌웨어 빌드/링크/테스트 기준으로 교체
  - codemap 산출을 app/drivers/interrupts 중심으로 변경
- Agents:
  - `claude-skill/agents/build-error-resolver.md` (컴파일/링커 에러 중심)
  - `claude-skill/agents/tdd-guide.md` (임베디드 TDD 지침)
  - `claude-skill/agents/security-reviewer.md` (펌웨어 보안 체크리스트)
  - `claude-skill/agents/refactor-cleaner.md` (링커 맵/nm 기반 dead code)
  - `claude-skill/agents/architect.md` (bare-metal 구조/ISR 중심)
  - `claude-skill/agents/doc-updater.md` (펌웨어 codemap/헤더 API 중심)
  - `claude-skill/agents/planner.md` (타이밍/메모리 리스크 포함)
  - `claude-skill/agents/code-reviewer.md` (버퍼/ISR/동적할당 중심 리뷰)
- Skills (내용 교체/신규화):
  - `claude-skill/skills/coding-standards/SKILL.md` (임베디드 C 기준)
  - `claude-skill/skills/embedded-patterns/SKILL.md` (HAL/상태기계/링버퍼 등)
  - `claude-skill/skills/project-guidelines-example/SKILL.md` (Renesas bare-metal 예시)
  - `claude-skill/skills/security-review/SKILL.md` (펌웨어 보안 기준)
  - `claude-skill/skills/tdd-workflow/SKILL.md` (임베디드 TDD)
- New Skills (신규 추가):
  - `claude-skill/skills/diff-impact-tc/SKILL.md` (Diff → 영향/TC 후보)
  - `claude-skill/skills/firmware-release-notes/SKILL.md` (펌웨어 릴리즈 노트)
  - `claude-skill/skills/eval-harness/SKILL.md` (임베디드 EDD 평가 프레임워크)
  - `claude-skill/skills/verification-loop/SKILL.md` (임베디드 검증 루프)
  - `claude-skill/skills/requirements-to-code/SKILL.md` (요구조건 → 코드 스켈레톤)
- Removed (불필요):
  - `claude-skill/skills/clickhouse-io.md` (ClickHouse 스킬 제거)
  - `claude-skill/skills/rtos-patterns.md` (RTOS 스킬 제거)
- Rename:
  - `claude-skill/skills/frontend-patterns.md` → `claude-skill/skills/embedded-patterns/SKILL.md`
