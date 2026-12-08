# Ampwire — Architecture

Shared context for every agent working on this project. It describes the system
as it exists today, the target domain it is growing toward, and the rules every
plan and every change must follow. When this file and the code disagree, the
code wins and this file is fixed in the same change.

Recon base: commit `b38a6f1`, 2026-12-08. The longer narrative about the audio
pipeline lives in the published site page `docs/architecture.md`; this file is
the shared foundation and wins on *rules*, while that page wins on *detail of
the pipeline*.

---

## 1. Product

Ampwire is a keyboard-driven terminal music player for people who keep their
own lossless library and want the Winamp 2 feeling inside a terminal. It
borrows Winamp 2's anatomy — player, equalizer, playlist — but the UI, the
playback engine and the library handling are written from scratch for the
terminal, and the sound path is hi-fi first: no transcoding, no resampling, no
normalization, and a `bit-perfect` verdict whenever the DSP stage is fully
bypassed.

Current state (what is built):

| Area | Status |
| --- | --- |
| TUI shell: two/one-column layout, themes, keymap, help, prompts | built |
| Local library: recursive scan, tag reading, playlist controls | built |
| Playback: decode, device output, play/pause/stop/next/prev | built |
| Hi-fi path: no resampling, `bit-perfect` verdict, per-codec format line | built |
| Live sync: frames-played clock, seek, FFT spectrum | built |
| Gain: volume, balance, L/R channel swap, click-free smoothing | built |
| Equalizer: 10-band + preamp, preset picker | built |
| Play order: album → disc → track sort, shuffle, repeat | built |
| Jellyfin: paged library load, `cache` / `stream` / `stream_pure` modes | built |
| SMB: native SMB2/3 client, recursive scan, `cache` / `stream` modes | built |
| Gapless: same-format pre-open and in-stream decoder swap | built |
| Desktop integration: control socket, `--status`/`--ctl`, MPRIS (Linux) | built |
| Distribution: cargo-dist releases, shell installer, GitHub Pages site | built |
| AUR package publication | not started |
| Windows support (WASAPI) | not started |

Keep this table honest. A row flips to `built` in the same change that builds
it, never before. The `AUR package publication` row is the subject of outline
`013-aur-publishing.md`; the `Windows support` row is a decision *against* for
now, recorded in §3 Target domain.

### 1.1 Monetization

- **Model and price:** None. Ampwire is MIT-licensed free software. There is
  no pricing model, no paid tier and no plan to add one.
- **Conversion event:** None. There is no paying conversion and no analytics
  event; the project ships no telemetry.
- **Payment provider:** None, and none planned. There is no payments module.
- **Free boundary:** Not applicable — every feature is available to every
  user. The `Payments` and `Analytics events` rows are omitted from §1 on
  purpose because neither exists.

## 2. Stack

- **Language and edition:** Rust, edition 2024, pinned in `Cargo.toml`. The
  toolchain is provisioned by `mise`, pinned in `mise.toml` as
  `rust = "1.99.1"`; CI uses `dtolnay/rust-toolchain@stable` with the `clippy`
  and `rustfmt` components. These two pins are not currently the same source
  of truth: verify the version that compiles before promising one. `Cargo.toml`
  has no `rust-version` (no explicit MSRV).
- **Crate kind:** one binary crate, `ampwire` (version `0.1.2`), entrypoint
  `src/main.rs`, declared modules only — there is no `src/lib.rs`. Integration
  tests reach the binary through `env!("CARGO_BIN_EXE_ampwire")`.
- **TUI:** `ratatui 0.30.2`, with crossterm imported as `ratatui::crossterm` —
  there is no direct `crossterm` dependency, so the versions cannot drift.
  Ratatui 0.30 requires an explicit `Terminal::draw` plus crossterm event
  polling; there is no framework auto-refresh.
- **Audio:** `symphonia 0.6.1` (features `mp3`, `isomp4`, `aac`, `alac`,
  `flac`, `wav`, `pcm`) decodes to interleaved `f32`; `cpal 0.18.2` plays it;
  `rtrb 0.4.0` is the lock-free SPSC ring between them; `rustfft 6` powers the
  spectrum. Linux builds need the ALSA development headers
  (`libasound2-dev` on Debian/Ubuntu, `alsa-lib` on Arch).
