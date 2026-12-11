# Build: 007 — Equalizer presets screen

**Product doc:** `.opencode/docs/features/07-eq-presets.md`
**Planned:** 2026-10-23 at commit bb120e1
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
Add a modal EQ preset picker that previews presets live, applies on Enter, and restores the previous EQ state on cancel. This gives local listeners fast, safe EQ starting points while reusing the existing EQ command/config path.

### 2.2 Read before step 1
- `src/ui/help.rs` — overlay structure/pattern (`centered`, `Clear`, rounded border, scroll handling style) to mirror for the preset picker.
- `src/ui/equalizer.rs` — EQ panel labels and where the presets context is shown.
- `src/app.rs` — key handling order (help overlay/prompt precedence), `send_eq()`/config dirty behavior, and UI state.
- `src/action.rs` and `src/keymap.rs` — action/keymap completeness rules.
- `src/player/mod.rs` — module declaration location for preset data.

### 2.3 Commands

| Purpose | Command | Pass |
| --- | --- | --- |
| Run one test file | `cargo test --test cli` | exit 0 |
| Run one unit test | `cargo test <module>::<name>` | exit 0 |
| Run all tests | `cargo test` | exit 0, no failures |
| Format check | `cargo fmt --check` | exit 0 |
| Lint | `cargo clippy --all-targets -- -D warnings` | exit 0 |
| Typecheck/build | `cargo check --all-targets` | exit 0 |

### 2.4 Conventions
1. **Reuse the EQ command path.** Preview/apply uses existing `send_eq()` / `PlayerCommand::SetEq`; no new audio path.
2. **Modal overlays swallow normal keys.** While picker is open, transport keys do not run; quit still works.
3. **Render code has no side effects.** Overlay renders from UI/app state only.
4. **Action/keymap completeness.** New action updates enum, name/scope/description/all/defaults and keymap tests.
5. **No config schema change.** Applying a preset only changes existing `[eq]` values.

## 3. Preconditions

| Check | Command | Expect |
| --- | --- | --- |
| Working tree is known | `git status --short` | output reviewed |
| Base compiles | `cargo check --all-targets` | exit 0 |
| Base tests are green | `cargo test` | exit 0 |
| Goldens exist | `ls tests/golden` | 5 golden files present |

## 4. Steps

### Step 1 — Add static preset catalog
**Covers:** AC2, AC3, AC4
**Files:**
- create `src/player/eq_presets.rs`
- edit `src/player/mod.rs` — declare `pub mod eq_presets;`

**Do:**
1. Add `Preset { name: &'static str, preamp: i8, bands: [i8; 10] }` and a `PRESETS` array of 10 entries in fixed order: Flat, Full Bass, Full Treble, Full Bass & Treble, Jazz, Rock, Blues, Pop, Classical, Folk.
2. Add `impl Preset { pub fn gains(&self) -> [i8; 11] }` returning `[preamp, bands...]`.
3. Add `pub fn find_matching(gains: &[i8; 11]) -> Option<usize>`.
4. Add tests: count is 10, names unique/non-empty, all gains within -12..=12, Flat is all zeros, matching preset found, custom curve returns `None`.

```rust
pub struct Preset {
    pub name: &'static str,
    pub preamp: i8,
    pub bands: [i8; 10],
}

pub const PRESETS: [Preset; 10] = [
    Preset { name: "Flat", preamp: 0, bands: [0, 0, 0, 0, 0, 0, 0, 0, 0, 0] },
    // ... remaining 9 presets in the fixed order ...
];

impl Preset {
    pub fn gains(&self) -> [i8; 11] { /* [preamp, bands...] */ }
}

pub fn find_matching(gains: &[i8; 11]) -> Option<usize>;
```

**Red check:** run `cargo test eq_presets::` after adding tests before module wiring; tests fail until module exists.
**Validate:** `cargo test eq_presets::`
**Expect:** exit 0.
**If it fails:** confirm module is declared in `src/player/mod.rs` and gain order is `[preamp, 60..16k]`.

### Step 2 — Add picker state to UI/app
**Covers:** AC1, AC2, AC4
**Files:**
- edit `src/app.rs` — add `PresetPicker` state and `UiState.presets`

**Do:**
1. Add `PresetPicker { cursor: usize, saved_gains: [i8; 11], saved_on: bool }`.
2. Add `pub presets: Option<PresetPicker>` to `UiState`, default `None`.
3. Add helpers `preview_preset()` (sets `ui.eq_bands` to selected preset gains, sets `ui.eq_on = true`, calls `send_eq()`) and `cancel_presets()` (restores saved gains/on, sends EQ, clears picker).

**Validate:** `cargo test app::`
**Expect:** exit 0.
**If it fails:** ensure cancel restores both gains and previous on/off state.

### Step 3 — Add action and keymap entry
**Covers:** AC1, AC5
**Files:**
- edit `src/action.rs` — add `EqPresets`
- edit `src/keymap.rs` — bind `p`

