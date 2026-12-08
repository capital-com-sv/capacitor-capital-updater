# Fork provenance

Vendored from https://github.com/Cap-go/capacitor-updater at tag `8.51.24`.

Licence: MPL-2.0 (see `LICENSE`, carried verbatim). MPL is file-level copyleft — modified
files stay MPL-2.0.

This tag already contains the ASA-3257 security fix upstream
([PR #917](https://github.com/Cap-go/capacitor-updater/pull/917) — reject updates missing a
valid `sessionKey` when a `publicKey` is set, `CryptoCipher.isValidSessionKey()`, and a
mandatory bundle checksum), so the native code needs no security backport and is taken
verbatim: `CapgoUpdater`, `CryptoCipher` and `DownloadService` are byte-identical to the tag on
both platforms, and so is the iOS `CapacitorUpdaterPlugin` (the Android one carries the startup
change listed below).

Every retained upstream file is byte-identical to that tag except:

| File | Divergence |
| --- | --- |
| `package.json` | `name` is `@capacitor-capital/updater`; `build`/`clean` use this repo's toolchain (upstream needs `bun`, `rimraf` and `@capacitor/docgen`, none of which are available here); `devDependencies` emptied so pnpm does not install upstream's toolchain into the monorepo; linter scripts (`lint`/`fmt`/`eslint`/`prettier`/`swiftlint`) and linter config keys (`prettier`/`swiftlint`) dropped — plugin package.jsons here carry no linters |
| `android/build.gradle` | Uses the `com.capital.capacitor.gradle.plugin` convention like every sibling plugin; upstream's own dependency lines and versions are preserved (upstream `8.51.24` dropped `guava`, moved `okhttp` to the `okhttpVersion` property and bumped `robolectric` to `4.17`) |
| `android/settings.gradle` | Sibling standalone form; upstream hardcodes `../node_modules/@capacitor/android/capacitor`, which does not resolve under pnpm's hoisted layout |
| `Package.swift` | SPM package and product renamed to `CapacitorCapitalUpdater` — Capacitor derives the expected product name from the npm package name, so `@capacitor-capital/updater` must expose `CapacitorCapitalUpdater` or `xcodebuild -resolvePackageDependencies` fails. The **target** stays `CapacitorUpdaterPlugin`, which is what preserves the native identity. Also pins `capacitor-swift-pm` to `exact: "8.5.2"` to match sibling plugins and avoid a split SPM resolution |
| `android/src/main/java/ee/forgr/capacitor_updater/DelayUpdateUtils.java` | Four enum switch labels unqualified; CI's javac rejects `case DelayUntilNext.background:` |
| `android/src/main/java/ee/forgr/capacitor_updater/CapacitorUpdaterPlugin.java` | Reads the Capacitor config from `bridge.getConfig()` instead of `CapConfig.loadDefault()`, which re-read and re-parsed `capacitor.config.json` from assets on the main thread in `load()` (cold start) and in every `_isAutoUpdateEnabled()` call (each foreground/background transition). |
| `android/gradle/wrapper/gradle-wrapper.properties` | `distributionUrl` set to `gradle-9.7.1-bin.zip` to match every sibling plugin and the app (upstream ships `8.14.5-all`) |

Not carried from the tag: `example-app/`, `scripts/`, `assets/`, `native-contract-tests/README.md`
(only its `core.json` and `crypto-rsa.json` fixtures are kept, for the native unit tests),
`bun.lock`, `jsr.json`, `renovate.json`, `eslint.config.js`, `.sonarcloud.properties`,
`CapgoCapacitorUpdater.podspec` (iOS here uses SPM), `api.md`,
`android/src/androidTest/java/com/getcapacitor/android/ExampleInstrumentedTest.java`
(Capacitor template boilerplate, asserts nothing about the plugin),
`ios/.gitignore` (every entry is already covered by the root `.gitignore`),
`CHANGELOG.md`, `AGENTS.md`, `SECURITY.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, and the
`.github/`, `.cursor/`, `.vscode/`, `.maestro/` tooling directories. Also absent:
`android/.project`, which the repo's global `.gitignore` rule for `.project` excludes — no
sibling plugin commits one either.

`FORK.md` and `project.json` are ours, not upstream's.

Upgrading: copy the new tag over this directory, then re-apply the divergences above.
