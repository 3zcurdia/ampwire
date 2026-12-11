# Feature: 006 — Real 10-band equalizer

**Status:** done
**Author:** plan agent (legacy plan, retroactively formatted)
**Date:** 2026-10-23
**Architecture version:** commit b38a6f1 of `.opencode/docs/architecture.md`
**Build doc:** `.opencode/docs/builds/06-equalizer-dsp.md`

---

## 1. Product requirements

### 1.1 Problem
The equalizer panel existed visually, but moving its sliders did not change the sound. Listeners could not shape playback, could not toggle EQ on or off, and could not trust that a flat EQ left the hi-fi path untouched. The feature needed real DSP without breaking Ampwire's bit-perfect promise.

### 1.2 Users and roles
- **Local listener (interactive terminal user):** can adjust preamp and 10 EQ bands, toggle EQ on/off, reset to flat, and hear the result during playback.
- **Script/CLI user (`--status`, `--ctl`, `--dump`):** no new controls; existing status/dump behavior remains stable.
- **Unauthenticated visitor / outsider:** nothing. Ampwire is a local single-user program with no accounts or remote access.

### 1.3 User stories
- As a local listener, I want EQ sliders to change the sound so that I can shape playback to my taste and room.
- As a local listener, I want to turn EQ off or reset it to flat so that I can quickly return to neutral sound.
- As a local listener, I want flat or disabled EQ to remain bit-perfect so that EQ does not degrade the signal unless I ask it to.
- As a local listener, I want my EQ settings remembered across restarts so that my tuning persists.

### 1.4 Acceptance criteria
1. Given playback is active, when the user changes a band or preamp value, then the audio output reflects the change promptly.
2. Given the EQ is on with non-flat settings, when playback is active, then the preamp and 10 bands shape the signal in the fixed band order used by the EQ panel.
3. Given the user toggles EQ off, when non-flat settings exist, then audio processing bypasses the EQ and the sound returns to the un-EQ'd signal.
4. Given the user resets the EQ, when reset is applied, then preamp and all bands return to zero.
5. Given the EQ is off, or on but flat, when audio is processed, then EQ leaves samples bit-identical.
6. Given EQ is active with boosted signal, when output would exceed full scale, then samples are clamped to the valid range to avoid wrap/garbage.
7. Given the user changes EQ settings, when Ampwire restarts, then EQ on/off state, preamp, and band values are restored.
8. Given the track format changes sample rate, when a band would be too close to Nyquist, then that band is skipped safely and processing remains stable.
9. Given volume is 100, balance is centered, swap is off, and EQ is off or flat, when a lossless track plays, then the bit-perfect marker is shown; when EQ is active and non-flat, the marker is not shown.

### 1.5 Out of scope
- Per-track auto EQ (the auto toggle remains inert).
- Named presets and preset picker UI (covered by the EQ presets feature).
- ReplayGain, loudness normalization, or compressor/limiter behavior beyond hard clamp.
- New remote-control commands for EQ.

### 1.6 Open questions resolved

| # | Question | Answer |
| --- | --- | --- |
| Q1 | What filter design should be used? | 10 peaking RBJ biquad filters in series plus preamp gain, Direct Form II Transposed. |
| Q2 | What bands and Q value? | 60, 170, 310, 600, 1000, 3000, 6000, 12000, 14000, 16000 Hz; Q 1.41 for every band. |
| Q3 | What gain range and step? | -12 to +12 dB for preamp and each band, whole dB steps. |
| Q4 | How should EQ interact with bit-perfect? | EQ off or flat bypasses completely; active non-flat EQ disables bit-perfect. |
| Q5 | Where does EQ sit in the DSP chain? | decode -> EQ -> spectrum tap -> volume/balance -> device. |
| Q6 | How is EQ controlled from UI thread? | Lock-free shared parameters with a version bump; callback recomputes coefficients on change. |
| Q7 | Is auto EQ included? | No, auto remains inert. |

---

## 2. Design decisions

### 2.1 Design considered

**Option A:** Compute EQ in the UI/player thread and hand processed buffers to the engine, or use a heavier DSP abstraction with allocations per update.
**Option B:** Keep EQ math as a pure audio-module filter and run it inside the existing callback through lock-free shared parameters, with coefficient recompute only on version changes.
**Chosen:** B, because it keeps real-time audio work in the engine callback without locks/allocations, makes the filter math unit-testable, and preserves the existing DSP ordering and bit-perfect bypass rules. It follows `architecture.md §5` rules for callback safety, fixed DSP order, bypass means bypass, and consistency with the existing gain stage.

### 2.2 What changes
- **Data:** Add persistent EQ settings: on/off, preamp, and 10 band gains. The player snapshot's bit-perfect marker also considers whether EQ is active.
- **Behavior and rules:** The player sends EQ state to the audio engine. The engine recomputes filter coefficients when EQ settings change, applies preamp and active bands per channel, skips bands at/above 0.45 of sample rate, clamps active output to ±1.0, and bypasses when EQ is off or flat. The spectrum tap sees post-EQ signal.
- **Screens and routes:** The EQ panel's existing sliders and on/off label become active controls; new EQ-scope keys toggle EQ and reset to flat. The auto toggle remains visible but inert.
- **Access:** None.
- **Background work:** None. Coefficient updates happen in the audio path only when the version changes.
- **Configuration:** New `[eq]` section with `on` (default true), `preamp` (default 0), and `bands` (10 zeros). Values are clamped to -12..=12. Missing values default safely.

### 2.3 External dependencies
None. This feature stays inside the process.

### 2.4 Assumptions and risks
- Assumes whole-dB steps and Q 1.41 provide useful musical control without extra complexity.
- Assumes hard clamping is acceptable protection for boosted settings; it is not a transparent limiter.
- Risk: very high bands can be invalid at low sample rates; skipping them is safer than processing unstable coefficients.
- Risk: coefficient updates must not allocate or click; filter state is kept across gain changes.

---

## 3. How we verify

| AC | What proves it | Kind |
| --- | --- | --- |
| AC1 | App tests confirm band/preamp changes emit EQ updates; manual/device smoke confirms audible change. | test |
| AC2 | EQ math tests confirm peaking response boosts/cuts expected frequencies and preamp scales signal. | test |
| AC3 | App/player tests confirm toggle off sends disabled EQ; DSP tests confirm disabled non-flat EQ is bypassed. | test |
| AC4 | App tests confirm reset zeros preamp and all bands. | test |
| AC5 | DSP tests confirm off or flat EQ leaves buffers bit-identical. | test |
| AC6 | DSP tests confirm boosted output is clamped to [-1.0, 1.0]. | test |
| AC7 | Config tests confirm `[eq]` round-trip and clamping; startup wiring restores values. | test |
| AC8 | DSP tests confirm no NaN/inf across supported sample rates and high bands are skipped at low rates. | test |
| AC9 | Player snapshot tests confirm bit-perfect only when EQ is inactive and other gain conditions are unity; active non-flat EQ clears bit-perfect. | test |
| AC1-AC9 | `cargo test` passes. | command |
| AC1-AC9 | `cargo fmt --check`, `cargo check --all-targets`, and `cargo clippy --all-targets -- -D warnings` pass. | command |
| AC1, AC3 | A human listens: boosting bass is audible, toggling EQ changes sound, and flat/on sounds neutral. | human |

---

## 4. Deviations

None — built before the product/build doc split; no per-step deviations were recorded.

---

## 5. Drifts

None.
