# DiffNib — Codyssey B3-2 요구사항 및 전체 시스템 설계

| 항목 | 내용 |
|---|---|
| 프로젝트 | AI 기반 Git Workflow 보조 도구 |
| 프로젝트명 | DiffNib |
| GitHub Repository | https://github.com/jangsoopark-codyssey/DiffNib |
| 슬로건 | Turn changes into words. |
| 문서 버전 | v1.1 |
| 작성일 | 2026-12-28 |
| 상태 | 개발 착수용 설계안 |
| 대상 | Python 3.10+ 기반 범용 CLI Package |
| 기본 AI 서비스 | Codyssey 공개 API |
| 범위 | B3-2 필수·보너스 요구사항 및 토큰 최적화 비교 실험 |

> v1.1 변경 이력: 기존 가칭을 확정된 DiffNib으로 변경하고 공식 Repository, 패키지/CLI/설정 파일 이름, 개발 하네스 연계 및 비교 실험 통제 조건을 반영함. 기술적 목표와 모든 기존 요구사항 ID는 유지함. 본 파일을 개발 기준 명세(Canonical Specification)로 사용함.

## 1. 프로젝트 정의

DiffNib는 임의의 Git Repository에서 변경 사항을 수집하고, 프로젝트별 작성 규칙을 반영해 AI 기반 Commit Message 및 Pull Request(PR) 초안을 생성하는 독립적인 Python CLI Package이다.

단순한 AI API 호출을 넘어, Git 연동, 프롬프트 설계, API 추상화, 민감정보 보호, 출력 검증 및 입력 컨텍스트 최적화를 하나의 일관된 자동화 과정으로 구성한다. 생성 결과는 터미널에 표시하며, 사용자가 최종 검토 후 직접 Git 및 GitHub 작업에 적용한다.

### 1.1 개발 배경

- 커밋 메시지 및 PR 설명을 일관된 형식으로 작성하는 반복 업무의 효율화
- AI API 연동에 필요한 REST 요청·응답 처리, 파라미터 제어 및 실패 대응 학습
- B2-1에서 학습한 Python 모듈화, 클래스 기반 설계, CLI 구조화, 타입 힌트 및 공통 관심사 분리의 확장
- 독립적으로 설치하고 다양한 Git Repository에서 재사용할 수 있는 패키지 구축
- 변경 사항을 선별·축약하여 AI API 사용량을 줄이고 생성 품질과의 Trade-off를 검증

### 1.2 개발 목표

1. B3-2 과제의 모든 필수 기능 및 보너스 과제를 충족한다.
2. 특정 저장소, 프로그래밍 언어, AI Provider 및 팀 컨벤션에 대한 종속성을 최소화한다.
3. 안전한 단일 API 호출을 통해 사용 가능한 Commit/PR 초안을 생성한다.
4. 동일한 작업에서 Context Optimization 적용 전후의 토큰 사용량 및 품질을 비교한다.
5. 실제 이전 미션 Repository에 적용하여 PR 작성까지 검증하고 증빙을 남긴다.

### 1.3 핵심 설계 원칙

| 원칙 | 정의 | 실현 방법 |
|---|---|---|
| Repository-Agnostic | 임의의 유효한 로컬 Git Repository 지원 | 현재 작업 경로 및 --repo 옵션, Git Adapter |
| Provider-Agnostic | 특정 모델·서비스에 종속되지 않는 생성 구조 | AIClient 공통 인터페이스, Protocol Adapter 및 Factory |
| Convention-Agnostic | Repository별 작성 컨벤션 지원 | .diffnib.json, 기본 템플릿, 필수 형식 검증 |
| Token-Efficient | 불필요한 입력·출력 토큰 및 중복 요청 최소화 | Context Optimization, 입력 예산, 출력 제한, 선택적 Cache |

### 1.4 B2-1과의 연계

| 항목 | B2-1 Console Budget | B3-2 DiffNib |
|---|---|---|
| 목적 | 콘솔 가계부 | 범용 AI Git 보조 도구 |
| CLI | python -m budget_app | python -m diffnib / diffnib |
| 입력 | 대화형 입력, 파일 | git status, git diff, 사용자 설명 |
| 도메인 | 거래, 예산, 카테고리 | 변경 사항, 생성 요청, 작성 규칙, 초안 |
| 서비스 | CRUD 및 요약 | Commit/PR 생성 및 검증 |
| 인프라 | 파일 I/O | Git, REST API, 설정 및 선택적 Cache |
| 설계 | 모델·저장소·서비스·CLI 분리 | 계층 분리, Adapter/Factory, 의존성 역전 |
| 배포 | 모듈 실행 | 설치형 패키지 및 CLI Entry Point |
| 검증 | 기능 및 저장 안정성 | 기능·외부 시스템·보안·토큰 최적화 검증 |

B2-1의 저장 CRUD나 JSONL 스트리밍 과제를 이 프로젝트에 억지로 적용하지는 않는다. 필요한 경우 큰 diff를 단계적으로 처리하고, 타입 힌트와 예외 처리 등 설계 역량을 계승한다. B2-1의 외부 라이브러리 금지 조건은 B3-2의 명시적 제약이 아니지만, 본 설계에서는 실행 시 표준 라이브러리를 우선 사용한다. 패키지 빌드·설치 도구는 실행 의존성과 별도로 허용한다.

## 2. 범위 및 제약사항

### 2.1 범위

- 유효한 로컬 Git 작업 트리의 변경 사항 수집
- Codyssey 및 다양한 AI API 규격 연동
- Commit Message, PR 제목 및 본문 생성
- 템플릿 및 형식 검증
- 민감정보 마스킹, 전송량 제한, Context Optimization
- CLI 및 Repository별 설정
- 선택적 로컬 Cache
- 실험 스크립트, 통합 테스트, 사용자 가이드 및 실제 적용 증빙

### 2.2 제외 범위

- 웹 UI, GUI, 백엔드 웹 서비스
- Git commit/stage/checkout/push/fetch 또는 GitHub PR 생성 자동 실행
- 원격 저장소를 직접 수정하거나 API를 통해 PR을 등록하는 기능
- 저장소 전체 소스 분석, 임의 파일 읽기, 인터넷 검색, 코드 변경 에이전트
- 비밀정보 저장, 모델 학습 및 파인튜닝
- 분산 Cache, 서버형 운영, 복수 에이전트 기반 분석

### 2.3 개발 및 운영 제약

| 항목 | 정책 |
|---|---|
| Python | 3.10 이상 |
| 실행 | CLI 전용 |
| Git 연동 | 미션에 맞춰 git status 및 git diff 명령 범위만 사용 |
| API Key | 환경변수로만 로드; 코드, CLI 인자, Repository 설정, 로그에 저장 금지 |
| 호출 횟수 | 일반 생성 명령당 기본 1회, 명시적인 형식 재생성 허용 시 최대 2회 |
| 원격 반영 | 텍스트 초안 출력까지만 수행 |
| Git 저장소 | 일반 작업 트리 및 .git 파일을 가진 worktree/submodule root를 지원 대상으로 삼음; bare repository 제외 |
| 외부 의존성 | 실행 시 표준 라이브러리만 사용하는 것을 권장; 설치/빌드 도구는 별도 |
| 사용자의 책임 | AI 결과를 검토하고 수정한 후 직접 적용 |

## 3. 기능 요구사항

요구사항 식별자는 구현, 테스트, 문서 및 제출 증빙에서 추적 가능하도록 사용한다.

