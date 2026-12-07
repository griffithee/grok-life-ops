# Nightly sync of a markdown notes folder

**Purpose:** keep a folder of markdown notes under version control without thinking about it.
**Schedule:** nightly, {{TIME}} {{TIMEZONE}}.
**Placeholders:** `{{VAULT_PATH}}`, `{{REMOTE}}` (a private remote), `{{TIMEZONE}}`.

## Prompt

```
In {{VAULT_PATH}}, and only there:
1. Run `git status`. If there are no changes, stop and log one line. Send no message.
2. Check the changed file names. If any look like credentials, keys, `.env` files, or secret files, do not stage them. Stop and message me with the file names only.
3. Otherwise stage and commit with the message "sync <date> <time> {{TIMEZONE}}".
4. Push to {{REMOTE}}. If the push fails, message me with the error text. Do not force-push, rewrite history, or change remotes.
5. Never delete or move files. Deletions and moves are mine to approve, one by one.
```

## Failure behavior
A failed push is reported with the error, once. The routine does not retry in a loop.
