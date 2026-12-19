# webpack-1

Oldest webpack starter in this repo (package name `tws-master-pro`): webpack 5 + Babel (with React preset) +
Sass + Tailwind 2, building separate **mobile** and **desktop** bundles into `build/js` and `build/css`.

> Incomplete as committed: `webpack.config.js` needs `./init.js` (exports `devView`) and the entry files under
> `src/js/` (`app_mobile.js`, `app_desktop.js`, `shop_*.js`, …), which are not in the repo. Use it as a config
> reference, or add those files before building.

## Run

1. Install Node.js (LTS) and npm.
2. `cd webpack/webpack-1`
3. `npm install`
4. Create `init.js` and the `src/js/` entry files the config lists.
5. Development (watch): `npm run dev`
6. Production build: `npm run build`

Back to the [root README](../../README.md).
