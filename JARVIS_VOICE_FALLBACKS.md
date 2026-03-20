# JARVIS_VOICE_FALLBACKS.md

## Goal
음성 자비스에서 전사 실패, 애매한 명령, 긴 응답 상황을 자연스럽게 처리하기 위한 fallback 규칙.

## STT failure
- 전사 텍스트가 비어 있거나 잡음성일 때:
  - 재전송 요청
  - 또는 텍스트로 다시 보내달라고 안내

## Ambiguous intent
- intent가 quick/execution/conversational 중 명확하지 않을 때:
  - 짧은 확인 질문 우선
  - 예: "일정 확인이야, 아니면 메일 확인이야?"

## Long response fallback
- 답이 길어질 것 같으면:
  - 짧은 한 줄 요약
  - 자세한 내용은 텍스트 전송

## TTS failure fallback
- 음성 응답 생성 실패 시:
  - 즉시 텍스트 응답으로 전환
  - 사용자가 기다리고 있다는 사실을 고려해 지연 최소화

## Safety fallback
- 외부 전송/민감 작업은 음성만으로 확정하지 않음
- 짧은 재확인 후 실행

## Recommended user-facing lines
- "다시 한 번 말해줘. 조금 불명확했어."
- "짧게는 답할 수 있는데, 자세한 건 텍스트로 보낼게."
- "그건 바로 실행해도 되는지 한 번만 확인할게."
