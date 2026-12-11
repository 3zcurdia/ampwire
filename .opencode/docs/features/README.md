# Ampwire feature docs — lifecycle, numbering and index

Every feature is documented twice, and the two documents have different
readers:

| File | For | Says |
| --- | --- | --- |
| `features/NNN-<name>.md` | people | What we build, for whom, why this design, how we will know it works. No code blocks, no file-by-file instructions. |
| `builds/NNN-<name>.md` | the executor | Exactly how, step by step, one design decision. Every step ends in a validation. |

The two files share the number and the kebab name. Outlines exist only as
product docs; `plan-feature` writes the build doc when it expands one.

## Lifecycle

The status line lives on the **product doc only**. The build doc never carries
a status.

| Status | Meaning | Who sets it |
| --- | --- | --- |
| `outline` | Only what the product interview proved. No design, no steps. | `init-context` |
| `draft` | Full product doc + full build doc, waiting for review. | `plan-feature` |
| `approved` | The user approved both documents; ready to build. | the user |
| `building` | A build run is executing the build doc. | `implement-feature` |
| `done` | Every step and final check passed; §4 Deviations and §5 Drifts are filled. | `implement-feature` |

`plan-feature` expands an outline **in place**: the file keeps its number and
name, and its `Status: outline` becomes `draft`. Nothing is ever approved by
the agent.

## Numbering

- `000` is always project setup (`000-project-setup.md` /
  `builds/000-project-setup.md`). It is never reused.
- `001` and up are allocated when a feature is drafted. The shipped release was
  originally recorded as plans `01`–`12`; those plans have been retroactively
  formatted into the product/build doc split (same numbers/names). `013` is the
  first number allocated after that release, and `plan-feature` takes the next
  unused number for a request that has no outline.
- Numbers are three digits and padded: `001`, `013`, `100`.
- Docs are **never deleted and never renumbered**. If a doc is replaced, it
  keeps its file and gets `Superseded by NNN-<name>.md` as the first line
  under the title.
- The number orders the release, not the codebase: each feature assumes the
  earlier numbers are merged.

## Rules for implementers

These are process rules, not design rules. The design rules are
`architecture.md §5` and always win.

1. **Read the status first.** `outline` or `draft` means the plan is not
   approved — stop and ask. `building` means someone is on it — coordinate,
   do not start over. `done` means do not re-implement; only fix a regression,
   and only after `cargo test` shows one.
2. **Read before writing:** the product doc, the build doc, `architecture.md`,
   `AGENTS.md`, and the source files the build doc names. Do not guess an API:
   for a new crate run `cargo add <crate>` and read docs.rs for the version
   Cargo resolved — Ratatui, crossterm, symphonia and cpal differ between minor
   versions.
3. **One step at a time.** After each numbered step run the step's `Validate`
   command. Commit each green step. Fix errors before moving on.
4. **Before declaring done,** all four must pass with no warnings:
   `cargo fmt --check`, `cargo check --all-targets`,
   `cargo clippy --all-targets -- -D warnings`, `cargo test`.
5. **Golden frames** (`tests/golden/*.txt`, `--dump`) must keep passing. They
   run the mock player. Never edit a golden file to make a test pass; regenerate
   it with `cargo run -- --dump WxH` only when the plan says the visible output
   changes, and review the diff by eye.
6. **Never block the UI thread** on disk, network, decode or audio-device work
   (see `architecture.md §5.1`).
7. **New keys go through `action.rs` + `keymap.rs`.** Adding an `Action` means
   editing the enum, `name()`, `scope()`, `description()`, `all()`, the default
   bindings in `keymap.rs::defaults()`, and the keymap table test.
8. **Unit tests live next to the code** in `#[cfg(test)] mod tests`;
   integration tests go in `tests/`.
9. **Docs move with behavior.** Update `README.md` (keys table, status line),
   `AGENTS.md` when structure changes, and `architecture.md §1` when a status
   row flips. Remove "(stub)" wording from any action made real.
10. **Ambiguity is a stop, not a guess.** If the build doc is ambiguous or a
    deviation is needed, stop and ask before inventing behavior.

## Index

### Foundation

| File | What it is |
| --- | --- |
| [`architecture.md`](../architecture.md) | Shared context: product, stack, domain map, code layout, design rules, interface, testing, security. |
| [`feature-template.md`](../feature-template.md) | The shape of a product doc. |
| [`build-template.md`](../build-template.md) | The shape of a build doc. |
| [`features/README.md`](README.md) | This file. |
| [`000-project-setup.md`](000-project-setup.md) | Feature zero: the scaffold, in plain words. |
| [`../builds/000-project-setup.md`](../builds/000-project-setup.md) | Feature zero's build doc: the conformance pass over the existing crate. |

### Drafted outlines

