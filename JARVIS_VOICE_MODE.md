# JARVIS_VOICE_MODE.md

## Goal
이지상용 자비스에 **음성 호출 인터페이스**를 추가한다.

## Voice interaction model
### Wake phrase
- 기본 웨이크 이름: `써니`
- 자비스 모드 웨이크 이름(옵션): `자비스`

### Supported flow
1. 사용자가 음성으로 호출
2. 짧은 음성 명령/질문 수신
3. speech-to-text
4. intent 분류
5. 자비스 응답 생성
6. 필요 시 text-to-speech로 음성 응답

## Recommended architecture
### Input
- 로컬 마이크 또는 모바일 녹음 입력
- STT: Whisper 계열 또는 동급 음성 인식

### Intent router
음성 명령을 아래 3가지로 나눈다.
- quick command: "오늘 일정", "메일 확인", "할 일 보여줘"
- execution command: "정리해줘", "브리핑해줘", "깃허브 올려줘"
- conversational command: "지금 뭐가 중요해?", "오늘 상태 어때?"

### Output
- 기본: 텍스트 응답
- 선택: TTS 응답
- 긴 응답은 텍스트, 짧은 응답은 음성 우선

## Voice reply rules
- 음성 응답은 짧고 선명해야 함
- 길어질 내용은 "짧게 말하고, 자세한 내용은 텍스트로 보낸다"
- 긴 리스트는 읽지 말고 요약만 음성으로 전달

## MVP scope
- push-to-talk 또는 녹음 파일 기반
- 웨이크워드 상시 감지는 이후 단계
- Telegram/desktop에서 사용할 수 있는 STT → 응답 루프부터 시작

## Future expansion
- 상시 wake word
- 이어폰/모바일 핸즈프리 호출
- 차량 모드
- TTS voice persona 선택
