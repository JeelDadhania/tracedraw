# TraceDraw: project map

Notes to save re-reading the repo, kept in this fork only. Written
2026-12-07 at commit 961caeec7 (version 0.59.0). `AGENTS.md` holds the rules
and wins over this file.

## Updating from the main project

`git pull upstream main`, then check `git diff ORIG_HEAD HEAD --stat` and
bring this file up to date (version, commit, layout, rules). Never push to
`upstream`.

## What it is

Open-source vector editor and page layout program in pure Rust (egui/eframe).
Windows, macOS, Linux, Android and browser (wasm). Reads `.cdr` 1 to 27,
writes 7 to 27; imports SVG, PDF, AI, EPS, DXF, PSD, EMF, WMF, PLT, PMD,
spreadsheets, text. Native format `.tdraw` (serde JSON of `Document`).
Alpha. About 919,000 lines of Rust outside `vendor/`.

This checkout is our own fork (`origin`) of `tracedraw/tracedraw`
(`upstream`). We modify it as needed and the fork on GitHub is the backup.
Nothing goes back to upstream; its updates are pulled only when asked. Push
to `origin` when asked.

## Rules that are easy to break

- Every document change is a `Command` run through `Engine::run`; the UI
  never mutates the document.
- No `unwrap`/`expect`/`panic!`/raw indexing on file or user data.
- Clean room: never decompile or disassemble anything (so no `rea` or
  reverse-engineering tools here), never port libcdr or other readers,
  never name other graphics software. Record format facts in `CLEANROOM.md`.
- No em dashes anywhere. English code, comments, commits.
- UI strings go through i18n: add the key to all 21 files in
  `apps/tracedraw/lang/` (a test fails otherwise).
- Units are mm, Y up, origin bottom-left. Angles in degrees, CCW.
- No frame may get slower. Web build must keep compiling: file access only
  through `files.rs`; no `std::time::Instant`, use `web_time`.
- New `.tdraw` fields: additive only, `#[serde(default)]`.
- Commits: `git commit -s` (DCO), no `Claude-Session:` line, keep
  `Co-Authored-By:`.
- A behaviour change also needs a test, `docs/behavior/<page>.md`,
  a row in `docs/features.md`, and a line under "Unreleased" in
  `CHANGELOG.md`.

## Workspace (lower layers never depend on higher ones)

| Path | What |
|---|---|
| `crates/core` | document model, `Command`, `Engine` (snapshot undo), geometry, nodes, boolean shaping, styles, colour, ICC, effects, tables, symbols |
| `crates/cdr-format` | `.cdr` container only: RIFF/ZIP, chunk tree, no document model |
| `crates/cdr` | `parse.rs` (read), `write.rs` + `write/` (save), `text.rs`, `cmx.rs`, `wl.rs` |
| `crates/text` | font database, shaping, glyph outlines, hyphenation |
| `crates/render` | tiny-skia CPU rasteriser |
| `crates/io` | `.tdraw`, SVG, PDF, AI, EPS, DXF, EMF, PSD, PLT, XLSX importers/exporters |
| `crates/tracecut` | cutting plotter geometry: HPGL, weeding, nesting, measuring |
| `crates/vba` | VBA to JavaScript compiler |
| `crates/vba-project` | reads and writes VBA projects (`.gms`, `.bas`, `.frm`) |
| `apps/tracedraw` | the egui app (a library plus thin `main.rs`) |
| `apps/tracedraw-cli` | `inspect`, `info`, `convert`, `check` |
| `apps/tracedraw-thumbnailer` | Windows Explorer thumbnail and preview DLL |
| `vendor/` | patched eframe and winit |

(`AGENTS.md`'s own map does not list `vba`, `vba-project` or the thumbnailer.)

## Inside `apps/tracedraw/src`

One flat folder, one file per feature, named after it (`knife.rs`,
`contour_tool.rs`, `trace*.rs`, `pixel_*.rs`, `shape_gen*.rs`,
`tracecut*.rs`, `ai*.rs`, `table*.rs`, `text_*.rs`).

- `app.rs`: `App` state (engine, page, view, tool, selection)
- `interaction.rs`, `interaction2.rs`: pointer and key input to commands
- `ops.rs`, `ops2.rs`: what menus and shortcuts call
- `canvas.rs`, `raster.rs`: drawing, cached page texture
- `ui/`: menus, toolbar, propbar, toolbox, dockers, dialogs, options
- `theme.rs` (colours; see `DESIGN.md`), `i18n.rs`, `settings.rs`, `files.rs`
- `scripting*`, `macros.rs`, `mcp.rs`: automation

## Do not read these whole (very large, search instead)

`CHANGELOG.md` (960 KB), `CLEANROOM.md` (140 KB), `pick_drag_tests.rs` (34k
lines), `cdr/src/parse.rs` (20k), `app.rs` (17k), `render/src/lib.rs` (17k),
`text/src/lib.rs` (14k), `ui/dialogs.rs` (14k), `core/src/document.rs` (14k).

How to find a feature: its page in `docs/behavior/` first, then search for
the `Command` variant or the English string in `lang/en.toml`.

## Build and test

CI pins Rust 1.97.0; this PC has only stable 1.99.0. The build works
(2026-12-07), with some deprecation warnings and `cargo fmt --check` diffs
from the newer toolchain: do not reformat whole files. The first app test
build takes well over 10 minutes, so run it in the background.

```text
cargo run -p tracedraw
cargo test -p tracedraw-core          one crate, fastest loop
cargo test --workspace                before a commit (long)
cargo clippy --workspace --tests      must be warning free
cargo fmt --all
cargo test --release -- --ignored frame_times --nocapture
scripts/web/build.sh                  browser build into ./site
```

Visual checks in `scripts/visual/` need Linux with Xvfb.

## Where else to look

`docs/architecture.md`, `docs/features.md` (status of every tool),
`docs/roadmap.md`, `docs/cdr-format.md`, `docs/i18n.md`,
`CONTRIBUTING.md` (pull requests, `merged-work` check), `MAINTAINING.md`.