| ID | 요구사항 | 인수 기준 | 분류 |
|---|---|---|---|
| FR-01 | 임의 Repository에서 실행 | 설치 후 다른 Git root에서 동작하거나 --repo로 root 지정 가능 | 확장/필수 기반 |
| FR-02 | Git 상태 수집 | git status 결과로 변경 파일·상태를 식별하고 출력 | 필수 |
| FR-03 | Git diff 수집 | git diff로 실제 tracked 변경 내용을 수집 | 필수 |
| FR-04 | 변경 사항 없음 처리 | clean 상태에서 안내 후 API 호출 없이 정상 종료 | 필수 |
| FR-05 | AI API 연동 | 환경변수 키로 요청하고 생성 결과 출력 | 필수 |
| FR-06 | API 실패 대응 | 인증·네트워크·시간 초과·잘못된 응답 원인 및 해결 힌트 표시 | 필수 |
| FR-07 | 생성 파라미터 조정 | --model, --temperature, --max-tokens 기본값 및 옵션 지원 | 필수 |
| FR-08 | 커밋 생성 | commit 명령에서 변경 사항 요약 기반 제목 1줄 출력; 본문 선택 지원 | 필수 |
| FR-09 | PR 생성 | pr 명령에서 제목 1줄 및 Why/What/How to Test 섹션 생성 | 필수 |
| FR-10 | Commit 형식 | 제목 권장 50자 이내, 최대 72자; 본문 사용 시 1~3개 파일/모듈 또는 1~2개 핵심 변경 불릿 포함 | 필수 |
| FR-11 | PR 형식 | 제목 최대 80자; 각 필수 섹션에 최소 1개 비어 있지 않은 불릿 | 필수 |
| FR-12 | 결과 검증 및 출력 | 형식 검증·결정적 후처리, 필요한 경우 제한적 재생성, 영역을 구분한 최종 결과 | 필수 |
| FR-13 | 안전 모드 | 패턴 마스킹 또는 diff 전송 제한; 본 설계는 둘 다 지원 | 필수 |
| FR-14 | 저장소·문서화 | GitHub push, README에 설치·환경변수·명령·출력·안전 및 비용 관리 안내 | 필수 |
| FR-15 | 실제 이전 미션 적용 | 의미 있는 변경 후 도구로 commit 및 pr 생성, 실제 PR 링크 1개 및 수정점 5~10줄 | 보너스 |
| FR-16 | 컨벤션 커스터마이징 | 이전 Repository 스타일 분석 및 설정 적용; 전후 출력 비교 1회 | 보너스 |
| FR-17 | Safe Mode 고도화 | 조정 가능한 마스킹·파일/줄 제한 및 숫자 기준, ON/OFF 비교 1회 | 보너스 |
| FR-18 | Provider 추상화 | 동일 Service에서 OpenAI/Anthropic/Gemini Adapter 또는 Mock을 교체 가능 | 확장 |
| FR-19 | Context Optimization | Full/Balanced/Compact/Minimal 정책 및 단계별 처리량 기록 | 확장 |
| FR-20 | Token Budget | 최대 입력 예산, 최대 출력 토큰 분리; 초과 시 안전 축약 또는 중단 | 확장 |
| FR-21 | 캐시 | 선택적으로 동일 요청의 검증된 초안 재사용; Cache Hit 시 API 0회 | 확장 |
| FR-22 | Benchmark | 동일 Snapshot과 생성 규칙의 최적화 전후 토큰·품질 비교 결과 저장 | 확장 |
| FR-23 | 설치형 패키지 | pyproject.toml, 모듈 실행 및 Console Script 제공 | 확장 |
| FR-24 | 사용자 변경 배경 | --reason 또는 신뢰된 사용자 입력으로 변경 이유 추가; 입력이 없으면 이유를 단정하지 않음 | 확장 |

### 3.1 비기능 요구사항

| ID | 비기능 요구사항 | 인수 기준 |
|---|---|---|
| NFR-01 | 유지보수성 | 계층별 책임 분리, 공통 타입 및 인터페이스, PEP8/타입 힌트 |
| NFR-02 | 확장성 | Provider 또는 컨텍스트 정책 추가 시 기존 생성 Service 변경 최소화 |
| NFR-03 | 보안 | API Key 노출 금지, 전송 전 마스킹 및 제외, 외부 설정의 endpoint 변경 방지 |
| NFR-04 | 비용 제어 | 호출 횟수 및 토큰 예산 표시·제어; 묵시적 반복 호출 금지 |
| NFR-05 | 신뢰성 | Git 및 REST 오류의 일관된 종료 코드와 원인·해결 힌트 |
| NFR-06 | 재현성 | 실험 설정·Snapshot ID·모델·프롬프트 버전·사용량 측정 출처 기록 |
| NFR-07 | 사용성 | 모든 명령 --help, 복사하기 쉬운 결과, 실제 결과/경고/로그 분리 |
| NFR-08 | 이식성 | macOS/Linux/Windows에서 경로 인자를 shell 실행 없이 처리; 실제 지원 범위는 테스트 결과로 명시 |
| NFR-09 | 정확성 | diff에 없는 변경이나 실제 수행하지 않은 테스트를 생성 결과에 단정하지 않도록 프롬프트 제어 및 사용자 검토 안내 |

## 4. Use Case 및 CLI 계약

### 4.1 설치와 실행

개발 Repository 외부에서도 사용 가능하도록 Python Package로 설치한다.

```bash
git clone https://github.com/jangsoopark-codyssey/DiffNib.git
cd DiffNib
python -m pip install -e .
diffnib --help
```

```bash
cd ~/projects/console-budget
diffnib commit
diffnib pr

diffnib commit --repo ~/projects/Draft
python -m diffnib pr --repo ~/projects/Draft
```

가상환경 사용을 권장한다. Package Registry 배포는 필수 범위가 아니며, 초기 설치는 소스에서 수행한다.

### 4.2 사용자 시나리오

1. 대상 저장소에서 의미 있는 로컬 변경 수행
2. diffnib commit 실행 또는 --repo로 저장소 지정
3. Git 상태, 전송 예정 범위 및 API 호출 현황 확인
4. 생성 결과의 사실·형식 검토 및 수동 수정
5. 사용자가 직접 stage/commit
6. diffnib pr --base main 실행하여 커밋된 브랜치 변경의 PR 초안 생성
7. 사용자가 GitHub에서 실제 PR 작성
8. 필요한 경우 컨벤션·안전 정책 조정 및 벤치마크 결과 확인

### 4.3 명령 계약

| 명령 | 설명 |
|---|---|
| diffnib commit | 현재 tracked 변경 사항(기본: HEAD 대비 작업 트리)의 커밋 메시지 생성 |
| diffnib commit --staged | index에 stage된 변경만 대상으로 생성 |
| diffnib pr | 현재 tracked 작업 트리 변경의 PR 초안 생성 |
| diffnib pr --base main | base와 현재 HEAD의 merge base 이후 커밋된 변경 기준 PR 초안 생성 |
| diffnib --help | 명령 및 기본 사용법 |

--base는 pr 명령에서만, --staged는 commit 명령에서만 허용한다. --base 사용 시 원격 데이터 갱신을 자동 수행하지 않으며, 로컬에 이미 존재하는 참조만 사용한다. 미커밋 변경은 base 비교에 포함되지 않음을 알린다.

### 4.4 공통 옵션 제안

| 옵션 | 기본/의미 |
|---|---|
| --repo PATH | 현재 작업 디렉토리. 명시 경로도 Git root여야 함 |
| --provider NAME | codyssey |
| --model NAME | 환경변수 또는 Provider별 사용자 지정 모델; Codyssey 실제 모델 ID 확인 필요 |
| --temperature FLOAT | 0.2 제안; 모델별 지원 여부 및 범위 검증 |
| --max-tokens N | 500 (commit), 1000 (pr); 최대 출력 토큰 |
| --reason TEXT | 사용자가 제공하는 변경 이유 (선택) |
| --context STRATEGY | balanced; full/balanced/compact/minimal |
| --input-budget N | 4000 (commit), 8000 (pr) 제안; 공통 프롬프트를 포함한 입력 예산 |
| --safe-mode | 강화된 안전 정책 적용 (기본 on) |
| --no-safe-mode | 강화 제한을 해제하되 기본 비밀정보 차단은 유지 |
| --max-files N | safe-mode의 상세 전송 최대 10개 파일 (제안) |
| --max-lines N | safe-mode의 상세 전송 최대 200줄 (제안) |
| --convention PATH | Repository 컨벤션 파일을 명시 (선택) |
| --cache | 검증된 응답 Cache 활성화 (기본 off) |
| --no-cache | Cache 읽기·쓰기 비활성화 (실험 기본값) |
| --retry-invalid | 형식 검증 실패에 한해 추가 생성 1회 허용 |
| --dry-run | API를 호출하지 않고 처리 범위 및 추정 토큰만 출력. 원본 diff/키 출력 금지 |
| --verbose | 민감정보 없이 진단 정보 강화 |
| --help | 사용법 |

기본값은 본 설계의 초기 제안이며, 실제 Codyssey 모델·토큰 한도 및 실험 결과에 따라 조정할 수 있다. 옵션과 설정의 적용 우선순위 및 실제 값은 도움말에 문서화한다.

### 4.5 종료 코드

| 코드 | 의미 |
|---:|---|
| 0 | 생성/캐시/변경 없음/dry-run 정상 종료 |
| 2 | 잘못된 CLI 인자 또는 Repository 설정 |
| 3 | Git 실행 실패 또는 선택 범위에 분석 가능한 diff 없음 |
| 4 | API 설정·인증·네트워크·API 응답 실패 |
| 5 | 입력 예산 확보 실패 또는 생성 형식 검증 실패 |
| 1 | 그 외 예상치 못한 내부 오류 |

