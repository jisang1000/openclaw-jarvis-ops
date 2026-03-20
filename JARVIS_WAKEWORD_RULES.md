# JARVIS_WAKEWORD_RULES.md

## Goal
Telegram/음성 자비스에서 호출어와 명령을 안정적으로 분리하기 위한 규칙.

## Wake words
- 기본 호출어: `써니`
- 보조 호출어: `자비스`

## Detection rules
### Case A — wake word only
예시:
- "써니"
- "자비스"

처리:
- 호출 인식 성공
- 짧게 응답: "응, 듣고 있어" / "말해줘" 수준
- 추가 명령을 기다리는 상태로 간주 가능

### Case B — wake word + command
예시:
- "써니 오늘 일정 알려줘"
- "자비스 메일 확인해줘"

처리:
- 호출어 제거
- 뒤 텍스트를 실제 명령으로 처리

### Case C — no wake word but clear command
예시:
- "오늘 일정 알려줘"
- "브리핑해줘"

처리:
- Telegram 음성 직접 입력이면 명령으로 처리 가능
- 다만 일반 대화/주변음 오인식 가능성이 크면 보수적으로 재확인

## Normalization rules
- 호출어 뒤 쉼표/공백/짧은 감탄사는 제거 가능
- 예: "써니,", "자비스 어", "써니 음" → 정리 후 명령 해석
- 너무 짧거나 불분명하면 바로 실행하지 않고 확인 질문

## Ambiguity rules
### If transcript is uncertain
- 짧은 확인 질문 우선
- 예: "일정 확인을 원한 거 맞아?"

### If transcript is noise-like
- 실행하지 않음
- 텍스트 fallback 또는 재전송 요청

## Safety rules
- 외부 전송/민감 작업은 호출어가 있어도 바로 실행하지 않음
- 삭제/금전/제3자 메시지는 재확인 필요

## Recommended reply style for wake-only
- 매우 짧게
- 음성 응답이면 1문장 이내
- 텍스트 응답이면 1줄 이내
