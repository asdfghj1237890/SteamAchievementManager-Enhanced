# Automated testing

The modern React + Tauri application is protected by five complementary
layers. All JavaScript commands use dependencies installed from
`package-lock.json`.

| Layer | Command | Coverage |
|---|---|---|
| Static checks | `npm run typecheck`, `npm run lint` | `tsc -b`, and oxlint with `react-hooks/rules-of-hooks` + `react-hooks/exhaustive-deps` as errors (the mechanical guard for `useMemo`/`useCallback` dependency lists) |
| Unit and state logic | `npm test` | Achievement rules, merging, caches, versioning, virtualization, themes, `MockSource`, and the completion-batch filter |
| Provider, component, and IPC integration | `npm test` | `AppProvider` driven through `renderHook` with a recording fake source (completion batching, silent-reload TTL, save diff, partial-save merge), a full React journey with Testing Library, render-count guards for the memoized hot paths, and the renderer-to-Tauri command contract |
| Browser UI, smoke, accessibility | `npm run test:e2e` | Chromium, Firefox, WebKit; route smoke, edit/save journeys, runtime errors, persistence, and axe WCAG A/AA |
| Native and Rust | commands below | Both Rust crates (pure rules plus file-only paths against synthetic Steam cache fixtures), clippy, a real Tauri debug build, and headless worker dispatch |

## One-time setup

```bash
cd web
npm ci
npm exec -- playwright install chromium firefox webkit
```

CI uses `npm exec -- playwright install --with-deps <browser>`, so browser
revisions come from the lockfile-pinned Playwright CLI rather than a floating
global install.

## Fast local loop

```bash
npm run typecheck
npm run lint
npm test
npm run test:coverage
npm run build
```

`npm run lint` runs oxlint (`.oxlintrc.json`) with warnings denied. It exists
for the two React Hooks rules; `react/refs` and `react/set-state-in-effect` are
switched off on purpose because they flag patterns this codebase uses
deliberately and documents inline (the latest-value refs in `AppContext`, the
reset-during-render in `Cover`, the metrics sync in `useVirtualScroll`).
ESLint was not an option: `typescript-eslint` does not support the TypeScript 7
compiler this project builds with.

`npm run test:coverage` measures everything under `src/` (components included)
with no allowlist to maintain — only tests, scaffolding, the entry point,
type-only files, the locale dictionaries, bundled demo data, the mocked data
seam, and the two Tauri-only shims are excluded. Two thresholds apply: a floor
of 70% statements, functions, and lines plus 60% branches over the whole tree,
and the stricter 85% / 70% bar over `src/{data,lib,state}/**/*.ts`. Use
`npm run test:watch` while developing. Generated reports under `coverage/`,
`test-results/`, and `playwright-report/` are ignored by Git.

On a supported Windows or macOS development host, `npm run test:all` runs the
complete web, browser, Rust, clippy, Tauri build, and native smoke sequence.

## UI, smoke, and accessibility

```bash
npm run test:e2e:smoke # quick Chromium route smoke
npm run test:a11y      # quick Chromium WCAG scan
npm run test:perf      # quick Chromium scale check (2,000-game synthetic library)
npm run test:e2e       # complete Chromium + Firefox + WebKit suite
```

Every browser test starts with deterministic English/dark-theme settings and
the web-only `MockSource`; it never reads or writes the user's Steam account.
The shared fixture fails on uncaught page exceptions or `console.error`.
Failures retain a trace, screenshot, and video; CI uploads those diagnostics for
seven days.

`e2e/flows.spec.ts` covers the user-visible flows beyond the core journey:
add-by-App-ID (inline validation, a known id, an unknown id's provisional row
and error pane), bulk unlock behind its confirmation, the player-category
filter (the demo source ships a few categories), cards/list switching with
every sort order, and reset-all-stats behind its confirmation.

