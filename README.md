# sizeofvar

## Description

sizeofvar allows you to get a realistic memory size of any variable upon initialization or variable setting.

## ✨ What's New

### Latest: v1.1.2 (November 2026)

- **Generic CommonJS shim and per-module build** — the CommonJS entry is now the generic CLDMV shim, and `dist/` is built one minified file per module instead of a single bundle. `require("@cldmv/sizeofvar")` still returns the `sizeofvar` function with `.default` and `.sizeofvar` set on it, and ESM `import` and the size heuristic are unchanged ([#82](https://github.com/CLDMV/sizeofvar/pull/82), [#86](https://github.com/CLDMV/sizeofvar/pull/86)).
- [View full v1.1.2 Changelog](https://github.com/CLDMV/sizeofvar/blob/master/docs/changelog/v1/v1.1.2.md)

### Recent Releases

- **v1.1.1** (November 2026) — `engines.node` set to the runtime floor (`>=16.0.0`), with the 22.22.0 toolchain floor moved to `devEngines`; size heuristic unchanged ([Changelog](https://github.com/CLDMV/sizeofvar/blob/master/docs/changelog/v1/v1.1.1.md))
- **v1.1.0** (November 2026) — ESM with a CommonJS entry, tsup build and TypeScript declarations; only the package root exported; size heuristic unchanged ([Changelog](https://github.com/CLDMV/sizeofvar/blob/master/docs/changelog/v1/v1.1.0.md))
- **v1.0.14** (October 2026) — dev-dependency patch: `vitest` and `@vitest/coverage-v8` 5.0.3; no runtime change ([Changelog](https://github.com/CLDMV/sizeofvar/blob/master/docs/changelog/v1/v1.0.14.md))
- **v1.0.13** (October 2026) — dev-tooling bumps: `@cldmv/fix-headers` 2.2.0, `@cldmv/configs` 1.2.4 and `@cldmv/vitest-runner` 1.5.3; no file header changed ([Changelog](https://github.com/CLDMV/sizeofvar/blob/master/docs/changelog/v1/v1.0.13.md))

📚 **For complete version history and detailed release notes, see the [docs/changelog/](https://github.com/CLDMV/sizeofvar/tree/master/docs/changelog/) folder.**

## Install

```bash
npm i @cldmv/sizeofvar
```

Requires Node.js `>=16.0.0` for `import` (the package's `engines` range). `require()` needs Node.js `^20.19.0 || >=22.13.0` (see below).

Developing this package needs Node.js 22.22.0 or later (`devEngines`).

## Usage

ESM:

```js
import sizeofvar from "@cldmv/sizeofvar";
// or the named export
import { sizeofvar } from "@cldmv/sizeofvar";

console.log(sizeofvar({ a: 1, b: "two" }));
```

CommonJS:

```js
const sizeofvar = require("@cldmv/sizeofvar");

console.log(sizeofvar([1, 2, 3]));
```

`require()` returns the `sizeofvar` function itself, with `.default` and `.sizeofvar` set on it, so `const sizeofvar = require(...)`, `const { sizeofvar } = require(...)` and `require(...).default` all work. The package is ESM, and the CommonJS entry loads it through Node's `require(esm)`, which is why `require()` needs Node.js `^20.19.0 || >=22.13.0`. On older versions, load it with `import()`.

Only the package root is exported. Deep imports such as `@cldmv/sizeofvar/sizeofvar.js` no longer resolve.

## Development

The source lives in `src/` (`src/index.mjs`, plus the CommonJS entry `src/index.cjs`), and `npm run build` builds it into `dist/`, one minified file per source file. Without a build, the package name resolves to `dist/` and fails with `ERR_MODULE_NOT_FOUND`. To run a checkout from source instead, pass the `sizeofvar-dev` condition:

```bash
node --conditions=sizeofvar-dev app.mjs
# or once per shell
export NODE_OPTIONS=--conditions=sizeofvar-dev
```

| Script              | What it does                                                        |
| ------------------- | ------------------------------------------------------------------- |
| `npm test`          | runs the vitest suite against `src/`, then builds and tests `dist/` |
| `npm run test:dist` | builds, then runs the vitest suite against `dist/`                  |
| `npm run coverage`  | runs the vitest suite with coverage                                 |
| `npm run test:cjs`  | builds, then checks `dist/index.cjs` against `dist/index.mjs`       |
| `npm run build:ci`  | lint, format check, type declarations and the build                 |

## ❤️ Contributors

This project exists thanks to all the people who contribute. [[Contributors](https://github.com/CLDMV/sizeofvar/graphs/contributors)].
<a href="https://github.com/CLDMV/sizeofvar/graphs/contributors"><img src="https://image.cldmv.net/github/contributors/?repo=sizeofvar" alt="sizeofvar contributors" /></a>
