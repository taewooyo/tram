# Tram 릴리스 검증 기록

## Claude Code 실제 호스트 fixture lifecycle · 2026-12-01

- Claude Code 2.1.333에 로컬 marketplace로 설치한 `tram@tram` 0.0.1이 당시 `build/claude` 후보와 파일 단위로 같음을 확인했다(70개 파일, `identical: true`). `tests/fixtures/python` 복사본(별도 git 저장소)에서 사람이 실제 대화로 init→quick 작업→full 작업→새 세션 status/start→commit을 수행했다. 공개 Git 설치·업데이트·제거·Linux는 이번 범위가 아니다.
- **연결·질문:** init은 `.tram/`·관리 block·로컬 기록 제외를 연결하고 pytest 부재를 확인해 `unittest discover`를 필수 검사로 제안했다. init 1회, quick 시작 2문항, full PRD 3문항이 native 선택 카드(AskUserQuestion)로 표시됐고 답변이 다음 단계에 반영됐다.
- **quick:** 작은 변경을 quick으로 판단해 light 검증(unittest exit 0) 후 완료했다. 새 세션 status/start는 완료를 인식하고 새 전이·승인·커밋을 만들지 않았다.
- **full:** 새 기능 요청은 full로 시작했다. PRD는 fresh reviewer 2회 검토 후 사용자 "확정", Plan은 사용자 "승인"으로 각각 기록됐고 Plan 승인이 PRD digest를 참조했다. 승인 digest와 현재 문서 hash가 일치했다. 구현 뒤 fresh `tram:reviewer`가 실제 `verify-run`·5축 채점(100/100, blocking 없음)을 수행했고 작업이 complete가 됐다.
- **재개:** 새 세션 status는 쓰기 없이 두 작업 상태를 구분했고, start는 대상을 선택 카드로 물어 선택한 작업의 마무리 단계로 재개했다.
- **발견·조치:** init이 `reviewer.configured: false`로 끝나 full 첫 완료가 검증 통과 뒤 `REVIEW_UNAVAILABLE`로 거부되고, 설정 변경으로 증거를 다시 만들어야 했다. 리뷰 루브릭의 한국어 축 이름과 runtime 축 ID가 달라 첫 리뷰 등록이 `INVALID_REVIEW`로 거부됐다. 후속 변경에서 full 검증 시작 시 미설정 reviewer를 증거 생성 전에 거부하고, init 안내와 루브릭에 축 ID를 병기했다. 이 변경본의 실제 호스트 재확인은 아직 하지 않았다.
- **미해결:** commit이 HEAD를 바꿔 완료된 full 작업이 코드 변경 없이 verifying으로 되돌아가고(`changes: head`), 독립 리뷰가 다시 필요해졌다. `finishing.commit`은 기록되지 않았다. 같은 파일을 공유한 앞선 quick 작업도 낡음으로 표시됐다. 그 밖에 quick 작업 기록에 존재하지 않는 PRD·Plan 경로가 남고 `__pycache__`가 관리 `.gitignore`에 없었다. 마무리 단계의 HEAD 처리는 설계 판단이 필요해 별도 작업으로 다룬다.

## 설명 문서 정합성 확인 · 2026-11-09

- README와 관련 HTML 도식을 현재 정본·검증 기록에 대조했다. README에는 선택형 하네스 관찰의 역할과 한계를 추가했고, `build/codex/README.md`·`build/claude/README.md`는 빌드로 동기화한다.
- `os-flow.html`에서 현재 절차에 없는 조건부 footprint 스캔 단계를 제거했다. `context-system.html`에는 검사·정책 후보 관찰이 실행 증거나 승인·완료 판정을 대체하지 않는다는 경계를 반영했다. 두 PNG를 다시 렌더해 잘림과 새 문구를 직접 확인했다.
- 이 확인은 저장소 문서의 정합성 검사이며 실제 호스트 lifecycle 검증을 추가하지 않는다. README 패키지 생성 검사는 `scripts/build.py --check` 결과를 따른다.

## 현재 후보 설치·질문 UI 확인 · 2026-11-08