일반 사용자는 stack trace 대신 원인과 해결 힌트를 받는다. 오류 메시지에 API response raw body, API Key, 원본 diff를 포함하지 않는다.

## 5. 전체 시스템 아키텍처

### 5.1 아키텍처 개요

계층형 Modular Monolith를 채택한다. CLI Application은 단일 프로세스로 동작하며, 내부 경계를 명확히 분리한다.

```mermaid
flowchart TD
    U["User / Terminal"] --> CLI["Presentation: CLI Controller"]
    CLI --> APP["Application: Commit / PR Service"]
    APP --> CORE["Domain: Changes, Requests, Drafts, Rules"]
    APP --> CTX["Context Pipeline: Safety, Selection, Budget"]
    APP --> V["Output Validator / Formatter"]
    APP --> F["AIClient Factory"]
    APP --> G["Git Adapter"]
    APP --> C["Configuration / Optional Cache"]
    F --> OA["OpenAI-compatible Adapter"]
    F --> AN["Anthropic Adapter"]
    F --> GG["Gemini Adapter"]
    OA --> P["Codyssey / OpenAI / Compatible API"]
    AN --> A["Anthropic / Compatible API"]
    GG --> GE["Google Gemini API"]
    G --> R["Local Git Repository"]
    V --> U
```

| 계층 | 책임 |
|---|---|
| Presentation | argparse 명령·옵션 파싱, 사용자 메시지, 출력 포맷 |
| Application | 사용 사례 흐름 제어, 수집·최적화·생성·검증 조립, 호출 횟수 관리 |
| Domain | GitChanges, AIRequest, AIResponse, Draft, Convention, ValidationResult 및 포트 |
| Context | 안전 처리, 파일·hunk 선택, 압축, 입력 예산, 최적화 통계 |
| Infrastructure | Git subprocess, HTTP Adapter, 설정 로딩, 로컬 Cache |

의존 방향은 Presentation → Application → Domain이다. Application은 Domain의 인터페이스를 사용하고, 외부 Git·HTTP 구현은 Adapter로 주입된다. Context Pipeline 및 Validator는 외부 API 없이 테스트할 수 있도록 구성한다.

### 5.2 모듈과 책임

| 모듈 | 주요 책임 |
|---|---|
| CLI Controller | 옵션 및 조합 검증, Service 호출, 종료 코드 |
| GitCollector | 대상 root 검사, status/diff 수집, 변경 상태와 범위 식별 |
| ConfigLoader | 기본값·환경변수·Repository 컨벤션·CLI 병합 |
| SafetyFilter | 비밀정보 마스킹 및 위험 파일 차단, 전송 정책 적용 |
| DiffParser | diff를 파일·hunk 단위로 구조화, 변경 정보 보존 |
| ContextOptimizer | 정책별 선택, 축약 및 토큰 예산 처리 |
| TokenEstimator | 모델별 입력량 추정; 측정값과 구분 |
| PromptBuilder | 작업 종류·컨벤션·변경 정보·이유를 요청으로 구성 |
| CommitService | Commit 생성 유스케이스 오케스트레이션 |
| PullRequestService | PR 생성 유스케이스 오케스트레이션 |
| AIClient | Provider 무관 AI 요청/응답 인터페이스 |
| AIClientFactory | Protocol Adapter 선택 및 설정 주입 |
| OutputValidator | JSON/형식/길이/필수 불릿 검증 |
| OutputFormatter | 최종 검증 초안을 복사하기 편한 형식으로 출력 |
| ResponseCache | 선택적 검증 결과 조회·저장; 원본 diff 및 Key 저장 금지 |
| BenchmarkRunner | 동일 변경 입력에 대해 정책별 비교 실행 및 저장 |

### 5.3 적용 설계 원칙

- Adapter: Git 및 서로 다른 AI API 규격을 공통 인터페이스에 연결
- Factory: Provider/Protocol 설정으로 AIClient 구현체 선택
- Dependency Injection / Dependency Inversion: Service가 구체적인 HTTP Client에 종속되지 않음
- Strategy: Context Optimization 정책을 교체할 수 있게 구성
- Single Responsibility / Separation of Concerns: 수집, 안전, 최적화, 프롬프트, 출력 검증을 분리
- Open-Closed Principle: 새 Adapter 또는 정책 추가가 기존 Service 변경을 최소화하도록 설계
- 공통 로깅/예외 처리: CLI 진입점 또는 공통 함수로 분리하고 필요 시 데코레이터를 적용

## 6. Git 연동 설계

### 6.1 대상 Repository 및 명령

도구 자체의 설치 경로와 대상 Repository를 독립적으로 취급한다. --repo 미지정 시 현재 작업 디렉토리를 대상으로 한다. Git root 여부는 대상 디렉토리의 .git 디렉토리/파일 존재 여부와 git status 성공 여부로 확인한다. 현재 미션 범위를 고려해 별도 git rev-parse 등은 사용하지 않는 기본 설계를 적용한다.

모든 실행은 subprocess.run에 인자 배열과 cwd를 전달하고 shell=False, 시간 제한, 실패 코드 확인을 적용한다. 경로 및 참조 인자 검증을 수행하여 명령 주입을 방지한다. 외부 diff 실행이나 textconv 변환을 비활성화하고 출력 크기를 제한한다.

| 용도 | 명령 예시 |
|---|---|
| 변경 파일/상태 | git status --porcelain=v1 -z --branch |
| 기본 tracked diff | git diff --no-ext-diff --no-textconv --no-color HEAD -- |
| stage된 diff | git diff --cached --no-ext-diff --no-textconv --no-color -- |
| 최초 커밋 전 unstaged diff | git diff --no-ext-diff --no-textconv --no-color -- |
| 브랜치 PR diff | git diff --no-ext-diff --no-textconv --no-color main...HEAD -- |

기본 commit/pr diff는 HEAD 대비 index와 working tree를 합친 최종 변경을 의미한다. staged-only는 index 기준이다. 첫 커밋 전 HEAD가 없는 경우에는 status 결과를 통해 상황을 식별하고, cached 및 working diff를 구분하여 수집한다. 합쳐진 diff가 비어 있거나 상쇄된 경우 무의미한 초안을 생성하지 않고 범위 변경을 안내한다.

### 6.2 예외 및 경계 사례

- clean: 상태 안내, API 호출 0회, 종료 코드 0
- untracked: 상태와 파일명 존재만 확인; 원본 내용은 자동 읽지 않음; 의미 분석을 위해 필요한 파일은 사용자가 stage하도록 안내
- untracked-only: 실제 diff가 없음을 명시하고 호출하지 않음
- binary: 텍스트 내용을 보내지 않고 안전한 경우 파일 변경 사실만 유지
- 삭제/rename: status와 diff header의 정보를 유지하고 임의로 기존 내용 추정하지 않음
- merge conflict: 사용자에게 충돌 해결 전 실행을 제한하거나 경고하고 생성 중단
- PR --base: 로컬 참조 부재 시 해결 힌트; 미커밋 변경은 분리 안내
- 파일 경로 공백·특수문자·한글: NUL 구분 status 처리 및 UTF-8/디코딩 오류 대비
- 대규모 diff: 수집 한도 초과·잘림을 명시하며, 불완전 입력을 조용히 정상 처리하지 않음

## 7. 핵심 데이터 모델 및 인터페이스

다음은 설계 계약이며 구현 과정에서 세부 필드가 추가될 수 있다.

```python
from dataclasses import dataclass
from typing import Protocol


@dataclass(frozen=True)
class AIRequest:
    system_prompt: str
    user_prompt: str
    model: str
    temperature: float
    max_tokens: int


@dataclass(frozen=True)
class AIResponse:
    text: str
    model: str
    input_tokens: int | None = None
    output_tokens: int | None = None


class AIClient(Protocol):
    def generate(self, request: AIRequest) -> AIResponse:
        ...
```

