# Changelog

All notable changes are documented here. Format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [v0.37.0] - 2026-12-31

### Changed

- **Bump go-gui v0.102.0 to v0.103.0 (#124).** Dependency update. go-gui
  v0.103.0 has breaking changes, so read its changelog before you upgrade. For
  example, `Theme.WithBorders` is removed. The examples no longer call it.

## [v0.36.0] - 2026-12-22

### Changed

- **Bump go-gui v0.101.0 to v0.102.0 (#122).** Dependency update. go-gui
  v0.102.0 has breaking changes, so read its changelog before you upgrade. The
  map legend now uses `gui.Checkbox`, the new name of `gui.Toggle`.

## [v0.35.0] - 2026-12-01

### Changed

- **Bump go-gui v0.100.1 to v0.101.0 (#118).** Dependency update.

## [v0.34.0] - 2026-11-27

### Changed

- **Bump go-gui v0.100.0 to v0.100.1 (go-glyph v1.30.0 indirect) (#116).**
  Dependency update. Transitive regexp2 bump to v2.13.3.

## [v0.33.0] - 2026-11-24

### Changed

- **Bump go-gui v0.99.1 to v0.100.0 (go-glyph v1.29.3 indirect).** Dependency
  update.

## [v0.32.0] - 2026-11-22

### Changed

- **go-gui v0.98.0 to v0.99.1 (go-glyph v1.29.2 indirect).** Picks up the go-gui
  v0.99.x line; no API change on the map surface. Transitive regexp2 bump to
  v2.13.2.

## [v0.31.0] - 2026-11-19

### Changed

- **go-gui v0.97.0 to v0.98.0 (go-glyph v1.28.0 indirect).** Picks up
  soft-keyboard avoidance (BREAKING: the layout sits above the soft keyboard, so
  drop any `SoftKeyboardInset` padding) and markdown spacing fixes.

## [v0.30.0] - 2026-11-17

### Changed

- **go-gui v0.96.0 to v0.97.0 (go-glyph v1.26.5 indirect) (#107).** Picks up
  `DrawCanvasCfg.OnAnyClick`, `ButtonCfg.Loading`, `Window.KeepAwake` and the
  Linux software renderer.

## [v0.29.0] - 2026-11-13

### Changed

- **go-gui v0.95.0 to v0.96.0 (go-glyph v1.26.5 indirect) (#104, #105).** Picks
  up CR/CRLF hard line breaks and the paragraph-scan fix, with transitive `x/`
  bumps.

## [v0.28.0] - 2026-10-31

### Changed

- **go-gui v0.94.0 (#102).** Picks up `TitlebarDark` on GNOME under Wayland,
  `PixelSurface` and shader textures, layout-correct Linux keys and shortcuts,
  and upstream `Input` and `Select` fixes.

## [v0.27.0] - 2026-10-25

### Changed

- **go-gui v0.93.0 (#100).** Picks up `Window.HTML`, table row headers, the
  input context menu and upstream touch and Android fixes.

## [v0.26.0] - 2026-10-21

### Changed

- **go-gui v0.92.0 (#98).** Picks up go-gui v0.92.0.

## [v0.25.0] - 2026-10-19

### Changed

- **go-gui v0.91.0 (#95, #96).** Picks up go-gui v0.90.0 and v0.91.0: native
  Wayland on a Linux Wayland desktop, touch fling scrolling and Markdown images
  off unless the app allows them.

## [v0.24.0] - 2026-10-15

### Changed

- **go-gui v0.89.0 (#93).** Picks up view transforms, `gui.FlipPanel`,
  `gui.HoverLift` and display-rate animation ticks.

## [v0.23.0] - 2026-10-12

### Changed

- **go-gui v0.88.3 (#91).** Picks up the upstream color-emoji width, size and
  baseline fix via go-glyph v1.26.4.

## [v0.22.0] - 2026-10-11

### Changed

- **go-gui v0.87.0 (#89).** Picks up ContainerCfg.Hover, Windows screen-reader
  support and allocation cuts upstream.

## [v0.21.0] - 2026-10-06

### Changed

- **go-gui v0.86.0 (#87).** Picks up lower draw and layout allocations upstream.
- **golangci-lint is pinned in a `tools/lint` module (#86).**

## [v0.20.0] - 2026-10-01

- Add `OSMConfig.BaseURL`, `Attribution` and `MaxZoom`. `tile.OSMWithConfig` can
  now point at a self-hosted slippy-tile server with the standard
  `{z}/{x}/{y}.png` layout (#82). Zero values keep the public OSM server.
- Bump go-gui v0.83.0 → v0.84.0 (no source changes needed).

## [v0.19.0] - 2026-09-30

- Bump go-gui v0.82.0 → v0.83.0 (go-glyph v1.26.1 indirect, no source changes
  needed). Add go.work.sum to .gitignore.

## [v0.18.0] - 2026-09-29

- **BREAKING: `LegendCfg.Spacing` and `GalleryCfg.Spacing` take a `gui.Spacing`
  (go-gui v0.82.0).** Bump go-gui v0.81.0 → v0.82.0. The fields changed from
  `gui.Opt[float32]` to match the go-gui Cfg fields. Migration:
  `gui.Some[float32](6)` → `gui.SpacingSmall` (a theme step) or
  `gui.SpacingPx(n)` (a fixed gap); `gui.Some[float32](0)` → `gui.NoSpacing`.
  The gallery card gap snaps from 8 px to `gui.SpacingSmall` (6 px); the
  selection ring keeps its fixed width.

## [v0.17.0] - 2026-09-28

- Bump go-gui v0.80.0 → v0.81.0 (no source changes needed).

## [v0.16.0] - 2026-09-25

- Bump go-gui v0.79.0 → v0.80.0 (no source changes needed).

## [v0.15.0] - 2026-09-23

- Bump go-gui v0.78.0 → v0.79.0 (no source changes needed).

## [v0.14.0] - 2026-09-21

- Bump go-gui v0.77.0 → v0.78.0 (no source changes needed).

## [v0.13.0] - 2026-09-16

- Bump go-gui v0.76.0 → v0.77.0.

## v0.12.0 - 2026-09-13

- Bump go-gui v0.75.0 → v0.76.0.

## v0.11.0 - 2026-09-12

- Bump go-gui v0.74.0 → v0.75.0.

## v0.10.0 - 2026-09-11

- Bump go-gui v0.73.0 → v0.74.0 and migrate off the deprecated forwarders
  (`UpdateWindow` → `InvalidateLayout`, `RequestRedraw` → `InvalidateRender`,
  `UpdateView` → `SetView`).

## v0.9.0 - 2026-09-10

- Bump go-gui v0.72.0 → v0.73.0.

## v0.8.0 - 2026-09-09

- Bump go-gui v0.69.0 → v0.72.0 (go-glyph v1.25.1 indirect). CI drops native
  deps and bumps actions.

## v0.7.0 - 2026-09-05

- Bump go-gui v0.68.0 → v0.69.0 (go-glyph v1.25.0 indirect). No migration
  needed: no use of the removed `Scrollable` fields.

## v0.6.0 - 2026-09-05

- Bump go-gui v0.66.1 → v0.68.0 and go-glyph v1.24.0 → v1.25.0 (indirect).

## v0.5.0 - 2026-09-02

### Changed

- **The module path is now `github.com/go-gui-org/go-map`.** This is the first
  tag under the new path. Tag v0.4.1 and earlier declare
  `github.com/mike-ward/go-map`, so a consumer that wants a tagged build must
  move to v0.5.0. Change the import paths, then run `go mod tidy`.
- **Bump go-gui v0.53.0 -> v0.66.1 and go-glyph -> v1.24.0.** This covers the
  per-scope effective IDs, the `ColorSet` per-state colors, the `Padding` and
  `Sizing` self-flag change, the single-method `View` interface, and the
  window-owned theme. The notes below describe the earlier steps of the same
  migration.
- `mapview` calls `gui.GenerateViewLayout` again. The local `layoutRecursive`
  fork is gone.
- `make prepush` runs the full local gate: race tests, lint, cross-compile, and
  the export audit.
- Structural lines use `DrawContext.Scale`, so a hairline is one physical pixel
  on a HiDPI display.
- **Bump go-gui v0.52.0 → v0.53.0.** go-gui's nine input factories now panic on
  an empty `Cfg.ID`: focus traversal and per-widget state are keyed by it, so a
  control without one renders and clicks but is unreachable by keyboard. No
  library code is affected — the two forced edits are both toolbar buttons in
  `examples/full-map`. The per-city buttons are keyed `"city:" + c.Name` rather
  than a constant, because they are built in a loop and a shared ID would
  collapse them onto one tab stop and one state slot.
- **BREAKING: event callbacks take a single `gui.EventCtx`.** Bump go-gui
  v0.51.1 → v0.52.0. `(*gui.Layout, *gui.Event, *gui.Window)` becomes
  `func(gui.EventCtx)`.
- **Consume-class callbacks are handled by default.** `OnClick` is marked
  handled by dispatch before the callback runs. One behaviour change follows: a
  click landing on the InfoWindow body used to keep bubbling to ancestors after
  `handlePopupClick` absorbed it, and is now consumed — which is what the
  surrounding comment always said should happen.
- Migration guide upstream: `docs/migration-eventctx.md` in go-gui.

## v0.4.1 — 2026-05-17

### Changed

- Bump `go-gui` to v0.19.1 (scroll phase bridge, context menu focus fix,
  animation heartbeat, Metal autorelease fix)
- Bump `go-glyph` to v1.7.1 (indirect)

## v0.4.0 — 2026-04-30

### Changed

- Bump `go-gui` to v0.17.0
- Bump `go-glyph` to v1.7.0 (indirect)

## v0.3.2 — 2026-04-26

### Changed

- `mapview`: split `input.go` into `keyboard.go`, `pan.go`, `scroll.go`; harden
  non-finite coordinates
- Bump `go-gui` to v0.12.7

### Added

- Docs: `tile-mapview` deep-dive; ignore antivibe deep-dive dir

## v0.3.1 — 2026-04-19

### Added

- Architecture document (`docs/architecture.md`)
- Benchmark test suites for `tile`, `tile/wms`, and `mapview`

### Changed

- `mapview`: state-version counter (`bumpVersion`) replaces per-frame
  `FrameCount` version — no-op frames replay cached tessellation without calling
  `OnDraw`
- `mapview`: fractional-zoom scale-bar spacing tolerance relaxed to 0.01 px

### Fixed

- Various lint and code-review fixes across `tile` and `mapview`

## v0.1.0 — initial

### Added

- `projection`: `LatLng`, `Point`, `Bounds`, Web Mercator
  `Project`/`ProjectF`/`Unproject`/`UnprojectF`; `TileSize = 256`
- `tile`: `Coord{Z,X,Y}`, `Source` interface, `OSM()` / `OSMWithUserAgent()`
  adapters, LRU `Cache`
- `mapview`: interactive tile rendering, pan/zoom state registry, input
  handlers, scale bar, attribution, home button, `OnMove`/`OnZoomChange`
  callbacks
- Phase 1 tests: viewport math, zoom-to-cursor, dateline wrap, OSM UA
- `examples/basic`: minimal runnable OSM demo
