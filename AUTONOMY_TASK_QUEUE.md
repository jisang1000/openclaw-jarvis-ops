# AUTONOMY_TASK_QUEUE.md

## Goal
요청/아이디어/후속조치를 하나의 작업 큐로 관리한다.

## Queue buckets
- inbox: 아직 분류 안 된 새 항목
- now: 지금 바로 처리할 일
- today: 오늘 안에 처리 가치가 큰 일
- later: 중요하지만 급하지 않은 일
- blocked: 외부 조건/권한/정보 부족
- done: 완료

## Task fields
- title
- source
- priority (P0/P1/P2)
- status (pending/active/blocked/done)
- project (optional)
- next action
- last update

## Operating rules
- 새 요청/후속조치는 먼저 inbox에 들어온다고 가정
- 실제 처리 시 now / today / later / blocked로 분류
- blocked는 이유를 반드시 남김
- done은 결과와 다음 액션 여부를 남김

## Priority mapping
- P0: 지금 안 하면 손해/위험 큼
- P1: 오늘 처리 가치 큼
- P2: 나중에 묶어서 처리 가능

## Success definition
- 요청이 대화 속에서 사라지지 않음
- 지금 할 일과 나중 할 일이 분리됨
- blocked 이유와 next action이 항상 보임
