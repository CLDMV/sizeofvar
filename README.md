# sizeofvar

## Description

sizeofvar allows you to get a realistic memory size of any variable upon initialization or variable setting.

## ✨ What's New

### Latest: v1.1.5 (December 2026)

- **Dev tooling only** — `@cldmv/fix-headers` 2.9.0, `@cldmv/configs` 1.8.1 and `@cldmv/vitest-runner` 2.2.4 ([#104](https://github.com/CLDMV/sizeofvar/pull/104), [#106](https://github.com/CLDMV/sizeofvar/pull/106), [#107](https://github.com/CLDMV/sizeofvar/pull/107), [#108](https://github.com/CLDMV/sizeofvar/pull/108), [#109](https://github.com/CLDMV/sizeofvar/pull/109), [#111](https://github.com/CLDMV/sizeofvar/pull/111)). The pre-commit hook also installs from a git worktree. No runtime code changed.
- [View full v1.1.5 Changelog](https://github.com/CLDMV/sizeofvar/blob/master/docs/changelog/v1/v1.1.5.md)

### Recent Releases

- **v1.1.4** (December 2026) — dev tooling bump (`@cldmv/vitest-runner` 2.2.2, `@cldmv/configs` 1.7.1, `@eslint/markdown` 9.0.0); no runtime change ([Changelog](https://github.com/CLDMV/sizeofvar/blob/master/docs/changelog/v1/v1.1.4.md))
- **v1.1.3** (December 2026) — Dev tooling bump (`@cldmv/fix-headers` 2.6.4, `@cldmv/configs` 1.7.0, `@cldmv/vitest-runner` 2.0.2) plus the `mark-implemented-dev` workflow and a `cla.yml` sync; no runtime change ([Changelog](https://github.com/CLDMV/sizeofvar/blob/master/docs/changelog/v1/v1.1.3.md))
- **v1.1.2** (November 2026) — generic CommonJS shim and a per-module `dist/` build; `require()` still returns the `sizeofvar` function and the size heuristic is unchanged ([Changelog](https://github.com/CLDMV/sizeofvar/blob/master/docs/changelog/v1/v1.1.2.md))
- **v1.1.1** (November 2026) — `engines.node` set to the runtime floor (`>=16.0.0`), with the 22.22.0 toolchain floor moved to `devEngines`; size heuristic unchanged ([Changelog](https://github.com/CLDMV/sizeofvar/blob/master/docs/changelog/v1/v1.1.1.md))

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
