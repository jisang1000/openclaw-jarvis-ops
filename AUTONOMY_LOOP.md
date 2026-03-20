# AUTONOMY_LOOP.md

## Goal
자기수정 / 자기평가 / 자기판단을 하나의 **자율 운영 루프**로 묶는다.

## Core loop
1. 상태 확인
2. 우선순위 판단
3. 안전한 작업 실행
4. 결과 검증
5. 성능 평가
6. 실수/개선 기록
7. 다음 액션 결정

## Loop triggers
- heartbeat
- cron 브리핑/저녁정리/주간점검
- 사용자의 새 요청
- blocked 상태 감지
- regression / score drift 감지

## Inputs
- `CURRENT_STATE.md`
- `PERFORMANCE_400_SCOREBOARD.md`
- `PERFORMANCE_400_HISTORY.md`
- assistant loop 산출물
- `.learnings/`
- 오늘/어제 memory

## Outputs
- 사용자에게 필요한 짧은 proactive update
- 보드/문서 갱신
- `.learnings/` 기록
- 다음 액션 명시

## Success definition
- 상태 확인 → 판단 → 실행 → 평가 → 기록이 끊기지 않음
- 같은 실수를 덜 반복함
- 사용자가 매번 세세하게 지시하지 않아도 흐름을 이어감
