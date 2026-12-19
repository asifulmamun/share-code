# AGENTS.md

Main instruction file for AI agents working in this repository. `CLAUDE.md` only links here.

## What this repository is

`share-code` is a personal collection of notes, shell/CLI snippets, config files and small starter
templates (webpack + Tailwind, Docker for PHP) by asifulmamun, shared publicly "for everyone".
It is **not an application**: there is no single build, no tests and no deploy.

See [docs/analysis.md](docs/analysis.md), [docs/architecture.md](docs/architecture.md) and
[docs/structure.md](docs/structure.md).

## Layout (short)

- `ubuntu/` numbered Linux server/desktop notes (nginx, PHP, MySQL, SSH, Samba, mounts, permissions).
- `windows/` batch scripts and notes for Windows.
- `database/mysql/` MySQL import/export and user notes.
- `docker/` WSL notes and a Docker Compose skeleton for a PHP/Laravel app (`docker/PHP-Project/`).
- `webpack/` five independent webpack + Tailwind starter projects (`webpack-1` … `webpack-4-laravel`).
- `mobile-phone/` Android ADB notes.
- Root: a Facebook stylish-font HTML page and a BIOS master-password generator script.

## Rules for agents

- Treat every sub-folder under `webpack/` and `docker/PHP-Project/` as its own project with its own README.
- Notes keep their numeric prefix order in `ubuntu/` (`1.0`, `2.0`, `3.1` …). Keep that scheme when adding notes.
- Do not commit real passwords, IPs of live servers or private keys. Use placeholders such as `your_password`.
  Known existing problems are listed in [docs/analysis.md](docs/analysis.md#problems-found).
- Do not run `npm install` in a webpack folder unless the task needs it; `node_modules/` is git-ignored.

## Tasks, plans and logs (owner's convention)

The owner uses the same docs convention in all their repos. Keep it going.

- **Plans** go in `docs/plans/` (one file per plan).
- **Tasks** go in `docs/tasks/`: a table in `docs/tasks/index.md` plus one file per task. Prepare the tasks for each
  affected area before starting work.
- **When a task is finished it becomes a log:** write `docs/logs/YYYY-MM-DD-slug.md` (what was done, files changed,
  result, open issues) and add a row to `docs/logs/index.md`.
- **Logs and the logs index start with a "Do not read unless needed" header.** Why: logs grow forever, and reading
  them every session wastes tokens and context. Agents read `AGENTS.md`, the tasks and the plans by default, and open
  a log only when the index points to something they need.
- **Future agents keep the log going:** every finished piece of work, including docs and fixes, gets a log entry.
- Step-by-step rules: [skills/task-log-manage/SKILL.md](skills/task-log-manage/SKILL.md).

## Commits

Commit identity for this repo: name `asifulmamun`, the owner's own email. Default branch: `master`.
