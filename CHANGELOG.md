# Changelog

All notable changes to `@mano8/astro-reparto-m8` are documented here.

## [Unreleased]

## [2.3.6] - 2026-12-17

**Patch.** Tracks `reparto-docente-m8` `2.2.7` and `@mano8/astro-auth-m8`
`2.8.0`. The contract stays `reparto-docente-m8@2.0.0`, range `>=2.0.0 <3.0.0`.

### Changed

- **Tested service version `2.2.5` → `2.2.7`**
  (`REPARTO_TESTED_SERVICE_VERSION`, `package.json` `testedServiceVersion`,
  `REPOSITORY_CONTEXT.md`). `reparto-docente-m8` 2.2.6 and 2.2.7 move only
  dependencies and its compose stack (`fastapi-m8` 4.8.1, `auth-sdk-m8`
  3.4.1, `fa-auth-m8` 2.5.1), and `CONTRACT_VERSION` stays `2.0.0`, so the
  MIN, MAX and contract constants stay. 2.2.7 was published and read back
  from Docker Hub on 2026-12-16 (in-image `__version__` `2.2.7`).
- **`@mano8/astro-auth-m8` `^2.7.5` → `^2.8.0`** (peer and dev dependency),
  the published release that tracks `fa-auth-m8` 2.5.2 and isolates
  identities across sign-in, sign-out and other tabs (npm `latest` `2.8.0`,
  read back 2026-12-17, provenance attached). README floor follows.

### Security

