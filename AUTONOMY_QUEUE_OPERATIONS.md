# AUTONOMY_QUEUE_OPERATIONS.md

## Goal
새 요청이 들어왔을 때 작업 큐에 넣고 이동시키는 실제 운영 규칙.

## Default intake rule
- 새 요청/아이디어/후속조치 후보는 먼저 `inbox`

## Routing rules
### Move to `now`
- 지금 바로 실행 가치가 큼
- 지연하면 손해/위험 발생 가능
- 사용자가 즉시 처리 의도를 보임

### Move to `today`
- 오늘 안에 처리 가치가 큼
- 즉시는 아니지만 당일 우선순위 높음

### Move to `later`
- 중요하지만 급하지 않음
- 묶어서 처리하는 편이 효율적임

### Move to `blocked`
- 권한 부족
- 외부 의존성 대기
- 사용자 확인 필요
- 정보 부족

### Move to `done`
- 결과가 검증됨
- complete / partial / blocked 여부가 명확함
- 다음 액션이 있으면 기록 후 종료

## Transition notes
- `blocked`는 이유와 필요한 조건을 남긴다
- `done`은 결과와 남은 다음 액션을 남긴다
- 긴 프로젝트 작업은 가능하면 project id를 연결한다
