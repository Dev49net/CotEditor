# CotEditor fork notes

This is a fork of [coteditor/CotEditor](https://github.com/coteditor/CotEditor) with extra features.
The upstream README is in `README.md`.

## Fork changes

- **Esc can be assigned as a shortcut** (upstream declined: coteditor/CotEditor#2209).
  Pressing Esc in the Shortcuts settings field now records it instead of cancelling.
  Click elsewhere to cancel recording.
  - AppKit never triggers menu items for a bare Esc, so `AppDelegate` installs a local key-down
    monitor that performs the menu item bound to Esc. It acts only when the main text editor is
    focused (not in Find & Replace, Settings, sheets, or with multiple cursors).
  - Esc is stored in `Shortcuts.plist` as `\033` (raw control characters are invalid in XML plists).
  - Typical use: bind Esc to **File > Close**. A menu item holds one shortcut, so `⌘W` then no longer
    closes windows; re-add it manually if you need both.
  - Tests: `escapeAlone`, `escapeKeySpecRoundTrip` in `Packages/MacUI/Tests/ShortcutTests`.
- **"Quit after the last window is closed" setting** (Settings > General, default on = upstream-like
  behavior of quitting). Turn it off to keep CotEditor running in the background so files open faster.
  Key: `quitsAfterLastWindowClosed`.
- **Hide after the last window closes** (when the setting above is off): `AppDelegate` calls
  `NSApp.hide(nil)` so keyboard focus returns to the previous app (e.g. a file manager) instead of
  staying in CotEditor.
- **Faster startup / file open**:
  - The rmate server and iCloud settings sync are no longer started at launch
    (so Settings > Integration > remote editing is inert).
  - The What's New check at launch was removed.
  - Window open animation is disabled (`animationBehavior = .none` in `DocumentWindowController`).
  - Profiling showed app-controlled launch cost is small (~60-100 ms of ~390 ms); keeping the app
    resident (the setting above) is the main speedup.
- **Links open only with ⌘-click** (`EditorTextView.clicked(onLink:at:)`). A plain click on a detected
  URL just places the cursor there, and the pointing-hand cursor is no longer shown over links.
  ⌘-click on a link opens it and does *not* add a multi-cursor insertion point (⌘-click elsewhere still does).
- **Inconsistent line endings alert is off by default** (`suppressesInconsistentLineEndingAlert` defaults to
  `true`). Re-enable it under Settings > General > Warnings.
- **Bundle ID** `net.dev49.CotEditor`, and permanent ad-hoc signing (see below).
- The checkbox label is English only (not localized).

## Build

The first build downloads ~20 tree-sitter packages and compiles everything (several minutes). Later builds are fast.

### Ad-hoc signing (no Apple developer account needed)

This fork permanently enables ad-hoc signing: `Configurations/CodeSigning.xcconfig` has
`#include "CodeSigning-AdHoc.xcconfig"` uncommented. Nothing to set up. If an upstream merge
conflicts on that file, keep the uncommented include line.

### Build and run

Build output goes to `build.noindex/` (the `.noindex` suffix keeps Spotlight/Launchpad from listing
a second CotEditor).

```sh
xcodebuild build -project CotEditor.xcodeproj -scheme CotEditor -configuration Debug \
  -derivedDataPath build.noindex/DerivedData -skipPackagePluginValidation -skipMacroValidation

open build.noindex/DerivedData/Build/Products/Debug/CotEditor.app
```

Or just open `CotEditor.xcodeproj` in Xcode and press Run.

## Install the fork (replacing the App Store version)

The fork uses its own bundle ID, `net.dev49.CotEditor` (one line in `CotEditor.xcodeproj/project.xcproj`),
so the App Store can never match or update it. Upstream merges only conflict if upstream touches that line.
Settings are stored per bundle ID: the fork starts with fresh settings. To carry old ones over, export
them from the old app (Settings window, `⌘,` > General > "Settings import & export" > Export…) and import
them in the fork the same way (Import…). The import button is in the Settings window, not the File menu.

1. Build Release:
   ```sh
   xcodebuild build -project CotEditor.xcodeproj -scheme CotEditor -configuration Release \
     -derivedDataPath build.noindex/DerivedData -skipPackagePluginValidation -skipMacroValidation
   ```
2. Quit and remove the App Store CotEditor (Trash it; optionally also delete
   `~/Library/Containers/com.coteditor.CotEditor` to wipe its settings).
3. Install the fork:
   ```sh
   cp -R build.noindex/DerivedData/Build/Products/Release/CotEditor.app /Applications/
   xattr -dr com.apple.quarantine /Applications/CotEditor.app
   ```
4. Verify: `defaults read /Applications/CotEditor.app/Contents/Info CFBundleIdentifier` prints
   `net.dev49.CotEditor`, and there is no `Contents/_MASReceipt`.

Note: file associations and "Open With" may still point at the old app; re-pick CotEditor once
(Finder > Get Info > Open with > Change All).

To update later: merge upstream (below), rebuild Release, repeat step 3.

## Test

Fast, package-only tests (e.g. the Shortcut package):

```sh
cd Packages/MacUI && swift test --filter ShortcutTests
cd Packages/MacUI && swift test            # all MacUI tests
```

App tests (needs a placeholder `CotEditor/Tests-AdHoc.entitlements`
containing an empty plist `<dict/>`; don't commit it):

```sh
xcodebuild test -project CotEditor.xcodeproj -scheme CotEditor -testPlan Tests \
  -derivedDataPath build.noindex/DerivedData -skipPackagePluginValidation -skipMacroValidation
```

Known baseline (2026-12-05, before/unrelated to fork changes): a few app tests fail in this
environment (EditorCounterTests number formatting, RMateTests, SyntaxControllerTests,
URLDetectorTests, CloudSettingsManagerTests). None involve shortcuts.

## Stay up to date with upstream

One-time setup (already done here): `git remote add upstream https://github.com/coteditor/CotEditor.git`

```sh
git fetch upstream
git checkout main
git merge upstream/main        # keep fork's main = upstream + our changes
git push origin main
```

If there are conflicts they will most likely be in the files listed under "Fork changes".
Keep fork changes small and in separate commits to make merges easy.

## Workflow for new features

```sh
git checkout main
git checkout -b feature/<name>
# ...edit, test, commit...
git push -u origin feature/<name>   # then open a PR into this fork's main
```