- 실제 Codex CLI 0.166.0에서 별도 `CODEX_HOME`을 사용해 저장소 로컬 marketplace 등록·설치·목록 조회를 수행했다. 현재 `build/codex`의 init 스킬과 격리 설치 cache 파일이 일치했다. 동일 절차를 자동 회귀 검사 `tests/test_codex_plugin_install.py`에 추가했다. 공개 Git 원격에서의 설치나 Desktop 전체 동작 검증은 아니다.
- 현재 Codex 활성 대화에서 native 선택 카드 답변 전달을 확인했고, 사용자는 두 질문이 `1 of 2` 진행 표시와 이동 조작으로 표시됐다고 확인했다. native UI를 사용할 수 없는 별도 CLI 실행은 일반 텍스트 질문으로 대체했고, 사용자의 `A` 답변이 활성 대화에 도착했다.
- 별도 Codex task probe는 native 구조화 질문 대신 텍스트 질문을 출력했다. task 간 native 도구 자동 선택은 보장되지 않는다. Claude Code 2.1.92에는 Tram plugin이 설치되어 있지 않아 실제 자동 로드·질문은 미검증이며, 사용자가 지인에게 설치 후 시험할 예정이다.
- 이는 설치 등록과 질문 입력 경로의 범위 한정 증거다. 심화 init의 코드·문서 조사→질문→제안 승인→문서 기록→독립 검토→새 세션 재개 전체를 통과했다는 뜻은 아니며, 공개 준비 완료 여부는 fresh full 검증 결과로 별도 판정한다.

## 심화 도입과 질문 입력 · 2026-11-07

현재 Codex 세션에서 비동기 질문 도구로 선택형 카드 표시와 실제 사용자의 답변 전달을 확인했다. 격리 메모 예제에서는 메인이 정본 지침을 읽고 심화 도입 질문·답변·문서 제안을 진행해 사용자 결정을 예제 문서에 반영했다. 별도 Codex CLI에서는 후보 init 지침을 명시해 빠른 연결과 staged 문서 삭제 보존을 관찰했다. 추가 UI·설치 관찰은 위 2026-11-08 기록에 정리했다. 이는 전체 심화 도입 시나리오의 통과가 아니다.

`0.0.1/schema 2` 최초 공개 후보에서 확인한 근거와 미검증 범위를 구분한다. Codex·Claude Code용 공개 alpha 준비 중이며 공개 릴리스·전체 호스트 지원 완료를 선언하지 않는다.

버전을 `0.0.1`로 초기화했다. 아래 과거 후보의 실행 기록은 새 공개 후보의 검증 통과를 뜻하지 않는다.

## 범용 하네스 관찰 도구 · 2026-11-06

- 기존 runtime의 승인·필수 검사·증거 유효성·full 독립 검토·예산·완료 판정을 유지하고, 선택형 검사 추천·정책 검색·선언 결과 해석을 보조 CLI로 추가했다. 관찰 결과는 실행 증거나 새 완료 조건이 아니다.
- 초기 통합 suite는 `289 passed, 1 skipped, 408 subtests passed`(101.81초, exit 0)였다. 이후 결과 조회에 선언 범위·한계·미실행 이유를 보존하는 보완 테스트를 추가했다. 최종 snapshot의 필수 검사와 독립 full 판정은 작업 runtime 증거를 따르며 이 초기 결과를 재사용하지 않는다.
- 두 생성 패키지·Python/Node fixture에서 관찰 전후 task/profile bytes·mtime, snapshot·완료 조건과 명시적 빈 매핑 보존을 검사했다. 고정 입력·holdout의 추천 평가와 정책·결과 해석 검사는 실무 전체 정확도나 속도 향상의 보장이 아니다. 완료 시간·개입 감소·완료 후 결함률은 미측정이다.
- native Codex의 초기 후보 읽기 전용 smoke에서 contract/recommend/search/show를 실제 호출했다. 필수 검사 생략 제안에도 검사 유지, 출처·현행 정책 미확인, 실제 검사 미실행, runtime 완료 근거 누락을 구분해 설명했다. 평가 프로젝트 11개 파일의 bytes·mtime이 그대로였다. 후보 identity·실행 JSONL·비교 근거는 프로젝트 로컬에 보관한다. 최종 후보 identity 비교와 재실행 여부는 해당 로컬 증거로 구분하며 설치 플러그인 전체 lifecycle 통과로 표현하지 않는다.
- 현재 환경에서 Claude CLI를 찾지 못해 Claude 실제 대화는 미실행이다. Codex의 직접 후보 CLI smoke는 설치·업데이트·전체 두 승인·구현·새 세션 재개의 대체 검증이 아니다.
- 구버전 runtime이 schema 2를 거부하는 검사는 보존된 구버전 fixture 부재로 skip한다. 구버전 호환성 검증 완료를 주장하지 않는다.
- `.codex/tram-generated.json` 부재로 `--local`이 최초 동기화를 거부했다. bootstrap은 소유권이 확인되지 않은 legacy를 덮어쓸 수 있어 실행하지 않았다. 기존 로컬 뷰와 관리 block은 보존하고 양 플랫폼 배포본만 정상 build/check 절차로 갱신한다.
- full 1라운드는 필수 명령 2개가 성공했지만 독립 검토에서 생성 artifact 경로의 과도한 제한과 손상 저장 command ID의 비구조화 예외를 발견해 구현결함으로 판정했다. 검색 제외와 artifact 안전 경로를 분리하고 저장 항목의 종류·검사 ID 검증 및 회귀 테스트를 추가했다. 수정 전 증거는 완료에 재사용하지 않고 fresh full 검토를 수행한다.

