# grok-life-ops

Routine prompts, role cards, and guardrail rules from a one-person life-ops system run on [Grok Bot](https://grok.com). Copy what's useful, change the placeholders, keep the rules.

This is prompts and rules, not a framework. There is nothing to install.

## Why it exists

I run twelve Grok Bot assistants, one job each, behind one front-door bot that routes work. The bot count is not the interesting part. The rules are: every send or delete needs my yes on that specific item, every number in a report carries its source, and nothing reports old data as new. This repo is those rules and the routine prompts that follow them, with all personal details removed.

## What's inside

```
GUARDRAILS.md                      the rules, plus a block to paste into any bot's standing instructions
routines/
  evening-report.md                facts-only plan-vs-actual report
  overnight-watch.md               quiet inbox/leak watch that speaks up only when something is real
  habit-check-in.md                one short question, logged to a plain-text file
  reconcile-export.md              correct reported numbers against a full export
  reflection-question.md           daily question bank; answers saved word for word
  nightly-vault-sync.md            git sync of a markdown notes folder
  monthly-fleet-audit.md           find overlaps, idle bots, and routines nobody owns
  cleanup-with-approval-cards.md   delete many things, one approval per item
roles/                             one card per bot: job, inputs, outputs, hard limits
LICENSE                            MIT
```

## How to use a routine

1. Pick one routine. Read the whole file.
2. Replace every `{{PLACEHOLDER}}` with your own value.
3. Paste GUARDRAILS.md's standing-instructions block into the bot's instructions.
4. Paste the routine's prompt as a Grok Bot routine, with the suggested schedule.
5. Run it by hand once and read the output before you let it run on a schedule.
6. After a month, cut anything you didn't read. See `routines/monthly-fleet-audit.md`.

## Design principles

- **Approval per item.** A bot never treats "looks good" or a thumbs-up as permission to send, pay, post, or delete.
- **Verify before you say it.** A number without a source is labeled UNVERIFIED, not guessed.
- **Quiet by default.** A background run messages you only when it has a real result.
- **Enough.** The system exists to give time back. If a routine would compete for your attention, cut it.

## Scope and status

Extracted in December 2026 from a private setup that has been in daily use for months. Nothing here is a guarantee, and every prompt assumes a human reads the output. No personal data is included; replace the placeholders with your own and keep yours private.

Licensed under MIT. Issues and forks welcome, but I won't promise a response.
