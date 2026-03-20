# AUTONOMY_REQUEST_ROUTING.md

## Goal
들어온 요청을 어떤 큐 버킷과 프로젝트로 연결할지 빠르게 판단하기 위한 규칙.

## Quick routing questions
1. 이 요청은 지금 바로 처리해야 하는가?
2. 오늘 안에 가치가 큰가?
3. 정보/권한 부족으로 막히는가?
4. 장기 프로젝트 일부인가?
5. 완료 후 다음 액션이 남는가?

## Mapping
- 즉시 처리 필요 → `now`
- 오늘 처리 가치 큼 → `today`
- 중요하지만 비긴급 → `later`
- 외부 조건 필요 → `blocked`
- 완료 검증됨 → `done`

## Project linking
- 자비스 구조/자동화/음성/프로액티브 운영 관련 → `jarvis-core`
- 성능/병목/실행 안정성/보드 관련 → `performance-400`
- 둘 다 아니면 project 없음 허용

## User-facing principle
- 큐는 내부 운영용
- 사용자에겐 버킷 자체보다 "지금 할 일 / 다음 액션 / 막힌 이유"를 더 중요하게 전달
