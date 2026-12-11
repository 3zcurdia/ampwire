# Feature: 02 — Playlist loading and editing

**Status:** done
**Author:** plan agent (legacy plan, retroactively formatted)
**Date:** 2026-10-22
**Architecture version:** commit b38a6f1 of `.opencode/docs/architecture.md`
**Build doc:** `.opencode/docs/builds/02-playlist-loading.md`

---

## 1. Product requirements

### 1.1 Problem
After the UI shell existed, Ampwire could only show a fake playlist. A listener needs to point the app at real music files or folders and manage the resulting list so the player has something meaningful to play. Without loading and basic playlist controls, the app cannot move from demo to real use.

### 1.2 Users and roles
- **Local listener (primary):** launches Ampwire with paths or adds paths from inside the app, browses the playlist, and edits/filter the list with the keyboard.
- **Unauthenticated visitor:** not applicable. Local terminal application with no accounts.
- **Outsider / other user:** not applicable. No multi-user access.

### 1.3 User stories
- As a local listener, I want to launch Ampwire with a file or folder path so that my music appears in the playlist immediately.
- As a local listener, I want to open or add paths from inside the app so that I can change or grow the playlist without restarting.
- As a local listener, I want each row to show a useful name and duration so that I can recognize tracks even when tags are missing.
- As a local listener, I want to delete, clear, reorder, and filter tracks so that I can shape what I am about to listen to.
- As a local listener, I want bad or unsupported files to be skipped safely so that one broken file does not block loading.

### 1.4 Acceptance criteria
1. Given a user launches `ampwire` with one or more file/folder paths, when startup completes scanning, then supported audio files are loaded into the playlist and shown in the UI.
2. Given a directory path, when it is scanned, then supported audio files (`wav`, `mp3`, `m4a`, `flac`, case-insensitive) are discovered recursively, symlinks are not followed, and non-audio files are ignored.
3. Given a supported file with artist and title tags, when it is shown in the playlist, then the row displays `artist - title` and a duration when known.
4. Given a supported file missing usable tags or duration, when it is shown in the playlist, then the row displays the file stem and `--:--` for unknown duration.
5. Given the user submits `Open` (`l`) with a valid path, when the scan completes, then the current playlist is replaced with the new sorted tracks and playback selection starts at the first track.
6. Given the user submits `Add` (`a`) with a valid path, when the scan completes, then the new tracks are sorted among themselves and appended after the existing list without starting playback.
7. Given the user presses delete/clear/move actions in playlist scope, when a track is selected, then the playlist updates correctly and the current-track marker/cursor remain consistent.
8. Given the user types in the Find prompt, when characters change, then the playlist view filters live by case-insensitive display name and selection actions operate on the visible rows.
9. Given a path does not exist or a scan finds no supported audio, when the action completes, then the app shows a clear notice and does not crash or corrupt the existing playlist.
10. Given a malformed/tagless supported file (including a 0-byte audio file) is scanned, when metadata is read, then it still produces a playlist row using fallback name/duration rather than failing the whole scan.

### 1.5 Out of scope
- Real audio playback (tracks do not produce sound in this feature).
- Persisting the playlist between runs.
- Network sources (Jellyfin/SMB).
- Advanced sorting modes beyond the defined append/sort-key behavior.
- Following symlinks.

### 1.6 Open questions resolved

| # | Question | Answer |
| --- | --- | --- |
| Q1 | Which formats are supported for loading? | `wav`, `mp3`, `m4a`, `flac` (case-insensitive). |
| Q2 | How should directory scanning behave? | Recursive, do not follow symlinks, include hidden files (except AppleDouble `._*` sidecars, which are skipped as a post-plan fix). |
| Q3 | How should track names be chosen? | Use `artist - title` only when both tags are present; otherwise use the file stem. |
| Q4 | What do `Open` and `Add` mean? | `Open` replaces the playlist and starts at track 1; `Add` appends sorted tracks and does not start playback. |
| Q5 | Is the playlist persisted? | No, out of scope. |

