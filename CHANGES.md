# Changes

## 0.4.0 2026-11-21

First entry of this change log. Earlier versions are on npm and in the git
history.

* Seneca 4: the peer dependency is `seneca` `^4.0.0` (was
  `>=3||>=4.0.0-rc2`). Seneca 3 users stay on `@seneca/webflow-provider@0.3`.
* The entity peer is `@seneca/entity` `^29.0.0` instead of `seneca-entity`.
  The other peers are `@seneca/provider` `^5.0.0` and `@seneca/env` `^0.6.0`,
  which is now optional: the plugin itself does not use it.
* The `seneca-promisify` peer dependency is removed. Seneca 4 has promises
  built in; do not call `use('promisify')` (D4).
* `@seneca/maintain` is no longer a runtime dependency; only the tests use
  it.
* Node.js 24 or later (`engines.node` `>=24`, was `>=14`).
* When `@seneca/provider` has no `webflow` provider, the plugin fails with
  the `keymap` error, as the other providers do, instead of a `TypeError`.
* Tests load plugins by full name (`@seneca/entity`, `@seneca/env`,
  `@seneca/provider`). Without credentials the site, collection and item
  tests run against a local mock of the Webflow API, with a dummy
  `WEBFLOW_ACCESSTOKEN`; with `test/local-config.js`, or the environment
  variables `WEBFLOW_ACCESSTOKEN`, `WEBFLOW_SITE0_ID`,
  `WEBFLOW_COLLECTION0_ID` and `WEBFLOW_ITEM0_ID`, they call the Webflow
  API. Live calls were not tested on Seneca 4.
* The `maintain` test skips `check_default` in a pull request or tag build
  and `url_pkgjson` on Windows.
* devDependencies: `seneca` `^4.0.0`, `@seneca/entity` `^29.0.0`,
  `@seneca/env` `^0.6.0`, `@seneca/provider` `^5.0.0`, `@seneca/maintain`
  `^0.1.0` and `seneca-msg-test` `^5.0.0`. Removed the unused `node-fetch`
  and `@seneca/doc`.
* README: Seneca 4 install line and a Webflow example, with plugins loaded
  by full name.
* `repository.url` uses `git+https`, `publishConfig` sets public access, and
  the package includes `CHANGES.md`.
* Tests run on the Node.js test runner (`node:test`) with
  `node:assert/strict` instead of jest 29. The test file is JavaScript and
  loads the plugin from `dist/`, as before, so `npm test` runs it directly;
  build first. The 6 tests are the same. `toEqual` is `equal` or
  `deepEqual`, `toMatchObject` is `partialDeepStrictEqual`, `toContain` on a
  string checks that it is a string that includes the part, `toBeNull` is
  `equal` to `null`, and `toBeDefined` is `notEqual` to `undefined`. The
  SDK's `WebflowClient` export is replaced with `mock.getter` from
  `node:test` instead of `jest.mock`, before the plugin loads. `npm test`
  prints a coverage report of `src/` through the source maps of `dist/`,
  with no threshold. `test-nocov` runs the tests without it. jest,
  `@types/jest`, esbuild, esbuild-jest, `jest.config.js` and the
  `test-watch` script are removed, and `tsconfig.json` no longer names the
  jest types. The repository has an `.nvmrc` that selects Node.js 24.
* Known security advisories: `npm audit` reports `qs` (moderate), through
  `webflow-api` 2. The faults are in parsing query strings and in writing
  arrays with commas. `webflow-api` only writes query strings, and repeats
  the name for each item of an array. A later release will move to
  `webflow-api` 3.
