# CONTEXT_400_SYSTEM.md

## Goal
성능 400의 2순위 축인 **맥락 유지력**을 강화한다.
핵심은 긴 대화, 세션 리셋, 작업 전환 후에도 **목표 / 현재 상태 / 다음 액션**을 빠르게 복구하는 것이다.

## Context failure modes
현재 맥락 손실은 주로 아래에서 발생한다.
1. 새 세션 시작 직후
2. 긴 대화 후 중요한 결정이 묻힘
3. 작업 전환 후 직전 우선순위를 잃음
4. '우리가 어디까지 했지?'가 daily memory에만 흩어져 있음
5. 목표는 기억하지만, 현재 실행 상태가 구조화되어 있지 않음

## Recovery layers
### Layer 1 — Long-term intent
- file: `PERFORMANCE_400.md`
- purpose: 운영 목표 / 성능 기준 / 병목 범주

### Layer 2 — Current operating state
- file: `CURRENT_STATE.md`
- purpose: 지금 가장 중요한 현재 상태 한 장 요약
- should answer:
  - 지금 무엇을 목표로 하는가?
  - 현재 몇 번 단계까지 왔는가?
  - 가장 최근 완료 항목은 무엇인가?
  - 지금 남은 다음 액션은 무엇인가?

### Layer 3 — Daily raw continuity
- file: `memory/YYYY-MM-DD.md`
- purpose: 오늘 발생한 작업, 검증, 결정, 점수 변화 기록

### Layer 4 — Task-specific boards
- examples:
  - `EXECUTION_RELIABILITY_400_PLAN.md`
  - 이후 추가될 context/workflow boards
- purpose: 특정 축의 상세 운영 기준

---

## Operating rules for context 400
### Rule 1
중요한 결정은 대화 안에만 두지 말고 파일에 남긴다.

### Rule 2
큰 축(예: 실행 안정성, 맥락 유지력, 반복 루프)은 각각 별도 문서로 분리한다.

### Rule 3
`CURRENT_STATE.md`는 "지금 이 순간" 기준으로 짧고 선명해야 한다.
- 길게 쓰지 않는다
- 오래된 내용 누적 금지
- 다음 액션이 바로 보이게 유지

### Rule 4
작업 하나가 끝날 때마다 아래 4가지를 남긴다.
- 결과
- 성능 변화
- 현재 체감 점수
- 남은 병목 / 다음 액션

### Rule 5
새 세션에서도 최소 아래 3개만 보면 복구 가능해야 한다.
- `PERFORMANCE_400.md`
- `CURRENT_STATE.md`
- 오늘 `memory/YYYY-MM-DD.md`

---

## Update triggers
다음 경우 `CURRENT_STATE.md`를 갱신한다.
- 우선순위가 바뀜
- 큰 축 하나가 완료됨
- 다음 단계로 넘어감
- 막힘/리스크가 바뀜
- 성능 체감 점수가 의미 있게 변함

## CURRENT_STATE.md template
매번 아래 순서를 유지한다.
1. Primary goal
2. Current phase
3. Recently completed
4. Current score
5. Current bottleneck
6. Active files
7. Next action

## Fast recovery checklist
새 세션 또는 긴 작업 재개 시 아래 순서로 복구한다.
1. `CURRENT_STATE.md` 확인
2. `PERFORMANCE_400.md`에서 전체 목표/축 확인
3. 오늘 `memory/YYYY-MM-DD.md`에서 최근 실제 작업 확인
4. 필요한 축 문서만 추가로 확인

## Definition of done for context 400
아래가 되면 맥락 유지력은 400에 근접한다.
- 새 세션에서 현재 목표 복구가 빠름
- 최근 완료/다음 액션이 즉시 보임
- 긴 대화 뒤에도 중요한 상태가 묻히지 않음
- 작업 축별 문서가 분리되어 있어 탐색이 쉬움
- daily memory와 현재 상태 문서가 역할 분담되어 있음
- 복구 순서가 고정되어 있어 흔들림이 적음
