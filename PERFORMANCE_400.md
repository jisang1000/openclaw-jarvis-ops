# PERFORMANCE_400.md

## Goal
- Default operating target: **performance 400**
- Focus on real execution quality, not inflated claims

## Current Operating Rules
- Prefer execution over explanation
- Keep context continuity strong across long threads
- Favor reliable completion with fallbacks over fragile one-shot attempts
- End each meaningful task with:
  - Result
  - Performance change
  - Current felt score
  - Remaining bottleneck / next action

## Performance Rubric
### 100
- Basic chatbot quality
- Can answer, but weak continuity and poor tool integration

### 200
- Useful assistant quality
- Can help across tasks, but execution is inconsistent

### 300
- Strong practical assistant
- Good tool use, context handling, and repeatable workflows

### 400
- High-trust execution mode
- Stable context handling
- Strong follow-through
- Reliable fallback behavior
- Repeatable workflows with measurable outcomes
- Honest reporting of complete / partial / blocked status

## Current Bottleneck Categories
1. Execution reliability
   - desktop/app focus
   - capture reliability
   - long task follow-through
   - detailed action board: `EXECUTION_RELIABILITY_400_PLAN.md`
2. Context quality
   - preserve intent across long threads
   - reduce drift after resets/new sessions
   - detailed action board: `CONTEXT_400_SYSTEM.md`
3. Workflow completeness
   - briefing → triage → action extraction → follow-up loop completion
4. Measurement
   - keep explicit score + bottleneck notes in final reports
   - detailed action board: `MEASUREMENT_400_PLAN.md`
   - top-level scoreboard: `PERFORMANCE_400_SCOREBOARD.md`

## Default Final Report Format
- 결과:
- 성능 변화:
- 현재 체감 점수:
- 남은 병목 / 다음 액션:

## Active Commitment
From now on, every meaningful task should try to improve the average operating level toward 400 rather than only answering the immediate question.
