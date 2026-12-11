# Build: 012 — Album order

**Product doc:** `.opencode/docs/features/12-track-order.md`
**Planned:** 2026-10-27 at commit bd5299a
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
Make newly loaded albums play in disc and track-number order instead of alphabetical title order. Tracks without track-number tags keep the previous alphabetical ordering so untagged files remain stable.

### 2.2 Read before step 1
- `src/player/mod.rs` — `Track`, `TrackSource`, and the existing `sort_key()` / `alpha_key()` behavior; copy the field style and test style.
- `src/player/playlist.rs` — `append_sorted`, `append_in_order`, and the existing sort tests; keep the "new batch only" rule.
- `src/library/mod.rs` — `TagFields`, `tag_fields`, `read_track`, and tag-reading tests; this is the local tag mapping pattern.
- `src/smb/scan.rs` — `track_for`; SMB tags reuse `library::tag_fields`.
- `src/jellyfin/mod.rs` and `src/jellyfin/test_server.rs` — Jellyfin item mapping, page query, and fixture tests; Jellyfin order stays server-owned.
- `AGENTS.md` — runtime and verification conventions (fmt/check/clippy/test, no sound card in normal tests).

### 2.3 Commands

| Purpose | Command | Pass |
| --- | --- | --- |
| Run one test file/module | `cargo test <name>` | exit 0, selected tests pass |
| Run all tests | `cargo test` | exit 0, test summary shows 0 failed |
| Lint | `cargo clippy --all-targets -- -D warnings` | exit 0, no warnings/errors |
| Typecheck or build | `cargo check --all-targets` | exit 0 |
| Format check | `cargo fmt --check` | exit 0, no diff |

### 2.4 Conventions
1. Keep the audio/render decoupling intact. Sorting changes happen in player/library/Jellyfin mapping code, not in the audio callback or render loop.
2. Do not re-sort an existing playlist. `append_sorted` sorts only the new batch; `append_in_order` remains the Jellyfin path.
3. Jellyfin tracks keep server order. The client may change the server sort request but must not client-side re-sort Jellyfin pages.
4. The mock player and golden frames stay untouched. `Playlist::from_tracks` is not changed.
5. Normal `cargo test` must not open a sound card or touch a real server; real-server/audio smokes remain `#[ignore]`d.

## 3. Preconditions
Check these before step 1. If one fails, stop and report. Do not fix it.

| Check | Command | Expect |
| --- | --- | --- |
| Clean working tree | `git status --short` | empty output |
| Base is green | `cargo test` | exit 0, 0 failed |
| Sort key exists today | `grep -n "pub fn sort_key" src/player/mod.rs` | a matching line prints |
| Playlist sorts new batches | `grep -n "append_sorted" src/player/playlist.rs` | a matching line prints |

## 4. Steps

### Step 1 — Add album position to Track
**Covers:** setup for AC1-AC10
**Files:**
- edit `src/player/mod.rs` — add `AlbumPos` and the `pos` field on `Track`

**Do:**
1. Add this type above `Track`:

```rust
/// Album position tags (plan 12): what the playlist groups and orders by
/// before falling back to [`Track::alpha_key`]. All `None` for a file
/// without such tags.
#[derive(Debug, Clone, Default, PartialEq, Eq)]
pub struct AlbumPos {
    pub album: Option<String>,
    pub album_artist: Option<String>,
    /// Disc number, `None` when missing or `0`.
    pub disc: Option<u32>,
    /// Track number on the disc, `None` when missing or `0`.
    pub number: Option<u32>,
}
```

2. Add this field at the end of `Track` after `bitrate_kbps`:

```rust
    /// Album/disc/track tags that drive the sort (plan 12).
    pub pos: AlbumPos,
```

**Validate:** `cargo check --all-targets 2>&1 | tail -5`
**Expect:** exit is non-zero at this point with missing-field `pos` errors only from existing `Track { ... }` literals (this is the expected red state before step 2).
**If it fails:** if errors are not missing-field `pos` errors, stop and report.

### Step 2 — Fix every Track literal
**Covers:** setup for AC1-AC10
**Files:**
- edit `src/app.rs` — test helpers that construct `Track`
- edit `src/jellyfin/mod.rs` — `track_from_item`
- edit `src/jellyfin/cache.rs` — test helpers
- edit `src/library/mod.rs` — `read_track`
- edit `src/smb/cache.rs` — test helpers
- edit `src/smb/scan.rs` — `track_for`
- edit `src/player/mock.rs` — demo list
- edit `src/player/playlist.rs` — test helpers
- edit `src/player/real.rs` — test helpers/literals
- edit `src/player/mod.rs` — test helpers

**Do:**
1. Add `pos: AlbumPos::default(),` (or `pos: Default::default(),` where `AlbumPos` is not in scope) as the last field of every `Track { ... }` literal.
2. Do not touch `QueuedTrack` or `MoveTrack` literals.
3. Confirm no `Track {` literal is missing `pos`.

**Validate:** `cargo test 2>&1 | tail -5`
**Expect:** exit 0 and the summary line ends with `0 failed`.
**If it fails:** use the compiler/test output to find the remaining missing-field site; add only the `pos` field.