- **Library and I/O:** `lofty 0.25.4` for tags, `walkdir 2.5.0` for recursive
  scans, `ureq 3.5.0` for Jellyfin HTTP, `smb 0.12.1` (features
  `multi_threaded`, `sign`, `encrypt`, no default features) for native SMB2/3.
- **Configuration and data:** `serde 1` + `serde_json 1.0.154` (the shared
  status view and JSON bodies), `toml 1.2` (read) and `toml_edit 0.25`
  (comment-preserving write), `unicode-width 0.2` for cell math. There is no
  database and no schema file; state is `$XDG_CONFIG_HOME/ampwire/config.toml`
  plus ephemeral temp-dir caches.
- **Platform integration:** `zbus 6.2` under
  `[target.'cfg(target_os = "linux")'.dependencies]`, for MPRIS only.
  `control.rs` and MPRIS are platform-gated in `src/main.rs`
  (`#[cfg(unix)]` / `#[cfg(target_os = "linux")]`).
- **Testing:** the built-in Cargo test runner. Unit tests live next to the
  code in `#[cfg(test)] mod tests`; integration tests live in `tests/`; golden
  frames live in `tests/golden/`. `tempfile 3` is the only dev-dependency.
- **Lint and formatting:** rustfmt and clippy defaults, with no `rustfmt.toml`
  and no `clippy.toml`. The only custom lint posture is one crate-level
  `#![allow]` in `src/main.rs` for the four pedantic numeric-cast lints
  (truncation, precision loss, sign loss, wrap), because the audio and
  terminal math casts on purpose and every cast is bounded at its site.
- **Deploy target:** GitHub Releases built by cargo-dist
  (`dist-workspace.toml`, generated `.github/workflows/release.yml`) for
  `aarch64`/`x86_64` on macOS and Linux, plus the shell installer served from
  the GitHub Pages site in `docs/` (`ampwire.ezcurdia.dev`).
- **Supported platforms:** Linux and macOS, both tested in CI. Windows is
  untested and unsupported: the code is not built there, and the exact-rate
  device rule and ALSA/CoreAudio-specific behavior were written for those two
  backends only.

