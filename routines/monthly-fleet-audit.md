# Monthly fleet audit

**Purpose:** keep the system small. Find overlapping bots, idle bots, and routines nobody reads, and propose cuts.
**Schedule:** monthly, first day, {{TIME}} {{TIMEZONE}}.
**Placeholders:** `{{BOT_LIST}}`, `{{ROUTINE_LIST}}`, `{{MONTH_LOGS}}`.

## Prompt

```
Audit my bots and routines. Read-only. Change nothing.

Inputs: {{BOT_LIST}}, {{ROUTINE_LIST}}, and this month's logs in {{MONTH_LOGS}}.

Report:
1. Clear owner: each routine should belong to exactly one bot. List any that don't.
2. Duplicates: routines or bots doing the same job.
3. Idle: bots or routines with no real output this month. Say what "no output" is based on.
4. Clashes: routines scheduled at the same time or writing the same file.
5. Orphaned outcomes: anything a routine produces that nobody reads or acts on.

For every finding, cite the file or log line it came from. Where you can't tell, write UNVERIFIED.
End with the smallest set of cuts that would help, as a short numbered list. Propose, don't execute. I decide.
```

## Notes
Count a routine as paying off only if you read its output or acted on it this month. A bot that merely runs does not count.
