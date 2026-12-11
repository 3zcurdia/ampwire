# Feature: 005 — Volume, balance and format line

**Status:** done
**Author:** plan agent (legacy plan, retroactively formatted)
**Date:** 2026-10-23
**Architecture version:** commit b38a6f1 of `.opencode/docs/architecture.md`
**Build doc:** `.opencode/docs/builds/05-volume-balance-format.md`

---

## 1. Product requirements

### 1.1 Problem
After the first real playback landed, Ampwire could play tracks but the listener could not control loudness or stereo position, and the player did not clearly explain what was playing. That made everyday listening awkward (no quick volume or balance adjustment), made troubleshooting silent output harder, and gave no trustworthy signal about whether the signal path was being altered.

### 1.2 Users and roles
- **Local listener (interactive terminal user):** can change volume and balance while listening, see the current track format and bitrate, and rely on a bit-perfect indicator when the signal is untouched.
- **Script/CLI user (`--status`, `--ctl`, `--dump`):** can observe the same playback state through the existing status surface; no new controls.
- **Unauthenticated visitor / outsider:** nothing. Ampwire is a local single-user program with no accounts or remote access.

### 1.3 User stories
- As a local listener, I want to change volume and balance from the keyboard so that I can listen comfortably without leaving the player.
- As a local listener, I want my volume and balance remembered across restarts so that I do not have to reset them every session.
- As a local listener, I want to see the codec, quality and channel format of the current track so that I know what is playing.
- As a local listener, I want a clear bit-perfect indicator only when nothing alters the samples so that I can trust the hi-fi path.
- As a local listener, I want clear feedback when a track cannot play on my device so that silence is explained.

### 1.4 Acceptance criteria
1. Given playback is active, when the user raises or lowers volume, then the heard level changes immediately, stays within 0 to 100, and defaults to 100 for a fresh configuration.
2. Given a stereo track is playing, when the user adjusts balance left or right, then only the opposite channel is attenuated and center balance leaves both channels unchanged; mono or non-stereo playback is not panned.
3. Given the user changes volume or balance, when they restart Ampwire, then the previous volume and balance are restored.
4. Given a track is playing, when the player shows its format, then a lossless track shows codec, bit depth, sample rate and channels, and a lossy track shows codec, bitrate, sample rate and channels; unknown fields are omitted rather than guessed.
5. Given volume is 100, balance is centered, channel swap is off, and the source is lossless, when the track plays, then the bit-perfect marker is shown and the audio samples are not processed by the gain stage.
6. Given volume is not 100 or balance is not centered or channel swap is enabled, when the track plays, then the bit-perfect marker is not shown.
7. Given volume or balance changes, when the change is applied, then the transition is smoothed so no click or pop is introduced.
8. Given the configured output device cannot open the track's exact format, when playback is attempted, then the user sees an error that names the device and the format and playback moves on instead of staying silent.
9. Given a device has reversed left/right wiring, when the user enables channel swap in configuration, then left and right are exchanged after gain is applied and balance direction remains musically correct.

### 1.5 Out of scope
- Resampling, normalization, dithering, loudness matching, or any automatic fallback to a different device or format.
- A keyboard shortcut for channel swap (configuration only in this feature).
- ReplayGain or per-track volume memory.
- Equalizer processing (covered by the equalizer feature).
- Persisting or exposing volume/balance through new remote-control protocol fields beyond the existing status view.

### 1.6 Open questions resolved

| # | Question | Answer |
| --- | --- | --- |
| Q1 | What is the default volume? | 100 (unity), so a fresh install starts bit-perfect. |
| Q2 | What volume curve should be used? | A squared curve so changes feel natural to the ear. |
| Q3 | How should balance behave? | Attenuate only the opposite channel; apply to stereo only. |
| Q4 | Where should gain be applied? | In the audio callback, after the spectrum tap and only over frames actually played. |
| Q5 | How should the setting be persisted? | In the audio section of the config file, debounced after changes and flushed on quit. |
| Q6 | How should reversed-wiring devices be handled? | Add a config-only channel-swap option; no resampling or device fallback. |

---

## 2. Design decisions

### 2.1 Design considered

