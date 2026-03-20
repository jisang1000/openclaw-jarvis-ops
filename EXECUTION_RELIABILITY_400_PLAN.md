# EXECUTION_RELIABILITY_400_PLAN.md

## Goal
성능 400의 1순위 축인 **실행 안정성**을 높인다.
핵심은 "똑똑해 보이는 설명"이 아니라 **실제 성공률, fallback 수습력, 재현 가능성**이다.

## Current factual state
### Stable patterns already confirmed
- `switch-app` → `focus-window` 순서가 안정화에 유효
- capture 실패 시 native `screencapture` fallback 패턴이 핵심
- Safari / Telegram / Finder용 앱 프로파일이 이미 존재
- A 등급 시나리오가 10개 이상 존재

### Main bottleneck
현재 반복적으로 보이는 핵심 병목은 **desktop capture/focus failure**다.
특히 metrics 기준 최근 취약 시나리오:
- `finder-open-applications` → 0/2 success
- `telegram-capture-focused` → 0/1 success
- `telegram-search-box-focus` → 0/1 success
- `telegram-capture` → 1/2 success

### Important observation
- 강한 시나리오는 이미 존재한다.
- 따라서 지금 필요한 건 시나리오 양산보다 **A급 패턴 재사용 + 실패 시나리오 재설계 + 검증 루프 강화**다.

---

## Priority 1 — Stop using weaker patterns as defaults
### Rule
아래는 기본 시나리오로 사용하지 않는다.
- `telegram-capture`
- `app-hotkeys`

### Use these as defaults instead
- `telegram-capture-focused`
- `app-hotkeys-focused`
- 그 외 검증된 A 등급 시나리오 우선 사용

### Why
성능 400은 "가능하면 됨"이 아니라 "기본값이 안정적임"을 의미한다.

---

## Priority 2 — Convert fragile capture flows into profile-first flows
### Required operating pattern
1. `launch-app` 시도
2. 실패하거나 흔들리면 `switch-app`
3. 짧은 안정화 대기
4. `focus-window`
5. `see` 또는 capture
6. 실패 시 native `screencapture` fallback
7. 결과 검증

### Rule
- Telegram/Safari/Finder 관련 새 시나리오는 이 패턴을 기본 뼈대로 삼는다.
- 새 시나리오를 추가하기 전에 **기존 A급 시나리오를 복제/변형**하는 것을 우선한다.

---

## Priority 3 — Re-test weakest scenarios before adding new ones
### Immediate re-test targets
1. `finder-open-applications`
2. `telegram-capture-focused`
3. `telegram-search-box-focus`

### Success criteria
- 각 시나리오 최소 2회 이상 연속 성공
- 마지막 상태가 `success`
- failureKind가 `capture-failure`에서 벗어남
- 가능하면 fallback 없이 성공, 아니면 fallback 성공률이라도 명시

### Why
400으로 가려면 새 기능보다 **기존 실패의 제거**가 먼저다.

---

## Priority 4 — Treat fallback as measurable recovery, not hidden magic
### Required metric view
각 시나리오마다 다음을 계속 추적한다.
- runs
- success
- failed
- fallbackUsed
- lastStatus
- lastError
- appProfilesUsed

### Interpretation rule
- fallback=0 성공은 최상
- fallback>0 성공은 허용되지만 개선 대상
- fallback 없이 실패 반복은 즉시 재설계 대상

### Why
400에서는 fallback도 성능의 일부지만, fallback 의존도가 높으면 아직 덜 안정적이다.

---

## Priority 5 — Verify after every real execution change
### Mandatory post-change check
실행부 관련 변경 뒤에는 아래 중 하나 이상이 있어야 한다.
- 실제 scenario run 결과
- metrics 변화 확인
- regression board에 이상 없음 확인
- weak scenario 순위 변화 확인

### Never do this
- 코드만 바꾸고 성공했다고 주장
- 성공 사례 1개만 보고 안정화 완료라고 말함

---

## Operating policy for 400 mode
### Do more of this
- 안정 시나리오 재사용
- 실패 원인별 분류
- 결과 검증
- 약한 시나리오를 우선 수리
- honest status: complete / partial / blocked

### Do less of this
- 새 시나리오 과잉 추가
- 검증 없는 낙관적 평가
- 실패 원인 미분류 상태 방치

---

## Immediate next actions
1. 약한 시나리오 3개를 재검증 대상으로 고정
2. 기본 시나리오 선택 시 A급 우선 규칙 유지
3. capture/focus 실패를 execution stability 보드의 최상위 병목으로 유지
4. 실제 작업 종료 때마다 성능 변화와 병목을 함께 보고

## Target definition for “Execution Reliability 400”
아래가 만족되면 실행 안정성 축은 400에 근접했다고 본다.
- 핵심 데스크톱 시나리오의 실패율이 낮음
- 실패 시 fallback으로 회복 가능
- 약한 시나리오가 지속적으로 줄어듦
- regression watchlist가 안정적으로 유지됨
- 결과 보고가 항상 검증 기반임
