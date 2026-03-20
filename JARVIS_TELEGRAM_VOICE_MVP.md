# JARVIS_TELEGRAM_VOICE_MVP.md

## Goal
Telegram 음성메시지를 받아 STT로 전사하고, 자비스 입력으로 해석하는 MVP 흐름.

## Intended flow
1. Telegram에서 음성/오디오 수신
2. 오디오 파일 경로 확보
3. Whisper로 전사
4. 전사 텍스트에서 호출어(`써니`/`자비스`) 확인
5. 호출어 뒤 명령을 자비스 입력으로 처리
6. 기본 응답은 텍스트
7. 이후 단계에서 짧은 답변만 TTS로 확장 가능

## MVP rules
- 호출어만 있으면: 호출 인식 성공으로 간주하고 짧게 응답
- 호출어 + 명령이 있으면: 일반 명령처럼 처리
- 호출어가 없더라도 사용자가 음성으로 지시했다고 명확하면 처리 가능
- 긴 응답은 텍스트 우선

## Current status
- Whisper 전사 테스트 성공 (`써니` 인식 확인)
- 음성 응답(TTS)은 아직 미연결
- 다음 단계는 Telegram 음성 입력을 안정적으로 명령 처리 루프로 연결하는 것

## Next implementation targets
- 오디오 수신 시 자동 전사 훅 검토
- 호출어/명령 분리 규칙 추가 (`JARVIS_WAKEWORD_RULES.md`)
- 음성 입력 실패 시 텍스트 fallback 규칙 추가 (`JARVIS_VOICE_FALLBACKS.md`)
- TTS 응답은 2단계로 분리