**Option A:** Apply volume and balance on the UI thread by scaling decoded samples before they are queued, and compute the format label in the UI from tags.
**Option B:** Keep a small lock-free gain state shared with the audio callback, smooth and apply gain in the callback over real output frames, and derive format facts from decoder and track metadata.
**Chosen:** B, because it preserves the real-time audio boundary (no blocking or locking in the callback, no UI-thread audio mutation) and keeps the bit-perfect decision tied to the actual output path. It follows the rules in `architecture.md §5` that the callback uses atomics/ring buffers only, the DSP bypass must be real, the clock/processing is based on frames actually delivered, and the UI reads snapshots rather than touching audio state.

### 2.2 What changes
- **Data:** Add persistent audio settings for volume, balance, and channel swap with safe defaults. Extend the playback format snapshot with bitrate and a lossless/lossy flag so the UI can describe the current source.
- **Behavior and rules:** The player accepts volume, balance, and channel-swap commands and publishes the resulting state in snapshots. The audio engine applies smoothed gain and optional left/right swap in the callback, skips processing entirely at unity, and computes bit-perfect as lossless plus unity volume, centered balance, swap off, and later no active EQ. Format text is derived from decoder/source facts; bitrate comes from tags or a size/duration estimate when needed.
- **Screens and routes:** The player panel shows the format line and a bit-perfect marker when applicable. Global keys adjust volume and balance; channel swap is configuration only. Error notices name the device and unsupported format when playback cannot start.
- **Access:** None. Local single-user controls only.
- **Background work:** None. Gain runs in the existing audio callback; config save is debounced on the UI side.
- **Configuration:** New `[audio]` settings: `volume` (default 100), `balance` (default 0), `swap_channels` (default false). Missing values fall back to defaults. An invalid config is not overwritten by audio changes.

### 2.3 External dependencies
None. This feature stays inside the process and uses the existing local audio device and config file.

### 2.4 Assumptions and risks
- Assumes the audio callback remains the only place where output samples are modified, so the bit-perfect marker reflects reality.
- Assumes smoothing settles to exact unity; otherwise the bit-perfect bypass would never return. The implementation must use a snap threshold that actually reaches unity in floating-point math.
- Risk: device-specific channel wiring may differ; channel swap is a pragmatic per-user workaround, not device auto-detection.
- Risk: some devices expose only discrete rates; the feature explains the failure but intentionally does not resample.

---

## 3. How we verify

| AC | What proves it | Kind |
| --- | --- | --- |
| AC1 | Unit tests confirm the volume curve maps 0 to silence, 100 to unity, and is monotonic; app-level tests confirm volume keys change state and clamp at bounds. | test |
| AC2 | Unit tests confirm balance gain mapping for center/left/right/partial cases and that mono processing ignores balance; app-level test confirms balance keys move balance by the configured step. | test |
| AC3 | Config round-trip tests confirm audio settings persist and reload; app tests confirm startup restores saved values and read-only/demo sessions do not write config. | test |
| AC4 | Unit tests confirm format description for lossless, lossy, and missing-field cases; library/player tests confirm bitrate is taken from tags or estimated when safe. | test |
| AC5 | DSP unit test confirms a unity buffer is bit-identical after processing; snapshot/app tests confirm bit-perfect is true only at unity/center/swap-off/lossless. | test |
| AC6 | App/snapshot tests confirm bit-perfect is false when volume or balance leaves unity or swap is enabled. | test |
| AC7 | DSP tests confirm smoothed gain settles without overshoot and processing touches only real frames (padding silence is not modified). | test |
| AC8 | Player/engine-facing tests confirm unsupported-format failures keep the device name and reason; manual run with a mismatched device shows the named error notice. | test |
| AC9 | DSP tests confirm channel swap exchanges stereo frames after gain and leaves mono untouched; manual config check confirms balance direction remains correct with swap enabled. | test |
| AC1-AC9 | `cargo test` passes. | command |
| AC1-AC9 | `cargo fmt --check`, `cargo check --all-targets`, and `cargo clippy --all-targets -- -D warnings` pass. | command |
| AC8, AC9 | A human listens on hardware: volume/balance audibly respond, swap fixes reversed wiring when configured, and an unsupported rate reports the device/format. | human |

---

## 4. Deviations

None — built before the product/build doc split; no per-step deviations were recorded.

---

## 5. Drifts

None.