### Step 3 — Replace sort key with album-aware key
**Covers:** AC1, AC2, AC3, AC4, AC5, AC6, AC7
**Files:**
- edit `src/player/mod.rs` — rename `sort_key` to `alpha_key`, add `SortKey`, add new `sort_key`, `album_group`, `folder_key`, and tests
- edit `src/player/playlist.rs` — update test comment only (`sort_key` -> `alpha_key` wording)
- edit `src/library/mod.rs` — update any `sort_key()` string assertion to `alpha_key()`

**Do:**
1. Rename the existing `pub fn sort_key(&self) -> String` to `pub fn alpha_key(&self) -> String`. Keep its body exactly. Change its first doc line to: `/// Today's alphabetical order (plans 02/08/10), used as the tie-break and as the whole key when a track has no track number.`
2. Add `SortKey`:

```rust
/// What [`Playlist::append_sorted`][crate::player::playlist::Playlist::append_sorted]
/// sorts on (plan 12): album group, disc, track number, then today's
/// alphabetical key. Field order is the comparison order.
#[derive(Debug, Clone, PartialEq, Eq, PartialOrd, Ord)]
pub struct SortKey {
    group: String,
    disc: u32,
    number: u32,
    alpha: String,
}
```

3. Add `sort_key()`, `album_group()`, and `folder_key()` to `impl Track` exactly as specified in the source plan (group by album artist+album lowercased when album tag exists, else folder key; missing disc defaults to 1 for numbered tracks; missing number uses the alpha-key fallback shape with `disc: 0, number: 0`; SMB folder key drops the file name; Jellyfin falls back to alpha key for folder).
4. Do not change `append_sorted` logic in `playlist.rs`; `sort_by_cached_key(Track::sort_key)` must continue to work with the new `Ord` key.
5. Update old tests that expected a `String` sort key to call `alpha_key()`.

**Validate:** `cargo test sort_key -- --nocapture 2>&1 | tail -10`
**Expect:** exit 0 and the selected sort-key tests pass with 0 failed.
**If it fails:** check field order in `SortKey` (it is the comparison order) and the `None`-number fallback shape; stop and report if `append_sorted` no longer compiles.

### Step 4 — Read album/disc/track tags for local files
**Covers:** AC9, AC10
**Files:**
- edit `src/library/mod.rs` — `TagFields`, `tag_fields`, `read_track`, tests

**Do:**
1. Add `pub pos: crate::player::AlbumPos,` to `TagFields`.
2. In `tag_fields`, inside the existing `if let Some(tag) = ...` block, after `title`, add:

```rust
        fields.pos.album = clean(tag.album().as_deref());
        fields.pos.album_artist = clean(tag.get_string(ItemKey::AlbumArtist));
        fields.pos.disc = tag.disk().filter(|n| *n > 0);
        fields.pos.number = tag.track().filter(|n| *n > 0);
```

3. In `read_track`, set `pos: fields.pos,`.
4. Add a test that writes tags with lofty (`TagType::Id3v2`, `AlbumArtist`, disc 2, track 3) to a WAV/temp file and asserts the fields read back; add a case where track 0 reads back as `None`.

**Validate:** `cargo test library:: -- --nocapture 2>&1 | tail -10`
**Expect:** exit 0, library tests pass including the new tag-fields test, 0 failed.
**If it fails:** check lofty 0.25.4 API names (`Accessor::album/track/disk`, `Tag::get_string(ItemKey::AlbumArtist)`); if WAV tag writing is unsupported in this version, use a container lofty can write in the test and keep the same assertions.

### Step 5 — Pass album position through SMB scan
**Covers:** AC7, AC9
**Files:**
- edit `src/smb/scan.rs` — `track_for`

**Do:**
1. In `track_for`, replace the default `pos` with `pos: fields.pos,`.
2. Do not add a duplicate tag parser; SMB continues to use `library::tag_fields`.

**Validate:** `cargo check --all-targets && cargo test smb:: -- --nocapture 2>&1 | tail -10`
**Expect:** exit 0 for check and SMB tests pass with 0 failed.
**If it fails:** confirm `track_for` still receives `TagFields` from `library::tag_fields`; stop and report if the SMB test fixtures need a shape change.

### Step 6 — Make Jellyfin server order album-aware
**Covers:** AC8
**Files:**
- edit `src/jellyfin/mod.rs` — `Item`, `Client::page` query, `track_from_item`, tests/comments
- edit `src/jellyfin/test_server.rs` — fixture JSON
- edit `src/player/playlist.rs` — comment update only
- edit `src/player/mod.rs` — `AppendInOrder` comment update only

**Do:**
1. Add `album`, `index_number`, `parent_index_number` (`Option<String>`, `Option<i64>`, `Option<i64>`) to `Item`.
2. Change the library page sort query from `SortBy=Artist,SortName` to `SortBy=AlbumArtist,Album,ParentIndexNumber,IndexNumber,SortName`.
3. In `track_from_item`, build an `AlbumPos` before `album_artist` is moved for the artist fallback: trim album/album artist, convert disc/track numbers with `u32::try_from`, treat zero as missing, and store in `Track.pos`.
4. Update comments/docs that still say `Artist,SortName` to the new order.
5. Extend the Jellyfin fixture so item1 has album/disc/track values and item2 does not; assert mapped `pos` in the existing parsing test.