Commands the build agent runs (always through the project's own entry points):

```
install        mise install && cargo fetch --locked
run            cargo run -- ~/Music            (needs a real TTY; pipes produce garbage)
run (demo)     cargo run -- --demo
run (dump)     cargo run -- --dump 104x18     (one frame to stdout, no TUI)
check          cargo check --all-targets
build          cargo build --release
test           cargo test
test one file   cargo test --test cli
test one unit   cargo test <module>::<name>    (unit tests are selected by name, not by file)
test ignored    cargo test -- --ignored        (needs a sound card / real servers; see §7)
format         cargo fmt --check               (fix with: cargo fmt)
lint           cargo clippy --all-targets -- -D warnings
release plan    dist plan
release config  dist generate --mode ci --check
release build   dist build --artifacts=global
```

This list is authoritative. Every build doc copies its commands, its step
validations and its final validation from here, so every line must be
copy-pasteable on a clean checkout of this machine. `dist` leaves
`.github/workflows/release.yml` generated and hand-editing it is forbidden.

## 3. Domain map

### Player (`src/player/`)

- `Track` — one playlist row. Identifies its bytes through `TrackSource`
  (`Local(PathBuf)`, `Remote { item_id, container }`, `Smb { url }`), carries
  display tags (`artist`, `title`, `duration`, `bitrate_kbps`) and `AlbumPos`
  (album, album artist, disc, track number). One stable `id` per row.
- `SortKey` — the load-order key: album group → disc → track number →
  `alpha_key()`. Built by `Track::sort_key()`; `alpha_key()` is the
  artist-title/path/URL fallback for tracks with no track number.
- `Playlist` (`playlist.rs`) — the ordered list plus the cursor. `append_sorted`
  sorts each *new batch only*; `append_in_order` preserves a server's order;
  `replace` is the `l` path.
- `PlayOrder` (`order.rs`) — the play permutation behind shuffle and repeat.
  Shuffle edits patch it (`appended` / `removed` / `swapped`); only a toggle,
  a replace or a clear reshuffles. `window(ahead, behind)` feeds the cache
  windows.
- `PlayerSnapshot` — the render-only view: state, current track, position,
  volume, balance, shuffle, repeat, format, spectrum bars.
- `PlayerCommand` — everything the UI may ask: transport, seek, volume,
  balance, swap, EQ, shuffle/repeat, and the playlist mutations.
- `Backend` — `Mock(Box<MockPlayer>)` for `--demo` / `--dump` / tests,
  `Real(Box<RealPlayer>)` for real sessions. `RealPlayer` owns the clock base,
  the queue for gapless and the cache windows.

### Audio (`src/audio/`)

- `Engine` / `EngineCmd` / `EngineEvent` (`engine.rs`) — the engine thread's
  mailbox. Commands: `Load`, `LoadRemote`, `LoadSmb`, `Queue`, `Unqueue`,
  `Pause`, `Resume`, `Stop`, `Shutdown`. Events: `Started(StreamInfo,
  PlaybackHandle)`, `Advanced(StreamInfo)`, `Finished`, `Error(PlayError)`,
  `Buffering`, `Notice(String)`.
- `PlaybackHandle` — `played: Arc<AtomicU64>` (frames really delivered),
  `boundary: Arc<AtomicU64>` (gapless switch point, `NO_BOUNDARY` otherwise),
  `sample_rate`, `start_offset` and the tap `Consumer<f32>`.
- `Decoder` / `StreamInfo` / `PlayError` (`decoder.rs`) — the symphonia probe,
  seek and decode wrapper, and the typed error (`SeekUnsupported` vs
  `Failed(reason)`). Never matched by error text.
- `SharedParams` / `Dsp` (`dsp.rs`) — the lock-free UI→callback seam: three
  `AtomicU32` gains, an `AtomicBool` for channel swap, an EQ-enabled
  `AtomicBool`, eleven `AtomicI32` EQ gains with an `eq_version`
  release/acquire pair, and the `eq_bypass` flag — plus the two DSP stages.
- `Equalizer` (`eq.rs`) — ten RBJ peaking biquads (`Q = 1.41`, ±12 dB, `f64`
  state) plus preamp, one filter set per channel.
- `Analyzer` (`analysis.rs`) — 2048-point Hann FFT over the mono tap into 32
  log-spaced bands (40 Hz → 16 kHz).

### Library (`src/library/mod.rs`)

- `is_audio` / `is_apple_double` — the extension gate and the `._` resource-fork
  filter used by every scan.
- `TagFields` / `tag_fields` / `read_track` — lofty tags mapped onto a `Track`.
  `read_track` never fails: an unreadable or tag-less file still yields a track
  with empty fields; bitrate is derived from the file size and the tag duration
  when both exist.
- `ScanMsg` / `spawn_scan` — the background local walk (`Started`, `Progress`,
  `Done`, `Failed`) over `std::sync::mpsc`, polled from `App::tick`.

### Jellyfin (`src/jellyfin/`)

- `Client` (`mod.rs`) — the blocking `ureq` client. The API key lives only here
  and travels only as `Authorization: MediaBrowser Token="…"`.
- `ItemId` — the one identifier allowed into a URL path or cache filename
  (ASCII alphanumerics, `-`, `_`, ≤ 64 chars), validated in `track_from_item`.
- `LibraryPage` / `JfMsg` / `spawn_library_load` — paged library load
  (`PAGE_SIZE = 500`) on a worker thread, feeding `Page` / `Done` / `Error`
  into `App::tick`.
- `HttpRangeSource` (`http_source.rs`) — the seekable HTTP `MediaSource`; a
  server that answers `200` to a `Range` request falls back to one whole-file
  download (`download_fallback`) on a cancellable thread.
- Cache (`cache.rs`) — the rolling temp-dir window on its own downloader
  thread, `<id>.part` renamed only when complete, `ampwire-jellyfin-<pid>` with
  mode `0700`.
- `test_server.rs` — the `#[cfg(test)]` mock server used by the HTTP tests.

### SMB (`src/smb/`)

- `SmbUrl` / `parse_load_input` / `LoadInput` (`mod.rs`) — the `smb://server/
  share/path` type and the one argument parser shared by the CLI and the `l`/`a`
  prompt; a malformed `smb://` falls back to the local branch on purpose.
- `SmbClientCfg` — server, username, optional NTLM domain and the resolved
  password (redacted `Debug`) shared by the scan, the cache and the stream
  source. Resolved as `AMPWIRE_SMB_PASSWORD` > `password_file` (relative to the
  config dir) > `password`.
- `SmbSetup` — the engine-owned credentials plus the mode, built only for
  `[smb] mode = "stream"`.
- Scan (`scan.rs`) — the recursive share walk behind the `ShareFs` trait
  (tests use an in-memory tree), one `spawn_smb_scan` thread per URL.
- `SmbFileSource` (`source.rs`) — the seekable `MediaSource` over positioned
  reads; `OpenError` is the typed failure.
- Cache (`cache.rs`) — the rolling window with the 512 MiB cap, `<hash>.<ext>`
  names, `ampwire-smb-<pid>` mode `0700`, and the same lazy/startup sweep as
  Jellyfin.

### UI (`src/ui/`)

- `Role` / `Theme` / `ColorDepth` (`theme/mod.rs`) — the seven semantic color
  roles, four built-in presets (`neon`, `amber`, `matrix`, `synthwave`), the
  `omarchy` preset that follows the OS theme and live-reloads it, the
  `transparent` flag and per-role hex overrides.
- `Panel` / `PlaylistSide` / `LayoutPrefs` / `Visibility` / `ComputedLayout`
  (`layout.rs`) — the layout model and its deterministic fallbacks.
- Panels (`player.rs`, `equalizer.rs`, `ui/eq_presets.rs`, `playlist.rs`,
  `chrome.rs`) — render code that reads `PlayerSnapshot` and the `UiState`.
- Widgets (`widgets/`) — `LcdDigits`, `Marquee`, `Spectrum`, `EqCurve`,
  `HSlider`, `VSlider`; the only primitives the panels use for those shapes.
- `help.rs` — the key help overlay, generated from the live keymap.

### Session, input and desktop integration

- `App` (`app.rs`) — the state machine: `run` (draw loop, 30 fps playing /
  2 fps paused / 1 fps stopped / 5 fps loading, 100 ms remote drain), `tick`
  (clock, spectrum, scan polling, cache windows, config debounce), and
  `dispatch` (every `Action`).
- `Action` / `Scope` (`action.rs`) and `Keymap` (`keymap.rs`) — the only
  vocabulary of user commands; scopes are `Global`, `Player`, `Eq`, `Playlist`.
- `Config` / `LoadedConfig` (`config.rs`) — `[layout]`, `[theme]`, `[audio]`,
  `[eq]`, `[jellyfin]`, `[smb]`, `[keys]`, with serde defaults and a
  comment-preserving save through `toml_edit`.
- `View` / `RemoteCommand` / `SharedView` (`remote.rs`) — the serializable,
  versioned (`VIEW_SCHEMA = 1`) snapshot every out-of-process client reads, and
  the commands they may send.
- `ControlServer` (`control.rs`) — the owner-only Unix socket (newline JSON:
  `status`, `ctl`, `open`, `ping`), the single-instance guard, `--status` and
  `--ctl` clients.
- `MprisHandle` / `start` (`mpris.rs`) — the Linux MPRIS2 service
  (`org.mpris.MediaPlayer2.ampwire`) driven from the shared view.

### Shared plumbing

- `cache_window.rs` — one rolling-window engine (`run`, `fetch_one`,
  `WindowCmd`, `Flow`, `DownloadError`) now shared by the Jellyfin and SMB
  caches.
- `player/rng.rs` — the deterministic shuffle source (tests seed it).

### Target domain (to be built, name things this way)

- **AUR publication** — outline `013-aur-publishing.md`. The package is
  already prepared in `packaging/aur/` (`PKGBUILD`, `.SRCINFO`,
  `ampwire.desktop`, `ampwire.svg`) and validated by `.github/workflows/
  aur.yml`; what remains is an AUR account, the two repository secrets
  (`AUR_SSH_PRIVATE_KEY`, `AUR_USERNAME`), the first publish, and dropping the
  "coming soon" caveats from `README.md`, `docs/index.html` and
  `docs/install.html`. `docs/AUR.md` is the operational runbook.
- **Excluded by product decision, not pending work:** Windows/WASAPI support;
  resampling or a fallback device for unsupported rates; transcoding,
  server-side transcoding, normalization, dithering, loudness matching; SMB1,
  DFS, Kerberos and symlink traversal; multiuser accounts, cloud sync, plugins
  and visualizations beyond the spectrum. A plan that wants any of these must
  say so explicitly and update this file before building.

## 4. Where code lives

| Kind of code | Location | Rule |
| --- | --- | --- |
| Binary entry, argument parsing, terminal setup | `src/main.rs` | Thin: parse flags and paths, load config and keymap, build `App`, run, map errors to exit codes. No player rules. |
| App loop, state, `Action` → `PlayerCommand` mapping | `src/app.rs` | Owns cadence, focus, prompts, notices and the poll of every worker channel. Never decode, block or touch a device. |
| User command vocabulary | `src/action.rs`, `src/keymap.rs` | Every remappable key is an `Action`; widgets never read keys. Adding one means editing the enum, `name()`, `scope()`, `description()`, `all()`, `defaults()` and the keymap table test. |
| Player domain and play order | `src/player/` | Owns the track list, the permutation, the cursor and the clock base; builds the `PlayerSnapshot` render code reads. |
| Audio decode, device, DSP, analysis | `src/audio/` | Owns the engine thread, the cpal stream, the ring, the decoder and the DSP. Never reads the playlist; everything arrives as an `EngineCmd`. |
| Local scan and tags | `src/library/` | Reads disk on a worker thread and returns tracks over `mpsc`. No UI types. |
| Jellyfin HTTP and cache | `src/jellyfin/` | Owns the client, the credentials and the download window. The API key never leaves this module. |
| SMB client, scan and cache | `src/smb/` | Owns the URL type, the credentials, the walk and the download window. The password never leaves `SmbClientCfg` / `SmbSetup`. |
| Render code, widgets, layout, theme | `src/ui/` | Reads `PlayerSnapshot`/`App` state and draws. Never mutates the player, never reads keys. |
| Config load/save | `src/config.rs` | One `Config` loaded once, validated with defaults, saved debounced through `toml_edit`. No other module writes the file. |
| Cross-process view and commands | `src/remote.rs` | The only serializable session shape. Bump `VIEW_SCHEMA` when a client would break. |
| Unix control socket | `src/control.rs` | Socket I/O, protocol parsing and the single-instance guard. It sends `RemoteCommand`; it never touches the player directly. |
| MPRIS | `src/mpris.rs` | `cfg(target_os = "linux")` only; reads the shared view, sends `RemoteCommand`. |
| Shared rolling download window | `src/cache_window.rs` | One implementation for Jellyfin and SMB; a wheel gets a new mode, not a second copy. |
| Unit tests | inline `#[cfg(test)] mod tests` next to the module | Named `<behavior>_<condition>`; helpers live in the same `mod tests`. |
| Integration tests | `tests/cli.rs` | Only public behavior: spawn `CARGO_BIN_EXE_ampwire`, assert stdout/stderr/exit code. |
| Golden frames | `tests/golden/*.txt` | Generated by `--dump`; only changed on purpose and reviewed by eye. |
| Published site | `docs/` | GitHub Pages: `index.html`, `install.html`, `install.sh`, `style.css`, `architecture.md`, `AUR.md`, `RELEASING.md`. Not the planning root. |
| Release config | `dist-workspace.toml`, `.github/workflows/release.yml` | The workflow is generated by `dist`; edit the config, never the workflow. |
| Packaging | `packaging/aur/` | Arch recipe and assets; published by `.github/workflows/aur.yml`. |

**The layer rule:** the UI decides *what* and the engine decides *how*. Everything
the user asks for becomes an `Action`, then a `PlayerCommand`; everything below
`EngineCmd` (which source, which decoder, which device, which DSP) belongs to
the engine thread, and everything about play order, cache windows, config and
presentation belongs to `App`/`RealPlayer`. Render code and the control socket
own neither: they read snapshots and send commands.

## 5. Design rules

These come from `AGENTS.md` and are enforced by review and tests, not by a
linter.

1. **Never block a frame.** The render loop reads a `PlayerSnapshot` and draws.
   Disk, network, decode and device work happen on other threads and come back
   over `mpsc` or a lock-free ring. A frame that waits on I/O is a bug.
2. **The audio callback is atomics and ring buffers only.** No allocation, no
   locking, no file or network I/O, no `println!` inside `fill()`. The callback
   pops whole frames, runs the DSP, taps the spectrum and counts frames played.
3. **Hi-fi by default, and bypass means bypass.** No resampling, no
   normalization, no dithering, no loudness matching, no transcoding. At
   volume 100, balance 0, swap off and EQ off-or-flat, the DSP returns before
   touching a sample — do not multiply by 1.0. The `bit-perfect` marker is
   Ampwire's own verdict and also requires an `f32`-exact source (≤ 24-bit or
   32-bit float).
