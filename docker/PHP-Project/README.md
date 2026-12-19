# Docker PHP-Project

Docker Compose setup for a Laravel/PHP app named `lems` (local development only).

| Service | Image | Host port |
|---------|-------|-----------|
| `lems-mysql` | `mysql:8.0` (db/user/password `lems`, root password `root`) | 3306 |
| `lems-php` | `php:8.1-fpm` + pdo_mysql, mysqli, zip, imagick, Composer, ionCube loader | 9000 |
| `lems-nginx` | nginx, serves `public/` | 80 |
| `lems-phpmyadmin` | `phpmyadmin/phpmyadmin` | 8080 |

## Run

1. Install Docker Desktop (Windows/macOS, with WSL 2 on Windows) or Docker Engine + Compose plugin (Linux).
2. Copy `docker-compose.yml` and the `Docker/` folder into the **root of your Laravel project**
   (the compose file mounts its own folder as `/var/www/html/lems`, and nginx serves `public/`).
3. In the Laravel `.env` set `DB_HOST=lems-mysql`, `DB_DATABASE=lems`, `DB_USERNAME=lems`, `DB_PASSWORD=lems`.
4. Make sure ports 80, 3306, 8080 and 9000 are free.
5. `docker compose up -d --build`
6. `docker compose exec php composer install` then `docker compose exec php php artisan key:generate` and
   `docker compose exec php php artisan migrate`.
7. Open http://localhost (app) and http://localhost:8080 (phpMyAdmin).
8. Stop: `docker compose down`. MySQL data stays in `Docker/MySql/data/` (git-ignored).

Change the demo passwords before using this anywhere but your own machine.

Back to the [root README](../../README.md).
