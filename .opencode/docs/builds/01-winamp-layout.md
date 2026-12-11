# Build: 01 — Basic layout (UI shell)

**Product doc:** `.opencode/docs/features/01-winamp-layout.md`
**Planned:** 2026-10-22 at commit 087a1c3 (retroactive build record)
**Steps:** 7

---

## 1. Rules for the executor

Copy this section verbatim into every build doc.

1. Do the steps in §4 in order, one at a time. Do not skip, reorder or merge
   steps.
2. Do exactly what a step says. Do not add files, dependencies, refactors or
   improvements that the step does not name.
3. Change only the files that the step lists under **Files**.
4. When a step has tests, write the tests first.
5. After each step, run its **Validate** command and paste the last lines of
   its output.
6. The step passes only when the output matches **Expect**. Any other result
   is a fail.
7. On a fail, read **If it fails**, fix the code you wrote in this step, and
   validate again. After 3 failed attempts, stop and report.
8. To get a pass, never rename or delete a test, weaken an assertion, edit a
   **Validate** command, or change a name or signature that this doc writes
   out.
9. Stop and report, without guessing, when: an instruction is unclear; an
   instruction conflicts with the code you find; a file, function, column or
   route that the step expects does not exist; a step needs a file or a
   dependency it does not list; a validation fails 3 times; a step asks for a
   human check.
10. A report gives: the step number, the instruction, what you found (file and
    line, or the command output), and the smallest change that would fix it.
    Then wait for the user.
11. Function bodies are the only thing you design. Keep them short, readable
    top to bottom, and in the style of the files in §2.2.

## 2. Context

### 2.1 Goal
Deliver a keyboard-only Ratatui TUI shell with Winamp-shaped panels (player, equalizer, playlist), mock playback state, configurable layout/theme/keymap, and deterministic layout fallbacks. This gives a local listener a usable, testable interface before real audio exists.

### 2.2 Read before step 1
- `AGENTS.md` — project commands, architecture boundaries (UI reads snapshot, no I/O in draw), and gotchas (ratatui 0.30 explicit draw/event loop, crossterm via ratatui).
- `.opencode/docs/architecture.md` — domain map and rules for player/ui/config boundaries.
- `src/main.rs` — entrypoint and CLI flag shape (`--demo`, `--dump WxH`).
- `src/app.rs` — app state machine and run/tick/dispatch structure to extend.
- `src/ui/mod.rs` — render entrypoint; keep panels reading snapshot/ui state only.
- `tests/golden/104x18.txt` — reference frame contract for the default demo render.

### 2.3 Commands

| Purpose | Command | Pass |
| --- | --- | --- |
| Run one test file | `cargo test --test golden` | exit 0, golden tests pass |
| Run all tests | `cargo test` | exit 0, tests pass (real-device/network smokes may be ignored) |
| Lint | `cargo clippy --all-targets -- -D warnings` | exit 0, no warnings/errors |
| Typecheck or build | `cargo check --all-targets` | exit 0 |
| Format check | `cargo fmt --check` | exit 0, no diff |

### 2.4 Conventions
1. **UI reads snapshot only.** Render code takes `PlayerSnapshot`/UI state and never talks to audio, disk, or network. Keep `draw` side-effect free.
2. **Explicit ratatui loop.** Use ratatui 0.30 with `Terminal::draw` + crossterm event polling; import crossterm as `ratatui::crossterm`.
3. **Pure/testable layout.** Layout fallbacks live in a pure function (`compute_layout`) with unit tests; automatic fallbacks never overwrite saved preferences.
4. **No emoji-width glyphs.** Use only vetted 1-cell glyphs; keep the unicode-width test for glyph constants.
5. **Config is safe.** Missing/invalid config never crashes; invalid parsed config is not overwritten; saves are atomic and preserve comments (`toml_edit`).
6. **Deterministic dump.** `--dump WxH` renders without entering raw mode and is used by golden tests.

## 3. Preconditions
Check these before step 1. If one fails, stop and report. Do not fix it.

| Check | Command | Expect |
| --- | --- | --- |
| On project repo | `git rev-parse --is-inside-work-tree` | `true` |
| Rust toolchain available | `cargo --version` | exit 0, prints cargo version |
| Base compiles | `cargo check --all-targets` | exit 0 |

## 4. Steps

### Step 1 — Add dependencies and module skeleton
**Covers:** setup
**Files:**
- edit `Cargo.toml`
- edit `src/main.rs`
- create `src/app.rs`
- create `src/action.rs`
- create `src/keymap.rs`
- create `src/config.rs`
- create `src/player/mod.rs`
- create `src/player/mock.rs`
- create `src/ui/mod.rs`
- create `src/ui/layout.rs`
- create `src/ui/theme/mod.rs`
- create `src/ui/widgets/mod.rs`