4. **One format per stream; report, never convert.** The stream opens at the
   track's own sample rate and channel count. A device that cannot play that
   exact format is named in the error (`<device>: cannot play 96000 Hz 2ch`)
   and the track is skipped; there is no resampling and no fallback device.
5. **The DSP order is fixed.** decode → EQ (`process_eq`) → spectrum tap →
   volume/balance (`process_gain`) → L/R swap → device. Anything inserted
   elsewhere changes what the spectrum shows and what "bit-perfect" means.
6. **The clock is frames played, never wall time.** `played` counts frames the
   callback really delivered, so it freezes while paused and cannot drift.
   Position = `start_offset + (played - track_base) / sample_rate`.
7. **Gapless only at equal formats, and the cursor follows the audio.** The
   engine pre-opens the next source and swaps decoders inside the same
   stream/ring/DSP when rate and channels match. `RealPlayer` moves the track
   cursor only when `played >= boundary`, never when `Advanced` arrives.
8. **One decode path for every source.** Local file, Jellyfin cache file,
   Jellyfin HTTP Range, SMB cache file and SMB positioned reads all end in the
   same symphonia `Decoder` and the same `f32` pipeline. A new source is a
   `MediaSource`, not a second player.
9. **Secrets never leave their module and never reach a log, notice or URL.**
   The Jellyfin API key lives in `jellyfin::Client` (header only) and the SMB
   password in `SmbClientCfg`/`SmbSetup`; every type that holds one has a
   redacted `Debug`. Every error is a fixed string or a bare HTTP status.
