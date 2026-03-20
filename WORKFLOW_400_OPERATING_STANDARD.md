# WORKFLOW_400_OPERATING_STANDARD.md

## Goal
반복 업무 루프를 개별 스크립트 모음이 아니라 **하나의 상시 운영 루프**로 다룬다.

## Core loop order
1. Inbox triage 생성
2. Daily briefing 생성
3. Meeting actions 추출/갱신
4. Smoke / performance / health 보드 갱신
5. 최종 상태 요약 기록

## Canonical artifacts
- briefing: `automation/assistant/output/daily-briefing-latest.md`
- triage: `automation/assistant/output/inbox-triage-latest.md`
- meeting actions: `automation/assistant/output/meeting-actions-latest.md`
- loop state: `automation/assistant/state/assistant-loop-state.json`
- loop summary: `automation/assistant/output/assistant-loop-summary-latest.md`

## Operating rules
- 최신 산출물 경로는 고정한다.
- 최신 산출물에는 항상 "next action" 감각이 보여야 한다.
- meeting input은 **bullet action형**과 **longform meeting형**을 구분해서 요약한다.
- 루프 상태는 changed/stable + importance로 요약한다.
- health board와 summary가 서로 어긋나지 않게 같은 실행 단위에서 갱신한다.

## Success definition
- 브리핑/triage/meeting-action이 각각 따로 놀지 않음
- 루프를 한 번 돌리면 최신 결과와 상태 요약이 같이 남음
- 다음 액션이 산출물과 상태 보드 양쪽에서 보임
