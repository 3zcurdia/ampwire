# Build: 02 — Playlist loading and editing

**Product doc:** `.opencode/docs/features/02-playlist-loading.md`
**Planned:** 2026-10-22 (retroactive build record; original plan noted implementation in working tree, no commit hash recorded)
**Steps:** 8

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
Let a local listener load real audio files/folders into Ampwire, see useful track rows, and manage the playlist (open/add/delete/clear/reorder/filter) without real playback yet. This turns the mock UI shell into a usable library front end.

### 2.2 Read before step 1
- `AGENTS.md` — boundaries: disk work runs on a thread, polled from `App::tick`; UI reads snapshot only.
- `.opencode/docs/architecture.md` — Player/Library domain model and config/command conventions.
- `src/player/mod.rs` — existing `Track`/snapshot/command types to evolve.
- `src/player/mock.rs` — mock backend that must keep deterministic demo behavior.
- `src/app.rs` — tick/dispatch loop where scan polling and prompt handling belong.
- `src/ui/playlist.rs` — row rendering, cursor, filter/notice behavior.
- `src/main.rs` — CLI positional path handling.

### 2.3 Commands

| Purpose | Command | Pass |
| --- | --- | --- |
| Run one test file | `cargo test --test golden` | exit 0 |
| Run all tests | `cargo test` | exit 0 |
| Lint | `cargo clippy --all-targets -- -D warnings` | exit 0 |
| Typecheck or build | `cargo check --all-targets` | exit 0 |
| Format check | `cargo fmt --check` | exit 0 |

### 2.4 Conventions
1. **Background I/O only off UI thread.** File system scans and tag reads run in a worker thread and report over `std::sync::mpsc`; `App::tick` polls them.
2. **Player owns playlist mutations.** App sends `PlayerCommand`s; it does not mutate playlist internals directly.
3. **No panic on bad files.** Unreadable/tagless/0-byte supported files become fallback tracks; unreadable dir entries increment skipped count.
4. **Stable display fallback.** Display name is `artist - title` only when both present; otherwise file stem; unknown duration renders as `--:--`.
5. **Demo/dump remain deterministic.** `--demo` and `--dump` keep mock playlist behavior and do not depend on user filesystem state.

## 3. Preconditions
Check these before step 1. If one fails, stop and report. Do not fix it.

| Check | Command | Expect |
| --- | --- | --- |
| On project repo | `git rev-parse --is-inside-work-tree` | `true` |
| Base compiles | `cargo check --all-targets` | exit 0 |
| Golden baseline exists | `test -f tests/golden/104x18.txt && echo ok` | `ok` |

## 4. Steps

### Step 1 — Add metadata/scan dependencies
**Covers:** setup
**Files:**
- edit `Cargo.toml`

**Do:**
1. Add `lofty` and `walkdir` dependencies.
2. Keep `tempfile` as dev-dependency for scanner tests.

**Validate:** `cargo check --all-targets`
**Expect:** exit 0
**If it fails:** confirm the resolved `lofty` API version and adjust imports in step 4 (do not guess feature names).

### Step 2 — Enrich track model and snapshot sharing
**Covers:** AC3, AC4
**Files:**
- edit `src/player/mod.rs`
- edit `src/player/mock.rs`
- edit `src/ui/player.rs`
- edit `src/ui/playlist.rs`
- edit `src/app.rs`

**Do:**
1. Replace the old `Track` shape with:
   - `TrackId = u64`
   - `TrackSource::Local(PathBuf)` (remote variant comes later)
   - `Track { id, source, artist, title, duration }`
2. Add `Track::next_id()`, `display_name()`, and `sort_key()` with the rules from the product doc.
3. Change `PlayerSnapshot.tracks` to `Arc<Vec<Track>>`.
4. Update mock/demo track construction so rendered text remains the same as before (goldens unchanged).

**Validate:** `cargo test player:: && cargo test --test golden`
**Expect:** exit 0
**If it fails:** check every `Track { ... }` literal (`grep -rn "Track {" src`) and keep mock display strings identical.

### Step 3 — Add Playlist owner and player commands
**Covers:** AC5, AC6, AC7
**Files:**
- create `src/player/playlist.rs`
- edit `src/player/mod.rs`
- edit `src/player/mock.rs`

