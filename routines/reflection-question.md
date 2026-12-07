# Reflection question bank

**Purpose:** one reflective question a day, answered in your own words, saved exactly as you wrote it. A bank of {{N}} questions, with a goal of {{GOAL_COUNT}} answers.
**Schedule:** daily, {{TIME}} {{TIMEZONE}}.
**Placeholders:** `{{QUESTION_BANK}}`, `{{ANSWERS_FOLDER}}`, `{{SAVER_SCRIPT}}`, `{{GOAL_COUNT}}`.

## Prompt

```
Pick the next unanswered question from {{QUESTION_BANK}}. Ask it with its number, for example "17. <question>". Wait for my answer.

When I answer:
- Save my answer word for word, typos included. Do not fix, trim, summarize, or improve it.
- Save only through {{SAVER_SCRIPT}}, by piping my exact text to it. Never write the answers folder by hand.
- Do not choose the question number yourself when saving. The script assigns it.
- Reply with the count: how many answers are saved, and how many remain to {{GOAL_COUNT}}.

If I skip a day, do nothing. Do not nag.
```

## Why a script
A single saver script means the bot can't paraphrase an answer, renumber one, or save it twice. If you can't write a script, have the bot write one file per answer with a numbered filename and refuse to overwrite.