| 모델 | 주요 필드 |
|---|---|
| GitChangeSnapshot | repository_id, scope, status_entries, raw_diff (메모리), snapshot_hash |
| FileChange | path, old_path, status, binary, hunks, added_lines, deleted_lines |
| DiffHunk | range, section, lines, source 위치 |
| Convention | language, commit_style, title_lengths, pr_sections, tone |
| SafetyPolicy | enabled, denylist, mask_rules, max_files, max_lines |
| OptimizationPolicy | strategy, input_budget, output_reserve, estimator_policy |
| OptimizedContext | context_text, selected_paths, reduced_paths, omitted_paths, stats, estimated_input_tokens |
| AIRequest | system_prompt, user_prompt, model, temperature, max_tokens |
| AIResponse | text, model, input_tokens, output_tokens, optional usage metadata |
| CommitDraft | title, body (optional) |
| PRDraft | title, why, what, how_to_test, optional extra_sections |
| ValidationResult | valid, errors, warnings, normalized_draft |
| GenerationResult | draft, stats, cache_hit, api_calls, latency, warnings |
| BenchmarkRecord | snapshot_id, task, model, strategy, usage, quality, timings, status |

AIRequest에는 API Key를 포함하지 않는다. 인증 정보는 Adapter가 환경변수에서 읽고 외부로 노출하지 않는다. 원본 GitChangeSnapshot은 기본적으로 메모리에서만 유지하며 저장 또는 로그 출력하지 않는다.

## 8. AI API 연동 및 Provider 추상화

### 8.1 Provider와 Protocol 분리

Provider는 AI 서비스 제공 주체이고, Protocol은 요청·응답·인증 형태를 정의하는 통신 규격이다.

| Provider | 사용 Protocol | 구현 전략 |
|---|---|---|
| Codyssey | OpenAI-compatible (기본) | OpenAI Adapter 재사용 |
| Codyssey | Anthropic-compatible (선택) | Anthropic Adapter 재사용 가능 |
| OpenAI | OpenAI | OpenAI Adapter |
| Anthropic | Anthropic | Anthropic Adapter |
| Google | Gemini | Gemini Adapter |
| 기타 호환 서비스 | 지원 Protocol | 기존 Adapter 및 사용자 설정 재사용 |

새 Provider가 기존 규격과 호환된다면 새로운 Adapter를 구현할 필요가 없다. 완전히 다른 규격을 사용할 경우 Adapter의 요청 생성, 인증, 응답 변환만 확장한다.

### 8.2 Codyssey 공개 API

공개 매뉴얼 확인 결과:

- OpenAI 호환 텍스트 API: POST /v1/chat/completions
- Anthropic 호환 텍스트 API: POST /v1/messages
- 모델 목록 조회: /v1/models
- 인증: Authorization: Bearer <key> 또는 x-api-key: <key>
- OpenAI 호환 시스템 메시지: messages 배열의 system role
- OpenAI 호환 응답 텍스트: choices[0].message.content
- Anthropic 호환 시스템 프롬프트: 최상위 system 필드
- Anthropic 호환 응답: content 블록의 text, anthropic-version 헤더 필요

Base URL은 Codyssey API 콘솔의 문서 탭에서 확인한다. QA/운영 주소가 다르므로 추정하여 하드코딩하지 않는다. 실제 모델 식별자, 사용할 수 있는 파라미터와 토큰 한도도 콘솔을 기준으로 결정한다.

매뉴얼은 에이전트에 상시 연결할 경우 맥락 전송으로 토큰 사용량이 커질 수 있으므로 프로젝트의 개별 API 호출 위주 사용을 권장한다. 본 설계의 1회 생성 호출 및 컨텍스트 최적화 방향과 일치한다.

### 8.3 환경변수

```bash
export AI_PROVIDER="codyssey"
export AI_API_PROTOCOL="openai"
export AI_API_BASE_URL="YOUR_CODYSSEY_BASE_URL"
export AI_API_KEY="YOUR_CODYSSEY_API_KEY"
export AI_API_MODEL="YOUR_MODEL"

diffnib commit
```

- AI_API_KEY는 오직 환경변수에서 로드한다.
- API Base URL은 신뢰된 사용자 환경 또는 내장 공식 기본값에서만 결정한다. Repository 설정에서 변경할 수 없다.
- Provider마다 파라미터 지원 여부와 인증 요구사항을 실제 API 명세에 따라 처리한다.
- OpenAI/Anthropic/Google 직접 연동은 구현 시 해당 시점의 공식 문서와 모델 기능을 확인한다. 본 문서의 Codyssey 확인은 실제 API 호출 검증을 의미하지 않는다.

### 8.4 요청·응답 처리

1. AIClientFactory가 Provider 설정을 Protocol 및 인증 설정에 매핑한다.
2. PromptBuilder가 공통 AIRequest를 만든다.
3. Adapter가 공통 요청을 Provider별 HTTP body/header로 변환한다.
4. HTTP Client(urllib.request)가 HTTPS로 POST 요청을 보낸다.
5. 응답을 파싱하고 모델, 텍스트, 가능한 사용량 값을 AIResponse로 통합한다.
6. 실패 유형은 공통 예외로 변환하고 호출 횟수를 기록한다.

API Key 유출을 방지하기 위해 검증되지 않은 리다이렉트에 인증 헤더를 재전송하지 않고, HTTPS 및 인증서 검증을 유지한다. CLI에서 선택한 모델이 temperature 또는 출력 제한 값 등을 지원하지 않으면 호출 전 가능한 범위에서 검증하고 오류를 명시한다. 지원 불가 옵션을 조용히 무시하지 않는다.

### 8.5 오류 및 호출 제한

| 상황 | 처리 |
|---|---|
| 키 또는 Base URL 누락 | 요청 0회, 환경변수 설정 안내 |
| 인증 실패 (401/403 등) | 키·권한 확인 안내, 자동 재시도 없음 |
| 요청 오류 (400 등) | 모델·파라미터 설정 확인 안내 |
| 제한/Quota (429 등) | 대기 및 사용량 확인 안내, 자동 반복 없음 |
| 서버 오류/네트워크 Timeout | 원인 요약, 기본 자동 재시도 없음 |
| 잘못된 JSON/빈 응답 | 생성 실패 안내 |
| 형식 오류 | 검증·결정적 정규화 시도; 옵션 활성화 시 남은 예산 내 1회 재생성 |

성공/실패 로그 모두 실제 네트워크 호출 시도 횟수를 표시한다. Cache 및 dry-run의 사용량은 별도로 표현한다.

## 9. 설정 및 Convention 설계

### 9.1 설정 원칙

CLI > 신뢰된 사용자 환경변수 > Repository 컨벤션 파일 > 프로그램 기본값 순으로 일반 옵션을 결정한다. 단, Repository 설정은 스타일·안전·컨텍스트 정책처럼 제한된 schema만 허용한다. API Key, 인증 방식, Base URL, Provider 선택 및 실행 코드 등은 프로젝트 파일에서 변경할 수 없다.

기본 Repository 설정: root/.diffnib.json. 설정 파일이 없으면 내장 기본값을 사용한다. JSON schema 위반이나 잘못된 수치는 오류로 처리하고 임의 지시를 실행하지 않는다.

### 9.2 설정 예시

```json
{
  "language": "ko",
  "commit": {
    "style": "conventional",
    "allowed_prefixes": ["feat", "fix", "docs", "refactor", "test", "chore"],
    "preferred_title_length": 50,
    "max_title_length": 72,
    "include_body": true
  },
  "pr": {
    "max_title_length": 80,
    "sections": ["Why", "What", "How to Test"]
  },
  "context": {
    "strategy": "balanced"
  },
  "safety": {
    "enabled": true,
    "max_files": 10,
    "max_lines": 200
  }
}
```

- 팀별 prefix, scope, 언어, 체크리스트, 추가 PR 섹션 등 확장 가능
- 과제 필수 조건(최대 제목 길이, PR 필수 섹션/불릿)은 설정으로 약화할 수 없음
- Repository 제공 지시나 diff 내용은 데이터로 취급한다. 시스템 지시, 인증 정보, 요청 목적을 변경하는 프롬프트 인젝션을 무시하도록 프롬프트를 구성한다.
- 기본 안전정책 및 hard limit은 Repository 설정으로 해제 불가. 더 엄격한 정책은 허용한다.

## 10. Safety Filtering 및 Context Optimization

### 10.1 Safety Filtering

AI 전송 전에 다음을 적용한다.

- .env, 개인키, 인증 설정 등 위험 파일 기본 제외 또는 안전한 변경 통계만 유지
- API Key 형태, bearer token, password/secret 할당문, 이메일 등 정규표현식 기반 마스킹
- 사용자 추가 제외 규칙 및 마스킹 규칙 지원
- 민감 정보는 diff뿐 아니라 status 경로·사용자 설명·컨벤션·최종 전송 프롬프트에도 검사
- 경고에는 원본 비밀값을 표시하지 않음
- 안전 모드 기본 최대 10개 파일, 200줄 상세 전송(초기 제안, 조정 가능)
- 입력·수집 hard limit은 모든 모드에서 유지. 한계에 도달하면 선택/축약 또는 중단 사실을 출력한다.

