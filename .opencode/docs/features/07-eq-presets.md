# Feature: 007 — Equalizer presets screen

**Status:** done
**Author:** plan agent (legacy plan, retroactively formatted)
**Date:** 2026-10-23
**Architecture version:** commit b38a6f1 of `.opencode/docs/architecture.md`
**Build doc:** `.opencode/docs/builds/07-eq-presets.md`

---

## 1. Product requirements

### 1.1 Problem
After the equalizer became real, listeners could tune bands manually but had no quick way to pick a known starting point. Manual tuning is slow during listening, and experimenting was risky without an easy way to preview and cancel.

### 1.2 Users and roles
- **Local listener (interactive terminal user):** can open a preset picker, preview presets live, apply one, or cancel and restore the previous EQ state.
- **Script/CLI user (`--status`, `--ctl`, `--dump`):** no new controls; dump/golden output remains unchanged when picker is closed.
- **Unauthenticated visitor / outsider:** nothing. Ampwire is a local single-user program with no accounts or remote access.

### 1.3 User stories
- As a local listener, I want a list of EQ presets so that I can choose a sensible sound quickly.
- As a local listener, I want presets to preview live as I move the cursor so that I can hear before committing.
- As a local listener, I want cancel to restore my previous EQ exactly so that experimentation is safe.
- As a local listener, I want applied presets to persist through existing EQ settings so that my choice survives restart.

### 1.4 Acceptance criteria
1. Given the player is running, when the user presses the preset key, then a centered preset picker opens over the UI.
2. Given the picker is open, when the user moves the cursor, then the selected preset is previewed live by updating EQ bands/preamp and turning EQ on.
3. Given a preset is previewed, when the user confirms, then the picker closes, the previewed EQ remains active, and the user sees a confirmation notice.
4. Given a preset is previewed, when the user cancels, then the picker closes and the previous EQ gains and previous on/off state are restored exactly.
5. Given the picker is open, when the user presses navigation keys, then up/down move selection and Home/End/PageUp/PageDown jump appropriately; unrelated player keys do not trigger transport actions.
6. Given a preset is applied, when Ampwire restarts, then the applied EQ settings remain because normal EQ persistence stores them.
7. Given the terminal is small, when the picker renders, then it stays within bounds, keeps the cursor visible, and does not panic.

### 1.5 Out of scope
- User-defined or saved custom named presets.
- Persisting the "last preset name" separately from EQ band values.
- Changing preset values based on genre detection or track metadata.
- New remote-control commands for presets.

### 1.6 Open questions resolved

| # | Question | Answer |
| --- | --- | --- |
| Q1 | Which presets are included? | Flat, Full Bass, Full Treble, Full Bass & Treble, Jazz, Rock, Blues, Pop, Classical, Folk (10, fixed order). |
| Q2 | Are user presets included? | No. |
| Q3 | How does preview behave? | Moving selection previews live; Enter applies; Esc or the preset key cancels/restores. |
| Q4 | Does preview affect EQ on/off? | Preview/apply turns EQ on; cancel restores the previous on/off state. |
| Q5 | Is there extra persistence? | No. Applying a preset changes EQ values already persisted by EQ config. |

---

## 2. Design decisions

### 2.1 Design considered

**Option A:** Apply a preset only after confirmation, with no live preview.
**Option B:** Make selection live-preview the EQ through the existing EQ command path, while keeping the previous state so cancel can restore it.
**Chosen:** B, because it gives immediate audible feedback and makes experimentation safe, while reusing the existing EQ apply/persistence path rather than inventing a second audio path. It follows `architecture.md §5` consistency (reuse existing command/config patterns) and the UI rule that overlays are modal and keyboard-driven.

### 2.2 What changes
- **Data:** Add a static preset catalog (name, preamp, 10 band gains) and a small transient picker state (cursor, saved gains, saved on/off) while the overlay is open.
- **Behavior and rules:** Opening the picker captures current EQ state. Cursor movement previews the selected preset by sending EQ settings and turning EQ on. Confirm keeps previewed values; cancel restores saved values and on/off state. Normal transport keys are swallowed while the picker is open, except quit still works.
- **Screens and routes:** A centered modal preset overlay appears above the main UI. The EQ panel indicates presets context when appropriate. The help/keys surface includes the preset key because actions are generated from the action catalog.
- **Access:** None.
- **Background work:** None.
- **Configuration:** None new. Applied presets persist through existing `[eq]` config.

### 2.3 External dependencies
None. This feature stays inside the process.

### 2.4 Assumptions and risks
- Assumes the bundled preset values are reasonable starting points; they are not claimed to match Winamp's historic curves.
- Assumes live preview is acceptable because EQ changes are already cheap and lock-free.
- Risk: modal key handling can accidentally leak keys to transport; tests must prove keys are swallowed while open.

---

## 3. How we verify

| AC | What proves it | Kind |
| --- | --- | --- |
| AC1 | App/render tests confirm the preset key opens the picker and overlay title/content is visible. | test |
| AC2 | App tests confirm moving selection updates EQ gains to the selected preset and turns EQ on. | test |
| AC3 | App tests confirm Enter closes picker, keeps previewed gains, and sets a confirmation notice. | test |
| AC4 | App tests confirm Esc/cancel restores previous gains and previous on/off state. | test |
| AC5 | App tests confirm navigation works and unrelated keys do not dispatch transport while picker is open; quit still works. | test |
| AC6 | Config/EQ persistence tests from the EQ feature cover persisted values after applying a preset. | test |
| AC7 | Render tests confirm small terminal rendering keeps cursor visible and does not panic. | test |
| AC1-AC7 | `cargo test` passes. | command |
| AC1-AC7 | `cargo fmt --check`, `cargo check --all-targets`, and `cargo clippy --all-targets -- -D warnings` pass. | command |
| AC2, AC4 | A human opens the picker during playback, previews presets, cancels, then applies one across restart. | human |

---

## 4. Deviations

None — built before the product/build doc split; no per-step deviations were recorded.

---

## 5. Drifts

None.