`e2e/perf.spec.ts` (`@perf`) drives the app at real-library scale: the web
build with `?mock=large` swaps the 16-game demo for a synthetic 2,000-game,
500-achievement library (`src/data/mockScale.ts`, deterministic, generated per
game on first load). It asserts behaviour only — search, open, filter, toggle,
statistics — and lets Playwright's expect timeout act as the budget, so a
non-virtualized list or an O(n)-per-keystroke regression fails it without any
stopwatch flakiness. Open `http://127.0.0.1:5173/?mock=large` on a dev server
to profile by hand at that scale.

## Rust and native shell

```bash
cargo fmt --manifest-path steam-core/Cargo.toml --all -- --check
cargo fmt --manifest-path src-tauri/Cargo.toml --all -- --check
cargo test --locked --manifest-path steam-core/Cargo.toml --all-targets --all-features
cargo clippy --locked --manifest-path steam-core/Cargo.toml --all-targets --all-features -- -D warnings
cargo test --locked --manifest-path src-tauri/Cargo.toml --workspace --all-targets --all-features
cargo clippy --locked --manifest-path src-tauri/Cargo.toml --workspace --all-targets --all-features -- -D warnings

npm run tauri -- build --debug --no-bundle --ci -- --locked
npm run smoke:native
```

The native smoke executes the built application with an intentionally unknown
worker mode. This proves the packaged entrypoint and worker dispatch run, then
exits before connecting to Steam.

`cargo test` in `steam-core` covers two kinds of code without a Steam install:
pure rules (write permissions, stat validation, KeyValues depth guard, app-list
parsing, call-result handles) and the file-only paths. For the latter the test
support module writes synthetic Steam cache files — `UserGameStatsSchema_*.bin`,
`UserGameStats_*.bin`, `sharedconfig.vdf`, the Collections cloud-storage JSON —
into a throwaway root under the OS temp dir and runs the real readers against
them: schema-derived permissions and stat definitions, completion counting and
account selection, the parallel completion scan, and category merging. Only
the FFI paths that need a live `steamclient` (reads, writes, ownership) remain
outside automated tests.

## CI matrix

`.github/workflows/test.yml` runs on pull requests, pushes to `master`, manual
dispatch, and as a required release gate:

- Ubuntu: typecheck, lint, coverage, production web build, and `npm audit`.
- Ubuntu: one isolated job per Chromium, Firefox, and WebKit UI suite. The
  browser build is cached per Playwright version (`actions/cache`), so a run
  only reinstalls the OS packages unless the pinned Playwright changes.
- Windows and macOS: formatting, tests, and Clippy for both Rust crates, Tauri debug build,
  and native smoke.
- Ubuntu: both Cargo lockfiles audited with pinned `cargo-audit` 0.22.2.

All third-party GitHub Actions use immutable commit SHAs and all test jobs have
read-only repository permissions.

Rust dependency warnings are denied in CI. Advisory exceptions are listed
individually in `.cargo/audit.toml`, and each excepted crate must be one that
Cargo records in the cross-platform lockfile but never compiles into a Windows or
macOS build (today only chrono, an inactive optional dependency of
`serde_with`). `scripts/verify-audit-exceptions.mjs` fails CI if one of them
ever becomes reachable from either target graph; keep its `EXCLUDED_CRATES` in
step with the ignore list.

## Releases and updates

A tag `vX.Y.Z` (or a manual dispatch) runs `.github/workflows/release.yml`: the
full test matrix, a tag-vs-version check, then one build per platform and a
single publish step. Every release carries:

| Asset | Purpose |
|---|---|
| `…-windows-x64-setup.exe` + `.sig` | NSIS installer (per-user, no admin) — what the in-app updater installs on Windows |
| `…-windows-x64.exe` | Portable single executable; cannot update itself (the app shows the download link instead) |
| `…-macos-arm64.dmg` | Manual macOS install |
| `…-macos-arm64.app.tar.gz` + `.sig` | What the in-app updater installs on macOS |
| `latest.json` | Updater manifest: version, per-platform package URL and minisign signature |
| `SHA256SUMS.txt` | SHA-256 of every asset above, for verifying a manual download |

