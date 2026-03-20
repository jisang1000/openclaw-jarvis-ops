# PERFORMANCE_400_SCOREBOARD.md

## Goal
성능 400 운영을 숫자와 상태로 추적하는 상위 통합 보드.

## Current overall score
- current felt score: **393~395**
- target score: **400**
- gap to target: **5~7**

## Axis status
- 1. 실행 안정성: **complete (1차 완료)**
- 2. 맥락 유지력: **complete**
- 3. 반복 업무 루프 완성도: **complete**
- 4. 측정 체계: **complete**

## Core measured signals
### Desktop execution
- success total: 40
- failed total: 13
- tracked scenarios: 9
- strongest signal: 최근 취약 시나리오 3개 회복 완료
- remaining weak spots:
  - `finder-open-applications` rate 67%
  - `telegram-search-box-focus` rate 75%

### Assistant loop
- loop status: changed
- loop importance: high
- smoke status: pass
- action needed count: 1
- latest action-needed item:
  - 2026-03-15 00:36 · Google <no-reply@accounts.google.com> · 보안 알림

## Current bottleneck summary
1. legacy weak scenario (`telegram-capture`) 정리
2. score history 자동 누적(장기 추세) 연결
3. 5번 축(model/settings 확장)에서 남은 격차 메우기

## Standard final report mapping
작업 종료 시 아래를 항상 이 보드 관점과 맞춘다.
- 결과
- 성능 변화
- 현재 체감 점수
- 남은 병목 / 다음 액션

## Axis change log (current)
- 1 실행 안정성: complete
- 2 맥락 유지력: complete
- 3 반복 업무 루프 완성도: complete
- 4 측정 체계: complete

## Measurement interpretation rule
- 점수는 단독 숫자가 아니라 "현재 병목 + 최근 회복/실패 + 축 상태"와 함께 읽는다.
- 즉, 높은 390대 점수는 매우 강한 운영 상태를 뜻하지만, legacy weak spot이 남아 있으면 아직 400은 아니다.

## Definition of done for measurement 400
- 현재 점수가 항상 명시됨
- 축별 상태가 항상 보임
- 남은 병목이 구체적으로 적힘
- 성공/실패/회복 사례가 측정 신호로 연결됨
- 마지막 보고와 상위 보드가 어긋나지 않음
- 점수 해석 기준이 일관됨
