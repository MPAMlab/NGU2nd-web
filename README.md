# ngu2nd-hp

## Requirements

Node.js 22 (see `.nvmrc` / `.node-version`). The project is a Vue CLI 5 app and
does not build on Node 14, which older CI images default to.

## Project setup
```
nvm use   # or otherwise select Node 22
yarn install
```

### Compiles and hot-reloads for development
```
yarn serve
```

### Compiles and minifies for production
```
yarn build
```

### Lints and fixes files
```
yarn lint
```

### Customize configuration
See [Configuration Reference](https://cli.vuejs.org/config/).

## Dependencies

Both `package-lock.json` and `yarn.lock` are committed, so `npm ci` and
`yarn install --frozen-lockfile` both work. If you bump dependencies, update
both lockfiles.

Two overrides are pinned in `package.json` (`overrides` for npm, `resolutions`
for yarn): `cross-spawn` and `websocket-driver`. Old transitive copies of those
packages (`yorkie`, `sockjs`/`faye-websocket`) are still requested by the Vue CLI
toolchain and carry critical advisories; the pinned versions are API compatible
for the way they are used.

Known remaining advisories are all development-only and come from the Vue CLI 5
webpack dev-server / PostCSS 7 chain (webpack-dev-server 4, webpack-dev-middleware
5, uuid 8, glob 7, nested postcss 7). None of them are part of the built site.
Clearing them requires moving off Vue CLI 5 (`@vue/cli-service` 6 or Vite).