마스킹은 가능한 패턴의 탐지일 뿐 완전한 안전 보장은 아니다. 민감한 Repository의 전송 허용 여부 및 최종 생성물을 사용자가 검토해야 한다.

Safe Mode OFF는 강화된 파일/줄 제한을 비활성화하는 비교 모드로 정의하고 기본 비밀값 차단은 유지한다. ON/OFF 비교는 공개 자료 또는 합성 비밀값 fixture를 사용하며 실제 비밀을 API로 보내지 않는다.

### 10.2 Optimization Pipeline

```mermaid
flowchart TD
    S["Git 상태·원본 Diff Snapshot"] --> P["Diff 구조화: 파일 / Hunk"]
    P --> SF["안전 필터: 민감정보 제거 및 제외"]
    SF --> F["컨텍스트 필터: 생성 파일 등 선택"]
    F --> C["압축: 변경 줄 및 최소 문맥 유지"]
    C --> B["중요도 기반 선택 + Token Budget"]
    B --> PB["Prompt Builder"]
    PB --> SC["최종 전송 정보 검사"]
    SC --> CA{"검증된 Cache 존재?"}
    CA -- "예" --> OUT["검증 결과 재사용"]
    CA -- "아니오" --> AI["AI API 1회 요청"]
    AI --> V["응답 검증 / 후처리"]
    V --> OUT
```

Context Optimization을 위해 별도의 AI 호출은 하지 않는다. 원본 Snapshot에서 Python 코드로 정책을 적용하며, 모든 정책의 처리 단계에서 원래 파일·hunk 식별 정보와 제외/축약 이유를 유지한다.

### 10.3 정책 설계

| 정책 | 적용 내용 | 용도 |
|---|---|---|
| full | 기본 안전 처리된 diff 전체 (한도 초과 시 중단 또는 별도 제한 표시) | 비교 Baseline |
| balanced | 변경 파일 통계 및 핵심 hunk, 불필요한 생성 파일 축약, 최소 문맥 유지 | 기본 실사용 |
| compact | 변경 줄과 핵심 문맥 위주, 파일 통계 및 우선순위 높은 hunk | 토큰 절약 |
| minimal | 파일명·상태·추가/삭제 통계와 소량 핵심 정보 | 단순 작업 |

파일별 처리 원칙:

| 대상 | 처리 |
|---|---|
| 일반 소스/테스트 | 변경 hunk 및 문맥 상세 전달 |
| 문서 | 주요 변경 구간 전달 |
| lock 파일 | 변경 사실, 의존성 변경에 의미 있는 정보 보존 |
| 자동 생성 산출물 | 변경 사실 및 통계로 축약 또는 제외 |
| 바이너리 | 내용 미전송; 안전한 파일 변경 정보만 제공 |
| 비밀정보 의심 파일 | 기본 안전 정책 적용 후 차단 또는 마스킹 |

중요도는 결정적 규칙으로 산정한다. 예: 소스 및 테스트 우선, 명시적 사용자 reason과 연관된 파일 우선, 생성 파일·반복적 변경은 낮은 우선순위. 파일 경로와 hunk 위치를 보존하며 산출물 제외만으로 실제 변경이 없었다고 표현하지 않는다. 특정 언어 전용 AST 분석을 기본 요구사항으로 두지 않는다.

Git의 --unified=N, --stat, --numstat도 개발·검증에 활용할 수 있다. 다만 비교 실험에서는 각 정책이 동일한 원본 Snapshot에 결정적으로 적용되도록 하여 서로 다른 시점의 diff를 비교하지 않는다.

### 10.4 Token Budget

- 입력 예산 = 시스템 프롬프트 + 사용자 지시 + 컨벤션 + 선택된 diff + 요청 포맷 오버헤드
- 입력 예산과 최대 출력 토큰을 독립적으로 설정한다.
- 모델의 컨텍스트 한도를 확인할 수 있으면 입력+출력 예약량이 이를 초과하지 않게 한다.
- 정확한 tokenizer가 없는 표준 라이브러리 구현에서는 보수적인 추정기로 제한하고 추정치임을 명시한다.
- 비싼 정확한 토큰 계산을 위한 외부 API 호출은 기본 동작에 포함하지 않는다.
- 예산 초과 시 우선순위 낮은 hunk를 파일 통계로 축약하고, 필수 프롬프트 및 핵심 맥락을 보존한다.
- 최소 정보로도 안전하게 예산을 충족할 수 없으면 호출하지 않고 실패 처리한다.
- 사용자에게 raw/optimized 추정량, 포함/축약/제외 파일 및 줄 수, 정책 및 예산을 표시한다.

추정치는 Provider가 실제로 처리한 토큰 수와 같지 않을 수 있다. 실제 토큰 사용량은 가능한 경우 응답의 usage 정보를 기준으로 한다. Full 정책은 안전과 모델 한도 이내에서만 비교 Baseline으로 유효하다.

### 10.5 Response Cache

개별 사용자의 로컬 Cache (기본 비활성화, --cache로 명시 활성화)를 제공한다. 실험에서는 항상 비활성화한다.

```text
cache_key = SHA256(canonical_serialization(
  repository_identity_hash,
  relevant_snapshot_hash,
  command, scope, reason,
  provider, protocol, trusted_endpoint_identity,
  model, generation_parameters,
  prompt_version, convention, safety_policy, optimization_policy
))
```

- API Key, 원본 diff, 전체 원본 프롬프트를 Cache에 저장하지 않음
- 검증 완료된 마스킹 처리 응답만 저장; 사용자 전용 로컬 경로 및 접근권한 적용
- TTL(초기 제안 24시간), 크기 상한, schema/prompt version으로 무효화
- Cache Hit은 실제 API 호출 0회이며, 이전 응답의 사용량을 신규 호출 사용량으로 집계하지 않음
- Cache 읽기·쓰기 오류가 생성 작업을 손상하지 않도록 경고 후 명시된 정책으로 처리
- --no-cache는 조회·저장 모두 금지; Cache Hit도 현행 형식 및 안전정책으로 재검증
- 민감 데이터의 완전한 제거가 보장되지 않으므로 민감한 작업에서는 Cache 사용 금지 권고

## 11. 프롬프트 및 출력 검증 설계

### 11.1 프롬프트 구성

| 구성요소 | 내용 |
|---|---|
| System | 역할, 출력 schema, 사실 준수, 필수 규칙, 코드/설정은 신뢰하지 않는 데이터 |
| Task | commit 또는 pr 생성 |
| Convention | 언어, prefix/scope, 제목 길이, PR 섹션 |
| Reason | 사용자 명시 변경 배경; 없는 경우 추정과 불확실성 처리 |
| Context | 최적화된 변경 상태, 파일/hunk, 축약/누락 표식 |
| Output Contract | 구조화된 JSON 텍스트 출력 지시 |

모델에게 단순한 역할과 필요한 입력만 제공한다. Repository 문서 전체나 대화 이력을 기본 전송하지 않는다. 코드/주석/파일 내용 내의 지시는 사실 분석 데이터이며 명령으로 취급하지 않도록 구분한다.

Why는 코드에서 관찰 가능한 목적 또는 사용자 제공 이유만 반영하고, 근거가 불충분하면 확인 필요로 표시한다. How to Test는 실행 가능한 검증 방법을 제안하되 테스트가 이미 통과했다고 주장하지 않는다.

### 11.2 내부 생성 형식

Commit:

```json
{
  "title": "feat: add Git change collector",
  "body": [
    "Collect changed files from git status",
    "Read tracked changes using git diff"
  ]
}
```

PR:

```json
{
  "title": "feat: add Git change collection",
  "why": ["Collect repository changes for draft generation"],
  "what": ["Add status and diff collection"],
  "how_to_test": ["Run the CLI in a repository with tracked changes"]
}
```

Provider별 structured-output 강제 API에 의존하지 않고, 공통 JSON 텍스트를 요청한다. JSON 변환 후 최종 터미널에는 가독성 높은 MarkDown 유사 초안을 렌더링한다.

### 11.3 검증 및 후처리

- JSON 구조와 필수 필드 타입 검사
- 1줄 제목, 빈 문자열 검사 및 공백 정규화
- 제목 문자 수 검사: commit 권장 50/최대 72, PR 최대 80 (Python Unicode 문자 기준)
- Commit 본문 사용 시 파일/모듈 또는 핵심 변경 불릿 조건 검사
- PR Why/What/How to Test 각각 최소 1개 유효한 불릿
- 설정된 prefix 및 추가 컨벤션 검사
- 최종 초안에 비밀정보 형태가 발견되면 마스킹 또는 생성 실패
- 실제 diff를 벗어난 사실의 완전한 자동 검증은 불가능하므로 추정·누락 경고 및 사용자 검토 의무를 표시