10. **Errors are values; text is not an API.** `PlayError` and `OpenError` are
    matched by variant. A user-facing notice is a fixed, greppable string.
    There are no `unwrap`/`expect` in production paths outside an invariant the
    code just proved, with the reason in the message.
11. **Consistency beats local elegance.** Match the module layout, naming,
    error style and test style of the nearest existing file. Golden frames,
    README status lines and `AGENTS.md` change in the same commit as the
    behavior they describe.

### Rust specifics that follow from the rules

- **Edition 2024, no `unsafe`.** There are no `unsafe` blocks in `src/`; a
  feature that needs one must say so in its design decisions.
- **Four cast lints are allowed crate-wide** (`cast_possible_truncation`,
  `cast_possible_wrap`, `cast_precision_loss`, `cast_sign_loss`) because sample,
  frame, pixel and cell conversions are deliberate and bounded at the site.
  Do not add more crate-level allows; annotate the one expression instead.
- **The cpal `Stream` is `!Send` on macOS.** It is created, played and dropped
  only on the engine thread (`src/audio/engine.rs`). Dropping `Engine` sends
  `Shutdown` and joins, so quitting is prompt mid-playback.
- **Linux-only code is `cfg`-gated, not runtime-gated.** `mpris.rs` is
  `#[cfg(target_os = "linux")]` and the `zbus` dependency is target-scoped;
  `control.rs` is `#[cfg(unix)]`. macOS will not compile MPRIS, so verify Linux
  changes in a container/VM, not with a macOS `cargo check` alone.
