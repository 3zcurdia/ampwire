# Feature: 01 — Basic layout (UI shell)

**Status:** done
**Author:** plan agent (legacy plan, retroactively formatted)
**Date:** 2026-10-22
**Architecture version:** commit b38a6f1 of `.opencode/docs/architecture.md`
**Build doc:** `.opencode/docs/builds/01-winamp-layout.md`

---

## 1. Product requirements

### 1.1 Problem
Ampwire needs a terminal interface that feels like Winamp 2.x in structure while fitting a modern terminal workflow. Before any audio, library, or network work is useful, a person launching the app needs a clear, keyboard-driven screen that shows the player, the equalizer, and the playlist in a stable layout they can trust and resize without surprises.

### 1.2 Users and roles
- **Local listener (primary):** opens Ampwire in a terminal, reads the current track and playlist, and controls the interface entirely with the keyboard.
- **Unauthenticated visitor:** not applicable. Ampwire is a local terminal application with no accounts or remote access in this feature.
- **Outsider / other user:** not applicable. There is no multi-user or permission boundary; the person running the process sees the session.

### 1.3 User stories
- As a local listener, I want a Winamp-shaped terminal layout (player, equalizer, playlist) so that the app feels familiar and the main controls are visible at a glance.
- As a local listener, I want to use the keyboard for every action and quit with `q` so that I never need a mouse.
- As a local listener, I want the layout to adapt to my terminal size and let me show/hide or reorder panels so that the interface stays usable on small and large terminals.
- As a local listener, I want my layout and theme choices saved so that the app comes back the way I left it.
- As a local listener, I want the look to follow a clear cyberpunk-retro theme and optionally follow my Omarchy theme so that Ampwire fits my desktop.

### 1.4 Acceptance criteria
1. Given Ampwire is launched in a terminal of at least 92 columns wide, when the UI renders, then the player and equalizer appear in a fixed-width left column and the playlist fills the remaining width and full height.
2. Given Ampwire is launched in a terminal narrower than 92 columns, when the UI renders, then the layout falls back to a single column without overwriting the saved layout preference.
3. Given the terminal is too small to render the UI, when the UI renders, then a centered "terminal too small" message is shown instead of a broken layout.
4. Given the user presses `1`, `2`, or `3`, when the key is handled, then the corresponding panel (player, equalizer, playlist) is shown or hidden.
5. Given the user presses the layout/order hotkeys, when the key is handled, then the column mode or panel order changes and the choice is persisted to the config file.
6. Given the user presses `q` (or `Ctrl+C`), when the key is handled, then the application exits immediately.
7. Given the default theme, when the UI renders, then it uses the neon (orange primary, aqua accent) palette on a transparent terminal background, with focused panels visually distinct from unfocused panels.
8. Given the theme preset is set to `omarchy` and a valid Omarchy theme is present, when the theme file changes, then the UI updates its colors on the next refresh without restarting.
9. Given a missing or invalid config file, when the app starts, then it uses defaults, shows a non-crashing notice, and does not overwrite a broken config file.
10. Given a mock playlist is active, when the UI renders, then the player shows transport, time, seek/volume/balance indicators, format line, and spectrum; the equalizer shows band sliders and curve; the playlist shows rows, current-track marker, scrollbar when needed, and totals.

### 1.5 Out of scope
- Real audio playback, decoding, or device output.
- Loading files or directories from disk (beyond the mock/demo data used by this shell).
- Real timer progression tied to audio, real seeking, or real FFT analysis.
- Mouse input.
- Jellyfin, SMB, MPRIS, or control socket integration.
- Persisting playlist contents between runs.

### 1.6 Open questions resolved

| # | Question | Answer |
| --- | --- | --- |
| Q1 | Should this phase include real audio? | No. Use mock player state only; the UI reads a snapshot so real playback can replace the mock later. |
| Q2 | What is the default visual style? | btop-style rounded borders, Winamp-anatomy content, neon orange primary with aqua accent, transparent background by default. |
| Q3 | How should layout preferences behave on small terminals? | Apply automatic fallbacks without overwriting the saved preference; restore the chosen layout when space returns. |
| Q4 | How should Omarchy integration work? | Read the active Omarchy theme directory (`~/.config/omarchy/current/theme`), map colors to Ampwire roles, poll for changes once per second, and fall back silently to `neon` when unavailable. |

---