**Do:**
1. Add runtime dependencies needed by the shell: `ratatui = "0.30"`, `serde` (derive), `toml`, `toml_edit`, `unicode-width`. Keep `crossterm` out of `Cargo.toml` (use `ratatui::crossterm`).
2. Declare modules in `src/main.rs` (`action`, `app`, `config`, `keymap`, `player`, `ui`).
3. Create minimal module skeletons so the crate compiles before feature behavior is filled in.

**Validate:** `cargo check --all-targets`
**Expect:** exit 0
**If it fails:** confirm ratatui 0.30 API imports and module paths; stop and report if the pinned toolchain cannot compile the dependency set.

### Step 2 — Define mock player snapshot and app state
**Covers:** AC10
**Files:**
- edit `src/player/mod.rs`
- edit `src/player/mock.rs`
- edit `src/app.rs`
- edit `src/action.rs`

**Do:**
1. Define the render-facing snapshot types: `PlayState`, `Track` (mock-era fields), `FormatInfo`, `PlayerSnapshot` with position/volume/balance/shuffle/repeat/format/spectrum/peaks/tracks/current.
2. Implement `MockPlayer` with deterministic `animated()` data for demo/dump and methods for `handle(Action-equivalent command)`, `tick(Duration)`, and `snapshot()`.
3. Define `Action` as the only UI-to-app command vocabulary (transport, seek/volume, focus, layout/theme toggles, prompt stubs, quit). Add `Scope` where key binding needs context.
4. In `App`, own `mock player + UiState + config + keymap`; expose `tick()`, `dispatch()`, and `snapshot()` used by rendering.

**Validate:** `cargo test player::`
**Expect:** exit 0, mock player/snapshot unit tests pass
**If it fails:** check snapshot field names used by UI tests and keep mock data deterministic for golden frames.

### Step 3 — Implement layout model and pure fallbacks
**Covers:** AC1, AC2, AC3, AC4
**Files:**
- edit `src/ui/layout.rs`
- edit `src/app.rs`

**Do:**
1. Add layout types: `Panel`, `PlaylistSide`, `LayoutPrefs`, `Visibility`, `LayoutRects`/computed layout result.
2. Implement `compute_layout(area, prefs, visibility) -> ComputedLayout` as a pure function with constants:
   - `NATURAL_LEFT_WIDTH = 52`, `MIN_PLAYLIST_WIDTH = 40`, `MIN_WIDTH = 40`, `MIN_HEIGHT = 3`, `PLAYER_HEIGHT = 11`, `COMPACT_PLAYER_HEIGHT = 3`, `EQ_HEIGHT = 9`, `MIN_EQ_TOTAL = 5`, `MIN_PLAYLIST_HEIGHT = 5`, `MIN_PANEL_HEIGHT = 3`.
3. Apply fallbacks in order: too small message; width < 92 forces single column (without mutating prefs); two-column gives playlist remaining width/full height and player fixed natural height; short single-column shrinks/hides playlist/EQ then compacts player.
4. Wire panel visibility toggles (`1`/`2`/`3`) and layout/order actions in `App` so they update in-memory prefs and trigger save when config is writable.

**Validate:** `cargo test layout::`
**Expect:** exit 0, layout unit tests pass
**If it fails:** inspect failing rect assertions first; ensure fallbacks do not mutate saved preferences.

### Step 4 — Implement theme, keymap, and config persistence
**Covers:** AC5, AC7, AC8, AC9
**Files:**
- edit `src/ui/theme/mod.rs`
- edit `src/keymap.rs`
- edit `src/config.rs`
- edit `src/app.rs`

**Do:**
1. Define semantic `Role` and `Theme` with built-in presets (`neon` default, `amber`, `matrix`, `synthwave`, `omarchy`). Keep `bg` transparent by default (`Color::Reset`) and support per-role overrides.
2. Add vetted 1-cell glyph constants and a unicode-width unit test proving every glyph is width 1.
3. Implement keymap defaults (Winamp-style transport/seek/volume plus layout/focus keys) and config-driven remapping.
4. Implement config load/save at `$XDG_CONFIG_HOME/ampwire/config.toml` (fallback `~/.config/ampwire/config.toml`): missing/invalid loads defaults + notice; invalid parsed config marks session read-only; save uses `toml_edit` and atomic temp-file rename.
5. Implement Omarchy mode: probe `~/.config/omarchy/current/theme` (and fallback as implemented), honor `AMPWIRE_OMARCHY_DIR`, map `colors.toml` named keys to roles, poll once per second for mtime/path changes, and silently fall back to `neon` on missing/parse failure.

**Validate:** `cargo test config:: && cargo test keymap:: && cargo test theme::`
**Expect:** exit 0, config/keymap/theme tests pass
**If it fails:** verify config parse errors do not panic and do not overwrite the broken file; verify Omarchy fallback is silent.

