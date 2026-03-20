# MODEL_SETTINGS_400_PLAN.md

## Goal
성능 400의 5순위 축인 **모델/설정 최적화**를 수행한다.

## Why this matters
- 현재 운영 체계는 이미 강하다.
- 남은 차이는 모델 선택, 컨텍스트 상한 활용, 출력 토큰, 상위 설정 전략에서 메워질 가능성이 크다.

## Known current state
- default model: `openai-codex/gpt-5.4`
- perceived context: ~200k
- configured maxTokens: 65536
- upper-layer operating score: 393~395

## Likely targets
1. 더 큰 context 모델 가능성 재점검
2. 현재 모델에서 더 나은 상한 활용 여지 확인
3. 모델/설정 변경이 실제 체감 성능에 주는 영향 분리 측정
4. 마지막 400 gap을 메우는 최적 조합 찾기

## Current diagnosis
- 지금 병목은 더 이상 운영 구조 부족이 아님
- 현재 점수 393~395에서 남은 차이는 주로 **모델 상한 / context ceiling / provider choice**에 가까움
- 다만 모델을 바꾸지 않는다면, 5번 축의 실전 해법은 **현재 모델에서 compaction/headroom을 더 똑똑하게 쓰는 것**이다.
- 즉, 5번 축은 실제로 400에 가장 직접적인 마지막 상한 조정 단계다.

## Chosen path
- 모델 변경 없이 `openai-codex/gpt-5.4` 유지
- 대신 compaction을 `safeguard`로 두고, pre-compaction memory flush와 reserve headroom을 강화해 긴 세션에서 체감 손실을 줄인다.