- **The f32 pipeline is the contract.** Sources that `f32` cannot hold exactly
  are rounded; this is why the bit-perfect marker has an `f32_exact` condition.
- **Two toolchain facts must be verified, not assumed:** the `mise.toml` pin and
  the CI `stable` channel. The crate defines no `[features]` of its own; the
  `symphonia` and `smb` feature sets in `Cargo.toml` are the ones that compile.

## 6. Interface conventions

- **Default rendering strategy:** Ratatui immediate-mode drawing every frame,
  with a fixed cadence: ~30 fps while playing, 2 fps paused (blink), 1 fps
  stopped or under an overlay, 5 fps during a background load. `App::dirty`
  marks out-of-cadence redraws (input, remote command, scan page, theme change).
- **Panel model:** three panels — `Player`, `Eq`, `Playlist`. Two columns by
  default: player + EQ stacked in a fixed 52-column left column, playlist
  filling the rest. `1`/`2`/`3` toggle visibility, `Shift+L` switches column
  count, `Shift+O` cycles panel order, `Tab`/`Shift+Tab` move focus. Automatic
  fallbacks never overwrite the saved preference: width < 92 forces one column;
  a short terminal shrinks the playlist to 5 rows and then hides the EQ; a very
  short one uses the 3-row compact player; below 40×3 the screen reads
  `terminal too small (need 40×3)`.
