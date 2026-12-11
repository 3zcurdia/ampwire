# Feature: 012 — Album order

**Status:** done
**Author:** plan agent (legacy plan, retroactively formatted)
**Date:** 2026-10-27
**Architecture version:** commit b38a6f1 of `.opencode/docs/architecture.md`
**Build doc:** `.opencode/docs/builds/12-track-order.md`

---

## 1. Product requirements

### 1.1 Problem
When a person loads an album into Ampwire, the tracks can play in alphabetical title order instead of the order the artist intended. That breaks album listening: multi-disc albums and albums whose track names do not sort alphabetically play in a confusing sequence. The player needs to respect album order when track-number information exists, while keeping the familiar alphabetical ordering for files that have no track-number tags.

### 1.2 Users and roles
- **Listener (local session user):** loads local folders, SMB shares, or a Jellyfin library and expects tracks to play in a sensible order.
- **Unauthenticated visitor / outsider:** nothing. Ampwire is a local terminal application with no remote access and no user accounts.

### 1.3 User stories
- As a listener, I want an album I load to play in disc and track-number order so that I hear it the way it was released.
- As a listener, I want tracks without track-number tags to keep their previous alphabetical order so that untagged files do not become randomly shuffled.
- As a listener, I want Jellyfin library tracks to arrive in the same album-aware order so that server and local libraries behave consistently.

### 1.4 Acceptance criteria
1. Given a loaded batch that contains numbered tracks from the same album, when the playlist is built, then tracks play in disc order and then track-number order within each disc.
2. Given a track whose disc number is missing but whose track number is present, when it is sorted, then it is treated as disc 1 so it groups with disc 1 tracks from the same album.
3. Given tracks in the same album where titles would sort differently than track numbers, when the playlist is built, then track number decides the order, not the title.
4. Given a track with no track number, when it is sorted, then its position follows the same alphabetical key used before this feature (artist and title, or the path or URL fallback).
5. Given two different albums with the same album name but different album artists, when they are loaded together, then their tracks do not interleave.
6. Given numbered tracks with no album tag that come from different folders, when they are sorted, then tracks are grouped by folder and ordered by track number within each folder.
7. Given an SMB track with no album tag but a track number, when it is sorted, then it groups by the SMB folder (the URL without the file name) instead of mixing with unrelated folders.
8. Given a Jellyfin library load, when tracks are fetched, then the server is asked for album-aware ordering and the client keeps that server order without re-sorting.
9. Given a local audio file with album, album artist, disc, and track tags, when the library reads it, then those values are stored on the track.
10. Given a track number or disc number of zero, when tags are read, then that value is treated as missing.

### 1.5 Out of scope
- Showing track numbers in playlist rows.
- A user-selectable sort mode.
- Re-sorting tracks that are already in the playlist.
- Compilation detection beyond the album-artist tag.
- Changing the mock/demo player's fixed ordering or golden frames.

### 1.6 Open questions resolved

| # | Question | Answer |
| --- | --- | --- |
| Q1 | How should tracks be ordered when only some have track numbers? | Group by album first, then sort numbered tracks by disc and track number; tracks with no track number keep the previous alphabetical key. |
| Q2 | What counts as the album group when album tags are missing? | Use the containing folder (local parent directory, or the SMB URL without its last segment). Jellyfin rows without a folder fall back to the alphabetical key. |
| Q3 | How should missing or zero disc/track numbers be treated? | Missing disc counts as disc 1. A disc or track number of zero is treated as missing. |
| Q4 | Should Jellyfin tracks be re-sorted by the client? | No. The server request asks for album-aware order and the client keeps server order. |

---

## 2. Design decisions

### 2.1 Design considered

**Option A:** Sort only by disc and track number. This is simple, but in a mixed library it would group every album's track 1 together, which is worse than the old behavior.

**Option B:** Sort by an album group first, then disc, then track number, then fall back to the existing alphabetical key when track number is missing. This preserves album playback and keeps untagged files stable.

**Chosen:** B, because it fixes album playback without breaking untagged libraries. It follows the architecture rule that the playlist owns ordering and that existing load behavior should remain predictable (`architecture.md §4`, player boundary and "no re-sort of existing playlist" behavior).

### 2.2 What changes
- **Data:** Tracks carry album position information: album name, album artist, disc number, and track number. Missing or zero disc/track values are treated as absent. The sort key becomes an ordered value: album group, disc, track number, then the existing alphabetical key.
- **Behavior and rules:** New batches added through the normal local/SMB append path are ordered by the new sort key. Tracks with no track number keep the previous alphabetical ordering. Existing playlist contents are still not re-sorted when a new batch is added. Jellyfin loading continues to append in server order, but the Jellyfin request asks the server to sort by album artist, album, disc, track number, then sort name.
- **Screens and routes:** None. The playlist and loading commands look the same; only the resulting order changes.
- **Access:** None.
- **Background work:** None. Tag reading happens in the existing local and SMB scan workers.
- **Configuration:** None.

### 2.3 External dependencies
**Jellyfin server (existing):** Ampwire relies on the server to honor the requested sort fields for library pages. If the server ignores those sort fields, Jellyfin tracks still load in the order the server returns; local and SMB ordering is unaffected. The Jellyfin client module owns the request.

### 2.4 Assumptions and risks
- Assumes the tag reader used by local and SMB scans can read album, album artist, disc, and track fields for the supported formats. If a format cannot expose those fields, the track falls back to the alphabetical key.
- Assumes Jellyfin item fields for album, index number, and parent index number are present when the server has them. Missing fields are treated as absent.
- Risk: grouping by folder for untagged files is a heuristic. It keeps numbered files from one folder together, but it cannot infer album intent when tags are absent.

---

## 3. How we verify

| AC | What proves it | Kind |
| --- | --- | --- |
| AC1 | A playlist ordering test loads a scrambled same-album batch and the resulting order is disc 1 tracks in number order followed by disc 2 tracks in number order. | test |
| AC2 | A sort-key test shows a track with no disc and track number 2 sorts between disc 1 track 1 and disc 1 track 3 in the same album. | test |
| AC3 | A sort-key test shows same-album track 1 titled "Zebra" sorts before track 2 titled "Apple". | test |
| AC4 | A sort-key test shows a track with no track number compares by the alphabetical key, matching previous behavior. | test |
| AC5 | A sort-key test shows two same-named albums with different album artists do not interleave. | test |
| AC6 | A sort-key test shows numbered untagged tracks from different folders group by folder and keep track-number order inside each folder. | test |
| AC7 | A sort-key test shows an SMB numbered track with no album tag uses the SMB folder path as its group. | test |
| AC8 | The Jellyfin client test proves the library request uses the album-aware sort fields, and the item mapping test proves album position fields are stored while the client still appends pages in server order. | test |
| AC9 | A library tag-reading test writes album, album artist, disc, and track tags to a file and reads them back with the expected values. | test |
| AC10 | The same library tag-reading test (or a companion case) proves a track number of zero is stored as missing. | test |

---

## 4. Deviations

None — built before the product/build doc split; no per-step deviations were recorded.

---

## 5. Drifts

None.
