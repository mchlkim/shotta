# Changelog

All notable changes to Shotta releases are documented here. The latest release
metadata is also published in [downloads/latest.json](downloads/latest.json), and
downloadable builds are attached to each [GitHub Release](https://github.com/mchlkim/shotta/releases).

## [1.4.6] — 2026-12-21

### Changed

- The menu bar menu no longer has the row of recent capture thumbnails. Open Editor follows the capture buttons directly; earlier captures open from the editor's history.

### Validation and distribution

- App tests: 536 run, 1 skipped, 0 failures. Core tests: 212 passed. Packaging tests: 21 passed. The packaged app, launched off-screen, passed a pointer-free smoke QA of the menu, action bar, copy, preview, save, and editor twice.
- ZIP and DMG contain the same signed 1.4.6 (build 139) app, with a signed Sparkle update archive whose appcast entry embeds the release notes. macOS 26+, Apple Silicon; existing local development signature, not Apple-notarized.

## [1.4.5] — 2026-12-21

### Fixed

- The text tool icon showed "가" in Korean. It is a "T" in every language now, and no other icon changes with the app language.
- The eyedropper loupe is centred on the pointer: its centre cell is the pixel a click picks, and the pointer is hidden while sampling.

### Validation and distribution

- App tests: 539 run, 1 skipped, 0 failures. Core tests: 212 passed. Packaging tests: 21 passed. The packaged app, launched off-screen, passed a pointer-free smoke QA of the menu, action bar, copy, preview, save, and editor twice.
- ZIP and DMG contain the same signed 1.4.5 (build 138) app, with a signed Sparkle update archive whose appcast entry embeds the release notes. macOS 26+, Apple Silicon; existing local development signature, not Apple-notarized.

## [1.4.4] — 2026-12-21

### Changed

- Check for Updates in the menu bar opens the update window directly instead of Settings. When a new version is out you can install it and relaunch from that window. The window follows the system language and now shows the release notes.
- A new colour eyedropper: the screen is captured once when it opens, so the loupe follows the pointer without stutter. The loupe shows a pixel grid, the pixel that will be picked, and its hex value. Click picks; Escape or a right click cancels.

### Fixed

- Two options bars could open on top of each other in the editor. Only one opens now, and clicking an object switches to that object's bar.

### Validation and distribution

- App tests: 535 run, 1 skipped, 0 failures. Core tests: 209 passed. Packaging tests: 21 passed. The packaged app, launched off-screen, passed a pointer-free smoke QA of the menu, action bar, copy, preview, save, and editor.
- ZIP and DMG contain the same signed 1.4.4 (build 137) app, with a signed Sparkle update archive whose appcast entry embeds the release notes. macOS 26+, Apple Silicon; existing local development signature, not Apple-notarized.

## [1.4.3] — 2026-12-21

### Fixed

- Live Text in the editor reported recognised lines with no characters as Accessibility elements with an infinite frame. They could not be pointed at or read, and tools that convert frames to integers could stop. VoiceOver and other Accessibility tools now see only readable lines. Nothing changes on screen.

### Validation and distribution

- App tests: 528 run, 1 skipped, 0 failures. Core tests: 201 passed. Packaging tests: 20 passed. The packaged app, launched off-screen, passed a pointer-free smoke QA of the menu, action bar, copy, preview, save, and editor.
- ZIP and DMG contain the same signed 1.4.3 (build 136) app, with a signed Sparkle update archive. macOS 26+, Apple Silicon; existing local development signature, not Apple-notarized.

## [1.4.2] — 2026-12-21

### Changed

- The editor history is a full-height sidebar on the left, with the window buttons inside it. Its header shows "Today" and that day's capture count, earlier days get their own section, and each thumbnail shows its capture time and pixel size.
- History toggle, tools, undo, zoom, and Save/Copy share one row at the top of the window. Save and Copy carry labels, with Copy as the accent button. A colour dot at the end of the tools shows the colour for the next annotation and opens the palette.
- Shape options appear in one row right under the toolbar: colours and a stroke-width slider. You can still type an exact width.
- The capture time (or the imported file's name), pixel size, and scale show at the bottom centre of the editor.
- The minimum editor width is 1150 pt so the toolbar fits on one row.

### Fixed

- Showing or hiding the history moves the image to the centre of the free area right away.

### Validation and distribution

- App tests: 525 run, 1 skipped, 0 failures. Core tests: 201 passed. Packaging tests: 20 passed. The packaged app, launched off-screen, passed a pointer-free smoke QA of the menu, action bar, copy, preview, save, and editor.
- ZIP and DMG contain the same signed 1.4.2 (build 135) app, with a signed Sparkle update archive. macOS 26+, Apple Silicon; existing local development signature, not Apple-notarized.

## [1.4.1] — 2026-12-21

### Added

- Settings → General → **After capture** chooses what happens when a selection is finished: Choose with action bar (default), Open editor, Copy to clipboard, or Open editor and copy to clipboard. A "Copy to clipboard" or "Open editor and copy to clipboard" choice from 1.3 comes back.
- An update card appears in the top-right corner when a new version is out, with Install, What's New, and Later. A version you answered is not announced again, and the card hides during captures so it never lands in a screenshot. It takes effect from the release after 1.4.1.

### Fixed

- The Region, Window, and Full Screen buttons at the top of the menu bar menu showed as an empty strip.
- The toolbar covered the top of the image when the editor first opened.
- The Copy button on the capture action bar and the Install button on the update card show in the accent colour.
- The button tooltip stayed visible under the shape menu (rectangle/ellipse, arrow/line).

### Validation and distribution

- App tests: 515 run, 1 skipped, 0 failures. Core tests: 198 passed. Packaging tests: 20 passed. The packaged app passed a pointer-free smoke QA of the menu, action bar, copy, preview, save, and editor.
- ZIP and DMG contain the same signed 1.4.1 (build 134) app, with a signed Sparkle update archive. macOS 26+, Apple Silicon; existing local development signature, not Apple-notarized.

## [1.4.0] — 2026-12-21

### Added

- Capture action bar: after selecting a region, choose Copy, Annotate, or Save next to the selection. `Return` or `⌘C` copies, `⌘Return` opens the editor, `⌘S` saves.
- Preview card: after copying or saving, a preview appears in the bottom-right corner. Drag it into another app, or annotate, save, or show it in Finder.
- The menu bar menu starts with Region, Window, and Full Screen capture buttons with their shortcuts, followed by your four most recent captures.

### Changed

- The editor toolbar always sits at the top centre and the history panel on the left. The editor's minimum height is now 560 pt.
- Rectangle/ellipse and arrow/line share one toolbar button each. Click the active button again or right-click it to choose the shape.
- Settings: the capture-completion and toolbar-position settings are replaced by one "Copy right after selecting" switch (off by default). Turn it on to skip the action bar.

### Fixed

- With several displays, the editor opened on a display other than the one you captured, or larger than that display. It now opens on the display under the pointer.
- When the editor was on another Space, opening it switched Spaces. The window now moves to the current Space.

### Validation and distribution

- App tests: 495 run, 1 skipped, 0 failures. Core tests: 186 passed. Packaging tests: 20 passed.
- ZIP and DMG contain the same signed 1.4.0 (build 133) app, with a signed Sparkle update archive. macOS 26+, Apple Silicon; existing local development signature, not Apple-notarized.

## [1.3.1] — 2026-10-29

### Changed

- Blur and mosaic strength is a 1–100 slider next to the number field, the same scale for both effects. Dragging previews the result; releasing records one undo step.
- Mosaic blocks range from 3 to 30 px (previously 3 to 7 px). The blur range and both default strengths are unchanged.
- `Option + +` and `Option + -` change blur and mosaic strength in steps of 10.

### Fixed

- Line the mosaic grid up with the image origin. Blocks were offset by half a block, so a mosaic touching the image's left or bottom edge started with a half-width block.

### Validation and distribution

- App tests: 481 run, 1 skipped, 0 failures. Core tests: 166 passed. Packaging tests: 20 passed.
- ZIP and DMG contain the same signed 1.3.1 (build 132) app, with a signed Sparkle update archive. macOS 26+, Apple Silicon; existing local development signature, not Apple-notarized.

## [1.3.0] — 2026-10-29

### Added

- Counter tool (N): place numbered badges 1, 2, 3… where you click. Duplicated badges and badges flattened by a crop keep the sequence going.
- Spotlight tool (F): dim everything outside a region. Choose a rectangle or an ellipse from the options HUD.
- Drag the edited image into other apps: ⌘-drag on the canvas or drag a history thumbnail. Finder, Mail, and Messages receive a PNG file; apps that read image data receive PNG bytes.
- Right-click menus: duplicate, delete, reorder, and recolor an annotation, or copy, save, select all, and show shortcuts from an empty spot.
- Press `?` for a list of every editor shortcut.
- Shift-drag constrains shapes to squares and lines to 45°. Arrow keys move the selection by 1 pt (10 pt with Shift). ⌘D or Option-drag duplicates it.

### Fixed

- Round both ends of the Settings sidebar selection. The overflow the source-list style adds for the selection pill was clipped at the scroll view's edge, squaring off the trailing corners.
- Keep the capture's color space through copy and save.
- Fix capture lifecycle gaps, restoring a hidden editor, and crashes in Settings.

### Changed

- Lighter canvas drawing, multi-display composition, and history thumbnail handling.

### Validation and distribution

- App tests: 481 run, 1 skipped, 0 failures. Core tests: 165 passed. Packaging tests: 20 passed.
- ZIP and DMG contain the same signed 1.3.0 (build 131) app, with a signed Sparkle update archive. macOS 26+, Apple Silicon; existing local development signature, not Apple-notarized.

## [1.2.7] — 2026-09-17

### Changed

- Fill every Settings pane from the top. The Shortcuts pane no longer floats in the vertical center; its form starts at the same top inset as the other panes.

### Validation and distribution

- Settings window tests: 39 run, 1 skipped, 0 failures, with the placement assertions updated to top alignment.
- ZIP and DMG contain the same signed 1.2.7 (build 129) app, with a signed Sparkle update archive; the installed copy matches both. macOS 26+, Apple Silicon; existing local development signature, not Apple-notarized.

## [1.2.6] — 2026-09-17

### Fixed

- Draw Settings card borders exactly one device pixel wide. The fixed 0.5pt hairline was antialiased away on non-Retina (1x) displays, so the top edge of each card was invisible.

### Validation and distribution

- Settings window tests: 39 run, 1 skipped, 0 failures, including a new device-pixel border check.
- ZIP and DMG contain the same signed 1.2.6 (build 128) app, with a signed Sparkle update archive; the installed copy matches both. macOS 26+, Apple Silicon; existing local development signature, not Apple-notarized.

## [1.2.5] — 2026-09-17

### Fixed

- Start Settings pane content below the title bar instead of letting the first group slide under it; the window grows by the title-bar height so every pane still fits.
- Give every control row in Settings the same height. Pop-ups, segmented controls, and shortcut recorders no longer overhang the row padding when space is tight, and the About update rows no longer stretch when space is available.
- Rename the About group header to **Software Updates** so it no longer repeats the **Update** row label in Korean, Chinese, and Japanese.

### Validation and distribution

- Settings window tests: 38 run, 1 skipped, 0 failures (previously 8 failures). Full suite: 385 run; the remaining failures are packaging-script tests that need an unrestricted signing environment and one locale-dependent editor tooltip test, none in Settings.
- Packaging now fails instead of silently skipping the Sparkle embed when `otool` is unavailable.
- ZIP and DMG contain the same signed 1.2.5 (build 127) app, with a signed Sparkle update archive; the installed copy matches both. macOS 26+, Apple Silicon; existing local development signature, not Apple-notarized.

## [1.2.4] — 2026-09-14

### Fixed

- Keep the Settings window at a shared size when switching between General, Shortcuts, Magnifier, and About.
- Give selectors consistent widths and align labels with the text inside their controls, including the screenshot-folder and permission rows.
- Center the shortcuts form vertically and the actual-size magnifier preview horizontally. Keep the About header centered and its footer at the bottom.

### Validation and distribution

- 37 settings tests passed, covering all four languages; one shortcut-recording test requiring a permission dialog was excluded. All four tabs and the maximum-size magnifier preview were checked in the installed app.
- 25 Swift packaging/update tests and 20 Python packaging tests passed. The full application test suite was not rerun for this release.
- ZIP and DMG contain the same signed 1.2.4 (build 126) app, with a signed Sparkle update archive. macOS 26+, Apple Silicon; existing local development signature, not Apple-notarized.

## [1.2.3] — 2026-09-12

### Fixed

- Keep the screenshot-folder control inside its bezel, with a white fill in light mode and an opaque appearance-aware fill in dark mode.
- Align the About pane's Update label with the status text baseline.
- Refresh the Shotta application menu when an editor or settings window comes to the foreground and when the app becomes active.

### Added

- Add Check for Updates… to both the Shotta application menu and the menu bar status icon. The command opens Settings > About and starts a manual check.

### Validation and distribution

- 48 focused settings, menu, and update tests passed, including light/dark window captures and duplicate-check prevention.
- The full suite ran 503 tests. One existing editor resize-handle rendering test still fails eight color/alpha assertions; no additional failing tests were introduced.
- ZIP and DMG contain the same signed 1.2.3 (build 118) app, with a signed Sparkle update archive. macOS 26+, Apple Silicon; local development signature, not Apple-notarized.

## [1.2.2] — 2026-09-12

### Added

- Install updates from Settings > About using Sparkle 2.9.6. After the user approves installation, Sparkle downloads and verifies the update, replaces the app, and handles relaunching.
- Verify update archives with Ed25519 signatures before extraction. Publish `downloads/appcast.xml` alongside the existing JSON update feed.
- Keep automatic version checks separate from installation: background checks do not automatically download or install updates.

### Upgrade and validation

- Users on 1.2.1 or earlier must install this release manually once; subsequent releases support in-app installation.
- 40 focused Swift tests and 8 Python packaging tests passed. An isolated installation test confirmed automatic replacement and rejection of an invalid signature without changing the existing app.
- ZIP and DMG contain the same signed 1.2.2 (build 115) app. macOS 26+, Apple Silicon. This release retains its local development signature and is not notarized by Apple.

## [1.2.1] — 2026-09-12

### Changed

- Remove the source code link and image-processing privacy paragraph from Settings > About.
- Provide version information, update checks, and release download links in Settings > About. Updates are downloaded and installed manually.
- Publish version 1.2.1 (build 114) with a versioned update manifest and matching ZIP/DMG assets.

### Validation and distribution

- 21 focused update, app information, and About pane tests passed.
- macOS 26+, Apple Silicon. Retains the existing local development signature; not notarized by Apple.

## [1.2.0] — 2026-09-10

### Added

- Show a live readout next to the selection while dragging a region: the output size in pixels (for example `1280 × 720 px`) and the top-left position in points relative to the display where the drag started. The label stays clear of the selection and the magnifier.
- Fine-tune a region with the arrow keys while the mouse button is held: 1 pt per press, or 10 pt with `Shift`. The adjustment is kept when the pointer moves again, and releasing the mouse still captures immediately.
- Add a `Control + Option + Shift + E` global shortcut and a status bar menu item that open the editor. The shortcut is configurable in Settings > Shortcuts.

### Changed

- Publish the DMG and ZIP as GitHub Release assets. `releases/latest/download/Shotta.dmg` and `releases/latest/download/Shotta.app.zip` always resolve to the newest build, and `downloads/latest.json` now records the release tag and asset URLs.

### Validation and distribution

- 445 automated tests passed, including new coverage for the selection readout, label placement, and keyboard nudging.
- DMG and ZIP contain the same v1.2.0 (build 113) app.
- macOS 26+, Apple Silicon. This build retains the existing local development signature and is not notarized by Apple.

## [1.1.2] — 2026-09-09

### Fixed

- Prevent recursive Live Text selection-reset callbacks from crashing the editor while panning an image or dragging annotations.
- Suppress programmatic selection notifications while installing, restoring, or clearing OCR results. Normal user text selection remains enabled.
- Route blank-image drags to canvas panning even when the native OCR overlay covers the entire image.
- Avoid reapplying OCR to the image already displayed, and remove completed OCR results when their capture is discarded.
- Let the active text editor handle copy and undo/redo shortcuts, including numeric field editors. Save remains an editor command.

### Validation and distribution

- 425 automated tests passed, including native VisionKit analysis and window-backed text-responder regression tests.
- DMG and ZIP contain the same v1.1.2 (build 112) app.
- macOS 26+, Apple Silicon. This build retains the existing local development signature and is not notarized by Apple.

## [1.1.1] — 2026-09-08

### Fixed

- Keep Live Text selection separate from annotation drawing, dragging, and resize handles. Cancel stale text-recognition callbacks when switching images.
- Stop copy, save, and crop when effect rendering fails instead of exporting an unprocessed image.
- Clear stale redo steps after a new edit and cancel active drags when switching documents.
- Preserve cached images and zoom when reselecting the current history item, while clearing text selection before copying that image.
- Load translations and cursor resources from the app bundle without requiring the development checkout.

### Improved

- Limit concurrent history compression and effect processing. Release queued images that are deleted or no longer needed and combine superseded effect requests.
- Validate required resources and read release metadata from the packaged app when preparing downloads.

### Validation and distribution

- DMG and ZIP downloads contain the same v1.1.1 app. The DMG includes an Applications shortcut; the existing ZIP link remains available. Both formats retain the app's development signature and require the same first-launch approval when prompted.

- 418 automated tests passed for this release; Release build and local signature verification passed.
- macOS 26+, Apple Silicon. This build uses a local development signature and is not notarized by Apple.
- Native end-to-end capture and VisionKit interactions have not been manually verified for this release.

## [1.1.0] — 2026-09-08

### Added

- Open PNG, JPEG, WebP, HEIC/HEIF, TIFF, BMP and GIF images with Command+O, Finder's Open With, or file drop. Animated and multi-page files open their first frame/page.
- Save As (Shift+Command+S) lets you choose the folder, filename and PNG/JPEG/TIFF/HEIC/BMP format. PNG/TIFF preserve transparency; JPEG/HEIC/BMP use a white background. Existing Command+S remains quick PNG save.
- Imported files join capture history without triggering capture auto-save or modifying their source files.

### Removed

- UI element capture, its menu item, and the default Control+Option+Shift+6 shortcut. Capture now offers full screen, region, and window modes; Space cycles through those three modes.
- Accessibility-based element detection and its permission prompts. Accessibility permission may still be requested when recording a new shortcut in Settings; keyboard interception runs only during shortcut recording.

### Improved

- Composite capture dimming with CALayer instead of CPU full-screen fills.
- Reuse capture overlay windows, preparing new pixels before presentation and releasing old snapshots afterwards.
- Store history thumbnails as compressed PNG data and compress inactive originals losslessly.
- Manage retained effect pixels with a 128 MiB target; active effects may exceed the target to avoid repeated recomputation.

### Validation and distribution

- 381 automated tests passed; Release build and local signature verification passed.
- Native GUI interaction testing and updated end-to-end capture timing have not been completed.
- macOS 26+, Apple Silicon. This build uses a local development signature and is not notarized by Apple.

## [1.0.0]

Initial public release.

### Capture

- Full screen, region, window, and visible UI element capture
- Capture overlay across all displays, with region selections that can cross display boundaries
- Frozen-screen overlay: the final image matches the moment the overlay opened
- Global shortcuts for every capture mode, configurable in Settings

### Editor

- Annotation tools: rectangle, ellipse, arrow, line, freehand pen, highlighter, text
- Crop, blur, and mosaic for hiding sensitive content
- Live Text: select and copy text recognized inside the capture
- Per-capture undo and redo
- Capture history with up to 100 recent captures
- Zoom in, zoom out, and fit to screen
- Copy to clipboard or save as PNG, with optional auto-save

### App

- Menu bar app with no dock icon
- Light, dark, and system appearance
- UI languages: English, Korean, Chinese, and Japanese
- Launch at login option