- **Component primitives:** use `widgets::LcdDigits` for numeric readouts,
  `Marquee` for scrolling text, `Spectrum` for the bars, `EqCurve` for the EQ
  response, and `HSlider`/`VSlider` for sliders. Do not hand-draw a shape one
  of these already provides; extend the widget instead.
- **Color and theme:** every color is a `Role` (`Bg`, `Fg`, `Primary`, `Glow`,
  `Accent`, `Muted`, `Warn`). Presets are `neon`, `amber`, `matrix`,
  `synthwave`; the default is `omarchy`, which reads the OS theme and
  live-reloads it, falling back to `neon` when no Omarchy theme exists.
  `transparent` paints no background; `[theme.colors]` overrides roles by name.
  Colors are downgraded to the terminal's detected `ColorDepth`. Never hardcode
  an ANSI index in a widget.
- **State handling:** the screen always renders *something*. Loads show
  progress notices (`loading…`, `buffering…`); failures show
  `skipped <name>: <reason>` and playback moves on; an empty playlist is a
  normal state, not an error. The last notice wins the notice line.
- **Prompts and modals:** `l` (replace) and `a` (append) open the path prompt,
  which accepts a local path or an `smb://` URL through the same
  `parse_load_input`. The EQ preset picker is a modal list with live preview
  (Enter applies, Esc reverts). The help overlay is generated from the live
  keymap, so a remap shows up everywhere.
- **Accessibility floor:** everything is keyboard reachable, focus is always
  visible, and no state is conveyed by color alone (the selected row has a
  marker, the time has a numeric readout). The interface must remain legible at
  40×3 and in a colorless terminal; `--dump` output is the reference.

## 7. Testing contract

- **Runner and layout.** `cargo test` runs everything. Unit tests live in
  `#[cfg(test)] mod tests` beside the module they cover; integration tests live
  in `tests/cli.rs` and drive the real binary via `CARGO_BIN_EXE_ampwire`.
  Test names read `<behavior>_<condition>`.
- **Golden frames.** `tests/golden/` holds the five reference sizes — `40x3`,
  `52x12`, `80x24`, `104x18`, `160x45` — produced by `cargo run -- --dump WxH`.
  They render the **mock** player, so a change to real playback must not move
  them. Regenerate only when the visible output is meant to change
  (`cargo run -- --dump WxH --frame N`), and review the diff by eye.
