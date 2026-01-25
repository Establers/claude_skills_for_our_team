# About
이 프로젝트는 **Claude/Copilot용 커스텀 스킬/룰 세트**입니다. `claude-skill/` 폴더를 사용해 **임베디드 C 베어메탈 개발**에 맞는 코드 리뷰, 코딩 스탠다드, 요구조건 기반 코드 스켈레톤, 변경 영향 분석, 릴리즈 노트 등을 제공합니다.

## How to Use (요약)
- **스킬 적용**: `claude-skill/skills/*/SKILL.md` 내용을 Copilot/Claude 환경에 반영
- **코드 작성/리뷰**: 코딩 시점에 `coding-standards`, `code-reviewer`, `requirements-to-code` 스킬이 주로 동작
- **변경 영향 분석**: 변경 diff 입력 시 `diff-impact-tc` 스킬 사용
- **릴리즈 노트**: 변경 요약 시 `firmware-release-notes` 스킬 사용

> 이 레포는 템플릿 성격이므로, 실제 제품 코드/규칙이 생기면 각 SKILL을 맞춤 수정하세요.

## What’s Inside (구성 소개)
- **agents/**: 코드리뷰, 빌드 에러 분석, 문서 갱신 등 역할별 에이전트 지침
- **commands/**: /plan, /tdd(테스트리스), /build-fix, /update-codemaps 등 명령 정의
- **rules/**: 코딩 스타일, 보안, 테스트(수동 검증), Git 워크플로우 규칙
- **skills/**: 임베디드 베어메탈 특화 스킬 모음
  - coding-standards, embedded-patterns, requirements-to-code
  - diff-impact-tc, firmware-release-notes
  - eval-harness, verification-loop
  - continuous-learning, strategic-compact, security-review, tdd-workflow
- **config/**: 도구 설정(예: `csplus.json`으로 CS+ CLI 경로/mtpj 검색 패턴)

## Skills Catalog (각 스킬 설명)
- **coding-standards**: 임베디드 C 코딩 표준/규칙(중괄호 스타일, 정적 변수 초기화 규칙 포함)
- **embedded-patterns**: HAL/드라이버 레이어링, 상태기계, 링버퍼 등 펌웨어 패턴
- **requirements-to-code**: 요구조건을 bare-metal 설계 + 코드 스켈레톤으로 변환
- **diff-impact-tc**: diff 기반 영향 범위 분석 + 회귀 테스트 후보 도출
- **firmware-release-notes**: 변경사항 기반 릴리즈 노트 요약
- **eval-harness**: 임베디드 EDD 평가 프레임워크(증빙 중심 평가 템플릿)
- **verification-loop**: IDE 빌드/정적분석/수동 검증 체크리스트
- **security-review**: 펌웨어 보안 체크리스트(입력 검증, 안전 API 등)
- **tdd-workflow**: 테스트 불가 환경의 spec-first 수동 검증 워크플로우
- **continuous-learning**: 세션에서 재사용 패턴 자동 추출
- **strategic-compact**: 컨텍스트 압축 타이밍 안내
- **project-guidelines-example**: bare-metal 프로젝트 가이드 템플릿(후에 제품 기준으로 교체)

## 제품 코드베이스 적용 체크리스트 (IDE/CS+ 기준)
1. **레포 접근 정보 준비**
   - GitLab URL
   - PAT(필요 시) → 로컬 환경 변수/자격증명 저장소에만 보관
2. **로컬 환경 변수(예시)**
   - `CSPLUS_EXE` = CubeSuite+.exe 경로 (선택)
   - `CSPLUS_PROJECT` = *.mtpj 경로
   - `CSPLUS_BUILD_MODE` = Debug/Release 등 빌드 모드 이름
3. **CS+ CLI 빌드/리빌드 명령**
   - `/bb` 빌드, `/br` 리빌드, `/bcb` 클린+빌드, `/bc` 클린
   - `/bol`로 Build Options List 출력 가능
   - `/odp`로 dependency 정보 파일 출력 가능(기본은 QualityRecord 폴더 생성)
   - `/odp`는 **문법 오류 정보가 나오지 않으므로** 먼저 빌드 오류 유무를 확인
   - 빌드 실행 결과는 **커맨드 프롬프트로 출력**되므로 로그로 캡처 가능
4. **CS+ 경로/프로젝트 설정 파일 (권장)**
   - `claude-skill/config/csplus.json`에 CS+ 경로와 mtpj 검색 패턴을 저장
   - 예시:
     ```json
     {
       "csplus_exe": "C:\\Program Files\\Renesas\\CS+\\CubeSuite+.exe",
       "project_search_roots": ["."],
       "mtpj_glob": "**/*.mtpj",
       "default_build_mode": "Debug"
     }
     ```
4. **Git 히스토리/변경 분석(선택)**
   - PAT 제공 시 커밋/변경 분석을 통한 영향 범위/리그레션 후보 추출 가능

# CS+ CLI 예시 (Rebuild)
```
"C:\Program Files\Renesas\CS+\CubeSuite+.exe" /br Debug "C:\project\firmware.mtpj"
```
# Usage Example (update-codemaps)
예시 상황: 팀 코드가 있을 때 “구조 정리”를 요청하는 경우

```
User: update-codemaps

Output (요약):
- codemaps/architecture.md: 전체 모듈 구조와 데이터 흐름
- codemaps/app.md: main loop, ISR, 핵심 상태기계 요약
- codemaps/drivers.md: 드라이버/ HAL/ BSP 목록과 역할
- codemaps/interrupts.md: ISR 벡터/핸들러 요약
```
# Changelog (embedded C bare-metal 전환)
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

# claude_skills_for_our_team