## 의도 중심 작업 경험 개선 · 2026-11-04

- 질문·진행 연결과 승인·문서·재개·완료 안내를 공통 정본에 반영했다. README에 오케스트레이션·실행·런타임 거버넌스와 문서·기록의 경계를 설명했다. 실제 사용자 경험의 개선 폭을 측정한 결과는 아니다.
- 현재 Codex CLI 0.166.0은 ChatGPT 로그인 상태, Claude Code CLI 2.1.92는 미로그인 상태임을 읽기 전용으로 확인했다. 개인 설정·인증정보는 변경하지 않았다. 이번 변경본의 실제 AI 작업·승인·새 세션 재개와 자동 훅 실행은 두 호스트 모두 미검증이다.
- 기존 격리 Codex 설치 cache와 현재 후보를 파일 단위 비교했다. 같은 0.0.1 표시여도 내용이 달라 기존 설치 성공을 이번 변경본의 설치·동작 증거로 재사용할 수 없다. 현재 후보 식별과 비교 자료는 저장소 로컬 검증 자료에 남겼다.
- README를 로컬 HTML로 렌더하고 PNG에서 첫 실행 동선·세 책임 표·기록 표와 하단까지 직접 확인했다. 이는 GitHub 화면이나 실제 호스트 E2E 검증을 대신하지 않는다.
- 이번 세 번째 묶음의 최종 필수 회귀·독립 검증은 별도 실행 결과를 따른다. 실제 행동 비교와 사람 표본 판정은 아직 실행하지 않았다.

## 설명 자산 최신화 · 2026-11-05

`docs/`의 HTML 12개·PNG 14개·SVG 4개를 현재 정본과 대조했다. 필수 interview·한 질문 강제·씨앗 저장 확인으로 이어지던 도식을 조사 후 추천·질문과 선택적 수집 모드로 갱신하고, status 표 안내·승인 스냅샷 보호·읽기 전용 경계를 반영했다. 전문 루프와 브랜드 SVG는 의미가 일치하여 유지했다. HTML 12개를 Chrome으로 렌더해 PNG를 갱신하고 직접 확인했다. README 테마와 SVG 묶음의 하단 잘림은 높이를 늘려 재확인했으며, page PNG 2개는 대응 이미지와 동일성을 확인했다. 이는 설명 자산 대조이며 실제 에이전트 행동·전체 호스트 lifecycle 검증을 대신하지 않는다.

## 호스트 근거 형식 대조 · 2026-11-05