**The .dmg install window.** Its layout (background, icon positions) comes from
`bundle.macOS.dmg` in `tauri.conf.json` and is applied by a Finder AppleScript
that Tauri skips under `CI=true`; the release job sets
`TAURI_BUNDLER_DMG_IGNORE_CI=true` and then fails if the mounted image has no
Finder layout. The background is `src-tauri/dmg/background.svg`, rendered to a
1x + 2x `background.tiff` by `node scripts/dmg-background.mjs` (macOS). Keep it
light: over a background picture Finder draws the icon labels in black, even in
Dark Mode.

**How the in-app update is protected.** `tauri-plugin-updater` fetches
`releases/latest/download/latest.json` from the fixed endpoint in
`tauri.conf.json`, downloads the package for the running platform, and verifies
its minisign signature against the public key compiled into the app
(`plugins.updater.pubkey`) before anything is installed. A package that does not
verify is refused. The plain version check (`latest_version`) reads only the
manifest's `version`, so a portable copy is still told about new releases.
`latest.json` on `master` is kept in step by the `bump-latest-json` job for
installs older than 1.4 that still read it there.

**Where the manifest comes from.** Both jobs call `scripts/release-manifest.mjs`
(Node built-ins only): `build` writes the release's `latest.json`, which the
release job then checks with `jq -e` for the right version and both platforms'
URL and signature, and `check-version` prints `write` or `refuse` so the
`master` pointer never moves backwards. Its tests live in
`src/__tests__/releaseManifest.test.ts`. Change the manifest shape there, not in
the workflow; the output was checked byte-for-byte against the published v1.4.1
`latest.json`.

**Signing key.** The private key never enters the repository. It lives with the
maintainer (generated with `npm exec -- tauri signer generate -w <path>`) and in
two repository secrets that the build jobs require:

| Secret | Value |
|---|---|
| `TAURI_SIGNING_PRIVATE_KEY` | Contents of the private key file |
| `TAURI_SIGNING_PRIVATE_KEY_PASSWORD` | Its password |

A release build fails early with a clear error if the key is missing; it is
never silently skipped. Rotating the key means generating a new pair, replacing
`plugins.updater.pubkey`, updating both secrets, and shipping one release that
users install manually (an app only trusts the key it was built with).

**Trying the pipeline locally** (Windows, produces the signed installer under
`src-tauri/target/release/bundle/nsis/`):

```bash
# The bundler reads the key *contents* from TAURI_SIGNING_PRIVATE_KEY (a
# TAURI_SIGNING_PRIVATE_KEY_PATH variable is not honoured by `tauri build`).
export TAURI_SIGNING_PRIVATE_KEY="$(cat "$HOME/.tauri/sam-enhanced-updater.key")"
export TAURI_SIGNING_PRIVATE_KEY_PASSWORD="$(cat "$HOME/.tauri/sam-enhanced-updater.key.password")"
npm run tauri -- build --bundles nsis
```

Debug builds and the native smoke use `--no-bundle`, which skips bundling and
therefore signing, so `npm run test:native` needs no key.

**Manual checks around a release.** Two things no automated layer reaches: the
native window (Vitest and Playwright run in a browser, and the native smoke
never opens one) and a real update, which needs a published release signed
with the real key.

- *Native window, before tagging.* Do this whenever a release moves Tauri, tao
  or wry. On Windows the main window has no system frame (`decorations: false`,
  drawn by `TitleBar`), so moving, resizing and snapping all go through tao's
  undecorated-window code. Run `npm run tauri -- dev` next to the previous
  release and check that both behave the same:
  - the window appears without a white flash;
  - dragging the title bar moves it, and a double-click maximizes and restores;
  - every edge and corner resizes, down to the 900×600 minimum;
  - snapping to screen edges and corners, and `Win`+arrow keys, work;
  - minimize, maximize/restore and close work, and a maximized window stays
    inside the work area (it covers neither the taskbar nor the screen edge);
  - moving between monitors with different scaling (for example 100% and 150%)
    keeps text sharp and the size sensible;
  - with an unsaved edit, closing asks first (choose not to close; nothing is
    written to Steam unless you save).
