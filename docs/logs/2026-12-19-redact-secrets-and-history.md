> **Do not read unless needed.** Past work log, kept for reference only.

# 2026-12-19: Redact secrets, add history and convention

## What was done
- Commit `3965fe0`: replaced personal passwords and public GCP server IPs in current notes with placeholders.
  Git history was not rewritten, so the old values are still in history.
- README: added "History" with "Changelog — fixes applied" and "Known issues / security notes".
- AGENTS.md: documented the tasks/plans/logs convention and why logs carry a "do not read" header.
- docs/analysis.md: marked problems 1 and 2 as fixed in current files.

## Files changed
`windows/computer-fileLock.txt`, `database/mysql/mysql-basic-etc.txt`, `database/mysql/db-import-export.md`,
`ubuntu/10.0.file_upload_download_via_scp.txt`, `ubuntu/14.0.gcp_connect_with_ubuntu.txt`, `README.md`, `AGENTS.md`,
`docs/analysis.md`, `docs/logs/`.

## Open issues
- Owner should change any of the exposed passwords still in use and check the old GCP servers.
- `webpack/webpack-1` still cannot build; Windows activation and BIOS password scripts remain (licence risk).
