# AGENTS.md

Boop is a macOS (AppKit, Swift 5) scratchpad app. It runs user-picked JavaScript "scripts" on the editor text through JavaScriptCore.

## Build and test

- The Xcode project is at `Boop/Boop.xcodeproj`, not at the repo root. There is no SPM `Package.swift`, Makefile, linter, or CI config in the repo. The README badge links to Bitrise, which is configured outside the repo.
- `xcodebuild` needs a full Xcode install. Command Line Tools alone are not enough (`xcode-select -p` must point into `Xcode.app`).
- Build: `xcodebuild -project Boop/Boop.xcodeproj -scheme Boop -configuration Debug build`
- Test: `xcodebuild test -project Boop/Boop.xcodeproj -scheme Boop`
- Single test: add `-only-testing:BoopTests/ScriptManagerTests/testManager`
- `BoopTests` is hosted in `Boop.app` (`TEST_HOST`). `ScriptManager()` loads the bundled scripts, so tests run against the real `scripts` resource folder.
- `Boop` is the only shared scheme. Targets: `Boop` (GitHub build), `Boop (App Store)` (uses `BoopRelease.entitlements` and hardened runtime), and `BoopTests`.
- `BoopTests` does not use `@testable import`. It compiles some app sources directly (the `Script*`, `ScriptManager`, `StatusView`, `UpdateTextField`, and `Colors` files).
- If you add a Swift file, add it to both app targets in `project.pbxproj`. If a file used by tests needs the new file, also add the new file to `BoopTests`.
- Dependencies are SPM forks pinned in `Boop/Boop.xcodeproj/project.xcworkspace/xcshareddata/swiftpm/Package.resolved`: `rsniezynski/savannakit` (on branch `main`; provides the editor `SyntaxTextView`) and `IvanMathy/fuse-swift` (fuzzy search). Do not change them to the upstream packages.
- Editor typing behavior (auto-closing brackets and quotes, tab, the line-number ruler) lives in SavannaKit, not in Boop. Change it in the fork (local clone: `~/dev/savannakit`), push its `main`, then update the `savannakit` revision in `Package.resolved`. Its `InnerTextView` is `final` and internal, so Boop cannot override it.
- Deployment target is macOS 10.14. Guard newer APIs with `#available`.

## Script system (most changes happen here)

- Built-in scripts are in `Boop/Boop/scripts/`. This is an Xcode **folder reference**, so new `.js` files there are bundled automatically and need no `project.pbxproj` edit. The `.gitattributes` file marks them as linguist-vendored.
- The top-level `Scripts/` folder holds community scripts. These are **not** bundled with the app. Users install them by hand.
- Shared modules are in `Boop/Boop/scripts/lib/`. Scripts load them with `require('@boop/<name>')`. Built-in scripts can only require `@boop/` modules. User scripts can also load modules by a path relative to the user's scripts folder. `require` is a custom wrapper in `Script+Require.swift`. It is not CommonJS/ES modules.
- Script file format (see `Boop/Documentation/CustomScripts.md`):
  - The file must start with a `/** { ...JSON... } **/` header that contains `api` (1), `name`, `description`, `author`, `icon`, `tags`, and optionally `bias`. `ScriptManager` parses the header with `JSONSerialization`. If parsing fails, the script is skipped and only `print("Unable to load")` runs, with no message in the UI.
  - The file must have a top-level `function main(state)`. `state` is a `ScriptExecution` (`text`, `fullText`, `selection`, `insert()`, `postInfo()`, `postError()`). Do not keep a reference to `state` after `main` returns.
  - `icon` must be the name of an asset in `Boop/Boop/Assets.xcassets/Icons/`, or an SF Symbol on macOS 11+.
- Runtime limits: plain JavaScriptCore, with no `window`, `process`, DOM, or Node APIs. `console` exists only in debug builds and throws an error in release builds, so do not leave `console` calls in scripts. Each script's `JSContext` stays alive for the whole app session, so keep scripts small and do not bundle large libraries.
- If there are several selections, `main` runs once for each selection. Reading or writing `fullText` stops that loop.
- To add a function to the JS API, change both `ScriptExecutionJSExport` (the `@objc` protocol) and `ScriptExecution`, and then update `CustomScripts.md`.

## Docs

- The user docs are `Boop/Documentation/*.md` (custom scripts, modules, debugging, converting node modules). Update them when script-facing behavior changes.
- `DOING.md` lists the roadmap. File load/save and tabs/multiple windows are explicitly **not planned**. Do not add them.