## 2. Design decisions

Plain language. The build doc contains the exact file and test layout.

### 2.1 Design considered

**Option A:** Build a Ratatui render loop that reads a mock player snapshot and keeps layout/theme/keymap as pure, testable data (layout computation as a pure function, theme as semantic roles, keymap as a remappable table). The UI never touches audio or I/O.
**Option B:** Build the UI directly around mutable app state with ad-hoc layout checks and hard-coded colors/keys, then refactor when real audio arrives.

**Chosen:** A, because it keeps the render boundary clean for later plans (real player swaps in behind the same snapshot) and makes the riskiest visual/layout rules unit-testable without a TTY. This follows the architecture rules that the UI reads a `PlayerSnapshot` only and that render code never blocks on I/O.

### 2.2 What changes

- **Data:** Introduces a player snapshot (play state, current track, position, volume, balance, format, spectrum/peaks, playlist rows) and UI state (focus, prompt/filter placeholders, notices, layout prefs, theme). Adds configuration data for layout, theme, and key bindings.
- **Behavior and rules:** The app runs an explicit draw/event loop. Key presses map through a remappable keymap to actions; actions update UI or mock player state. Layout is computed by a pure function with deterministic fallbacks. Theme resolves semantic roles from built-in presets, optional overrides, or Omarchy colors.
- **Screens and routes:** One terminal screen with up to three panels: player, equalizer, playlist. States include normal render, compact player, hidden panels, prompt/notice in the playlist border, and a centered "terminal too small" message.
- **Access:** None. Local single-user terminal app; no authentication or authorization boundary.
- **Background work:** None for playback. A once-per-second config/theme poll is used only for Omarchy live reload while that preset is active.
- **Configuration:** `$XDG_CONFIG_HOME/ampwire/config.toml` (fallback `~/.config/ampwire/config.toml`) stores layout, theme, and key bindings. Missing/invalid config falls back to defaults; an invalid parsed config becomes read-only for the session so the broken file is not overwritten.

### 2.3 External dependencies
- **Terminal (TTY) via crossterm/ratatui backend:** used for raw mode, input events, and frame rendering. If not running in a real TTY, interactive mode is not supported; the `--dump` path renders a frame to stdout for tests.
- **Omarchy theme files (optional):** read from the active Omarchy theme directory when preset is `omarchy`. If missing or unreadable, the app silently falls back to the `neon` preset. No network calls.

### 2.4 Assumptions and risks
- Assumes Ratatui 0.30's explicit draw/event loop is used (no framework auto-refresh). If the API differs, the executor must follow the pinned crate docs.
- Assumes fixed-width glyphs from the vetted glyph set render as one cell in supported terminals; emoji-width glyphs would break alignment.
- Risk: terminal-size edge cases can produce cramped or empty regions. Mitigation: pure layout fallbacks with unit tests and golden frames at reference sizes.

---

## 3. How we verify

| AC | What proves it | Kind |
| --- | --- | --- |
| AC1 | Rendering a 104x18 frame shows player+eq in a 52-column left column and playlist on the right; golden frame `tests/golden/104x18.txt` matches. | test |
| AC2 | Layout computation returns single-column layout for widths below 92 while keeping the saved preference value unchanged. | test |
| AC3 | Layout computation returns the centered "terminal too small" state for areas below 40x3. | test |
| AC4 | App key handling toggles panel visibility for keys `1`, `2`, `3`. | test |
| AC5 | Layout/order actions update prefs and save config; config save writes atomically and preserves editable config behavior. | test |
| AC6 | `q` and `Ctrl+C` produce quit behavior in the app/key handling tests. | test |
| AC7 | Default theme resolves to neon roles and transparent background; player/eq/playlist render expected glyphs/labels in golden frames. | test |
| AC8 | Omarchy theme mapping reads fixture colors and reload path logic updates theme when the fixture changes (env-var fixture). | test |
| AC9 | Missing config loads defaults; invalid config produces a notice and read-only session that does not overwrite the broken file. | test |
| AC10 | Golden frames (`80x24`, `104x18`, `120x40`, `50x20`) show player transport/time/format/spectrum, EQ sliders/curve, and playlist rows/totals. | test |

---

## 4. Deviations

None — built before the product/build doc split; no per-step deviations were recorded.

---

## 5. Drifts

None. This feature was built before drift tracking existed; no per-step drift records were captured.
