---
name: task-log-manage
description: Use when starting, updating or finishing a share-code task, and when writing a work log.
---

# Tasks and logs

- Tasks: `docs/tasks/index.md` table (ID, title, area, status, priority, file). One file per task: `docs/tasks/T-XXX-slug.md` with goal, context, steps, acceptance, files.
- Prepare the tasks for each affected area (notes, webpack starters, docker) before work starts.
- Start: set status `doing` in the index.
- Finish: set `done`, then write a log `docs/logs/YYYY-MM-DD-slug.md` (what was done, files changed, result, open issues) and add a row to `docs/logs/index.md`.
- Logs and the logs index start with a "do not read" header: agents open a log only when the index points to it, to save tokens.
- Over 20 done tasks or logs: move the oldest to `archive/` and link them from `archive/index.md`.
