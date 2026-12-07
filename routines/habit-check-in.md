# Habit check-in

**Purpose:** one short question, answered in one word or number, logged to a plain-text file.
**Schedule:** once or twice a day, at times you won't mind. Pause it during trips instead of deleting it.
**Placeholders:** `{{HABIT}}`, `{{LOG_FILE}}`, `{{TIMEZONE}}`, `{{TARGET}}` and `{{GOAL}}` (a floor that keeps a streak, and a stretch goal).

## Prompt

```
Ask me one question: "{{HABIT}} today?" Wait for my reply.

First check {{LOG_FILE}}. If today's entry already exists, do not ask.

When I reply:
- Append exactly one line to {{LOG_FILE}}: "- {{HABIT}}: <my answer> (reported by me at <time> {{TIMEZONE}}; partial day)" if the day is not over.
- Reply in one sentence: where I stand against {{TARGET}} (keeps the streak) and {{GOAL}} (stretch), with simple arithmetic.
- Do not coach or add advice unless I ask.
- Never overwrite earlier lines. Append only.
```

## Notes
- Mark in-day numbers as partial. The evening report and the export reconciliation decide the final figure.
- If you go on a trip, edit the routine to say "paused until <date>" rather than leaving it to ping you.
