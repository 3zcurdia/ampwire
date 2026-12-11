# Feature: 04 — Live timer, seeking, and spectrum sync

**Status:** done
**Author:** plan agent (legacy plan, retroactively formatted)
**Date:** 2026-10-23
**Architecture version:** commit b38a6f1 of `.opencode/docs/architecture.md`
**Build doc:** `.opencode/docs/builds/04-live-sync.md`

---

## 1. Product requirements

### 1.1 Problem
After real playback landed, the UI clock and spectrum did not reflect what the listener actually heard. A listener needs the elapsed/remaining time, seek bar, and spectrum to follow real playback so pausing, seeking, and stopping behave truthfully and the player feels alive.

### 1.2 Users and roles
- **Local listener (primary):** watches playback progress, seeks within a track, and uses visual feedback to understand what is playing.
- **Unauthenticated visitor:** not applicable. Local terminal application.
- **Outsider / other user:** not applicable. No multi-user access.

### 1.3 User stories
- As a local listener, I want the clock and seek bar to match the actual audio position so that I can trust what I see.
- As a local listener, I want pause to freeze time and visuals and stop to reset them so that state changes are obvious.
- As a local listener, I want left/right seek keys to jump by 5 seconds so that I can quickly move within a track.
- As a local listener, I want the spectrum to react to the music being played so that the player feels responsive and musical.

### 1.4 Acceptance criteria
1. Given a track is playing, when time advances, then the displayed position follows frames actually delivered by audio playback (not wall-clock drift).
2. Given playback is paused, when time passes, then position and spectrum freeze/decay appropriately and do not advance as if playing.
3. Given playback is stopped, when the UI renders, then position is zero and spectrum is cleared.
4. Given the user seeks forward/backward during playback or pause, when the seek is applied, then playback position jumps by 5 seconds (clamped to track bounds) and paused state is preserved when seeking while paused.
5. Given the user presses previous after more than 3 seconds have elapsed, when handled, then the current track restarts from the beginning; otherwise previous track behavior applies.
6. Given decoded audio samples are available, when the spectrum is computed, then it shows 32 log-spaced bands derived from FFT analysis of recently played mono samples.
7. Given a seek is unsupported for a file, when the user seeks, then the app falls back safely (restart from 0 with a notice) without panicking or skipping to a different track as a failure-streak error.

### 1.5 Out of scope
- Volume/balance/equalizer DSP changes (except keeping spectrum tap point as decided).
- Gapless playback.
- Network playback.
- Perfectly glitch-free seeking (a brief glitch on seek is accepted).

### 1.6 Open questions resolved

| # | Question | Answer |
| --- | --- | --- |
| Q1 | What is the clock source? | Frames actually delivered by the audio callback, counted atomically. |
| Q2 | How is seek implemented? | Reload the same track at a start offset (`Decoder::open_at`/engine load with start); accept a brief glitch. |
| Q3 | Where does FFT run? | On the UI thread inside real-player analysis; the audio callback only taps mono samples into a ring buffer. |
| Q4 | What spectrum shape is used? | 2048-point Hann FFT, 32 log-spaced bands (40 Hz to min(16 kHz, 0.45 * sample rate)), dB-mapped with smoothing/decay behavior matching mock feel. |

---

## 2. Design decisions

Plain language. The build doc contains the exact file and test layout.

### 2.1 Design considered

**Option A:** Count played frames in the audio callback and tap mono samples into a lock-free ring for UI-thread FFT analysis; implement seek by reloading the decoder/stream at an offset.
**Option B:** Use wall-clock time for position and compute spectrum from decoded buffers on the audio thread.

**Chosen:** A, because wall-clock drifts and advances during buffering/pause, and FFT work on the audio callback would violate the real-time/no-alloc rule. The frame counter and tap rings keep timing truthful while preserving the audio thread's constraints.

### 2.2 What changes

- **Data:** Playback handle carries played-frame counter, sample rate, start offset, and spectrum tap consumer. Stream info/start offset can be refined from decoded packet timing. Real player stores analyzer state and pending seek offset.
- **Behavior and rules:** Position = start offset + played frames / sample rate. Seek clamps to bounds and reloads track; paused seek keeps pause. Prev restarts current track when position > 3 seconds. Spectrum uses attack/release/peak-decay smoothing; paused decays, stopped clears.
- **Screens and routes:** Existing player UI now reflects live position/spectrum; no new screens.
- **Access:** None.
- **Background work:** Audio callback increments played frames and pushes mono tap samples; no allocations/locks. FFT runs on UI thread during tick.
- **Configuration:** None.

### 2.3 External dependencies
- **Audio decoder/engine:** used to reopen streams at offsets. Seek may be unsupported for some files; the app reports a notice and restarts from 0.
- **`rustfft`:** used for spectrum analysis on the UI thread.

### 2.4 Assumptions and risks
- Assumes seek reload glitch is acceptable for v1.
- Risk: seek races with in-flight engine start can show stale position. Mitigation: keep a pending start offset until `Started` arrives.
- Risk: compressed formats report coarse seek points. Mitigation: prefer first decoded packet PTS for clock base and test invariant properties.

---

## 3. How we verify

| AC | What proves it | Kind |
| --- | --- | --- |
| AC1 | Position math unit tests and real-player/engine handle tests confirm frame-based position calculation. | test |
| AC2 | Engine callback tests show paused playback does not advance played frames; analyzer/snapshot behavior decays/holds as specified. | test |
| AC3 | Real-player snapshot/state tests show stopped state yields zero position/spectrum. | test |
| AC4 | Real-player tests verify `SeekBy` sends load at expected offset and paused seek reasserts pause; decoder seek tests verify bounded/clean behavior. | test |
| AC5 | Real-player tests verify Prev > 3s restarts same track at zero. | test |
| AC6 | Analyzer tests verify 1 kHz/100 Hz/silence behavior and 48 kHz/96 kHz edge handling; spectrum widget tests verify 32-bin rendering support. | test |
| AC7 | Decoder/real-player tests verify unsupported seek maps to safe restart notice path (no fail-streak skip). | test |

---

## 4. Deviations

None — built before the product/build doc split; no per-step deviations were recorded.

---

## 5. Drifts

None. This feature was built before drift tracking existed; no per-step drift records were captured.
