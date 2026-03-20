# MEASUREMENT_400_PLAN.md

## Goal
성능 400의 4순위 축인 **측정 체계 강화**를 수행한다.

## Why this matters
- 좋아졌다고 느끼는 것과 실제로 좋아진 것은 다르다.
- 400 근처 운영을 하려면 결과, 변화량, 병목을 계속 숫자와 상태로 추적해야 한다.

## Initial measurement targets
1. 현재 체감 점수
2. 작업별 성능 변화
3. 현재 핵심 병목
4. 축별 완료 상태
5. 최근 성공/실패/회복 사례

## Existing signals
- `ClawCore/tasks/reports/metrics/ops-summary.json`
- `ClawCore/tasks/reports/metrics/PERFORMANCE_340_BOARD.md`
- `automation/assistant/state/assistant-loop-state.json`
- `automation/assistant/output/assistant-loop-summary-latest.md`
- `CURRENT_STATE.md`

## Reporting contract
앞으로 작업 종료 보고는 아래 4개를 기본으로 유지한다.
- 결과
- 성능 변화
- 현재 체감 점수
- 남은 병목 / 다음 액션

## Scoring guidance
### Score bands
- 380대: 구조는 많이 좋아졌지만 아직 병목이 자주 보임
- 390대: 운영 완성도가 높고 실제 체감이 강함, 다만 소수 병목이 남음
- 400: 축별 상태와 실전 운영이 모두 높은 신뢰도로 맞물림

### Change wording
- 상승: 구체적으로 무엇이 좋아졌는지 적는다
- 유지: 왜 유지인지 적는다
- 하락: 어떤 실패/병목이 영향을 줬는지 적는다

## Automation hook
- `automation/assistant/scripts/generate_performance_400_scoreboard.py`로 상위 보드를 재생성한다.
- 측정 체계 완료 기준은 보드가 수동 메모가 아니라 실제 신호 기반으로 갱신되는 상태까지 포함한다.

## Next step
- 성능 400용 요약 보드를 만들고, 작업 종료 시 붙이는 보고 포맷과 연결한다.
- 가능하면 작업 종료 때 축별 상태 변화도 함께 반영한다.
- 상위 보드를 실제 신호 기반 재생성 흐름에 붙인다.