격리 Codex 기준 패키지의 Python fixture에서 실제 두 승인 응답 후 runtime 테스트·리뷰와 완료 상태를 관찰했다. 이는 수정 후보의 전체 lifecycle 통과 기록이 아니다. 절대경로로 실제 호출한 init/status는 기존 수집기에서 인식됐지만 reviewer 생성 관계의 native 증거 검사는 미통과다. 관측된 저장 기록은 `session_meta`·`response_item` 형식이며 spawn 결과는 task_name을 반환한다. 자식 metadata에 부모 UUID가 있어도 현재 어댑터가 요구하는 spawn/wait와 명령 실행의 완전한 연결 근거를 대체하지 않는다. 미지원 형식 진단을 보완하며 기존 검증 문턱은 유지한다. 지원 형식 재검증·후보 업데이트·전체 호스트 행동 평가는 여전히 미완료다.

## 두 호스트 공개 배포 준비 · 2026-11-01

- 공개 저장소 `taewooyo/tram`의 존재·public 상태를 확인했다. 소스·패키지 push·태그·GitHub Release는 아직 실행하지 않았다.
- Apache-2.0을 확정하고 공식 LICENSE 원문을 두 생성 패키지에 포함했다. GitHub 비공개 취약점 제보는 API 활성화 후 `enabled: true`를 확인했다.
- 실제 Codex CLI 0.166.0과 Claude Code CLI 2.1.92에서 저장소 내부 격리 설정으로 로컬 marketplace 등록·설치·목록 조회·제거·재설치에 성공했다. 당시 두 설치 cache의 파일별 동일성을 확인했다. Claude의 `plugin update`는 같은 버전이 최신임을 반환했고 `agents`에서 `tram:reviewer`가 노출됐다. 새 버전 업그레이드·공개 Git 설치·전체 기능 성공을 뜻하지 않는다.
- Claude 기본 계정과 격리 설정 모두 로그인되지 않아 실제 AI 작업 대화·승인·새 세션 재개 검증은 실행하지 못했다. 인증정보를 복사하거나 호스트 인증을 우회하지 않았다.
- 전체 suite: `242 passed` (233.27초, exit 0). 이후 검증 기록·지원 안내·도식 문구를 정리했으며 패키지 계약·빌드·설치 동일성은 최종 동기화 후 별도 확인한다.
- 사용자 중심 README와 두 호스트별 설치·업데이트·첫 사용·제거·기존 `tram-local` 전환 안내를 준비했다. README를 실제 HTML로 렌더하고 도식 HTML 12개·PNG 14개를 갱신·직접 확인했다. 후보 ZIP·checksum은 공개 게시 전 검토용이다.

## 최초 공개 버전 초기화 · 2026-11-01

- 버전은 `0.0.1`, 프로젝트 schema는 2로 유지했다. 기존 PRD·Plan과 CHANGELOG 개발 이력을 정리했다.
- 로컬 전체 테스트: `242 passed` (180.41초, exit 0). 샌드박스 안에서는 프로세스 관찰 제한으로 실패하여 제한 밖에서 재실행한 결과다. 실제 호스트 E2E 검증과 구분한다.
- `python3 scripts/build.py --check`: exit 0. 버전 표기를 수정한 HTML 12개를 Chrome으로 렌더해 PNG 14개를 갱신하고 직접 확인했다.

## 현재 문서 대조 · 2026-11-01

- docs의 설치·지원·운영 안내와 HTML 도식을 현재 runtime·스킬·훅 등록·배포 메타데이터에 대조했다. 최초 공개 버전 초기화와 대상 프로젝트의 새 작업 문서 생성을 구분했다.
- 훅의 도구 matcher·통계 수집 범위와 추가 full 검증 요청 절차를 보완했다. Codex 설치 명령은 공식 패키징·개발자 명령 문서와 대조했다.
- 패키지·스킬 계약·smoke·훅 검사: `52 passed` (35.33초, exit 0). 이번 문서 변경 후 전체 suite는 다시 실행하지 않았으며 위 `242 passed`와 구분한다.
- 변경한 HTML 도식 3개를 Chrome으로 렌더하고 PNG 3개를 직접 확인했다. 로컬 문서 링크와 빌드 일치 검사를 함께 확인한다. 실제 호스트 lifecycle은 여전히 미검증이다.

## 이전 개발 후보의 근거 · 2026-10-29