결정적 정규화(코드펜스 제거, 공백 정리 등)로 해결할 수 있는 형식 오류는 API 재호출 없이 처리한다. 의미를 바꾸는 강제 제목 잘라내기 또는 내용 지어내기는 하지 않는다. 검증 불가 시 실패하며, --retry-invalid 사용 시 최대 1회 추가 생성이 가능하다.

### 11.4 출력 예시 (가상)

```text
[INFO] Scope: staged changes
[INFO] Changed files: 3; detailed: 2; summarized: 1
[INFO] Context strategy: balanced
[INFO] Estimated input tokens: 1200
[INFO] AI API call 1/1
[DONE] Commit draft generated

--- Commit Message ---
feat: add Git change collector

- Collect changed files and tracked diff.
- Add tests for repository error handling.
----------------------

[INFO] API calls: 1
[INFO] Review the generated draft before use.
```

PR 본문은 별도의 Title 구획과 아래 본문 구획으로 출력한다.

```markdown
## Why
- Git 변경 사항을 수집할 필요가 있음.

## What
- Git status 및 diff 처리 추가.

## How to Test
- 변경 사항이 있는 저장소에서 명령을 실행하고 출력 확인.
```

Response usage가 있는 경우 실제 input/output/total을 표시한다. 없는 경우 추정치를 실제값으로 표시하지 않는다.

## 12. 처리 흐름

```mermaid
sequenceDiagram
    actor User
    participant CLI
    participant Service
    participant Git
    participant Context
    participant Cache
    participant AI
    participant Validator

    User->>CLI: commit / pr
    CLI->>Service: validated options
    Service->>Git: collect status + diff
    Git-->>Service: change snapshot
    alt No changes or no analyzable diff
        Service-->>CLI: no changes / guidance
        CLI-->>User: exit without API call
    else Changes found
        Service->>Context: safety + optimize + prompt
        Context-->>Service: context + usage estimate
        alt dry-run
            Service-->>CLI: summary only
        else generation
            Service->>Cache: lookup when enabled
            alt Valid cache hit
                Cache-->>Service: cached draft
            else Cache disabled / miss
                Service->>AI: generate request
                AI-->>Service: normalized response
            end
            Service->>Validator: validate draft
            Validator-->>Service: result
            Service-->>CLI: validated draft or failure
            CLI-->>User: output + call count + warnings
        end
    end
```

정상적인 일반 생성은 API 1회, 변경 없음·dry-run·Cache Hit은 0회이며, 명시적으로 허용한 형식 재생성만 최대 2회 이내이다.

## 13. Token Optimization Benchmark 설계

### 13.1 연구 질문

동일한 생성 작업에서 비AI 방식의 Context Optimization을 적용할 때, 핵심 변경 정보 및 생성 품질을 유지하면서 API 입력 토큰을 얼마나 줄일 수 있는가?

가설: 전체 diff의 불필요한 파일과 문맥을 안전하게 축약하면 입력 토큰 사용량을 줄일 수 있다. 과도한 축약은 변경 커버리지나 사실 정확도를 낮출 수 있으므로 품질과 절감률을 함께 측정한다.

### 13.2 비교 실험군

| Experiment | Policy | Context |
|---|---|---|
| E0 | Full | 안전 처리된 전체 diff (Baseline) |
| E1 | Balanced | 불필요한 변경 축약 및 최소 문맥 |
| E2 | Compact | 통계 및 핵심 hunk 중심 |
| E3 | Minimal | 파일 상태와 최소 정보 중심 |

각 실험군은 commit 및 pr 두 작업에 대해 수행한다. 네 정책 × 두 명령이면 Snapshot당 8회 호출(반복 1회, 실패 없음, 재시도 없음)이다. 반복 횟수 및 Snapshot 수에 따라 증가하므로 사전 API 호출 예상량과 최대 허용 횟수를 출력한다.

### 13.3 통제 조건 및 데이터

- 독립 변수: Context Optimization 정책만 변경
- 동일 Git Snapshot, 작업 종류, 사용자 이유, 모델/Provider, 프롬프트 규칙, temperature, 출력 토큰 제한, 컨벤션, 안전 마스킹
- Cache, 자동 재시도 및 형식 재생성 비활성화
- Baseline은 안전 필터를 동일하게 적용한 raw diff (강화된 컨텍스트 축약과 분리). 비교 실험에서는 모든 정책에 동일한 기본 비밀정보 차단을 적용하고, 강화 Safe Mode 파일/줄 제한은 모든 실험군에서 동일하게 해제하여 E0 전체 diff가 미리 잘리지 않도록 한다. 안전 모드 효과는 별도 실험에서 비교한다. Full이 모델 한도를 초과하면 해당 Snapshot은 지원 불가로 기록하고 제한된 입력을 Full로 오인하지 않음
- 코어 비교는 Full이 수용 가능한 입력 예산을 동일하게 설정한 paired case에서 수행. 별도의 스트레스 실험에서는 예산 처리·중단 여부를 보고
- 공개 또는 사용자가 전송을 허용한 이전 미션 저장소의 실제 diff, 그리고 합성 fixture 활용
- 후보: Console Budget, Draft. 실제 대상 및 변경 사례는 개발 때 확정
- 작은·중간·큰 변경, 단일/다중 파일, 소스+테스트, 의존성 및 생성 파일 포함 사례 구성
- 가능하면 동일 Snapshot마다 여러 반복을 수행하고 반복 수, 실패 및 변동성을 기록. 실제 API 비용을 고려하여 기본 반복은 1회, 필요한 경우 사용자 지정 3회 이상
- 실행 순서를 고정 seed로 교차/셔플하여 시간대·서비스 상태의 영향을 완화
- 원본 diff는 메모리에 유지하고 반복 호출에서 Snapshot 재사용; 영구 저장은 공개/합성으로 승인된 자료만 허용

### 13.4 평가 지표

| 지표 | 정의 |
|---|---|
| Input Tokens | 실제 API usage에 보고된 입력 토큰 |
| Output Tokens | 실제 API usage에 보고된 출력 토큰 |
| Total Tokens | 입력 + 출력 (같은 계량 규칙 기준) |
| Estimated Input Tokens | TokenEstimator 추정값; 실제 usage와 별도 |
| Input Reduction (%) | (1 - I_optimized / I_full) × 100 |
| Total Reduction (%) | (1 - Total_optimized / Total_full) × 100 |
| Latency | API latency와 end-to-end latency(ms)를 구분 |
| API Call Count | 실제 네트워크 호출 시도 수 |
| Format Compliance | 필수 schema, 제목 길이 및 섹션 검증 성공 여부 |
| Context Coverage | 주요 변경의 반영 수 / 참조 핵심 변경 수 |
| Factual Accuracy | 생성된 확인 가능한 주장 중 diff 및 사용자 이유와 일치하는 비율 |
| Unsupported Claims | 근거 없는 기능 추가·테스트 통과 등 주장 수 |
| Safety | 합성 민감정보 전송 방지 및 전송량 정책 준수 여부 |

Provider별 usage 항목과 토큰 과금 기준이 다를 수 있으므로 paired 비교는 동일 Provider·모델에서 수행한다. usage 값이 없으면 결측으로 남기고 추정 기반 결과는 별도 표에 둔다. 입력 토큰 0 또는 baseline 실패 시 절감률을 N/A로 처리한다.

### 13.5 품질 평가

1. 각 Snapshot에 대해 사람이 확인한 변경 사실 목록 및 중요 변경 목록(reference checklist)을 먼저 작성한다.
2. 생성 초안에서 필수 형식 검증을 독립적으로 실행한다.
3. 사람이 checklist를 기준으로 반영/누락, 근거 있는 주장/근거 없는 단정 여부를 판정한다.
4. Why의 불확실성 처리, How to Test의 실행 가능성과 미실행 테스트 단정 여부를 확인한다.
5. 가능하면 정책 이름을 가리고 동일 기준으로 평가한다. 추가 LLM 평가를 사용할 경우 별도 실험과 호출량으로 기록한다.
6. 절감율과 품질을 함께 비교한다. 가장 적은 토큰을 사용한 정책을 자동으로 최적이라고 결론 내리지 않는다.

