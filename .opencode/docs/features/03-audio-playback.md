# Feature: 03 — Real audio playback

**Status:** done
**Author:** plan agent (legacy plan, retroactively formatted)
**Date:** 2026-10-22
**Architecture version:** commit b38a6f1 of `.opencode/docs/architecture.md`
**Build doc:** `.opencode/docs/builds/03-audio-playback.md`

---

## 1. Product requirements

### 1.1 Problem
Ampwire could load and display playlists, but it could not produce sound. A local listener needs actual playback through the system audio device, with basic transport controls and safe handling of bad files, so the app becomes a real music player instead of a playlist browser.

### 1.2 Users and roles
- **Local listener (primary):** selects tracks and uses play/pause/stop/next/prev to hear music from local files.
- **Unauthenticated visitor:** not applicable. Local terminal application.
- **Outsider / other user:** not applicable. No multi-user access.

### 1.3 User stories
- As a local listener, I want to play local `wav`, `mp3`, `m4a`, and `flac` files so that I can listen to my library in Ampwire.
- As a local listener, I want play/pause/stop/next/prev to work predictably so that I can control playback from the keyboard.
- As a local listener, I want tracks to advance automatically so that an album or playlist continues without manual input.
- As a local listener, I want broken or unsupported files to be skipped with a clear notice so that playback keeps going when possible.
- As a local listener, I want shuffle and repeat to define a sensible next-track order so that playback behavior is understandable.

### 1.4 Acceptance criteria
1. Given a playlist with supported local audio files, when the user starts playback, then audio is decoded and played through the default output device.
2. Given a track is playing, when the user presses pause/resume/stop/next/prev, then the player state and engine commands follow the expected transport behavior.
3. Given a track reaches end of stream, when repeat is off, then playback advances to the next track and stops after the last track; when repeat is on, then playback wraps according to play order.
4. Given shuffle is off, when next/prev/auto-advance occurs, then tracks follow playlist order.
5. Given shuffle is on, when next/prev/auto-advance occurs, then tracks follow a full permutation (every track once before reshuffle), and toggling shuffle keeps the current track playing.
6. Given a file cannot be decoded or the device cannot open its format, when playback attempts it, then the app shows a skip/error notice and advances; repeated failures across the playlist stop playback with a clear notice.
7. Given `--demo` or `--dump` mode, when the app runs, then it uses the mock backend and does not require an audio device.
8. Given this feature is complete, when the UI is rendered, then the clock/spectrum remain static/zeroed as documented (live sync is deferred to the next feature).

### 1.5 Out of scope
- Accurate live clock/spectrum synchronized to played audio (plan 04).
- Seeking (plan 04).
- Volume/balance DSP application (plan 05).
- Equalizer DSP (plan 06).
- Resampling for unsupported device rates.
- Gapless playback.
- Network playback sources.

### 1.6 Open questions resolved

| # | Question | Answer |
| --- | --- | --- |
| Q1 | Which decode/output stack should be used? | `symphonia` for decode, `cpal` for output, `rtrb` for the SPSC ring buffer. |
| Q2 | Should playback resample to device-preferred rates? | No. Open the stream at the track's own rate/channels; unsupported device configs are treated as unplayable for that track. |
| Q3 | How should next/prev behave before the real clock exists? | Next follows play order; Prev goes to previous track (or restart first) until plan 04 adds the "> 3 seconds restarts current track" rule. |
| Q4 | How should shuffle behave? | A full random permutation with current track first; every track plays once before reshuffle; repeat reshuffles when exhausted. |
| Q5 | What about demo/dump modes? | They keep using `MockPlayer` and must not open audio devices. |

---

## 2. Design decisions

Plain language. The build doc contains the exact file and test layout.

### 2.1 Design considered

**Option A:** Run decoding and device output on a dedicated engine thread with a lock-free ring buffer to the cpal callback; the UI thread talks to it only through commands/events and reads snapshots.
**Option B:** Decode and write audio directly from the UI loop/timer.

**Chosen:** A, because audio must not block rendering and the cpal callback must stay allocation/lock-free. This matches the architecture's hard boundary: decode/playback is decoupled from the Ratatui render loop.

### 2.2 What changes

- **Data:** Adds engine commands/events, decoded stream info, playback handle concepts, and a real player backend. Adds `PlayOrder` to represent ordered/shuffle traversal.
- **Behavior and rules:** Real player translates UI commands into engine commands. The engine opens/decodes files and feeds a ring buffer consumed by the cpal callback. End-of-stream and errors advance via play order; repeated failures stop with `no playable tracks`. Shuffle is a permutation rebuilt/patched by defined rules.
- **Screens and routes:** No new panels. Existing transport keys become real in normal sessions; demo/dump remain mock.
- **Access:** None.
- **Background work:** Dedicated engine thread owns decoder and cpal stream; cpal callback thread only moves samples atomics/ring-buffer style. No disk/network work is added beyond local file decode.
- **Configuration:** None new in this feature (volume/balance persisted later).

### 2.3 External dependencies
- **System audio device via cpal:** required for real playback sessions. Missing device or unsupported rate/channel config produces a user-visible playback error/skip.
- **Local filesystem:** audio files are opened and decoded from paths in the playlist.
- **Linux ALSA dev headers:** required to build cpal on Linux (`libasound2-dev` on Debian/Ubuntu).

### 2.4 Assumptions and risks
- Assumes track sample rate/channel count can be opened directly on common devices; unsupported configs are skipped rather than resampled.
- Risk: cpal stream is not `Send` on macOS. Mitigation: engine thread owns the stream lifecycle.
- Risk: decoder errors can cascade. Mitigation: skip with notice and stop after a full-playlist fail streak.
- Assumes small gaps between tracks are acceptable until gapless playback (plan 09).

---

## 3. How we verify

| AC | What proves it | Kind |
| --- | --- | --- |
| AC1 | A real-session smoke test (`--ignored`) plays a fixture to end through the engine/device path. | test |
| AC2 | Real player state-machine tests (fake audio output) assert Play/Pause/Stop/Next/Prev send expected commands and update state. | test |
| AC3 | State-machine tests assert `Finished` advances and last-track behavior respects repeat off/on. | test |
| AC4 | PlayOrder tests prove ordered next/prev/wrap/stop-at-end behavior. | test |
| AC5 | PlayOrder tests prove shuffle permutation coverage, prev history, reshuffle rules, and jump/toggle behavior. | test |
| AC6 | Decoder tests reject invalid files; real-player tests assert error notice + advance and fail-streak stop. | test |
| AC7 | Demo/dump paths continue to use mock backend and golden tests remain unchanged. | test |
| AC8 | Real player snapshot reports zero position/spectrum while live sync is not implemented; existing golden frames remain unchanged. | test |

---

## 4. Deviations

None — built before the product/build doc split; no per-step deviations were recorded.

---

## 5. Drifts

None. This feature was built before drift tracking existed; no per-step drift records were captured.
