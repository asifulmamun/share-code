# Architecture

There is no single application. The repository is a **flat library of independent items**:

```
share-code
├── notes (ubuntu/, windows/, database/, docker/*.md, mobile-phone/)   -> read and copy commands
├── scripts (windows/*.bat|*.cmd, bios-pwgen-fsi-6x4dec.py, fb-font…html) -> run one file alone
└── starter projects (independent, each with its own README)
    ├── webpack/webpack-1          webpack 5, Tailwind 2, mobile/desktop bundles (incomplete)
    ├── webpack/webpack-2          webpack 5, single entry -> dist/bundle.js, Tailwind 3
    ├── webpack/webpack-3          webpack 5, multi entry -> build/js, build/css, Tailwind 3
    ├── webpack/webpack-4          webpack 5, multi entry -> dist/js, dist/css, Tailwind 3.4
    ├── webpack/webpack-4-laravel  same as webpack-4, dist path set for a Laravel project
    └── docker/PHP-Project         Docker Compose: mysql:8.0, php:8.1-fpm, nginx, phpMyAdmin
```

## Webpack starters (shared pattern)

`src/` (JS + Sass/CSS + Tailwind directives) → `babel-loader`, `sass-loader`, `postcss-loader` (Tailwind +
autoprefixer), `mini-css-extract-plugin` → `dist/` or `build/` with `js/[name].js` and `css/[name].css`.
`tailwind.config.js` `content` lists the HTML/PHP/Blade files Tailwind scans; change it to point at your templates.

## Docker PHP-Project

```
browser :80  -> nginx (root /var/www/html/lems/public) -> php-fpm :9000 (lems-php) -> mysql :3306 (lems-mysql)
browser :8080 -> phpMyAdmin -> mysql
```
All four containers share the `lems-network` bridge network. The compose file mounts the folder it sits in as the app,
so it is meant to be copied into the root of a Laravel project.