**Do:**
1. Create `Playlist` with `tracks: Arc<Vec<Track>>` and `current: Option<usize>`.
2. Implement: `new`, `tracks`, `len`, `is_empty`, `current`, `set_current`, `append_sorted`, `remove`, `clear`, `move_up`, `move_down`, `replace`, and `from_tracks` (preserves given order for deterministic mocks).
3. Make `append_sorted` sort only the new batch by `sort_key`, then append.
4. Add `PlayerCommand` variants: `AddTracks(Vec<Track>)`, `ReplaceTracks(Vec<Track>)`, `RemoveTrack(usize)`, `ClearPlaylist`, `MoveTrack { from, up }`. Remove `Copy` from `PlayerCommand` if needed; keep `Clone`.
5. Move mock playlist ownership into `Playlist` and implement the new commands. `ReplaceTracks(non-empty)` behaves like replace + play first track.

**Validate:** `cargo test player::playlist`
**Expect:** exit 0, playlist mutation/current-bookkeeping tests pass
**If it fails:** focus on current-index adjustment after remove/move/replace.

### Step 4 — Implement library scanner
**Covers:** AC1, AC2, AC4, AC9, AC10
**Files:**
- create `src/library/mod.rs`
- edit `src/main.rs`

**Do:**
1. Add `library` module.
2. Implement:
   - `is_audio(path) -> bool` for `wav/mp3/m4a/flac` case-insensitive.
   - `is_apple_double(path) -> bool` for `._*` sidecars.
   - `read_track(path) -> Track` using `lofty`; on metadata error return fallback track (`artist/title None`, duration None, display name from stem).
   - `ScanMsg::{Progress { found }, Done { tracks, skipped }}`
   - `spawn_scan(paths, tx)` that walks dirs recursively (`follow_links(false)`), skips AppleDouble sidecars, emits progress every 50 files, never panics, and sends `Done`.
3. Do not sort in the scanner; sorting is owned by `Playlist::append_sorted`.

**Validate:** `cargo test library::`
**Expect:** exit 0, scanner tests pass (nested dirs, mixed case, non-audio ignored, 0-byte/tagless file yields fallback track)
**If it fails:** ensure `lofty` tag access matches the resolved version (`Cow<str>` handling may be needed).

### Step 5 — Add prompt/filter UI state and key handling
**Covers:** AC5, AC6, AC8, AC9
**Files:**
- edit `src/action.rs`
- edit `src/keymap.rs`
- edit `src/app.rs`
- edit `src/ui/mod.rs`

**Do:**
1. Add prompt state (`Open`, `Add`, `Find`) and active filter to `UiState`.
2. Add actions/key bindings: `D` clear playlist, `Shift+Up/Down` move track, `Esc` clear filter (and close prompt when open). Keep existing `l/a/d//` actions but update descriptions.
3. When prompt is open, handle text editing keys (`Esc`, `Enter`, `Backspace`, `Char`) before normal keymap dispatch. `Find` updates filter live on each keystroke.
4. Submitting Open/Add expands leading `~`/`~/` via `HOME`, rejects missing path with a notice, otherwise starts a scan.

**Validate:** `cargo test keymap:: && cargo test app::`
**Expect:** exit 0
**If it fails:** ensure `shift+up/down` bindings do not conflict with plain arrows; key matching must distinguish shifted special keys where needed.

### Step 6 — Wire scan polling and playlist commands in App
**Covers:** AC1, AC5, AC6, AC7, AC8, AC9
**Files:**
- edit `src/app.rs`
- edit `src/main.rs`

**Do:**
1. Add scan state (`scan_rx`, scan mode replace/append). `load_paths(paths, mode)` refuses to start a second scan while one is running.
2. Poll scan messages in `tick()`: progress updates notice; done applies `ReplaceTracks` or `AddTracks`, updates notices/counts, clears scan state.
3. Introduce `visible_indices()` based on active filter; make cursor/selection/delete operate on visible rows. Block reorder while filter is active with a notice.
4. CLI positional args (`--dump` excluded) call `load_paths(..., Replace)` in normal session mode. `--demo`/`--dump` keep mock data.

