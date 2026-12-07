# Cleanup with approval cards

**Purpose:** delete or move a list of things safely, one approval per item. Use it for old folders, cache directories, or files you have already named.
**Schedule:** on demand only.
**Placeholders:** `{{APPROVED_ITEMS}}` (the exact list you approved), `{{PROTECTED}}` (never touch).

## Prompt

```
Work through {{APPROVED_ITEMS}} in order, one item at a time.

For each item:
1. Show me the exact path and its size. Do not change the path.
2. Raise a separate approval card for that one item and wait. If I don't answer, stop. Do not continue to the next item, and do not delete anything.
3. Only after I approve that item, delete it.
4. If the delete is declined or blocked, record "skipped" and move to the next item. Do not try another way to delete it.
5. Verify afterward that the item is gone and report the space freed.

Hard limits:
- Never touch {{PROTECTED}}.
- Never delete anything that is not on {{APPROVED_ITEMS}}, even if it looks like clutter.
- Never read or open credential, key, or secret files.

End with a table: item, result (deleted / skipped / failed), size, and total space reclaimed.
```

## Why one card per item
A single "approve all" is how a wrong path gets deleted. One card per item costs a few taps and keeps every delete a decision.
