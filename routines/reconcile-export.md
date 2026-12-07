# Reconcile reported numbers against a full export

**Purpose:** numbers you type from your phone during the day are rough. A full-day export is exact. This routine corrects the log against the export and shows what changed.
**Schedule:** nightly, after the export normally lands.
**Placeholders:** `{{EXPORT_FOLDER}}`, `{{LOG_FILE}}`, `{{METRIC}}`, `{{DAYS}}` (how many recent days to recheck, for example 5).

## Prompt

```
Recheck the last {{DAYS}} days of {{METRIC}} in {{LOG_FILE}} against the export files in {{EXPORT_FOLDER}}.

For each day:
1. Find that day's export file. Note its filename and the time its data runs through.
2. If the file is missing, say "no export for <date>". Do not estimate.
3. If the file came back cut off or unreadable, say "export truncated, could not total <date>". Do not estimate.
4. If it is complete, read the total and compare with the logged number.
5. If they differ, append a correction line to {{LOG_FILE}} that names the old value, the new value, and the export filename. Do not delete the old line.

Report only the days that changed or are missing: "<date>: <old> -> <new> (source: <filename>)".
Send no message if nothing changed.
```

## Failure behavior
A partial or missing export is stated, not guessed. The old reported value stays in the log until an exact one replaces it.