### Step 5 — Render player, equalizer, playlist, and chrome
**Covers:** AC1, AC7, AC10
**Files:**
- edit `src/ui/mod.rs`
- edit `src/ui/player.rs`
- edit `src/ui/equalizer.rs`
- edit `src/ui/playlist.rs`
- edit `src/ui/chrome.rs`
- edit `src/ui/widgets/mod.rs`
- create `src/ui/widgets/lcd_digits.rs`
- create `src/ui/widgets/marquee.rs`
- create `src/ui/widgets/spectrum.rs`
- create `src/ui/widgets/eq_curve.rs`
- create `src/ui/widgets/hslider.rs`
- create `src/ui/widgets/vslider.rs`
- create `src/ui/help.rs`

**Do:**
1. Implement `ui::render(frame, app)` to compute layout, then render panels by kind. No panel may perform I/O or mutate player state.
2. Player panel: play-state glyph, half-block LCD time (elapsed/remaining toggle support), spectrum, marquee title, format line (`codec rate channels bit-perfect` style), seek + volume/balance sliders, boxed transport buttons with hotkey letters.
3. Equalizer panel: on/auto/presets/readout header, braille curve, dB scale, preamp + 10 band sliders, labels that skip collisions.
4. Playlist panel: row marker for playing track, cursor background, right-aligned durations, overflow scrollbar, bottom border key hints/totals/notice slot.
5. Chrome/widgets: rounded borders, focused=`glow`/unfocused=`muted`, btop-style key hints, and shared widget primitives.

**Validate:** `cargo test ui::`
**Expect:** exit 0, UI unit tests pass
**If it fails:** check width calculations use display width (`unicode-width`) and that empty/small areas do not panic.

### Step 6 — Wire CLI flags and deterministic dump/golden frames
**Covers:** AC1, AC6, AC10
**Files:**
- edit `src/main.rs`
- edit `src/app.rs`
- create `tests/golden.rs`
- create `tests/golden/80x24.txt`
- create `tests/golden/104x18.txt`
- create `tests/golden/120x40.txt`
- create `tests/golden/50x20.txt`

**Do:**
1. Implement CLI handling for `--demo`, `--dump WxH [--frame N]`, `--help`/`-h`, and `--version`/`-V`. `--dump` must render one frame to stdout without raw mode.
2. Make demo/dump use the mock playlist and default layout; do not read or write the user config in demo/dump paths.
3. Add golden test that renders the demo app at fixed sizes and compares output to `tests/golden/*.txt` byte-for-byte.

**Validate:** `cargo test --test golden`
**Expect:** exit 0, golden frames match
**If it fails:** run `cargo run -- --dump 104x18` and compare against `tests/golden/104x18.txt`; only update goldens if the visual change is intentional and matches the product doc.

### Step 7 — Final docs/index touch-up for the shipped shell
**Covers:** docs
**Files:**
- edit `README.md`
- edit `AGENTS.md` (only if command/test-count facts changed)

**Do:**
1. Document quickstart, keyboard controls, config path, `--demo` and `--dump` usage.
2. Keep AGENTS command/gotcha facts aligned with the real shell (`cargo run`, golden dump, no audio yet at this phase's original state).

**Validate:** `cargo fmt --check && cargo check --all-targets && cargo clippy --all-targets -- -D warnings && cargo test`
**Expect:** all commands exit 0
**If it fails:** fix formatting/lints/tests; do not weaken assertions or edit golden expectations except for an intentional, reviewed visual change.

## 5. Final validation
Run every check in order after the last step. All must pass. Paste the summary
line of each.

| # | Command | Expect |
| --- | --- | --- |
| 1 | `cargo fmt --check` | exit 0 |
| 2 | `cargo check --all-targets` | exit 0 |
| 3 | `cargo clippy --all-targets -- -D warnings` | exit 0 |
| 4 | `cargo test` | exit 0; tests pass |

Acceptance criteria. Each one must be proven by a check that passed. Same
mapping as the product doc §3, with the exact commands.

| AC | Proven by | Command | Expect |
| --- | --- | --- | --- |
| AC1 | layout tests + golden frame 104x18 | `cargo test layout:: && cargo test --test golden` | exit 0 |
| AC2 | layout fallback test (narrow width keeps preference) | `cargo test layout::` | exit 0 |
| AC3 | layout too-small test | `cargo test layout::` | exit 0 |
| AC4 | app visibility toggle tests | `cargo test app::` | exit 0 |
| AC5 | config save/layout action tests | `cargo test config:: && cargo test app::` | exit 0 |
| AC6 | quit key handling test | `cargo test app::` | exit 0 |
| AC7 | theme/golden tests | `cargo test theme:: && cargo test --test golden` | exit 0 |
| AC8 | omarchy mapping/reload tests | `cargo test theme::` | exit 0 |
| AC9 | config invalid/missing behavior tests | `cargo test config::` | exit 0 |
| AC10 | golden frames + widget/ui tests | `cargo test --test golden && cargo test ui::` | exit 0 |

## 6. Legacy deviation notes

Original plan recorded no deviation section; it included a post-merge fix note in status (`087a1c3` fixed layout review findings: config crash, frame pacing, EQ curve). That fix is part of the shipped baseline referenced by this record.
