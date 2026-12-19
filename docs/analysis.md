# Analysis

## Summary

`share-code` (public, default branch `master`) is asifulmamun's personal knowledge base: how-to notes,
copy-paste commands, config files, small scripts and starter templates collected while working as a
PHP/Laravel/WordPress web developer. The original README says: "Share for every one. Like as People help
for create code or share in blog or forum etc."

- **Owner / author:** asifulmamun (Al Mamun). One commit (`404dd70`, 2024-05-07, webpack minify work) was made
  under another git identity on a work machine.
- **History:** 112 commits. First commit 2020-11-28 (Ubuntu/MySQL notes), last 2025-02-28.
  - 2020–2021: Ubuntu, MySQL, nginx, SSH and Windows notes.
  - 2023: Samba, mounts, Docker/WSL, webpack-1 to webpack-3 starters.
  - 2024: webpack-4 and webpack-4-laravel (Tailwind 3), multi-PHP + nginx notes, Docker PHP project,
    renumbering of `ubuntu/` notes (`1.0`, `2.0`, `3.1` …), "dashboard system" theme toggle snippet.
  - 2025: updates to `database/mysql/db-import-export.md`.

## Content by area

| Area | What it holds | Runnable? |
|------|---------------|-----------|
| `ubuntu/` | 16 notes: first setup, multi-version PHP CLI, nginx configs (default, fast site, multi-site WordPress), file permissions, Composer, Apache/phpMyAdmin fixes, SSH key for GitHub, audio, mounts and disk space, SCP, Samba, screen recording, remote login, GCP VM SSH | Read and copy commands |
| `windows/` | Temp-file cleaners (`.bat`), SSH key for GitHub, a folder-lock batch trick, Windows 8/10 activation scripts | `.bat`/`.cmd` on Windows |
| `database/mysql/` | Import/export, user and root password commands | Read and copy |
| `docker/` | WSL commands; `PHP-Project/` Docker Compose (MySQL 8, PHP 8.1-FPM with imagick + ionCube, nginx, phpMyAdmin) for a Laravel app | `docker compose up` (see its README) |
| `webpack/` | 5 independent webpack 5 + Babel + Sass + PostCSS/Tailwind starters | `npm install`, `npm run dev` |
| `mobile-phone/` | Android ADB and APK management | Read and copy |
| root | `fb-font-style_…html` (Unicode "stylish font" converter page for Facebook posts), `bios-pwgen-fsi-6x4dec.py` (third-party GPL script, Python 2) | Open in browser / `python2` |

## Problems found

Items 1 and 2 were fixed in the current files on 2026-12-19 (commit `3965fe0`); the old values remain in git
history. The rest are recorded only.

1. **Personal passwords in a public repo.** A real-looking personal password is hardcoded in
   `windows/computer-fileLock.txt` (folder-lock unlock check) and a personal-looking MySQL password appears in
   `database/mysql/mysql-basic-etc.txt` and `database/mysql/db-import-export.md`. If these were ever real,
   change them wherever they are still used. They also stay in git history.
2. **Real cloud server IPs.** `database/mysql/mysql-basic-etc.txt` and `ubuntu/14.0.gcp_connect_with_ubuntu.txt`
   show public IP addresses of GCP machines next to `root` login examples. Only a public SSH key is included
   (no private key was found).
3. **The folder lock is not security.** `windows/computer-fileLock.txt` only hides and renames a folder; anyone
   can read the password in the script or unhide the folder.
4. **Windows activation scripts** (`windows/Windows_8_activator.cmd`, Windows 8/10 activation notes) activate
   Windows without a purchased licence. Using them may break Microsoft's licence terms.
5. **BIOS master-password generator** (`bios-pwgen-fsi-6x4dec.py`) unlocks Fujitsu Siemens laptop BIOS passwords.
   It is third-party code (GPL v2, original author named in the file header) and written for Python 2.
6. **`webpack/webpack-1` cannot build as committed:** `webpack.config.js` requires `./init` and `src/js/*_mobile.js`
   / `*_desktop.js` entries that are not in the repo, and there is no `tailwind.config.js`.
7. **`webpack/webpack-3` has no `build` script**, only `dev`.
8. **Docker PHP-Project** uses demo credentials (`root`/`lems`) and exposes MySQL on host port 3306; fine for
   local use only. It must be copied into a Laravel app root to work (see its README).
9. Mixed file types (`.txt`, `.md`, `.conf`) and some typos in file names (`file-shareing`, `Begining`), and
   a leftover `hi.html` in `webpack-2`.