---

## 2. Design decisions

Plain language. The build doc contains the exact file and test layout.

### 2.1 Design considered

**Option A:** Introduce a `Playlist` data owner and a background scanner that sends progress/done messages over a channel; the UI/app polls messages and applies `AddTracks`/`ReplaceTracks` commands to the player backend.
**Option B:** Scan paths synchronously on the UI thread and mutate the mock player's vector directly.

**Chosen:** A, because scanning can touch large directories and metadata reads can be slow; keeping it off the UI thread preserves responsiveness and matches the architecture's "disk work runs on a thread, polled from `App::tick`" rule. A dedicated `Playlist` also makes plan 03's real player reuse the same mutation rules.

### 2.2 What changes

- **Data:** `Track` gains a stable id, source (`Local` path for now), optional artist/title, and optional duration. A `Playlist` owns track rows and current index. Player snapshots carry shared playlist data (`Arc<Vec<Track>>`) to avoid cloning every frame.
- **Behavior and rules:** Paths are scanned in a worker thread; supported audio files become tracks with tag-derived or fallback display names. `Open` replaces, `Add` appends (new batch sorted by `sort_key`). Delete/clear/move keep current-track bookkeeping consistent. Filter is a live case-insensitive view over display names; reorder is blocked while a filter is active.
- **Screens and routes:** Playlist panel gains prompt states for Open/Add/Find, filter label, empty-playlist hint, and loading/no-audio/not-found notices. CLI accepts positional paths as an initial Open.
- **Access:** None. Local single-user terminal app.
- **Background work:** A scan worker walks paths and reads tags via lofty, emitting progress and final results over `std::sync::mpsc`. It never panics on unreadable entries; it counts skipped files.
- **Configuration:** None.

### 2.3 External dependencies
- **Filesystem:** local paths are read for scanning and metadata. Missing paths produce a user-facing notice.
- **`lofty` tag reader:** reads tags/duration. Any metadata read error yields a fallback track row (file stem, no duration) rather than aborting the scan.
- **`walkdir`:** recursive directory traversal; symlinks are not followed.

### 2.4 Assumptions and risks
- Assumes metadata-less but supported files may still be playable later; scan therefore keeps them.
- Risk: large scans can feel unresponsive if done on the UI thread. Mitigation: background worker + progress notices.
- Risk: filter/reorder interactions can corrupt cursor/current-track mapping. Mitigation: cursor operates on visible indices and unit tests cover filtered delete/select/move.

---

## 3. How we verify

| AC | What proves it | Kind |
| --- | --- | --- |
| AC1 | CLI/session load path starts a scan and replaces mock-empty playlist with discovered tracks. | test |
| AC2 | Scanner tests cover nested dirs, mixed-case extensions, non-audio ignored, symlinks not followed. | test |
| AC3 | `display_name`/row rendering uses `artist - title` when both tags exist. | test |
| AC4 | `display_name` falls back to file stem; missing duration renders as `--:--`. | test |
| AC5 | App dispatch/scan handling for Open replaces tracks and selects first track. | test |
| AC6 | `Playlist::append_sorted` sorts only the new batch; Add path leaves existing order intact and does not autoplay. | test |
| AC7 | Playlist unit tests cover remove/move/current bookkeeping; app tests cover delete/clear/reorder behavior. | test |
| AC8 | App tests cover live filter narrowing and selecting/deleting the correct real track under filter. | test |
| AC9 | Missing-path submit and empty scan produce notices; no panic. | test |
| AC10 | Scanner tests accept 0-byte/tagless audio and return fallback track rows. | test |

---

## 4. Deviations

None — built before the product/build doc split; no per-step deviations were recorded.

---

## 5. Drifts

None. This feature was built before drift tracking existed; no per-step drift records were captured.