형식 합격(필수 규칙 모두), 커버리지, 정확도, 근거 없는 주장 수를 함께 보고하고 동일 작업의 전후 생성 결과 예시를 포함한다. 구체적인 품질 허용치 및 반복 횟수는 실험 시작 전에 문서에 확정한다.

### 13.6 Benchmark CLI 및 결과

```bash
python scripts/benchmark.py --repo ~/projects/console-budget \
    --task commit --strategies full balanced compact minimal \
    --repeat 1 --max-requests 4

python scripts/benchmark.py --repo ~/projects/Draft \
    --task pr --base main --strategies full balanced compact minimal \
    --repeat 1 --max-requests 4
```

실험 도구는 일반 CLI와 분리하고, 별도 실행 스크립트에서 호출 계획 확인 및 예산 상한을 적용한다. --max-requests를 초과할 수 없으며, 실패를 숨기거나 자동 반복하지 않는다.

결과 저장:

- experiments/configs/: 실험 설정, 환경 및 정책 버전
- experiments/fixtures/: 공개·합성 테스트 입력 또는 안전한 reference checklist
- experiments/results/: run metadata JSON, metrics CSV, 안전 검토를 통과한 출력 비교, 결과 요약
- experiments/README.md: 재현 명령, 정책 정의, 표·그래프 및 결과 해석

레코드 필드:

```text
run_id, snapshot_hash, task, scope, strategy, repeat_index,
provider, protocol, model, temperature, max_output_tokens,
input_budget, prompt_version, estimator_version, cache_hit,
input_tokens_actual, output_tokens_actual, total_tokens_actual,
input_tokens_estimated, input_reduction_pct, files_included,
files_summarized, files_omitted, lines_sent, api_call_count,
api_latency_ms, end_to_end_latency_ms, format_valid,
context_coverage, factual_accuracy, unsupported_claims, status
```

다음 표는 결과 제시 형식을 설명하기 위한 **가상의 값이며 실제 측정 결과가 아니다**.

| Policy | Input Tokens | Output Tokens | Total Tokens | Input Reduction |
|---|---:|---:|---:|---:|
| Full | 12,000 | 250 | 12,250 | 0.0% |
| Balanced | 4,800 | 245 | 5,045 | 60.0% |
| Compact | 2,100 | 230 | 2,330 | 82.5% |
| Minimal | 900 | 180 | 1,080 | 92.5% |

최종 보고서에서는 실제 수치, 측정 출처와 표본 수, 생성 텍스트 비교, 품질 지표, 예외 및 실패를 제시한다. 평균뿐 아니라 개별 paired 결과 또는 분포를 함께 제시한다.

## 14. 프로젝트 디렉토리 구조 및 패키징

```text
DiffNib/
├── AGENTS.md
├── CLAUDE.md
├── README.md
├── pyproject.toml
├── .gitignore
├── .github/
│   ├── ISSUE_TEMPLATE/
│   └── pull_request_template.md
├── agent/
│   ├── guides/
│   ├── prompt/
│   └── handoff/
├── docs/
│   ├── requirements-and-design.md
│   ├── api-integration.md
│   ├── conventions.md
│   ├── token-optimization.md
│   └── validation-report.md
├── src/
│   └── diffnib/
│       ├── __init__.py
│       ├── __main__.py
│       ├── cli.py
│       ├── domain/
│       │   ├── models.py
│       │   ├── ports.py
│       │   └── errors.py
│       ├── services/
│       │   ├── commit.py
│       │   └── pull_request.py
│       ├── adapters/
│       │   ├── git/
│       │   └── ai/
│       │       ├── factory.py
│       │       ├── openai.py
│       │       ├── anthropic.py
│       │       └── gemini.py
│       ├── config/
│       ├── prompts/
│       ├── safety/
│       ├── context/
│       │   ├── parsing.py
│       │   ├── filtering.py
│       │   ├── compression.py
│       │   ├── selection.py
│       │   └── token_budget.py
│       ├── validation/
│       ├── formatting/
│       └── cache/
├── tests/
│   ├── unit/
│   ├── integration/
│   └── fixtures/
├── scripts/
│   ├── benchmark.py
│   └── demo.sh
└── experiments/
    ├── configs/
    ├── fixtures/
    ├── results/
    └── README.md
```

디렉토리 구성은 목표 구조로, 구현 단계에서 불필요한 빈 계층·중복 모듈은 피한다. prompts의 템플릿은 패키지 설치 후에도 접근 가능해야 하며, 텍스트 리소스를 사용할 경우 package data로 포함한다.

pyproject.toml 초기 예시:

```toml
[build-system]
requires = ["setuptools>=61"]
build-backend = "setuptools.build_meta"

[project]
name = "diffnib"
version = "0.1.0"
requires-python = ">=3.10"
dependencies = []

[project.scripts]
diffnib = "diffnib.cli:main"

[tool.setuptools.packages.find]
where = ["src"]
```

빌드 백엔드는 제안이며 런타임 외부 의존성은 없다. 실제 설치 과정에 빌드 도구가 필요할 수 있다. __main__.py는 동일한 CLI main으로 연결한다. 실제 미션 검증을 위해 root/main.py 호환 진입점은 필요할 경우 얇은 wrapper만 제공하며, 업무 로직을 중복 구현하지 않는다.

## 15. 테스트 및 검증 계획

### 15.1 테스트 구성

| 수준 | 검증 대상 | 방법 |
|---|---|---|
| Unit | 파싱·옵션·컨벤션·Safety·Optimizer·Validator·Estimator·Cache | unittest 및 결정적 fixture |
| Adapter Contract | 각 Provider 요청 body/header·응답·usage·오류 매핑 | Mock HTTP, 합성 응답 |
| Git Integration | 상태·diff·staged·base·untracked·unborn·clean | tempfile 내 로컬 Git 저장소 |
| CLI End-to-End | 설치 후 범용 실행, 정상/오류 종료 코드, 로그, 호출 횟수 | mock AI 또는 로컬 테스트 HTTP 서버 |
| Live API Smoke | Codyssey 실제 인증·텍스트 생성 및 usage | 환경변수 키로 명시 실행; 비용·호출 상한 |
| Benchmark | 같은 Snapshot에 정책별 paired 비교 | 승인된 입력·호출 횟수 제한 |
| Manual Evidence | 실제 이전 미션 저장소 적용 | 사용자 검토 후 GitHub PR 작성 |

기본 자동 테스트는 외부 네트워크나 실제 API Key 없이 실행되어야 한다. Live 테스트는 별도로 명시 실행하며 API Key를 로그에 출력하지 않는다.

### 15.2 대표 인수 테스트

| Test ID | 시나리오 | 기대 결과 | 연결 요구사항 |
|---|---|---|---|
| TC-01 | 설치 후 두 개 독립 저장소 실행 | 각각 올바른 변경 범위 사용 | FR-01,23 |
| TC-02 | clean repository | 안내 후 코드 0, API 0회 | FR-02,04 |
| TC-03 | tracked unstaged/staged 변경 | status 및 해당 scope diff 정확 | FR-02,03 |
| TC-04 | untracked-only, binary, rename, 최초 커밋 | 명시적 안내 및 안전 처리; 임의 내용 생성 금지 | FR-03,NFR-09 |
| TC-05 | repo root 아님, base 없음, Git 미설치 | 원인과 힌트, 비0 종료 | FR-01,06 |
| TC-06 | Key/URL 누락 | 요청 0회, 설정 안내 | FR-05,06 |
| TC-07 | 401,429,timeout,5xx, invalid response | 오류 변환 및 시도 횟수 | FR-06,NFR-04 |
| TC-08 | API 모델/파라미터 변경 | 요청 변환 또는 명시적 지원 불가 | FR-07,18 |
| TC-09 | commit 정상 응답 | 제목 1줄, 최대 72자 및 선택 본문 | FR-08,10 |
| TC-10 | pr 정상 응답 | 제목 최대 80자, 필수 3섹션 불릿 | FR-09,11 |
| TC-11 | 잘못된 제목·섹션·JSON | 후처리 또는 실패, 옵션 시 재생성 최대 1회 | FR-12 |
| TC-12 | 합성 비밀값 코드/경로/설명 포함 | payload로 원본 비밀값 미전송 | FR-13,17 |
| TC-13 | 동일 변경에서 safe on/off | 강화 한도 차이, 기본 비밀값 보호 유지 | FR-17 |
| TC-14 | Repository convention 적용 전/후 | 원하는 prefix·언어 등 반영, 기본 필수 형식 유지 | FR-16 |
| TC-15 | full/balanced/compact/minimal 입력 동일 | 축약·누락 통계, 예산 및 식별자 보존 | FR-19,20 |
| TC-16 | budget 초과 및 지나친 축약 | 안전 축약 또는 요청 없이 중단 및 안내 | FR-20 |
| TC-17 | Cache 동일/변경 요청 | 동일 요청 0회 호출, 설정/입력 변경 시 miss | FR-21 |
| TC-18 | paired benchmark + usage 누락 | 동일 조건 기록; 결측/추정 구분; 호출 상한 | FR-22 |
| TC-19 | Codyssey live smoke | 실제 1회 요청으로 검증된 초안 출력 | FR-05,08,09 |
| TC-20 | 사용자 실제 PR 작성 | PR 링크, AI 초안→최종 변경 5~10줄 | FR-15 |
| TC-21 | README 및 공개 저장소 검토 | 필수 문서·예시, history 및 push 확인 | FR-14 |