| 확인 범위 | 관찰 결과 | 한계 |
|---|---|---|
| 준비 상태 안내 기능의 구현 검증 | controller task complete, full 독립 리뷰 100/100; round 1의 tests·build-check exit 0, stale=false | 해당 기능 검증 snapshot의 결과. 이후 공개 문서 정리의 검증 결과로 재사용하지 않음 |
| 전체 suite 직접 실행의 이전 snapshot | 242 passed | 현재 문서 정리 후 재실행 결과가 아니며 host E2E 증거가 아님 |
| Codex 격리 실제 대화 | init에서 선택형 지식 조사 생략, quick 변경, HEAD 변경 후 재검증 안내, 읽기 전용 PR 준비 조회를 확인 | CLI 일부 시나리오. Desktop UI 자동 플러그인 로드·전체 기능 lifecycle은 미검증 |
| Codex 설치·스킬 노출 | `tram-local` 등록 및 설치 스킬 노출 확인, 설치 버전 `0.2.1`은 사용자 보고 | 현재 후보와 설치 cache의 최신 파일별 동일성은 미확인 |
| 실제 프로젝트 연결 | Android 연결·Gradle 성공 사용자 보고 | 원본 실행 로그를 직접 확인한 결과가 아니며 full 기능 흐름·훅·Kover 성공을 뜻하지 않음 |
| 후보·설치본 hash 대조 | 과거 snapshot에서 일치 확인 뒤, 문서 변경으로 불일치 관찰 | 현재 설치 cache의 동일성 근거로 재사용하지 않음 |
| 패키지·fixture 회귀 | Codex/Claude 생성 패키지와 Python/Node fixture 검사 이력 | 실제 에이전트 설치·대화·native lifecycle의 대체 증거가 아님 |

이 표는 기존 실행 기록의 요약이다. 테스트·빌드·설명 자산을 변경한 뒤에는 해당 snapshot에서 다시 확인해야 한다. 조회의 `ready`와 버전 표시는 검증 통과·패키지 동일성·작업 완료를 뜻하지 않는다.

## 문서·설명 자산 정리 · 2026-10-29

일회성 동기화 문서를 배포 목록에서 제거하고 설치·지원·운영 안내를 사용자 중심으로 정리했다. HTML 12개와 PNG 14개를 갱신했으며 Chrome 렌더 16회와 모든 PNG의 직접 확인을 수행했다. coverage·성능 도식의 하단 잘림을 수정했다. SVG 4개와 배너 GIF는 설명 의미 변화가 없어 보존했다. 당시 개발 세션·개인 설정·PRD/Plan 스냅샷은 로컬에 보존하고 공개 Git 대상에서 제외했다. 이후 2026-11-01 최초 공개 버전 초기화에서 기존 PRD·Plan 26개를 삭제했다. 구현 코드·스킬·테스트는 유지한다.

## 공개 alpha 전에 남은 확인

| 항목 | 상태 |
|---|---|
| 공개 저장소 owner/repo·배포 위치 | `taewooyo/tram`, 공개 저장소 존재 확인. 소스·배포본 게시 전 |
| 라이선스·비공개 보안 제보 | Apache-2.0 확정·패키지 포함, GitHub 비공개 제보 활성화 확인 |
| 자동 검사 | 두 호스트 공개 준비 중 전체 suite 242 passed (2026-11-01, exit 0). 문서 후속 정리와 호스트 검증 범위는 위 기록 참조 |
| 격리 로컬 설치 cache 파일별 동일성 | Codex·Claude CLI 모두 확인. 최종 공개 Git 설치는 별도 확인 |
| Codex Desktop UI 설치→승인→구현→새 세션 재개→업데이트→제거·복귀 | 전체 lifecycle 미검증 |
| Claude Code 실제 호스트 | CLI manifest·로컬 설치 확인. 로그인된 전체 작업 대화는 미검증 |
| Linux 실제 native 호스트 | 미검증 |

Git marketplace의 capability probe와 사용자의 과거 제거·재설치 보고는 전체 후보 lifecycle 증거와 구분한다. 설치·업데이트는 [설치 안내](setup.md), 적용 가능한 도구·환경 조건은 [지원 조건](support.md), 진단·복구는 [운영 안내](operations.md)를 따른다. 공개 게시·tag·push·merge는 실제 실행 및 권한 확인 없이 완료로 기록하지 않는다.
