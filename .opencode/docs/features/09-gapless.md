# Feature: 009 — Gapless playback

**Status:** done
**Author:** plan agent (legacy plan, retroactively formatted)
**Date:** 2026-10-23
**Architecture version:** commit b38a6f1 of `.opencode/docs/architecture.md`
**Build doc:** `.opencode/docs/builds/09-gapless.md`

---

## 1. Product requirements

### 1.1 Problem
Track transitions reopened the audio device and waited for the next track to be probed/decoded after the previous one finished. That created audible silence between tracks, even when albums were meant to flow continuously. The player also paid avoidable device-setup cost on every transition.

### 1.2 Users and roles
- **Local listener (interactive terminal user):** hears continuous playback across compatible adjacent tracks and sees the track/title/clock switch at the moment the next track is actually heard.
- **Script/CLI user (`--status`, `--ctl`, `--dump`):** observes normal playback status; no new commands.
- **Unauthenticated visitor / outsider:** nothing. Ampwire is a local single-user program with no accounts or remote access.

### 1.3 User stories
- As a local listener, I want consecutive same-format tracks to play without a gap so that albums flow naturally.
- As a local listener, I want the displayed track and timer to change when the new track is actually heard so that UI and audio stay in sync.
- As a local listener, I want incompatible tracks to still play reliably so that gapless never breaks playback.
- As a local listener, I want remote/cached tracks to benefit from gapless when possible so that continuous playback is not local-only.

### 1.4 Acceptance criteria
1. Given two consecutive tracks have the same sample rate and channel count, when the first reaches its end, then the next track's audio follows continuously with no device reopen and no silent gap.
2. Given a queued next track crosses the boundary, when audio reaches the boundary, then the current track, format line, and clock switch at that moment and not earlier.
3. Given the next track has a different sample rate or channel count, when the current track ends, then playback falls back to the normal reopen/load path and the next track still plays.
4. Given the play order changes, playback is stopped, a track is loaded manually, or a seek/queue-invalidating action occurs, when the previous next track is no longer valid, then the stale queued track is not played.
5. Given a remote track is in stream-pure mode, when a gapless boundary is crossed, then EQ bypass state follows the track that is actually playing.
6. Given repeated track transitions, when the same device is used, then device/config discovery is reused where safe and only re-queried after an invalidation/error.
7. Given the next track cannot be pre-opened, when the boundary arrives, then the failure is reported through the normal playback error path and the player continues with its normal skip behavior.

### 1.5 Out of scope
- Crossfade.
- ReplayGain, loudness matching, or normalization.
- Resampling or format conversion to force gapless across incompatible formats.
- Encoder delay/padding trimming beyond what the decoder already provides.
- Gapless for repeat-wrap/end-of-order cases where the next track is not truly known.

### 1.6 Open questions resolved

| # | Question | Answer |
| --- | --- | --- |
| Q1 | When is gapless allowed? | Only when adjacent tracks have identical sample rate and channel count. |
| Q2 | Who decides the next track? | The UI/player order logic decides and tells the engine ahead of time; the engine never guesses. |
| Q3 | How is the switch timed? | The engine records a frame-played boundary and the player moves current track only when played crosses that boundary. |
| Q4 | What happens on format mismatch? | Do not gapless-switch; use the existing reopen/load path. |
| Q5 | How does stream-pure behave? | EQ bypass is per track and flips at the real boundary for gapless transitions. |
| Q6 | Do remote tracks participate? | Yes. Cache-ready remote tracks can queue as local cache files; range-capable remote streams can be pre-opened; no-range queue attempts fall back safely. |

---

## 2. Design decisions

### 2.1 Design considered

**Option A:** When a track ends, quickly open the next track and start a new stream, reducing gaps with buffering.
**Option B:** Pre-open the next compatible decoder and switch decoders inside the same running stream/ring/DSP at an exact frame boundary.
**Chosen:** B, because only a same-stream switch can be sample-continuous and keep the existing DSP/device state intact. It follows `architecture.md §5` rules: no resampling, clock is frames played, gapless only at equal formats, cursor follows audio, one decode path for every source, and callback remains atomics/ring-buffer only.

### 2.2 What changes
- **Data:** Playback handles gain a boundary marker for the frame where the next track begins. The real player tracks the current track's base frame/offset so position can be computed across a boundary. The engine keeps a queued next source/decoder and a cached device/config snapshot.
- **Behavior and rules:** After a track starts or advances, the player queues the next eligible track. The engine pre-opens the next decoder. On EOF, if the queued decoder is compatible it swaps into the same stream and emits an advance event; if not compatible or absent it finishes normally. The player changes current track only after the played frame count crosses the boundary. Stop/load/seek/order changes invalidate stale queued work. Stream-pure bypass follows the actual playing track.
- **Screens and routes:** No new screens. The existing player/playlist/format display updates when the boundary is crossed.
- **Access:** None.
- **Background work:** Decoder pre-open happens on the engine thread; remote pre-open uses the existing source mechanisms. Device/config lookup is cached on the engine thread and invalidated on errors.
- **Configuration:** None.

### 2.3 External dependencies
None new. Existing local files, Jellyfin range sources, and SMB sources use the same decode pipeline.

### 2.4 Assumptions and risks
- Assumes "same format" means same sample rate and channel count; bit depth/codec differences still require compatible output format.
- Assumes decoder gapless trimming is sufficient for supported formats; MP3 may be trimmed well while some AAC-in-MP4 cases can retain encoder priming.
- Risk: an order change arriving after EOF is read may miss the switch window and fall back to normal finish.
- Risk: a no-range remote source cannot be queued for gapless pre-open; it must fall back safely to the existing download/load path.

---

## 3. How we verify

| AC | What proves it | Kind |
| --- | --- | --- |
| AC1 | Unit tests confirm decoder/feed switches produce contiguous frames with no gap for same-format sources; hardware smoke confirms back-to-back playback on one stream. | test |
| AC2 | Unit tests confirm boundary crossing moves current track/clock only at or after the boundary frame; advance event alone does not move UI early. | test |
| AC3 | Unit tests confirm incompatible next track does not switch and normal finish/reopen path remains. | test |
| AC4 | Unit tests confirm stop/load/order changes drop or replace queued next track. | test |
| AC5 | Tests confirm bypass flag follows queued/load boundary rules; manual/stream-pure scenario confirms EQ bypass matches the playing track. | test |
| AC6 | Unit tests confirm device/config cache is reused and invalidated on error/miss. | test |
| AC7 | Unit tests confirm queued open failures are surfaced as normal playback errors and do not corrupt playback state. | test |
| AC1-AC7 | `cargo test` passes. | command |
| AC1-AC7 | `cargo fmt --check`, `cargo check --all-targets`, and `cargo clippy --all-targets -- -D warnings` pass. | command |
| AC1, AC2 | A human listens to two adjacent same-format tracks and hears no gap while title/timer switch at the boundary. | human |

---

## 4. Deviations

None — built before the product/build doc split; no per-step deviations were recorded.

---

## 5. Drifts

None.
