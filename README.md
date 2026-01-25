# claude-skill (Bare-Metal Embedded)

이 프로젝트는 **Claude/Copilot용 커스텀 스킬/룰 세트**입니다. `claude-skill/` 폴더를 사용해 **임베디드 C 베어메탈 개발**에 맞는 코드 리뷰, 코딩 스탠다드, 요구조건 기반 코드 스켈레톤, 변경 영향 분석, 릴리즈 노트 등을 제공합니다.

## Quick Start
- **스킬 적용**: `claude-skill/skills/*/SKILL.md` 내용을 Copilot/Claude 환경에 반영
- **코드 작성/리뷰**: 코딩 시점에 `coding-standards`, `code-reviewer`, `requirements-to-code` 스킬이 주로 동작
- **변경 영향 분석**: 변경 diff 입력 시 `diff-impact-tc` 스킬 사용
- **릴리즈 노트**: 변경 요약 시 `firmware-release-notes` 스킬 사용

> 이 레포는 템플릿 성격이므로, 실제 제품 코드/규칙이 생기면 각 SKILL을 맞춤 수정하세요.

## 제품 코드베이스 적용 체크리스트 (IDE/CS+ 기준)
1. **레포 접근 정보 준비**
   - GitLab URL
   - PAT(필요 시) → 로컬 환경 변수/자격증명 저장소에만 보관
2. **로컬 환경 변수(선택)**
   - `CSPLUS_EXE` = CubeSuite+.exe 경로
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

## Directory Layout
- **agents/**: 역할별 에이전트 지침 (코드리뷰, 빌드 에러 분석 등)
- **commands/**: /plan, /tdd(테스트리스), /build-fix, /update-codemaps 등 명령 정의
- **rules/**: 코딩 스타일, 보안, 테스트(수동 검증), Git 워크플로우 규칙
- **skills/**: 임베디드 베어메탈 특화 스킬 모음
- **config/**: 도구 설정(예: CS+ 경로/mtpj 검색 패턴)

## Skills Catalog (각 스킬 설명)
- **coding-standards**: 임베디드 C 코딩 표준/규칙(중괄호 스타일, 정적 변수 초기화 규칙 포함)
- **embedded-patterns**: HAL/드라이버 레이어링, 상태기계, 링버퍼 등 펌웨어 패턴
- **requirements-to-code**: 요구조건을 bare-metal 설계 + 코드 스켈레톤으로 변환
- **diff-impact-tc**: diff 기반 영향 범위 분석 + 회귀 테스트 후보 도출
- **refactor-suggestions**: 코드 리뷰 결과를 기반으로 안전한 리팩터링 제안(동작 보존, ISR/타이밍 주의)
- **firmware-release-notes**: 변경사항 기반 릴리즈 노트 요약
- **eval-harness**: 임베디드 EDD 평가 프레임워크(증빙 중심 평가 템플릿)
- **verification-loop**: IDE 빌드/정적분석/수동 검증 체크리스트
- **security-review**: 펌웨어 보안 체크리스트(입력 검증, 안전 API 등)
- **tdd-workflow**: 테스트 불가 환경의 spec-first 수동 검증 워크플로우
- **continuous-learning**: 세션에서 재사용 패턴 자동 추출
- **strategic-compact**: 컨텍스트 압축 타이밍 안내
- **project-guidelines-example**: bare-metal 프로젝트 가이드 템플릿(후에 제품 기준으로 교체)

## Agents (요약)
- **code-reviewer**: 코드 리뷰 및 결함 탐지(경계값/논리/우선순위 포함)
- **build-error-resolver**: 빌드/링커 오류 원인 분석 및 최소 수정 제안
- **refactor-cleaner**: dead code 정리 및 안전 삭제 절차
- **planner / architect**: 구조 설계, 위험/의존성 파악
- **doc-updater**: codemap/문서 갱신
- **security-reviewer**: 보안 점검

## Commands (요약)
- **/plan**: 구현 계획 수립
- **/tdd**: 테스트리스 환경용 spec-first 흐름
- **/build-fix**: IDE/CS+ 빌드 로그 기반 오류 분석
- **/refactor-clean**: dead code 정리
- **/update-codemaps**: 코드 구조 요약 문서 생성
- **/update-docs**: 빌드/플래시/운영 문서 갱신
- **/test-coverage**: 자동 커버리지 대신 수동 검증 계획 정리

## Usage Example (update-codemaps)
예시 상황: 팀 코드가 있을 때 “구조 정리”를 요청하는 경우

```
User: update-codemaps

Output (요약):
- codemaps/architecture.md: 전체 모듈 구조와 데이터 흐름
- codemaps/app.md: main loop, ISR, 핵심 상태기계 요약
- codemaps/drivers.md: 드라이버/ HAL/ BSP 목록과 역할
- codemaps/interrupts.md: ISR 벡터/핸들러 요약
```

## Changelog
자세한 변경 이력은 `docs/CHANGELOG.md`를 참고하세요.