| # | File | Status | Intent |
| --- | --- | --- | --- |
| 013 | [`013-aur-publishing.md`](013-aur-publishing.md) | outline | Publish the prepared Arch package to the AUR and drop the "coming soon" caveats. |

### Shipped release — retroactively formatted plan set

These features predate the product/build split and were shipped before it.
Their docs were retroactively reformatted into the current product-doc/build-doc
structure; the content is faithful to the original plans and to what was built.
Do **not** re-implement a `done` feature.

| # | Product doc | Build doc | Status | Feature |
| --- | --- | --- | --- | --- |
| 01 | [`01-winamp-layout.md`](01-winamp-layout.md) | [`../builds/01-winamp-layout.md`](../builds/01-winamp-layout.md) | done | UI shell (mock player, no audio) |
| 02 | [`02-playlist-loading.md`](02-playlist-loading.md) | [`../builds/02-playlist-loading.md`](../builds/02-playlist-loading.md) | done | Load files/dirs into the playlist + playlist controls |
| 03 | [`03-audio-playback.md`](03-audio-playback.md) | [`../builds/03-audio-playback.md`](../builds/03-audio-playback.md) | done | Play wav/mp3/m4a/flac: transport, ordered/shuffle play order |
| 04 | [`04-live-sync.md`](04-live-sync.md) | [`../builds/04-live-sync.md`](../builds/04-live-sync.md) | done | Real timer, seeking, FFT spectrum synced to the audio |
| 05 | [`05-volume-balance-format.md`](05-volume-balance-format.md) | [`../builds/05-volume-balance-format.md`](../builds/05-volume-balance-format.md) | done | Volume + balance that work, format/bitrate line |
| 06 | [`06-equalizer-dsp.md`](06-equalizer-dsp.md) | [`../builds/06-equalizer-dsp.md`](../builds/06-equalizer-dsp.md) | done | Real 10-band equalizer + preamp |
| 07 | [`07-eq-presets.md`](07-eq-presets.md) | [`../builds/07-eq-presets.md`](../builds/07-eq-presets.md) | done | Presets screen with live preview |
| 08 | [`08-jellyfin.md`](08-jellyfin.md) | [`../builds/08-jellyfin.md`](../builds/08-jellyfin.md) | done | Jellyfin server → playlist; cache / stream / stream_pure |
| 09 | [`09-gapless.md`](09-gapless.md) | [`../builds/09-gapless.md`](../builds/09-gapless.md) | done | Gapless between same-format tracks; device/config cache |
| 10 | [`10-samba.md`](10-samba.md) | [`../builds/10-samba.md`](../builds/10-samba.md) | done | Native Samba: `smb://` as a file URL |
| 11 | *(no file)* | *(no file)* | shipped | Release/distribution work (cargo-dist, installer, Pages site). Named in the legacy index; executed without a plan file. |
| 12 | [`12-track-order.md`](12-track-order.md) | [`../builds/12-track-order.md`](../builds/12-track-order.md) | done | Playlist order: album → disc → track, alphabetical fallback |

The product docs' `**Status:**` lines are the source of truth. The table above
mirrors them; if the two disagree, the file wins.

## Product decisions already made (from the product Q&A)

These are settled; a plan that contradicts one must say so explicitly and
update `architecture.md`.

- Load: CLI args **and** an in-app path prompt. Directories are scanned
  recursively. `smb://` URLs are accepted anywhere a path is.
- Playlist controls: add / remove / clear / reorder / find-filter. Default order:
  album → disc → track number (grouped by album tag, folder when it is
  missing); tracks with no track number keep the `artist - title` order, and
  untagged files sort by full path.
- Audio: `symphonia` (decode) + `cpal` (output). Auto-advance at end of track;
  unreadable files are skipped with a notice.
- Spectrum: real FFT, log-spaced bars. Timer comes from samples actually played.
- Volume/balance: software gain, saved in `config.toml`.
- Format line is per-codec (lossless: bit depth + rate; lossy: kbps + rate).
- EQ: 10-band biquad + preamp, saved in config. Presets screen is a modal list
  with live preview (Enter applies, Esc reverts).
- Play order: ordered (default) or shuffle (full permutation) via `s`; repeat
  via `r`.
- Jellyfin: URL + API key in `config.toml`; paged background fetch; original
  file only (never server transcoding); server tracks mixed into the same
  playlist. `mode = cache` (temp dir, 3 tracks ahead + 3 behind, cleaned on
  exit) / `stream` (HTTP Range, EQ still works) / `stream_pure` (stream, EQ
  bypassed).
- SMB: `[smb]` credentials only (never in the URL); `mode = cache` (rolling
  window, 3 ahead + 3 behind) or `stream` (positioned reads). SMB1, DFS,
  Kerberos and symlinks are out of scope.
- Platforms: Linux and macOS supported and tested; Windows untested and
  unsupported.