- **Stubs and seams.** `MockPlayer` for the UI and golden frames; the
  `AudioOut` trait for a fake engine in player state-machine tests; the
  `#[cfg(test)]` `jellyfin::test_server::MockServer` for HTTP; the in-memory
  `ShareFs` for SMB walks; `tempfile` for cache directories. No test reaches a
  real device or server by default.
- **Ignored smoke tests.** `#[ignore]`d tests cover a sound card, a real
  Jellyfin server, real Samba and the MPRIS session bus. They run only on
  demand (`cargo test -- --ignored`); the SMB ones need
  `AMPWIRE_SMB_TEST_SERVER`, `AMPWIRE_SMB_TEST_SHARE` and
  `AMPWIRE_SMB_TEST_PATH`, and the MPRIS one needs
  `dbus-run-session -- cargo test mpris -- --ignored`. Plain `cargo test` opens
  no sound card and touches no network.
- **Environment isolation.** Tests that touch the control socket set
  `AMPWIRE_CONTROL_SOCKET` to a `tempfile` path; tests that must not be affected
  by the user's config stay on defaults. `AMPWIRE_NO_CONTROL` disables the
  socket.
- **What every new surface is tested for:** the success path; the empty state;
  the failure path with its fixed notice; and the invariant it could break
  (bit-perfect bypass, whole-frame popping, boundary ordering, secret
  redaction, golden frame). A new key needs the keymap table test.
- **Done means:** `cargo fmt --check`, `cargo check --all-targets`,
  `cargo clippy --all-targets -- -D warnings` and `cargo test` all exit 0 with
  no warnings, and `tests/golden/` is byte-identical unless the change
  intentionally altered the UI.

## 8. Security and data

- **Never logged, never in a URL, never in a notice:** the Jellyfin API key,
  the SMB password, and the full contents of `config.toml`. The key is sent
  only as the `Authorization: MediaBrowser Token="…"` header; the password goes
  only to `share_connect`. `Config::save` leaves `[jellyfin]` and `[smb]`
  untouched, and a parse error never quotes the file text.
- **Redacted debug.** `JellyfinConfig`, `SmbClientCfg` and `SmbSetup` print
  `"<redacted>"` for secrets. A new type that holds a secret does the same in
  the same change that introduces it.
- **Ownership.** This is a single-user local program: there is no account
  system and no authorization layer. The only local trust boundary is the
  control socket, which is `0600` under `$XDG_RUNTIME_DIR/ampwire` (or
  `~/.cache/ampwire`), accepts bounded requests (64 KiB) and is disabled with
  `AMPWIRE_NO_CONTROL`. MPRIS is published on the session bus only and is
  absent when there is no bus.
- **Secrets in, secrets out.** The Jellyfin key resolves
  `AMPWIRE_JELLYFIN_API_KEY` > `api_key_file` > `api_key`; the SMB password
  resolves `AMPWIRE_SMB_PASSWORD` > `password_file` (trimmed, relative to the
  config dir) > `password`. Environment variables win so a secret can be kept
  out of the file; the file is mode `0600` (POSIX).
- **On-disk rules.** Config files are `0600`; Jellyfin and SMB cache
  directories are created `0700` as `ampwire-jellyfin-<pid>` /
  `ampwire-smb-<pid>`, are never adopted from an existing entry, and are
  removed on drop; stale >24 h siblings are swept by exact prefix in every
  mode. `.part` files are opened `create_new` and are never reported ready or
  decoded. Cache file names are a hash or a validated `ItemId` — no server,
  share or path text reaches disk.
- **Bounded input.** JSON bodies are capped at 32 MiB; the library walk stops
  at the reported total or the first empty page; the control request is bounded
  at 64 KiB; `track_from_item` validates the item id before it can enter a URL
  or a filename; `parse_load_input` is the only gate between an untrusted path
  string and a load.
- **Rate limiting:** none, and none needed — there is no network listener and
  no multiuser surface. The control socket and MPRIS are per-user local
  transports. Do not add a listener without adding this section first.
- **No telemetry, no analytics, no crash reporting.** Nothing leaves the
  machine except the Jellyfin and SMB requests the user configured.
