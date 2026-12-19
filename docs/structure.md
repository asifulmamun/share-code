# Full structure

Generated 2026-12-19 from the `master` branch (excluding `.git`, `node_modules`, lock files).

```
AGENTS.md
CLAUDE.md
README.md
bios-pwgen-fsi-6x4dec.py
database/
    mysql/
        db-import-export.md
        mysql-basic-etc.txt
docker/
    PHP-Project/
        Docker/
            MySql/
                Dockerfile
                data/
                    .gitignore
                lems.cnf
            Nginx/
                Dockerfile
                default.conf
            PHP/
                Dockerfile
        README.md
        docker-compose.yml
    wsl-docker-windows-sub-system-linux.md
docs/
    analysis.md
    architecture.md
    logs/
        2026-12-19-redact-secrets-and-history.md
        2026-12-19-repo-analysis-and-docs.md
        index.md
    plans/
        .gitkeep
    structure.md
    tasks/
        index.md
fb-font-style_for-copy-paste-stylish-font-in-fb-post.html
mobile-phone/
    android-adb-tools-use-and-apk-manage.md
skills/
    task-log-manage/
        SKILL.md
ubuntu/
    1.0.Begining Required.md
    10.0.file_upload_download_via_scp.txt
    11.0.samba-file-shareing.md
    12.0.screen record default.md
    13.0.user remote login permission.md
    14.0.gcp_connect_with_ubuntu.txt
    2.0.php-cli-multiversion.md
    3.0.nginx-default-config-which-runable.txt
    3.1.nginx-custom-faster-site-tested.conf
    3.2.nginx-multi-custom-server-php7.4-mysql-wordpress.md
    4.0.File_permission.txt
    5.0.Install-Composer.txt
    6.0.APACHE2-2-PHP-PHPMYADMIN-problem-Ubuntu20-mainly-for-APACHE2.txt
    7.0.Ubuntu-SSH-Key-Generate-and add-Github_tested.txt
    8.0.audio input and output.md
    9.0.file-folder-mount-show-disk-volume-space-etc.md
webpack/
    webpack-1/
        .babelrc
        .gitignore
        README.md
        index.html
        package.json
        webpack.config.js
    webpack-2/
        .babelrc
        .eslintrc.json
        .gitignore
        README.md
        documentation/
            README.md
        hi.html
        package.json
        postcss.config.js
        src/
            index.js
            styles.css
            styles.scss
        tailwind.config.js
        webpack.config.js
    webpack-3/
        .babelrc
        .gitignore
        README.md
        build/
            css/
                app.css
                index.css
            js/
                app.js
                index.js
        dist/
            index.html
        package.json
        postcss.config.js
        src/
            css/
                tailwind.css
            js/
                app.js
                index.js
            sass/
                app.scss
                index.scss
            tailwind.css
        tailwind.config.js
        webpack.config.js
    webpack-4/
    webpack-4-laravel/
        .babelrc
        .gitignore
        README.md
        package.json
        postcss.config.js
        src/
            global/
                _variables.scss
                global.scss
            js/
                app.css
                app.js
                app.scss
                new.js
        tailwind.config.js
        webpack.config.js
        .babelrc
        .gitignore
        README.md
        dist/
            index.html
        package.json
        postcss.config.js
        src/
            global/
                _variables.scss
                global.scss
            js/
                app.css
                app.js
                app.scss
                new.js
        tailwind.config.js
        webpack.config.js
windows/
    ClickToClean Temp - Desktop  img doc pdf - Download all - Documents all - Cach.bat
    ClickToCleanWindows.bat
    Windows-SSH-Key-Generate-and add-Github_tested.txt
    Windows_10_64x_86x_Active-Without-Software-and-with-CMD-Command-Promt-by-asifulmamun.txt
    Windows_8_64x_86x_Active-Without-Software-and-with-CMD-Command-Promt-by-asifulmamun.txt
    Windows_8_activator.cmd
    computer-fileLock.txt
```

## Notes on naming

- `ubuntu/` files are numbered for reading order: `1.0` first setup, `2.0` PHP CLI, `3.x` nginx, `4.0` permissions,
  `5.0` Composer, `6.0` Apache/phpMyAdmin, `7.0` SSH for GitHub, `8.0` audio, `9.0` mounts, `10.0` SCP,
  `11.0` Samba, `12.0` screen recording, `13.0` remote login, `14.0` GCP SSH.
- Each folder under `webpack/` and `docker/PHP-Project/` is a separate project with its own `package.json` or compose file.