**Do:**
1. Add `Action::EqPresets` (`eq_presets`, global scope, key `p`, description "equalizer presets").
2. Update action name/scope/description/all/defaults and keymap tables.
3. Make help overlay handling treat `EqPresets` like `Help`/`Quit` so pressing `p` while help is open closes help and opens picker in one press.

**Validate:** `cargo test keymap:: && cargo test app::`
**Expect:** exit 0.
**If it fails:** update keymap completeness/conflict tests and help-overlay exception handling.

### Step 4 — Implement modal key handling
**Covers:** AC1, AC2, AC3, AC4, AC5
**Files:**
- edit `src/app.rs` — open/close/preview/cancel key behavior

**Do:**
1. On `EqPresets` dispatch: if picker open, cancel; else close help if open, then open picker with cursor at matching preset or 0, saving current gains and on/off without changing EQ.
2. In key handling, before normal keymap dispatch and alongside existing overlay handling, when picker is open handle: Up/Down (clamp), Home/End/PageUp/PageDown (jump by 10), Enter (apply/close/notice), Esc or key bound to EqPresets (cancel), Ctrl+C (still quits). Swallow all other keys.
3. `preview_preset()` updates bands, turns EQ on, sends EQ, and marks config dirty through existing path.
4. Keep existing help-overlay close behavior unchanged for other keys.

**Validate:** `cargo test app::`
**Expect:** exit 0.
**If it fails:** ensure opening does not mutate EQ; preview does; cancel restores exact previous state.

### Step 5 — Render overlay
**Covers:** AC1, AC7
**Files:**
- create `src/ui/eq_presets.rs`
- edit `src/ui/mod.rs` — export/render overlay
- edit `src/ui/equalizer.rs` — show presets context when picker open if present

**Do:**
1. Render a centered modal overlay (rounded border, glow role) with title ` eq presets ` and footer showing preview/apply/cancel keys (shorten when narrow).
2. Show one row per preset; mark cursor row with `▸` and accent/reverse style; mark the saved/origin preset with `●` when width allows.
3. Keep cursor visible on small terminals by deriving a scroll offset from cursor and available rows.
4. Render overlay after help overlay so it appears on top.

**Validate:** `cargo test ui::`
**Expect:** exit 0.
**If it fails:** clamp width/height to terminal bounds and ensure rendering never panics at small sizes.

### Step 6 — Tests for behavior and rendering
**Covers:** AC1, AC2, AC3, AC4, AC5, AC7
**Files:**
- edit `src/app.rs` tests
- edit `src/ui/eq_presets.rs` or `src/ui/mod.rs` tests
- edit `src/keymap.rs` tests as needed

**Do:**
1. Add app tests: open picker leaves bands unchanged; Down previews selected preset and turns EQ on; Esc restores previous bands and previous on/off (including initial off case); Enter keeps preset, closes, sets notice; unrelated keys swallowed while open; `p` while open cancels.
2. Add render tests: buffer contains preset names/title at normal size; small size does not panic and keeps cursor visible.
3. Keep goldens unchanged (picker closed in golden dumps).

**Validate:** `cargo test`
**Expect:** exit 0.
**If it fails:** check key swallowing order and small-terminal clamping.

### Step 7 — Final verification and docs
**Covers:** AC1, AC2, AC3, AC4, AC5, AC6, AC7
**Files:**
- edit `README.md` — document `p` and picker keys

**Do:**
1. Document preset key and overlay controls.
2. Run all required checks and confirm no golden diffs.

**Validate:** `cargo fmt --check && cargo check --all-targets && cargo clippy --all-targets -- -D warnings && cargo test`
**Expect:** all commands exit 0; `git diff --name-only -- tests/golden` is empty.
**If it fails:** stop and report.

## 5. Final validation

Run every check in order after the last step. All must pass. Paste the summary
line of each.

| # | Command | Expect |
| --- | --- | --- |
| 1 | `cargo fmt --check` | exit 0 |
| 2 | `cargo check --all-targets` | exit 0 |
| 3 | `cargo clippy --all-targets -- -D warnings` | exit 0 |
| 4 | `cargo test` | exit 0, no failures |
| 5 | `git diff --name-only -- tests/golden` | empty output |

Acceptance criteria. Each one must be proven by a check that passed. Same
mapping as the product doc §3, with the exact commands.

| AC | Proven by | Command | Expect |
| --- | --- | --- | --- |
| AC1 | picker open/render tests | `cargo test app:: && cargo test ui::` | exit 0 |
| AC2 | live preview tests | `cargo test app::` | exit 0 |
| AC3 | apply/notice tests | `cargo test app::` | exit 0 |
| AC4 | cancel restore tests | `cargo test app::` | exit 0 |
| AC5 | key swallowing/navigation tests | `cargo test app:: && cargo test keymap::` | exit 0 |
| AC6 | existing EQ config persistence | `cargo test config::` | exit 0 |
| AC7 | small-terminal render tests | `cargo test ui::` | exit 0 |
| AC2, AC4 | human listening check | manual | preview audible; cancel restores; apply persists after restart |