- *In-app update, after publishing.* Do this whenever a release changes the
  update path (the updater plugin, the Tauri CLI that signs, the NSIS template,
  or the key). It is worth doing for any release. Keep the previous version
  installed from its `-setup.exe` (a portable copy only offers the download
  link) and, on a Mac, from its `.dmg`. Then:
  1. Search the release job's log for a warning that the signing key does not
     match `plugins.updater.pubkey`. The CLI only warns, but every installed
     app would then refuse the update.
  2. Open the old version. It shows "New version … available"; choose
     **Update now**.
  3. "Downloading update…" and "Installing update…" appear, the passive NSIS
     installer closes the running app by itself, and the app restarts as the
     new version with its settings (theme, language, sidebar width) intact.
  4. On macOS, the `.app` is replaced and restarts as the new version.

  If it fails, note the "Update failed: …" text. Users can still install the
  new version by hand from the release page.

## Steam safety boundary

CI deliberately does not perform live Steam writes: achievement/stat changes
are irreversible and hosted runners have no authenticated Steam client. The
renderer write journey uses `MockSource`, the Tauri IPC payload is
contract-tested, and Rust permission/write rules are unit-tested.

Live read-only integration remains opt-in on a machine with Steam running. The
`live_*` tests in `steam-core` are `#[ignore]`d and additionally gated on an
environment variable, so neither `cargo test` nor CI ever touches the client:

```bash
cd steam-core
SAM_LIVE_STEAM=1 cargo test --release -- --ignored live_ --nocapture       # bash
$env:SAM_LIVE_STEAM=1; cargo test --release -- --ignored live_ --nocapture # PowerShell
```

They time the ownership scan, the whole-library completion scan, and one
per-game read (`SAM_LIVE_APP_ID`, default 480 = Spacewar, which every account
owns). The per-game read puts the account "in" that app on Steam for a moment,
exactly as opening it in the app does. The older probes still work too:

```bash
cargo run --manifest-path steam-core/Cargo.toml --bin probe -- <appId>
cargo run --manifest-path steam-core/Cargo.toml --bin read-game -- <appId>
```

Automated tests must never add a real-account write smoke test.

## Adding coverage

- Pure rules and reducers: colocate `*.test.ts` under `src/`.
- Provider behaviour (effects, loaders, save flow): extend
  `src/state/__tests__/AppContext.test.tsx`; its `FakeSource` records every
  call and can hold a save open, so assertions are about what was requested,
  not about timing.
- Memoization on a hot path: add a case to `src/__tests__/renderCounts.test.tsx`.
  It counts renders by wrapping a helper the component calls once per render,
  which is deterministic — never assert on durations.
- React journeys: add a focused case to `src/__tests__/App.ui.test.tsx` using
  its `renderApp(hash)` helper — deep-link straight to the screen under test
  rather than extending one long journey, so a failure names the flow.
- Renderer/Tauri changes: update `tauriSource.test.ts` to lock command names,
  argument validation, payload shape, and response mapping.
- User-visible flows: add a Playwright scenario under `e2e/`; tag startup
  critical cases with `@smoke` and accessibility scans with `@a11y`.
- Rust/Steam parsing changes: add deterministic tests that do not require an
  installed or authenticated Steam client. For anything that reads Steam's
  cache files, build the fixture with `test_support` (`kv_bytes`,
  `schema_bytes`, `user_stats_bytes`) and point the reader at a temp root, as
  the `imp::tests` module does.