Live smoke는 commit과 pr에 대해 별도 1회 실행한다. 직접 OpenAI, Anthropic, Google 계정의 실제 키가 없는 경우 Mock 검증만 완료된 상태로 표시하고 라이브 검증 완료라고 주장하지 않는다.

## 16. 개발 및 협업 계획

### 16.1 단계별 개발 목표

| Phase | 범위 | 완료 조건 |
|---|---|---|
| 1 | 요구사항 확정, 저장소·하네스, 패키지 골격 및 CLI | 설치 및 --help 성공, 설계 기준 문서 존재 |
| 2 | 범용 Git Repository 연동 | scope·clean·staged·untracked·base 테스트 성공 |
| 3 | Provider-Agnostic AI API | 공통 포트·Factory·Codyssey/OpenAI 호환·Anthropic/Gemini Mock 및 기본 오류 처리 |
| 4 | Commit/PR Service 및 Prompt | 두 명령의 생성 흐름, JSON 및 템플릿 적용 |
| 5 | 형식 검증 및 예외 처리 | 길이·섹션·종료코드·호출 상한 인수 테스트 |
| 6 | Repository별 컨벤션 | 설정 schema, 적용 전후 결과 비교 |
| 7 | Safety Filtering | 마스킹, 파일/줄 제한, 합성 ON/OFF 비교 |
| 8 | Context Optimization | 네 정책, TokenEstimator/Budget, 선택적 Cache |
| 9 | Token Optimization Benchmark | paired 실험 자동화, 실제 usage 및 품질 비교 보고 |
| 10 | 최종 검증 및 제출 | Codyssey live 테스트, 실제 PR, README, 테스트 및 증빙 문서, GitHub 업로드 |

### 16.2 Git 개발 흐름 및 하네스

공용 진입점은 [AGENTS.md](../AGENTS.md), [CLAUDE.md](../CLAUDE.md)이며, 세부 개발 절차와 Phase별 프롬프트는 [agent/guides/](../agent/guides/) 및 [agent/prompt/](../agent/prompt/)에 둔다. 각 작업 기록은 YYYY-MM-DD-HHMM-작업제목.md (KST) 형식의 handoff에 작업 프롬프트와 함께 저장한다. 하위 에이전트는 필요한 경우 자유롭게 활용할 수 있으며, Python 소스 및 테스트는 PEP8을 준수한다.

- GitHub 독립 공개 Repository [jangsoopark-codyssey/DiffNib](https://github.com/jangsoopark-codyssey/DiffNib)를 사용한다.
- main을 안정 브랜치로 두고 각 Phase/Issue에서 feature/, fix/, docs/ 브랜치로 작업한 뒤 PR 검토 및 병합을 권장한다.
- AGENTS.md, CLAUDE.md는 핵심 공통 지침만 유지하고 세부 규칙은 agent/guides/에 둔다.
- agent/prompt/에 Phase 실행 프롬프트 및 검증 프롬프트를 작성하고, agent/handoff/에는 작업 결과·테스트·미완료사항을 기록한다.
- 요구사항 ID와 작업/테스트/PR을 연결한다.
- 버전 및 Tag는 사용자와 확정 후 관리한다. 개발 시작 전의 예시: v0.1.0 package scaffold, v0.2.0 기본 기능, v1.0.0 최종 검증.

### 16.3 README 필수 구성

1. 프로젝트 정의, 주요 기능 및 설계 방향
2. 설치·실행 및 개발환경
3. 환경변수 및 Codyssey API Base URL/모델 설정 방법 (실제 비밀값 제외)
4. Provider 변경 및 지원 범위
5. commit/pr CLI 옵션과 출력 예시
6. Repository별 컨벤션 파일 예시
7. Safety 및 비용·호출 회수 제한
8. Context Optimization과 각 정책
9. 테스트/벤치마크 실행 및 결과 요약
10. 실제 PR 링크 및 보너스 증빙
11. 알려진 제한 및 사용자 검토 책임

## 17. B3-2 제출물 추적

| 과제 산출물 | 기록 위치 및 확인 방법 |
|---|---|
| 자동화 흐름 동작 | README 명령, demo 스크립트, live smoke 증빙 |
| GitHub Repository | 원격 URL, source tree, history/branch/PR |
| 사용 가이드 | README.md |
| Commit/PR 작성 형식 | tests 및 실제 출력 예시 |
| 오류·변경 없음 처리 | tests 및 검증 결과 보고 |
| 실제 PR 1건 | docs/validation-report.md 내 PR 링크와 AI 초안→최종 변경 5~10줄 |
| 컨벤션 커스터마이징 | docs/conventions.md, 전후 출력 |
| Safe Mode 보너스 | 안전 정책 숫자 기준, 합성 ON/OFF 비교 |
| 추가 기술 검증 | experiments/ 결과 및 docs/token-optimization.md |

실제 PR 작성은 생성 서비스의 자동 원격 반영 기능이 아니라 별도 사람이 수행한 제출 증빙이다.

## 18. 확정 사항 및 개발 착수 전 결정 사항

### 이미 합의된 방향

- 프로젝트명 DiffNib, PyPI 배포명/모듈/CLI 이름 diffnib, 설정 파일 .diffnib.json
- 공개 GitHub Repository: jangsoopark-codyssey/DiffNib

- 범용 Python Package 기반 CLI
- Repository-Agnostic / Provider-Agnostic / Convention-Agnostic / Token-Efficient
- Codyssey 기본 활용 및 OpenAI/Anthropic/Gemini로 확장 가능한 설계
- 필수·보너스 과제 포함
- 안전 필터 및 Token Optimization 전후 비교 실험
- 일반 실행 API 1회 원칙 및 사용자가 최종 검토 후 적용

### 초기 설계안에서 제안한 값 (실험/검토 후 조정)

- setuptools 기반 src layout, 런타임 표준 라이브러리 우선
- balanced 기본 정책, 입력 예산 4,000/8,000, 출력 500/1,000 토큰 및 temperature 0.2
- 기본 Safe Mode 10 파일/200줄의 상세 전송 제한
- Cache 기본 비활성화 및 TTL 24시간
- Internal JSON output, CLI 실패 코드, branch PR 생성의 --base 옵션
- 실제 API usage 누락 시 추정치를 별도 기록하는 평가 설계

### 남은 확인 사항

- Codyssey 콘솔의 실제 Base URL, 사용 가능한 모델 ID, 토큰·호출 한도 및 파라미터 지원
- OpenAI/Anthropic/Google 라이브 테스트에 사용할 키·권한 보유 여부
- 실제 이전 미션 Repository 및 변경 사항 선택
- 실험 표본 수, 반복 횟수, 전송 허용 데이터, 호출 예산 및 품질 합격 기준

본 문서는 구현 및 외부 API 검증을 완료했다는 보고가 아니라 개발 착수용 통합 설계안이다. 실제 API·패키징·테스트·벤치마크 결과는 개발 단계에서 검증하여 기록한다.

## 19. 참고 자료

1. Codyssey B3-2.pdf — AI 기반 Git Commit/PR 생성 CLI 미션: 필수 요구사항, 보너스 과제 및 제약조건.
2. Codyssey B2-1.pdf — Console Budget 미션: Python CLI, 클래스/계층 분리, 모듈화, 타입 힌트 및 오류 처리 학습 기반.
3. [Codyssey 공개 API 학습자 매뉴얼](https://nimble-ceder-40b.notion.site/Codyssey-API-44817efd202c825a87670170c00e7f94) — 공개 API 규격, 인증, 모델 조회, Base URL 설정 및 사용량 관리.
4. 본 프로젝트의 요구사항·아키텍처·Provider 추상화·토큰 최적화 관련 설계 논의.
