# share-code

Share for every one. Like as People help for create code or share in blog or forum etc.

A personal, public collection of how-to notes, copy-paste commands, config files, small scripts and starter
templates for web development and system setup (Ubuntu, Windows, MySQL, nginx, Docker, webpack + Tailwind,
Android ADB).

- **Made by:** asifulmamun (Al Mamun), https://github.com/asifulmamun
- **When:** started 2020-11-28, last content update 2025-02-28 (112 commits). Mostly 2020–2021 server notes,
  2023–2024 webpack/Tailwind starters and Docker.

It is a library, not one app: open the file you need, or run one starter project on its own.

## Contents

| Folder / file | What it is | How to use |
|---------------|-----------|-----------|
| [`ubuntu/`](ubuntu/) | Numbered Linux notes: setup, PHP versions, nginx, permissions, Composer, SSH, Samba, mounts, SCP, GCP | Read in number order, copy commands |
| [`windows/`](windows/) | Cleaner `.bat` scripts, SSH key for GitHub, folder lock, activation notes | Double-click / run in CMD |
| [`database/mysql/`](database/mysql/) | MySQL import/export, users, passwords | Copy commands |
| [`docker/`](docker/) | WSL commands | Copy commands |
| [`docker/PHP-Project/`](docker/PHP-Project/README.md) | Docker Compose for a Laravel app (MySQL, PHP-FPM, nginx, phpMyAdmin) | See its README |
| [`webpack/webpack-1/`](webpack/webpack-1/README.md) | webpack + Tailwind 2, mobile/desktop bundles (incomplete) | See its README |
| [`webpack/webpack-2/`](webpack/webpack-2/README.md) | webpack + Tailwind 3, single bundle | See its README |
| [`webpack/webpack-3/`](webpack/webpack-3/README.md) | webpack + Tailwind 3, multi entry to `build/` | See its README |
| [`webpack/webpack-4/`](webpack/webpack-4/README.md) | webpack + Tailwind 3.4, multi entry to `dist/` | See its README |
| [`webpack/webpack-4-laravel/`](webpack/webpack-4-laravel/README.md) | Same as webpack-4, set up for Laravel Blade | See its README |
| [`mobile-phone/`](mobile-phone/) | Android ADB and APK commands | Copy commands |
| `fb-font-style_for-copy-paste-stylish-font-in-fb-post.html` | Stylish Unicode font converter for Facebook posts | Open in a browser |
| `bios-pwgen-fsi-6x4dec.py` | Third-party Fujitsu Siemens BIOS master-password generator (GPL, Python 2) | `python2 bios-pwgen-fsi-6x4dec.py` |

## Open and run, step by step

1. Get the code: `git clone https://github.com/asifulmamun/share-code.git` then `cd share-code`
   (or use **Code → Download ZIP** on GitHub).
2. **Notes** (`.md`, `.txt`, `.conf`): open in any editor or on GitHub. Run commands on the matching OS.
   Replace placeholders (user names, IPs, passwords, paths) with your own.
3. **Windows scripts**: open CMD in `windows/`, read the script first, then run it, e.g. `ClickToCleanWindows.bat`.
4. **A webpack starter** (needs Node.js LTS + npm):
   1. `cd webpack/webpack-4` (or another starter)
   2. `npm install`
   3. `npm run dev` to build and watch, `npm run build` for production (where the script exists)
   4. Edit `tailwind.config.js` `content` to list your HTML/PHP/Blade files, and the output path in `webpack.config.js`.
5. **Docker PHP project** (needs Docker + Compose): follow [docker/PHP-Project/README.md](docker/PHP-Project/README.md).
6. **Stylish font page**: open the `.html` file in a browser.

## Docs for contributors and AI agents

- [AGENTS.md](AGENTS.md) (main agent instructions; [CLAUDE.md](CLAUDE.md) links to it)
- [docs/analysis.md](docs/analysis.md): what is here, history, known problems
- [docs/architecture.md](docs/architecture.md) and [docs/structure.md](docs/structure.md)
- Tasks, plans and logs: `docs/tasks/`, `docs/plans/`, `docs/logs/` (see [skills/task-log-manage](skills/task-log-manage/SKILL.md))

## History

### Changelog — fixes applied

- **2026-12-19, commit `3965fe0`:** replaced personal passwords and public cloud-server IPs in the current notes with
  placeholders (`your_password`, `<server-ip>`). Files: `windows/computer-fileLock.txt`,
  `database/mysql/mysql-basic-etc.txt`, `database/mysql/db-import-export.md`,
  `ubuntu/10.0.file_upload_download_via_scp.txt`, `ubuntu/14.0.gcp_connect_with_ubuntu.txt`.
  No behaviour changes beyond that: `computer-fileLock.txt` now unlocks with whatever you put in place of `your_password`.
- **2026-12-19, commit `189a98e`:** added docs, `AGENTS.md`, `CLAUDE.md`, skills and READMEs.

### Known issues / security notes

- **Exposed values stay in git history.** The passwords and server IPs above were public in this repo for years and
  git history was not rewritten. If any of those passwords are still used anywhere (MySQL users, the folder lock, other
  accounts), change them, and check that the old GCP servers are shut down or locked down.
- **`webpack/webpack-1` will not build** as committed: `init.js` and its `src/js/` entry files are missing.
- **Licence-risky scripts:** the Windows activation scripts in `windows/` activate Windows without a bought licence, and
  `bios-pwgen-fsi-6x4dec.py` unlocks laptop BIOS passwords. Use only on machines you own and are licensed for.
- `windows/computer-fileLock.txt` only hides a folder; it is not real protection.
- More detail: [docs/analysis.md#problems-found](docs/analysis.md#problems-found).