- **`css-what` `7.0.0` → `8.1.0`** through an npm `overrides` entry
  (`"css-what": "^8.1.0"`). It closes
  [GHSA-4x64-245j-54h4](https://github.com/advisories/GHSA-4x64-245j-54h4),
  [GHSA-2xp8-p559-r942](https://github.com/advisories/GHSA-2xp8-p559-r942) and
  [GHSA-9j36-46c5-8qff](https://github.com/advisories/GHSA-9j36-46c5-8qff)
  (moderate: raw CSS delimiters re-emitted in selectors, and deeply nested
  selectors exhausting the call stack), which reached the tree through
  `astro` → `svgo` → `css-select`. `svgo` `4.1.0`, its latest release, still
  asks for `^7.0.0`, so only an override reaches the fix. `8.x` exports the
  same `parse`, `stringify`, `isTraversal` and types as `7.0.0`'s ESM build
  and drops only the CommonJS build, which `svgo` and `css-select` never load.
  `npm audit` now reports no vulnerability. The override shapes this
  repository's own installs only: npm ignores a dependency's `overrides`, so
  a host is unaffected.

## [2.3.5] - 2026-12-07

**Patch.** Tracks `reparto-docente-m8` `2.2.5` and `@mano8/astro-auth-m8`
`2.7.5`. The contract stays `reparto-docente-m8@2.0.0`, range `>=2.0.0 <3.0.0`.

### Changed

- **Tested service version `2.2.4` → `2.2.5`**
  (`REPARTO_TESTED_SERVICE_VERSION`, `package.json` `testedServiceVersion`,
  `REPOSITORY_CONTEXT.md`). `reparto-docente-m8` 2.2.5 is the `fa-auth-m8`
  2.4.0 cascade: only its compose stack and `__version__` move, and
  `CONTRACT_VERSION` stays `2.0.0`, so the MIN, MAX and contract constants
  stay. 2.2.5 was published and read back from Docker Hub on 2026-12-07
  (in-container `__version__` `2.2.5`).
- **`@mano8/astro-auth-m8` `^2.7.4` → `^2.7.5`** (peer and dev dependency),
  the published release that tracks `fa-auth-m8` 2.4.0 (npm `latest` `2.7.5`,
  read back 2026-12-07). README floor follows.

## [2.3.4] - 2026-12-06

**Patch.** Tracks `reparto-docente-m8` `2.2.4` and `@mano8/astro-auth-m8`
`2.7.4`. The contract stays `reparto-docente-m8@2.0.0`, range
`>=2.0.0 <3.0.0`.

### Changed

- **Tested service version `2.2.3` → `2.2.4`**
  (`REPARTO_TESTED_SERVICE_VERSION`, `package.json` `testedServiceVersion`,
  `REPOSITORY_CONTEXT.md`). `reparto-docente-m8` 2.2.4 moves to
  `fastapi-m8` 4.7.0 / `auth-sdk-m8` 3.3.0; only `__version__` changes in
  its package and `CONTRACT_VERSION` stays `2.0.0`, so the MIN, MAX and
  contract constants stay. 2.2.4 was published and read back from Docker Hub
  on 2026-12-06 (in-container `__version__` `2.2.4`).
- **`@mano8/astro-auth-m8` `^2.7.3` → `^2.7.4`** (peer and dev dependency),
  the published release that tracks `fa-auth-m8` 2.3.0 (npm `latest`
  `2.7.4`, provenance attached, read back 2026-12-06). README peer row
  follows.

## [2.3.3] - 2026-12-06

**Patch.** Tracks `reparto-docente-m8` `2.2.3`, `@mano8/astro-ui-m8` `1.5.4`
and `@mano8/astro-auth-m8` `2.7.3`, and clears the dependency advisories. The
contract stays `reparto-docente-m8@2.0.0`, range `>=2.0.0 <3.0.0`.

### Changed

- **Tested service version `2.2.2` → `2.2.3`**
  (`REPARTO_TESTED_SERVICE_VERSION`, `package.json` `testedServiceVersion`,
  `REPOSITORY_CONTEXT.md`). `reparto-docente-m8` 2.2.3 moves dependencies
  only (`fastapi-m8` 4.6.2, `auth-sdk-m8` 3.2.3, lock CVE fixes);
  `CONTRACT_VERSION` stays `2.0.0`, so the MIN, MAX and contract constants
  stay. 2.2.3 was published and read back from Docker Hub on 2026-12-06
  (in-container `__version__` `2.2.3`).
- **`@mano8/astro-ui-m8` `^1.5.3` → `^1.5.4` and `@mano8/astro-auth-m8`
  `^2.7.2` → `^2.7.3`** (dependency; peer and dev dependency), the published
  releases that clear their own advisories and move to the Node 26 baseline
  (npm `latest` `1.5.4` and `2.7.3`, read back 2026-12-06). `README.md`
  names both floors.

### Security

- **`npm audit` clean.** The lock carried 20 advisories (1 critical, 6 high),
  so `npm audit --audit-level=high` failed. `npm audit fix` (no `--force`)
  moves them inside the existing ranges, lock only: among others `astro`
  7.4.14, `vite` 8.4.1, `undici` 8.14.1, `source-map-js` 1.3.0, and `vitest`
  4.1.12 with `@vitest/coverage-v8` 4.1.12 (the pair pin each other exactly).

### CI

- **Node 26.14.0 (Active LTS) is the baseline.** `astro` 7.4.6 and later
  (the advisory fix) require Node `>=22.23.4`, above the old `22.18.0`. The
  Quality, Security and coverage jobs and the npm publish run on 26.14.0;
  the test matrix is `22.23.4` (Astro's floor), `24.x` and `26.14.0`.
- **jsdom tests on Node 25+.** Node 25+ defines a global `localStorage` /
  `sessionStorage` whose getters return `undefined` without
  `--localstorage-file`, and vitest's jsdom environment does not replace
  names that already exist, so 22 jsdom tests failed on Node 26.
  `tests/setup/web-storage.ts` (as in `astro-auth-m8`) points both names at
  the jsdom window's storage in jsdom files only. The runtime guards
  `typeof window`, so the package is unaffected.

## [2.3.2] - 2026-09-27

**Patch.** Admits `@astrojs/react` 7 and Starlight 0.42 as peers, tracks
the published `@mano8/astro-ui-m8` `1.5.3` and `@mano8/astro-auth-m8`
`2.7.2`, and adds the fleet's dependency compatibility gate. Peer ranges only
widen, with both old lines still accepted, and the floors that rise are to
published releases. The contract stays `reparto-docente-m8@2.0.0`, range
`>=2.0.0 <3.0.0`, and the tested service version stays `2.2.2`.

### Added

- **A tree that breaks a declared range fails the build.**
  `scripts/verify-dependency-compat.mjs` (`npm run verify:dependency-compat`)
  and `tests/dependency-compat.test.ts`, byte-identical across the fleet's
  six npm repositories and first shipped in `@mano8/astro-ui-m8` `1.5.3`.
  The gate reads `npm ls --all --json --long` with peer edges forced on. It
  names every installed package outside a range declared on it, and every
  missing required dependency or peer that a required edge reaches. CI runs
  it after `npm ci`.
- **`.npmrc` with `legacy-peer-deps=true`**, byte-identical fleet-wide.
  `npm ci` never refuses to resolve on a peer conflict, and neither does
  Dependabot. The gate above enforces the ranges npm no longer checks.

### Changed

- **Peers `@astrojs/react` `^6.0.1` → `^6.0.1 || ^7.0.0` and
  `@astrojs/starlight` `^0.41.3` → `^0.41.3 || ^0.42.0`**, matching
  `@mano8/astro-auth-m8` `2.7.2`. `src/` imports nothing from
  `@astrojs/react`. From Starlight it imports only
  `components/StarlightPage.astro`, which 0.42 still ships. The starter
  routes build against 0.42.4. Starlight 0.42 is the line built for `astro`
  7.3, whose optional `@astrojs/markdown-remark` `^7.3.0` peer Starlight 0.41
  cannot meet. `docs/host-integration.md` states the widened range.
- `@mano8/astro-ui-m8` floor `^1.5.2` → `^1.5.3` (`dependencies`) and
  `@mano8/astro-auth-m8` `^2.7.1` → `^2.7.2` (`peerDependencies` and
  `devDependencies`, still equal), the newest published releases, each read
  back as npm `latest`. The README states the new floors.
- Dev dependencies test the new lines, matching `fa-ui-m8`: `@astrojs/react`
  `^7.0.0`, `@astrojs/starlight` `^0.42.4`, `astro` `^7.3.4`, `react` /
  `react-dom` / `@types/react` `^19.3.0`, `typescript-eslint` `^8.70.1`,
  `globals` `^17.12.0`. `@types/react-dom` `^19.3.0` is now declared: it is
  a required peer of `@astrojs/react` that npm no longer installs on its own.

## [2.3.1] - 2026-09-26

**Patch.** Tracks the published `@mano8/astro-ui-m8` `1.5.2` and
`@mano8/astro-auth-m8` `2.7.1` (`B39-astro-ui-changelog-release`, finding
`G38`). The only shipped change is `package.json`'s floors, with the README
that states them. The contract stays `reparto-docente-m8@2.0.0`, range
`>=2.0.0 <3.0.0`, and the tested service version stays `2.2.2`.

### Added

- **A lock that does not pin every package fails the build**
  (`B34-npm-lock-integrity-guard`, finding `G34`(b)).
  `scripts/verify-lock-integrity.mjs` (`npm run verify:lock-integrity`)
  refuses a `package-lock.json` below `lockfileVersion` 3, or one with any
  entry that lacks `integrity` or `resolved`, carries a non-`sha512` hash,
  resolves outside `https://registry.npmjs.org/`, or is a link or `file:`
  source, and names every offending key. `npm ci` installs an entry with no
  `integrity` without checking a hash and says nothing, which is how `G33`
  went unseen. CI runs it before `npm ci` in every job that installs.
  `tests/lock-integrity.test.ts` proves each refusal against a fixture lock
  and asserts this repository's own lock passes. The script is
  dependency-free and byte-identical in the fleet's six npm repositories.
  This lock already passed; the fixtures prove the red path. Only
  `package.json`'s `scripts` gains an entry, so no release is owed.

### Changed

- `@mano8/astro-ui-m8` floor `^1.5.1` → `^1.5.2` (`dependencies`) and
  `@mano8/astro-auth-m8` `^2.7.0` → `^2.7.1` (`peerDependencies` and
  `devDependencies`, still equal), the newest published releases (§0.5's
  explicit-pin rule). The lock moves those two entries, each with its
  registry `resolved` and `sha512` `integrity`. The README states the new
  floors.
- The `astro` peer floor `^7.0.8` → `^7.0.9`, the value
  `astro-auth-m8`, `astro-media-m8` and `astro-prompt-m8` already declare
  (a peer-range alignment found in the same review, riding this patch).

### Security

- **The publish job verifies the lock before it installs**
  (`B37-publish-lock-guard`, finding `G36`). `B34` guarded every `CI.yaml`
  job but not the one that holds `id-token: write` and builds the tarball,
  and the environment's `tag:v*` rule matches a tag by name, not by where it
  points. `npm-publish.yml` now runs `npm run verify:lock-integrity` before
  `npm ci`, and `tests/publish-workflow.test.ts` holds the order.

## [2.3.0] - 2026-09-20

An out-of-range `reparto-docente-m8` is now **refused at preflight**. Since
`2.0.0` the manifest has advertised `repartoDocenteM8.serviceVersionRange`
`>=2.0.0 <3.0.0` while `assertRepartoCompatibility` compared only the contract
identity, so a service outside that range was silently admitted (`G6`). The
`contract` stays `reparto-docente-m8@2.0.0` and the range stays
`>=2.0.0 <3.0.0`; `testedServiceVersion` tracks the published `2.2.2`, and
nothing about the served surface moves. A minor, not a patch: a host that was
reaching a `1.x` or `3.x` service through this guard will start failing at
startup, which is the guard doing its job — no schema, route, adapter or export
changes.

### Added

- **The service package version is gated numerically.** `compatibility`
  exports `REPARTO_MIN_SERVICE_VERSION` (`2.0.0`),
  `REPARTO_MAX_SERVICE_VERSION_EXCLUSIVE` (`3.0.0`),
  `REPARTO_SERVICE_VERSION_RANGE` (`>=2.0.0 <3.0.0`),
  `REPARTO_TESTED_SERVICE_VERSION` (`2.2.2`) and
  `isRepartoServiceVersionCompatible(version)`, the same shape the other three
  M8 plugins carry. `assertRepartoCompatibility` reads the top-level `version`
  of the GET `{API_PREFIX}/meta` payload (`service_version` accepted as the flat
  legacy key) and throws `Expected reparto-docente-m8 service version
  >=2.0.0 <3.0.0, received 1.9.0` (naming the served version) when it falls
  outside the range or is not a numeric `major.minor.patch` core. The check
  runs **after** the `contract.name` and contract-version checks, so a wrong
  service is still reported as a wrong service and a wrong contract as a wrong
  contract, never as a version mismatch. A payload that names no service
  version is admitted on its contract alone, as before. The existing
  contract-identity behaviour is unchanged.

### Changed

- **Tracks the published `reparto-docente-m8` `2.2.2`**
  (`B31-plugin-tracking-tail`, finding `G32`).
  `REPARTO_TESTED_SERVICE_VERSION` and `package.json`'s
  `repartoDocenteM8.testedServiceVersion` move `2.2.0` → `2.2.2`, and
  `REPOSITORY_CONTEXT.md` names it. Read from `v2.2.0` to `v2.2.2` on the
  service, no route or schema moved: `2.2.1` is the Debian patch layer, and
  `2.2.2` adds the hash-locked release set, a UTC PostgreSQL session clock and
  controller typing fixes (a bulk-created cell with an explicit `null`
  `required_teacher_count` now falls back to `1` instead of failing on
  insert). Timestamps now always carry a UTC offset, which this package's
  `z.iso.datetime({ offset: true, local: true })` already admits. This rides
  the unreleased `2.3.0`; it takes no version of its own.
- **The `@mano8/astro-auth-m8` peer floor is `^2.7.0`**, in both
  `peerDependencies` and `devDependencies` (`B31-plugin-tracking-tail` leg 2),
  up from `^2.6.0`. `2.7.0` is the auth tracking release for `fa-auth-m8`
  `2.2.3`, published before this one; `package-lock.json` resolves its tarball
  and the `README.md` requirements table names it.

### Security

- **npm is reached only from a published release**
  (`B30-pre-publish-hardening` leg 5, finding `G25`). `npm-publish.yml` ran
  `npm publish` on any `workflow_dispatch`, from any branch, into an `npm`
  environment with no protection. A dispatch now
  runs `npm publish --dry-run`; a release fails unless its tag, with the `v`
  stripped, is `package.json`'s `version`; the environment links
  `@mano8/astro-reparto-m8` instead of `@mano8/astro-prompt-m8`; and this
  release's tarball ships `CHANGELOG.md` (`G31`(b)).
  `tests/publish-workflow.test.ts` locks each rule. The operator's `v*` tag
  policy on the `npm` environment is the platform half of the same rule.

## [2.2.0] - 2026-09-19

Tracks `reparto-docente-m8` `2.2.0`: `repartoDocenteM8.testedServiceVersion`
moves `2.1.1` (a service version that was bumped but never published) →
`2.2.0`. The `contract` stays `reparto-docente-m8@2.0.0` and
`serviceVersionRange` stays `>=2.0.0 <3.0.0`; `verify:contract-operations`
confirms all 116 declared operations are still served. A minor, not a patch:
the export schemas gain a field and every request gains a header.

**Publish this before the service deploys.** `reparto-docente-m8@2.2.0` emits
`locale` on every export row; the `2.1.0` client's strict `ExportArtifactPublic`
schema rejects it, so the host must be on `2.2.0` first.

### Added

- **The language of a stored document travels with it.** `ExportArtifactCreate`
  and `ExportArtifactPublic` carry an optional closed `locale` (`en` / `fr` /
  `es`). `history.createExport` fills it from the runtime config — the same
  value every request already sends as `Accept-Language` — unless the caller
  names one, so a persisted document's language and the request language
  cannot disagree by accident. The export centre names that language on
  document rows (`data-export-artifact-locale`), in the reader's own locale,
  and stays silent on `json` / `csv` rows, whose bytes are language-neutral.
  Staged ahead of the service per the contract strategy: a pre-`2.2.0` service
  ignores the request field and answers without the response field, and both
  shapes parse.

### Changed

- **The auth peer floor is `@mano8/astro-auth-m8` `^2.6.0`** in both
  `peerDependencies` and `devDependencies`, and the dev lockfile resolves it.
  `2.5.0` and `2.6.0` only move the peer's tested-issuer constant to track the
  published `fa-auth-m8` `2.2.x` line; the `authorization` subpath this package
  re-exports is unchanged, and `tests/authorization-mirror.test.ts` still
  asserts the bindings are the peer's own. The same lockfile refresh takes
  `js-yaml` `4.3.1` → `4.3.2`, closing the high-severity advisory
  `npm audit --audit-level=high` had been reporting against the locked tree
  since the C8 pass; the audit is clean. `README.md`'s requirements table,
  which still named `^2.3.0` and `astro-ui-m8` `^1.5.0`, now matches
  `package.json`.

- The locale selected by the Reparto route now has one provider/request-layer
  owner. Every ordinary request, authentication retry, and bearer-authenticated
  SSE connection sends the normalized `en` / `fr` / `es` value as
  `Accept-Language`, independent of the browser's preferred language.

- Structured errors from the service's 157-code C7 taxonomy are now classified
  without inspecting English message text. Bare string details from an older
  service retain the legacy HTTP 400 compatibility classifier. A future unknown
  structured code falls back by status and emits a sanitized warning containing
  only a validated machine code and HTTP status; message prose and params are
  never logged.

## [2.1.0] - 2026-09-06

A guidance release, folded rather than following `2.0.0` with a number of its
own: `2.1.0` was prepared on 2026-09-04 and never published — `2.0.0` is still
the newest tag on `origin` — so the checklist/UX rework this section also
rides the same unreleased number, per the Wave 6c
one-bump-per-unpublished-release rule that already folded
`reparto-docente-m8`/`@mano8/astro-reparto-m8`'s own `2.0.0`. Every step now
explains itself and the setup checklist opens from any step rather than
sitting as a fixed preamble; a produced export document can finally be opened
or saved, where the centre used to answer with a toast and nothing reachable;
and the auth adapter is shared across duplicate module instances, so a local
dev server stops refusing signed-in administrators. No backend or contract
change — `reparto-docente-m8@2.0.0` is unaffected throughout, and the
`repartoDocenteM8.testedServiceVersion` metadata moves `2.0.0` → `2.1.1` to
name the service this client is actually exercised against.

### Added

- **A way out of the group-subject matrix.** The matrix route listed its cells
  with an *Edit* action and nothing else, so a cell added by mistake — or a
  subject a group stopped taking — could be re-valued but never taken out of the
  plan. `GroupSubjectMatrixList` now carries a per-row *Retire* action behind
  the same focused confirmation the secondary-activity flow uses, driven by a
  new `useRetireRepartoGroupSubject` hook over the existing
  `POST …/group-subjects/{id}/retire`, and the list filters to `active` cells so
  a retired one leaves rather than lingering.

  It is retirement, not deletion, because that is the only shape the service
  offers: the path carries no `DELETE`, the backend clears `active` and keeps
  the row, and it answers **409** when the process is not draft, when the cell is
  already retired, or while a live downstream activity still points at it. The
  refusal travels to the operator in the service's own words, since naming the
  activity that has to go first is the useful half of it.

  For the same reason there is no selection column and no combined retire: the
  matrix has no bulk-retirement endpoint, and a checkbox promising one write per
  selected row would be an affordance no request can commit — and it would hide
  exactly the per-cell 409 that explains why one of them was refused. The bulk
  editor above the list stays what it is: a create/update tool.

- **A `?` help panel on every step.** `RepartoRouteGuard` renders a *What do I
  do here?* button above every route it admits, opening a collapsed panel that
  answers the three questions a first-time reader actually has, in order: what
  this page is, why it matters, and how to work it as a numbered list. The copy
  is written for somebody who has never used the application, and it is the same
  material as the host-side Reparto Docente guide, which each panel links to at
  its foot.

  It sits on the guard rather than in twenty-two views because the guard is the
  one place every route passes through, exactly once, with its own name in hand:
  a step cannot be added without a guard, so a step cannot be added without its
  help. It is withheld below the route's `view` floor and while the session is
  unresolved — a session that may not see a route is not told how to work it —
  and it fetches nothing, so the words are present at the first paint whatever
  the network is doing.

  The panel's heading and stage label are read from `nav.item.*` and
  `nav.group.*` rather than restated, so the help and the menu cannot drift
  apart. `tests/step-help.test.tsx` asserts all twenty-two steps carry real
  guidance in all three locales, that the panel renders on every route a viewer
  may open, and that it is absent on the two cases where it must be.

- **`help.*` in the `en`/`fr`/`es` dictionaries** — the panel's own labels and
  `help.step.<route>` for each of the twenty-two steps, fully translated rather
  than an English string in three files. The existing key-parity test covers the
  new subtree, so a step added in one language and not the others fails the
  build.

- **`docs.base` integration option**, baked in as
  `PUBLIC_FA_REPARTO_DOCS_BASE` and carried on the runtime config as `docsBase`
  (default `/docs/reparto`). It is used only for the *Read the full guide* link;
  a host that publishes no guide sets it to `""` and the link is dropped rather
  than pointing at a page that is not there. The locale segment is taken from
  the path the reader is already on, the same test `faAuthBridge` applies to the
  login path, so a localized host needs no separate setting.

- **`@mano8/astro-reparto-m8/step-help`** — `repartoStepGuidance(dict, route)`
  returns one step's resolved title, stage, copy and guide link as plain data,
  so a headless host composing its own views can render the same guidance
  without this package's panel.

- **`routes` on the runtime config**, so a link built inside a view points at
  this host's URLs rather than the package's defaults. The integration bakes its
  resolved route map in as `import.meta.env.PUBLIC_FA_REPARTO_ROUTES` and the
  starter routes pass it through with `apiBase` and `docsBase`; a headless host
  passes the same fragments it gave `faReparto`, and a partial map is completed
  from the defaults rather than taken half-filled. `repartoRouteHref`
  (`src/runtime/routes.ts`) resolves one address from it — filling the
  `[processId]` placeholder, adding the locale segment only when the reader's
  path already carries one, and returning `null` for a route the host disabled
  so a dropped route yields plain text rather than a dead link.

- **`flow.bootstrap.openChecklist` / `closeChecklist` / `checking` /
  `progress` / `unknownCount` / `next` / `allDone`**, **`picker.gateTitle` /
  `gateHint` / `gateEmptyHint` / `gateCreate`**, and **`help.overview`** in the
  `en`/`fr`/`es` dictionaries, frozen in `docs/ui-naming-freeze.md` §8 alongside
  the new `data-reparto-checklist-toggle`, `-link`, `-summary`, `-stage` and
  `-next` slots.

### Changed

- **The setup checklist is a button on every step, not a preamble.** The
  fifteen-step checklist used to be printed at the top of the process picker —
  which is what every process-scoped step page falls back to while no process is
  selected — so an operator opening *Subjects* met the state of the whole year
  above the one form they came for. It now opens from a **Setup checklist**
  button in the `RepartoRouteGuard` toolbar, beside the `?` help, on every route
  but the dashboard; the dashboard keeps it laid out in full, because the state
  of the process already *is* its subject, and is therefore the one route with
  no button.

  The panel fetches nothing until it is opened: its queries live in a component
  that is mounted only while the dialog is, so a reader who never presses the
  button pays nothing, and the reads it then makes are the same list reads the
  Stage 1 routes make. Which reads those are depends on the answer it needs —
  with a process selected it reads that process's summary and Stage 1 counts and
  skips the school/year/department lists entirely, because a process is already
  proof all three exist.

  The toggle is deliberately not a `data-reparto-action`: that attribute marks
  the write affordances the role floors withhold, and a read-only summary of what
  is done is offered to every role that may see the route at all.

- **Every checklist line links to the page its step is done on.** The checklist
  answers *what is left*; a reader told they still owe the group-subject matrix
  should not then have to find it in the menu. `SETUP_CHECKLIST_STEP_ROUTE`
  (`src/runtime/ui/setupChecklist.ts`) names the one route per step, stated once
  beside the derivation it belongs to. Process-scoped links carry the reader's
  own process id and fall back to the route map's `current` placeholder when
  none is selected.

  This replaces the picker's three inline-create buttons on the checklist, which
  duplicated the *Create new* option the picker's own FK selects already offer.

- **The no-process gate selects; it no longer creates.** Every process-scoped
  route falls back to `WithSelectedProcess` when no process is remembered, and
  that fallback was the whole `ProcessPicker` — a three-select create form. So
  `/reparto` answered *Dashboard* with *fill in this form*, on a cold browser,
  and the dashboard never drew. The gate is now a real empty state: a selector
  over the existing processes, or a statement that there are none, plus a link to
  the `processList` route. Creating an assignment process stays where it belongs
  — that route already opens the same three-select form from its own Create
  button, with one level of inline creation and never a raw UUID. The link is
  withheld below the `processList` act floor, so a reader is told what is missing
  rather than handed an affordance that would refuse them.

- **The dashboard reads its checklist at a dashboard's altitude.** Fifteen
  bordered rows beside four panels of metrics was a worklist where a report
  belonged. `SetupChecklistSummary` opens the panel with a progress bar, the
  three per-stage counts, and the first genuinely outstanding step named as a
  link — and the rows still follow it, because the dashboard is the one surface
  that carries the checklist in full. Steps the surface could not check are
  reported beside the count and never folded into it: `11/15` with two unknown is
  a different statement from `11/15` with none. An `unknown` step is never
  offered as the next action, because nobody looked at it.

- **The dashboard and the process list are `Overview`, not `Stage 1`.** The `?`
  panel's first line used to read *Stage 1 · Configuration* on both, telling a
  reader they were standing on a workflow step when nothing is performed on
  either page — they report on the workflow. `REPARTO_STEP_STAGE` gains a fourth
  value, `overview`, resolved through the new `repartoStageLabel` against
  `help.overview` rather than a `nav.group.*` label it would have had to invent.
  The sidebar still groups both under Stage 1, and rightly — nothing else opens
  until a process is selected — but that is a menu-ordering fact and it stops at
  the menu.

### Fixed

- **Validation findings now render from code and typed parameters in all three
  locales.** `PlanValidationMessage` accepts optional scalar `params`, with an
  exact key/type contract for the service's 17 current validation codes.
  `ProcessValidationList` formats those codes through the `en`/`fr`/`es`
  catalogs, including zero/one/many count forms and signed decimal-hour
  strings, while an older service without parameters and an additive unknown
  code still fall back to the service message. Teacher, group, subject and
  activity labels are substitutions; `entity_id` remains machine data and is
  never promoted to the finding headline.

- **Two bulk-preview prose fields are already forward-compatible.** The
  group-subject bulk preview is the next surface the service will give stable
  codes (`C11-non-exception-prose`): a conflict's `reason` and each
  `validation_errors` entry are service-authored English today. Both response
  objects are `.strict()`, so a service that starts sending a code would be
  rejected by a client already on npm — the same trap the validation `params`
  field had. So the arms are declared now, ahead of the service: a conflict may
  carry an optional `code` and language-neutral `params`, and one
  `validation_errors` entry may arrive as `{code, message, params?}` instead of
  a bare sentence. Nothing renders differently yet — either arm shows the
  service's own prose through the single `groupSubjectBulkValidationErrorText`
  reader — but the service can now migrate those two fields on its own
  schedule, without a client release standing in front of it.

- **A structured service error lost its message.** `messageFromDetail` and the
  error mapper accepted only a string `detail` or a FastAPI 422 array, and
  answered `undefined` for anything else. Three responses already send
  `detail={"code","message"}` — `classroom_stage_in_use`,
  `classroom_stage_exists` (classroom stages) and `classroom_conflict`
  (teaching groups) — so the operator was shown the generic API-failure line
  instead of the refusal the service had actually written. Both extractors now
  read `{code, message, params}` through one `structuredDetail` reader in
  `src/runtime/errors.ts`, and `RepartoFormError` carries the `code` and
  `params` alongside the message for a caller that wants to render its own
  copy.

  The **code decides the error key**, ahead of the status and whatever language
  the message happens to be in: that is the point of a machine code, and it is
  what lets a translated `detail` classify at all. A code the package does not
  know is not a failure — it falls back to the status, so a newer service never
  loses its text on an older client. String details are untouched, 422 arrays
  still map to their fields, and the HTTP 400 English-substring branch is
  **kept**, because the other 161 error sites in the service still send an
  English sentence and classifying them is still the only thing that branch is
  for.

  This is the tolerant client that has to ship before the service can widen the
  structured shape; expanding it first would lose error text and the 400
  classification in between.

- **A produced export document could not be read or kept.** The export centre
  answered a successful `POST …/exports` with a toast and a line in the
  artifact list, and stopped there — no link, no download, no new tab. The
  document was rendered, checksummed and stored, and there was no way to reach
  its content from the interface that had just asked for it. Both readings of
  "give me the document" are now offered on every stored artifact:
  **View** (`data-reparto-action="view-export"`) opens it in a new tab and
  **Download** (`data-reparto-action="download-export"`) saves it, with the
  download also fired once automatically when an export is created.

  Neither is a request. `POST …/exports` and `GET …/exports` both return the
  artifact's full `content` inline, so the page already holds what it is
  handing over, and both actions are a client-side save off the query cache.
  They sit on the artifact list rather than behind the act floor, which is
  deliberate: the list is already at the read floor, and a reader who may see
  a document may keep it.

  `exportArtifactFilename` / `exportArtifactMimeType` (`src/runtime/ui`) name
  the file and its type. A **`pdf` artifact is saved as `.txt` and served as
  `text/plain`**, because that is what it is — `reparto-docente-m8` renders
  the plan §15 documents as deterministic text under a `pdf` label, and a
  `.pdf` extension on a file no viewer can open is more misleading than no
  file at all. The blob URL is revoked on a timer rather than in the same
  tick: `a.click()` only *starts* a save and `window.open` hands the URL to a
  document that has not loaded yet, so an immediate revoke cancels the very
  thing the click was for — and leaves the UI looking like it worked, which is
  the shape of the original bug. `tests/export-artifact-delivery.test.tsx`
  holds all three properties.

- **A signed-in administrator was refused every reparto route under
  `astro dev`,** client-side, before a single request reached the service, and
  the route painted its read-only reader notice. The production bundle was
  unaffected, which is why this only ever appeared locally.

  Astro serves a `client:only` island from the package's raw path while a bare
  specifier — the integration's injected bridge script, or a host importing
  `@mano8/astro-reparto-m8/react` — is served from Vite's optimized dependency
  cache. Both graphs load `authAdapter.js`, and they load *different copies of
  it*, each evaluating its own `let activeAdapter`. So
  `installRepartoFaAuthBridge` registered the fa-auth session on one copy while
  `useRepartoCurrentUser` read the other, still the anonymous in-memory adapter,
  and every role gate failed closed as designed on a session it could not see.

  `src/runtime/moduleState.ts` now holds the package's mutable runtime state in
  one slot per realm, keyed by `Symbol.for`, so every copy of a module reads and
  writes the same storage. Four values move into it: the auth adapter and the
  runtime config, which one module registers and another reads back; the
  bridge's install guard, so a second copy cannot install an adapter and
  redirect again; and the role hook's cold-start recovery, whose whole purpose
  is that concurrent mounts refresh once. The public surface is unchanged.

- **`configureReparto` no longer erases a setting when handed `undefined`.** A
  starter route passes `import.meta.env.PUBLIC_FA_REPARTO_*` straight through,
  and a host that has not defined one of those would otherwise spread
  `undefined` over a working default and take the setting away.

## [2.0.0] - 2026-08-29

`2.0.0` is a major release. Read the **Breaking changes** section before
upgrading from the published `1.0.0` — the backend contract, the UI vocabulary,
the auth peer and eight route view floors all move.

It was first prepared on 2026-08-25 and never published, so the remediation
batch it now also carries rides the same unreleased number rather than taking
one of its own. It releases together with `reparto-docente-m8@2.0.0`: this
client cannot drive an older service, and a `1.0.0` client cannot drive the new
service's administrator read floors.

### Breaking changes

- **Four routes move to an administrator view floor** (remediation `W5.3`).
  `REPARTO_ROUTE_ACCESS` gives `dashboard`, `meeting`, `participants` and
  `assignments` `view: "admin"`; every other route keeps `view: "reader"`. The
  four are the ones built on `GET …/dashboard` or `GET …/teachers`, and
  `reparto-docente-m8` now serves both to an administrator only: they carry the
  confidentiality tier §20.25 calls *department head* — every participant's
  target, assigned and remaining hours, the validation findings that name them,
  and the head's written extra-hours reason — which the SSE teacher tier and the
  shared screen have always redacted. Leaving the floor at `reader` would render
  a shell around a request the service refuses, which is the same mistake as
  offering an affordance the backend would reject, one layer up.

  A `READER` or `WRITER` session now meets `RepartoRouteGuard`'s refusal on
  those four instead of a read-only page. **The teacher's own route is
  untouched:** *My view* reads `…/lan/me` and the projected screen reads
  `…/summary`, both still at the reader floor, so a participant keeps their own
  five figures, the free positions, whose turn it is and the aggregate balances.
  A host that overrode `REPARTO_ROUTE_ACCESS`, or that mounts these views behind
  its own gate, should re-check that gate against the service's floor.

- **Four more routes move to an administrator view floor** (remediation
  `W7.1`). `REPARTO_ROUTE_ACCESS` gives `planning`, `audit`, `versions` and
  `exports` `view: "admin"`, joining `W5.3`'s four. Where those four read the
  *live* department-head payload, these four read the same tier **after the
  fact**, and `reparto-docente-m8` now serves all of it to an administrator
  only:

  | Route | Read it is built on |
  | --- | --- |
  | `planning` | `GET …/teaching-plan/validations` — since `W5.1` every finding names the participant it is about and quotes their hours |
  | `audit` | `GET …/audit-events/` — the extra-hours event carries the head's written reason beside that participant's hours |
  | `versions` | `GET …/versions`, `GET …/compare-previous-year` and `GET …/versions/{left}/compare/{right}` — whole-process snapshots |
  | `exports` | `GET …/exports` — the inventory of artefacts built from all of it |

  A `READER` or `WRITER` session now meets `RepartoRouteGuard`'s refusal on
  these four instead of a read-only page. **A participant keeps their own
  view:** *My view* reads `…/lan/me` and the projected screen reads `…/summary`,
  both still at the reader floor — and `…/summary` is where the nameless
  readiness counts live, which is the question a participant actually asked of
  a validation report. A host that overrode `REPARTO_ROUTE_ACCESS`, or that
  mounts these views behind its own gate, should re-check that gate against the
  service's floor.

  `docs/host-integration.md`'s route table now prints the `view` floor
  correctly for all eight; it had still shown `reader` for `W5.3`'s four.

- **`REPARTO_ROLE_ORDER` is removed** from `@mano8/astro-reparto-m8/auth-adapter`
  in favour of `ORDERED_ROLES`, which runs **highest** privilege first (the
  removed constant ran lowest first). `hasMinimumRole` keeps its name but now
  takes two roles, matching the auth peer and the SDK; the session-shaped helper
  it replaced is `sessionHasMinimumRole(user, minimum)`.
- **The backend contract is now `reparto-docente-m8@2.0.0`.** The compatibility
  gate rejects any service answering an older contract, so a host must upgrade
  its `reparto-docente-m8` deployment to `2.0.0` **before** upgrading this
  plugin. The check fails closed at preflight rather than letting a page 404 at
  runtime, but the plugin is unusable against a `1.x` service.
- **The Classroom UI vocabulary is renamed to "teaching group"** (`S2-11`).
  Exported types, props, hook names and translation keys that spoke of a
  classroom now speak of a teaching group. A host that imported the old names
  will not compile until it renames them.
- **The required auth peer is `@mano8/astro-auth-m8` `^2.4.0`.** The previous
  `^2.0.0`/`^2.1.0`/`^2.2.0`/`^2.3.0` ranges are no longer accepted, in both
  `peerDependencies` and `devDependencies`. Two reasons stack and the floor is
  the higher. `2.3.0` is the release that coordinates the two token-refresh
  paths behind one single-flight guard; below it, a page mounting both paths
  against one expired token can issue two rotations, which `fa-auth-m8` reads as
  reuse and answers by revoking every session for the account. `2.4.0` is the
  release in which `@mano8/astro-auth-m8/authorization` becomes a **supported**
  import surface rather than an internal module this package happens to be able
  to reach. That one is load-bearing here and not merely prudent: `authAdapter.ts`
  re-exports `ORDERED_ROLES`, `hasMinimumRole`, `privilegeClaimsAreConsistent`
  and `hasSuperuserPrivileges` from that specifier, and
  `tests/authorization-mirror.test.ts` asserts they are the peer's own bindings
  by identity — so below `2.4.0` this package would be depending on a promise
  the peer had not yet made.
- **Obsolete assignment inputs were removed from the registry** (`§13.2`), and
  the reparto auth runtime imports were dropped in favour of the auth peer's
  adapter. Skins installed from the `1.0.0` registry must be reinstalled.
- **Five new process-scoped routes are generated** —
  `/reparto/processes/[processId]/{allocation,teaching-groups,group-subjects,settings,planning}`.
  A host that hard-codes its own route map must add them; `fa-ui-m8` already
  expects them and carries a self-retiring allowance until this release lands.

### Added

- **The contract table declares every operation the wrappers call, and a gate
  holds it there** (remediation `W7.2`). `REPARTO_CONTRACT_OPERATIONS` declared
  67 operations while `src/runtime/api/` called 115. The two teacher-profile
  claim operations `W1.4` added were the visible half — the plugin shipped
  `issueClaimCode` and `claim` wrappers against endpoints its own compatibility
  statement did not say the service serves — but whole resource groups had
  never been declared at all: `schools`, `academicYears`, `departments`,
  `classroomStages`, `teacherProfiles`, `subjects`, `teachingGroups` and
  `auditEvents`, plus the participant roster, the two feasibility reads, the
  matrix sync pair and the requirement list/get pair. The table is now all 115
  wrapper operations plus the SSE stream. **Existing entries keep their names,
  methods and paths**, so a host reading the table by key is unaffected; this
  is additive.

  `npm run verify:contract-operations` (new, and wired into CI) checks both
  directions: every declared operation appears in the service's published
  surface, and every `request({ method, path })` under `src/runtime/api/`
  appears in the table. The second direction is the one that had never been
  checked by anything, and it is the one the claim pair failed. The gate reads
  `contract/served-api-surface.json`, a tracked copy of
  `reparto-docente-m8/docs/served-api-surface.json` refreshed by
  `npm run refresh:served-surface` — vendored rather than read across
  repositories so the gate runs from a bare `npm ci` of this package alone,
  and refreshed by a deliberate act with a reviewable diff, the same rule the
  service applies to producing the artifact.

  The `response` column names the **service's** response model, not this
  package's local type for it. The two differ on the three feasibility reads,
  where the client models `FeasibilityWitnessPublic` as
  `FeasibilityWitnessReport`; the existing witness entry already had this
  right, and the two newly declared reads follow it with
  `FeasibilityEvaluationPublic` and `FeasibilityDiagnosticsPublic`. The gate
  compares method and path only — the published surface artifact records no
  response models, so that column stays reviewed rather than checked.

- **The shared screen and the control room show balanced/pending/overloaded
  participant counts** (remediation `W1.6`). `ProcessSummary` gains
  `balanced_participant_count`, `pending_participant_count` and
  `overloaded_participant_count`, computed by the service from the same
  per-participant `state` the head's dashboard already reads — nameless
  aggregates, so they are safe on the projected `SharedScreenWorkspace`, which
  now renders all three in a new "Participants" panel. `MeetingControlWorkspace`
  drops its local `participants.filter((p) => p.is_overloaded).length` in favor
  of the shared `overloaded_participant_count` field, so the count can no longer
  disagree with the service's own arithmetic over the same rows.
  `summarizeProcessDashboard` computes the three counts from the dashboard's
  own participant rows for a view that already holds a `ProcessDashboard` and
  must not make a second round trip to `/summary`.

- **A teacher claims their own profile with a code** (remediation `W1.4`).
  The roster's *Link user* linked `currentUserId`, so a head pressing it on a
  colleague's row linked **themselves**, and *My view* answered a teacher with
  no linkage by rendering the service's 404 string and stopping there. Neither
  could be fixed by looking a user id up: `fa-auth-m8` owns the accounts
  directory and restricts it to superusers by its own design. So the direction
  is reversed. The roster row of an unlinked profile now offers **Issue claim
  code**, which mints a single-use, expiring code and shows it once in a
  copyable dialog — the service stores only its hash, so a lost code is
  reissued, never read back. *My view* offers **Claim my profile** in place of
  the dead end: a form carrying the code and nothing else, because the account
  it binds is the signed-in one, read from the token by the service. New
  `teacherProfiles.issueClaimCode` / `teacherProfiles.claim` wrappers,
  `useIssueRepartoTeacherProfileClaimCode` / `useClaimRepartoTeacherProfile`
  hooks (the claim invalidates the whole reparto prefix, since it is the moment
  every process-scoped teacher projection starts resolving), and
  `TeacherProfileClaimSchema` / `TeacherProfileClaimCodeSchema`.

- **The turn controls are now gated on an open meeting session**
  (remediation `W1.3`). `buildMeetingControlState` derived every control's
  `disabled` state from `plan_status`, `readiness` and `current_turn` only, so
  with no meeting session open `initialize-turns` rendered enabled — the
  "offered and then refused" behaviour its own docstring exists to prevent. It
  now takes a `sessionOpen` flag and gains a `no_meeting_session` blocked
  reason that closes all five actions when none is open;
  `MeetingControlWorkspace` derives the flag from its `sessionControls`
  session, the same "latest known session" reading the turn hook already uses,
  so the session panel from `W1.2` and the turn row it gates never disagree.
- **The five meeting turn controls are wired to the selection-turn API**
  (remediation `W1.1`). The buttons in `MeetingControlWorkspace` rendered with a
  label, a `data-reparto-action` and a `disabled` flag but **no `onClick`**,
  while `src/runtime/api/selectionTurns.ts` had been complete since the
  three-stage adaptation — so the live meeting could be watched from the
  interface and not run from it. New `useSelectionTurns(processId,
  meetingSessionId)` in `/react` bundles the turn order with one mutation per
  action (`useInitializeRepartoTurns`, `useStartRepartoTurn`,
  `useCompleteRepartoTurn`, `useSkipRepartoTurn`, `useOverrideRepartoTurn`,
  each also exported on its own), and every one invalidates the turn order and
  the assignment projections a turn moves. The workspaces take the bound API as
  an optional prop — `turnControls` on `MeetingControlWorkspace`,
  `choiceControls` on `TeacherLanWorkspace` — so they still render without a
  query client and stay inert rather than crashing when a host has not wired
  them. The starter routes wire both.
- **Every `data-disabled-reason` is now a visible hint.** The turn controls
  carried the reason code as an attribute only, which told the e2e suite why a
  control was shut and told the head nothing; each closed control now states its
  reason beside itself, and `initialize`/`start`/`complete`/`skip`/`override`
  render the service's own refusal instead of failing as a silent no-op.
- **The teacher can pick, take and pass.** The LAN panel's position list was
  read-only, so *Take this position* sat above a selection nothing could make;
  the rows are now selectable (`data-reparto-action="select-slot"`), *Take this
  position* posts the direct choice, and *Pass* skips the caller's **own** turn
  with an audited reason — defaulted rather than required, so passing a turn
  that is genuinely theirs is never blocked by an empty field. Skipping or
  overriding somebody *else's* turn stays closed until the head types one.
- **The three-stage workflow** (`13.2a`): teaching-plan creation and its unlock
  path, the group-subject matrix on its own route, the process settings form and
  reopen control, and a setup checklist rewritten to the three stages.
- **Role-gated routing** (`§21.8`). Every `§8.1` route is gated by its required
  minimum role, view mode is derived from the signed-in role, and per-role view
  visibility is proven per record and on the wire.
- **Feasibility and planning diagnostics** (`§20.20`): the infeasibility
  diagnostics panel, the out-of-sync activity panel with feasibility SSE,
  witness-safe assignment choice UI, and feasibility surfaced on the dashboard
  as its own invariant.
- **Every React island root is wrapped in an error boundary** (`A-C3`). A throw
  inside a view renders the canonical `astro-ui-m8` error state instead of
  tearing the island down and leaving a blank region on the host page.
- **Dev-only `/_preview` gallery** (`A-C2`). `npm run preview:dev` mounts every
  shipped island against an in-memory stand-in for `reparto-docente-m8`; only
  `fetch` is replaced, so the views, hooks, API wrappers and Zod schemas are the
  shipped ones. Not part of the published tarball.
- Planning artifacts separated from the final export (`§13.2`), the `§10.3`
  comparison dimensions, the meeting control room (closing `RBAC-07`), and
  multi-assignment undo under one shared reason.

### Changed

- **A linked roster row offers *Unlink*, never a link** (remediation `W1.4`).
  *Link user* used to appear on any row not linked to the caller — including a
  colleague's linked row, where pressing it took that colleague's participation
  away. Which control a row offers now follows the row's linkage rather than
  whose it is: linked rows unlink, unlinked rows issue a claim code. *Link to
  me* survives beside the latter, renamed from *Link user* to the only thing it
  has ever done.
- **`is_superuser` no longer grants anything on its own** (remediation `W6.1`).
  `authAdapter.ts` used to read `is_superuser: true` as `superadmin` whatever
  the role said, which gave the department-head surface to a session the service
  refuses outright: `reparto-docente-m8` decides from the role alone
  (`AUTH-INV-01`) and `auth_sdk_m8`'s `UserModel` will not validate a token whose
  `role` and `is_superuser` disagree. The two claims must now agree, and the role
  decides — matching both the service and `@mano8/astro-auth-m8`, which read it
  this way already.
- **The role hierarchy is imported, not re-implemented** (`RBAC-06`,
  remediation `W7.7`). `authAdapter.ts` re-exports `ORDERED_ROLES`,
  `hasMinimumRole`, `privilegeClaimsAreConsistent` and `hasSuperuserPrivileges`
  straight from `@mano8/astro-auth-m8/authorization` — the TypeScript mirror of
  `auth_sdk_m8/authorization.py` — under the same names, so the package surface
  is unchanged and the fleet now states its hierarchy exactly once.
  `W6.1` had to land this as a *copy* pinned by an exhaustive agreement test,
  because the fleet's `no-cross-plugin-import` gate (`C12`) refused the import;
  the fleet-wide decision behind `W7.7` widened that gate for this one exact
  specifier, and a new `authorization-purity` gate keeps the exemption honest by
  walking the module's import closure and failing on React, on any bare
  dependency but `zod`, or on any runtime global. Nothing else in
  `@mano8/astro-auth-m8` is importable. `tests/authorization-mirror.test.ts`
  now asserts these *are* the peer's own bindings by identity, so a re-fork
  fails the build where a behavioural comparison would have passed.
- **Every planning panel carries its own `admin` write floor** (`W6.3`, §21.5).
  The six connected panels — main materialization, activity sync, secondary
  activities, plan lock/requirement generation, feasibility diagnostics and
  allocation reconciliation — were exported individually while their gate lived
  in `RepartoPlanningView`, so a host composing its own planning page got an
  ungated mutation surface. Each now renders nothing below the floor, and mounts
  none of its queries there either. `PlanningPanelGate` is exported for a host
  gating a panel of its own.
- **`@mano8/astro-ui-m8` raised to `^1.5.0`** — the version this release was
  actually built and gated against, rather than a wider inherited range.
- **A sibling service's `/meta` is rejected by contract name** (`A36`), so a
  `prompt-engine-m8` or `media-service-m8` deployment answering on the reparto
  base URL is refused instead of being read as a version mismatch.
- **The nested `/meta` contract shape is read correctly** (`A35`). The gate
  accepts the `{ name, version, range }` object `reparto-docente-m8` actually
  serves, alongside the legacy flat string.
- The teacher choice is gated on the session's selection mode (`13.6`), and a
  cold-start session is recovered rather than waited on forever.
- Activities and cells are retired rather than deleted (`13.2a` `S2-08`/`S2-09`).
- CI adopts the ESLint 10 flat config, typechecks the registry skins, normalizes
  CRLF when inlining, and runs the fleet alignment gates (`C12`).