**Validate:** `cargo test app::`
**Expect:** exit 0
**If it fails:** clamp cursor/scroll after list mutations and after filter changes.

### Step 7 — Render playlist prompts/filter/empty states
**Covers:** AC3, AC4, AC8, AC9, AC10
**Files:**
- edit `src/ui/playlist.rs`
- edit `src/ui/mod.rs`
- edit `src/ui/player.rs`

**Do:**
1. Render row text from `display_name()` and right-aligned duration (`m:ss` or `--:--`).
2. Render only visible rows when filter is active; keep now-playing marker based on real track index.
3. Show prompt text in bottom border when prompt is open; show `filter:` label when active; show empty-playlist hint `empty — press l to open a file or folder`.
4. Show `no matches` when filter matches nothing.

**Validate:** `cargo test --test golden && cargo test ui::`
**Expect:** exit 0
**If it fails:** ensure the demo/mock rendering remains unchanged for existing golden frames.

### Step 8 — Docs and full checks
**Covers:** docs
**Files:**
- edit `README.md`

**Do:**
1. Document CLI path loading and playlist keys (`l`, `a`, `d`, `D`, `/`, `Esc`, `Shift+Up/Down`).
2. Keep status notes aligned with "mock playback, real playlist loading".

**Validate:** `cargo fmt --check && cargo check --all-targets && cargo clippy --all-targets -- -D warnings && cargo test`
**Expect:** all commands exit 0
**If it fails:** fix formatting/lints/tests without weakening assertions.

## 5. Final validation
Run every check in order after the last step. All must pass. Paste the summary
line of each.

| # | Command | Expect |
| --- | --- | --- |
| 1 | `cargo fmt --check` | exit 0 |
| 2 | `cargo check --all-targets` | exit 0 |
| 3 | `cargo clippy --all-targets -- -D warnings` | exit 0 |
| 4 | `cargo test` | exit 0 |

Acceptance criteria. Each one must be proven by a check that passed. Same
mapping as the product doc §3, with the exact commands.

| AC | Proven by | Command | Expect |
| --- | --- | --- | --- |
| AC1 | app/session load path tests | `cargo test app::` | exit 0 |
| AC2 | scanner filesystem tests | `cargo test library::` | exit 0 |
| AC3 | display name + playlist render tests | `cargo test player:: && cargo test ui::` | exit 0 |
| AC4 | fallback name/duration tests | `cargo test player:: && cargo test library::` | exit 0 |
| AC5 | Open replace behavior tests | `cargo test app::` | exit 0 |
| AC6 | append_sorted/add semantics tests | `cargo test player::playlist && cargo test app::` | exit 0 |
| AC7 | remove/move/clear bookkeeping tests | `cargo test player::playlist && cargo test app::` | exit 0 |
| AC8 | filter selection/delete tests | `cargo test app::` | exit 0 |
| AC9 | missing path/no-audio notice tests | `cargo test app:: && cargo test library::` | exit 0 |
| AC10 | 0-byte/tagless scan fallback tests | `cargo test library::` | exit 0 |

## 6. Legacy deviation notes

The original plan recorded these implementation deviations (preserved for factual history):

1. `src/ui/player.rs` also changed because enriched `Track` fields affected marquee/seek/remaining-time rendering; docs/index files were also updated.
2. `App::new_session()` was added so existing tests using `App::new(..., false)` kept the deterministic mock playlist; only real entrypoint used the empty real session path.
3. `Playlist` gained `from_tracks()`, `is_empty()`, and test-only `set_title()` to preserve deterministic mock ordering and test ergonomics.
4. `MockPlayer::handle` was split so Add/Replace work on an empty playlist.
5. `Key::matches` was tightened so `shift+up/down` and shifted chars behave correctly (preventing conflicts/missed move actions).
6. `SeekBy` also clamps when duration is unknown (180 s assumed).
7. A filter with zero matches renders a dim `no matches` row; border totals still show unfiltered count.
8. `~` expansion supports only bare `~` and `~/...`.
9. Scroll resets with cursor on Replace/Clear/ClearFilter/live-filter typing.
10. `lofty` resolved to 0.25.4 (`Cow<str>` handling).
11. Post-plan fix: AppleDouble `._*` sidecars are skipped during scans.
