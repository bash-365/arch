# 0002. Build, lint and test with esbuild, ESLint flat config and Vitest

- **Status:** proposed
- **Date:** 2026-12-03
- **Affects:** core

## Context

The extension is moving into the bash-365 organization, beside the CSV Grid Editor extension (bash-365/csv-vscoode). The two extensions should share one way of building, linting, testing and releasing a VS Code extension, so that what someone learns in one repository holds in the other, and a fix to the shared machinery is made once.

## Options

- **Keep webpack and mocha, and fix #75 and #76 alone.** That leaves the two bash-365 extensions on different toolchains, which is the problem this record exists to solve.
- **Drop the integration and e2e layers to match the CSV Grid Editor exactly.** They catch what unit tests cannot: menu wiring, the CSP the webview runs under, export round trips. Sharing a toolchain does not require sharing its gaps.
- **Move every pure-layer directory under `src/core/`, as the CSV Grid Editor has one `src/core/`.** That would be a large rename with no behavioural gain. The layering rule, not the directory name, is what keeps the pure layer pure.
- **TypeScript 7.** typescript-eslint 8 supports only TypeScript below 6.1.

## Decision

Adopt the CSV Grid Editor's toolchain and layout, and keep the two extra test layers.

- **Build:** `esbuild.mjs` replaces `webpack.config.js`. It writes `out/extension.js` (Node, CommonJS, `target: 'node20'`, `vscode` external) and `out/webview/preview.js` and `out/webview/studio.js` (browser, IIFE, ES2022), copies the two HTML pages beside them, and with `--tests` bundles the integration suite into `out/test/`. `--production` minifies and drops source maps. `dist/` is gone, and the host reads the webview from `out/webview/`.

## Consequences

- One way to build, lint and test across the bash-365 extensions, with a single build script.
- A build in about 100 ms instead of webpack's several seconds, and unit tests that run without a compile step.
- Closes #75 and #76.
- Running the integration files in a fixed order exposed a test-isolation bug: the formatter tests rewrote the shared `hello.zpl` fixture in memory, and the hover and dry-run deploy tests passed only while they happened to run first. Those tests now use their own untitled document.

- The coverage thresholds have new numbers, and comparing them with historical c8 reports means accounting for the different measurement.
