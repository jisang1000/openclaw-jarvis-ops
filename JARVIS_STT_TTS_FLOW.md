# JARVIS_STT_TTS_FLOW.md

## End-to-end flow
1. 사용자 음성 입력 수신
2. 오디오 파일 저장 / 임시 경로 확보
3. STT 실행 (Whisper 등)
4. 전사 텍스트 정리
5. intent 분류
6. 자비스 응답 생성
7. 응답 길이 판단
8. 짧으면 TTS 생성
9. 길면 텍스트 응답 + 필요 시 짧은 음성 요약
10. 실패 시 텍스트 fallback

## Intent classes
### quick command
예시:
- 오늘 일정 알려줘
- 메일 확인해줘
- 지금 뭐가 중요해?

처리:
- 짧게 답변
- 가능하면 음성 응답 우선

### execution command
예시:
- 정리해줘
- 브리핑해줘
- 깃허브 올려줘

처리:
- 내부 작업이면 실행
- 외부/민감 작업이면 확인 후 실행

### conversational command
예시:
- 지금 상태 어때?
- 오늘 뭐부터 하면 좋을까?

처리:
- 해석과 우선순위 포함 답변
- 길면 텍스트로 확장

## Output decision rule
- 1~2문장 답변 가능 → 음성 우선 가능
- 리스트/긴 설명/여러 단계 → 텍스트 우선
- 긴급 경고 → 짧은 음성 + 텍스트 보강

## Failure handling
- STT 실패 → 재전송 요청 또는 텍스트 fallback
- intent 불명확 → 짧은 확인 질문
- TTS 실패 → 텍스트만 전송

## Recommended MVP
- 입력: Telegram 음성메시지
- STT: Whisper
- 출력: 텍스트 기본 + 짧은 응답만 TTS
- 호출어: 써니
- tone: Voice mode 우선, 긴급 시 Alert mode
