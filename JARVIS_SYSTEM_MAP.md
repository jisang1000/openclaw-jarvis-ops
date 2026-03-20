# JARVIS_SYSTEM_MAP.md

## 1. Interface layer
- Telegram: 메인 채널
- Voice: `JARVIS_VOICE_MODE.md` 기준 음성 호출/응답 레이어
- (future) Dashboard: 상태판/브리핑 UI

## 2. Memory layer
- `MEMORY.md` → 장기 기억
- `memory/YYYY-MM-DD.md` → 일일 로그
- `CURRENT_STATE.md` → 현재 단계/다음 액션
- `PERFORMANCE_400_SCOREBOARD.md` → 상위 성능 상태
- `PERFORMANCE_400_HISTORY.md` → 장기 추세

## 3. Execution layer
- `ClawCore/` → 실행 코어
- `automation/assistant/scripts/` → 브리핑/triage/meeting-actions/health/history
- desktop scenarios → 앱 조작 / 캡처 / 포커스 안정화

## 4. Workflow layer
- daily briefing
- inbox triage
- meeting actions extraction
- assistant loop summary
- performance scoreboard/history

## 5. Skills layer
- `openclaw-development-skills/`
- OpenClaw installed skills
- notes/calendar/reminders/github/browser 계열 skill

## 6. Governance layer
- `PERFORMANCE_400.md`
- `EXECUTION_RELIABILITY_400_PLAN.md`
- `CONTEXT_400_SYSTEM.md`
- `WORKFLOW_400_OPERATING_STANDARD.md`
- `MEASUREMENT_400_PLAN.md`
- `MODEL_SETTINGS_400_PLAN.md`

## 7. External integrations
- Gmail
- Calendar
- Reminders
- GitHub
- Telegram
- web search / web fetch
- desktop automation

## 8. Sensitive boundary
Public repo에 넣지 않는 것:
- bot tokens
- oauth/auth profiles
- private memory
- personal session logs
- local-only secret config