**Validate:** `cargo test jellyfin:: -- --nocapture 2>&1 | tail -10`
**Expect:** exit 0, Jellyfin tests pass, and the page/mapping test proves album-aware sort request and mapped `pos`.
**If it fails:** inspect the JSON field names against the `PascalCase` serde rename; keep fields optional.

### Step 7 — Add sort-order and playlist regression tests
**Covers:** AC1, AC2, AC3, AC4, AC5, AC6, AC7, AC10
**Files:**
- edit `src/player/mod.rs` — sort-key unit tests
- edit `src/player/playlist.rs` — playlist ordering test

**Do:**
1. Add a small `numbered(...)` test helper in `player/mod.rs` tests.
2. Add tests named/described by the plan: `disc_then_number_within_an_album`, `missing_disc_counts_as_disc_one`, `track_number_beats_title_alphabet`, `no_number_falls_back_to_alpha_key`, `album_artist_separates_same_named_albums`, `folder_groups_numbered_tracks_without_album_tag`, `smb_folder_key_drops_the_file_name`.
3. Add `append_sorted_orders_albums_by_disc_and_track` in `playlist.rs` tests.
4. Keep existing playlist stability tests unchanged.

**Validate:** `cargo test player:: -- --nocapture 2>&1 | tail -10`
**Expect:** exit 0, new and existing player/playlist tests pass with 0 failed.
**If it fails:** read the failing ordering assertion; adjust only the new sort-key logic if it contradicts the product ACs, otherwise stop and report.

### Step 8 — Update docs
**Covers:** docs
**Files:**
- edit `README.md` — describe album/disc/track ordering and Jellyfin server sort
- edit `AGENTS.md` — mention `Track::sort_key`/`SortKey`/`alpha_key` in player boundary and refresh test count
- edit `CHANGELOG.md` — add the shipped ordering note if the project changelog records features

**Do:**
1. Update the playlist/load behavior description to say tracks sort by album, disc, track number, and tracks with no track number keep the `artist - title` / path order.
2. Update the Jellyfin description to the new server sort order.
3. Update AGENTS player boundary text to mention `Track::sort_key` (`SortKey`: album group -> disc -> number -> `alpha_key`).
4. Update the test-count line in AGENTS to the real `cargo test` count.

**Validate:** `grep -n "album group -> disc -> number -> \`alpha_key\`" AGENTS.md && grep -n "AlbumArtist,Album,ParentIndexNumber,IndexNumber,SortName" README.md`
**Expect:** both grep commands print matching lines.
**If it fails:** stop and report which document still has stale wording.

## 5. Final validation
Run every check in order after the last step. All must pass. Paste the summary
line of each.

| # | Command | Expect |
| --- | --- | --- |
| 1 | `cargo fmt --check` | exit 0 |
| 2 | `cargo clippy --all-targets -- -D warnings` | exit 0 |
| 3 | `cargo test` | exit 0, 0 failed |
| 4 | `grep -n "append_in_order" src/player/playlist.rs` | matching line shows Jellyfin path still uses append_in_order |

Acceptance criteria. Each one must be proven by a check that passed. Same
mapping as the product doc §3, with the exact commands.

| AC | Proven by | Command | Expect |
| --- | --- | --- | --- |
| AC1 | `append_sorted_orders_albums_by_disc_and_track` | `cargo test append_sorted_orders_albums_by_disc_and_track -- --nocapture` | pass |
| AC2 | `missing_disc_counts_as_disc_one` | `cargo test missing_disc_counts_as_disc_one -- --nocapture` | pass |
| AC3 | `track_number_beats_title_alphabet` | `cargo test track_number_beats_title_alphabet -- --nocapture` | pass |
| AC4 | `no_number_falls_back_to_alpha_key` | `cargo test no_number_falls_back_to_alpha_key -- --nocapture` | pass |
| AC5 | `album_artist_separates_same_named_albums` | `cargo test album_artist_separates_same_named_albums -- --nocapture` | pass |
| AC6 | `folder_groups_numbered_tracks_without_album_tag` | `cargo test folder_groups_numbered_tracks_without_album_tag -- --nocapture` | pass |
| AC7 | `smb_folder_key_drops_the_file_name` | `cargo test smb_folder_key_drops_the_file_name -- --nocapture` | pass |
| AC8 | Jellyfin mapping/query tests | `cargo test jellyfin:: -- --nocapture` | pass |
| AC9 | `tag_fields_reads_album_disc_and_track` | `cargo test tag_fields_reads_album_disc_and_track -- --nocapture` | pass |
| AC10 | `tag_fields_reads_album_disc_and_track` (zero treated as missing) | `cargo test tag_fields_reads_album_disc_and_track -- --nocapture` | pass |
