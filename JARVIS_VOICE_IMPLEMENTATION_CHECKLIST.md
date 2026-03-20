# JARVIS_VOICE_IMPLEMENTATION_CHECKLIST.md

## Goal
음성 자비스를 실제 동작하게 만들기 위한 구현 체크리스트.

## Phase 1 — Input path
- [ ] Telegram 음성메시지 입력 경로 확정
- [ ] 로컬 push-to-talk 입력 경로 검토
- [ ] 모바일 녹음 업로드 흐름 검토
- [ ] 입력 파일 저장 위치/임시 파일 정책 정리

## Phase 2 — STT
- [ ] Whisper 기반 전사 기본 루프 구축
- [ ] 짧은 음성/긴 음성 처리 시간 측정
- [ ] 한국어 음성 정확도 확인
- [ ] 잡음/배경음 케이스 샘플 수집

## Phase 3 — Intent routing
- [ ] quick command 분류
- [ ] execution command 분류
- [ ] conversational command 분류
- [ ] 음성에서 실행 명령일 때 확인이 필요한 범주 정리

## Phase 4 — Output policy
- [ ] 짧은 응답은 음성 우선
- [ ] 긴 응답은 텍스트 우선
- [ ] 핵심 요약 + 자세한 내용 텍스트 전송 규칙 적용
- [ ] 음성 응답 최대 길이 기준 정하기

## Phase 5 — TTS
- [ ] 사용할 TTS 엔진 확정
- [ ] 기본 음성 persona 확정
- [ ] Alert / Calm / Voice tone 대응 여부 검토
- [ ] 응답 생성 속도 측정

## Phase 6 — Safety / UX
- [ ] 외부 액션은 음성만으로 실행하지 않도록 확인 규칙 정리
- [ ] 심야 시간대 proactive 음성 응답 제한
- [ ] 반복 호출/오인식 대응 규칙 정리
- [ ] 실패 시 텍스트 fallback 제공

## MVP definition
- Telegram 또는 로컬 음성 입력 가능
- Whisper STT 동작
- 기본 intent 분류 동작
- 짧은 답변 TTS 가능
- 긴 답변은 텍스트로 전환 가능
