# Feature: 000 — Project setup

<!--
File name: features/000-project-setup.md
Written by the init-context skill once the interview was complete.
Its build instructions are in builds/000-project-setup.md.
Every section is mandatory; write "None" rather than leaving one out.
This file is never deleted and never renumbered: 000 is always the scaffold.
-->

**Status:** draft
**Author:** init-context skill, reviewed by the project owner
**Date:** 2026-12-08
**Architecture version:** commit `b38a6f1` of `.opencode/docs/architecture.md`
**Build doc:** `.opencode/docs/builds/000-project-setup.md`

---

## 1. Product requirements

### 1.1 Problem
Ampwire is no longer an empty project: it is a shipped `0.1.2` terminal player
with a working audio engine, server integrations and a release pipeline. What
it lacks is a single, authoritative statement of the ground it stands on — the
toolchain, the exact dependency set, the commands, the CI gate and the release
path. Without that, every later plan re-derives the foundation from the code
and can quietly contradict it. Feature zero is that statement, plus the
conformance pass that proves the statement is true of the repository as it is
today.

### 1.2 Users and roles
- **Owner (the only user):** runs the binary on their own machine, holds the
  Jellyfin key and SMB password in their own config, and is the only one who
  can drive the control socket. Feature zero gives the owner a project that
  builds, tests and releases from a clean checkout with the documented
  commands.
- **Ordinary member:** not applicable — the product has no accounts, no
  multiuser mode and no shared server.
- **Outsider:** not applicable — nothing is published except the GitHub
  repository, the release artifacts and the public Pages site, which carry no
  private data.
- **Unauthenticated visitor:** can read the public docs site and install the
  released binary. Nothing in feature zero changes that.

### 1.3 User stories
- As the owner, I want a clean checkout to build with one documented toolchain
  command, so that a new machine or a new agent does not have to guess.
- As the owner, I want `cargo test` to pass without a sound card or a network,
  so that CI and local runs are trustworthy and safe.
- As the owner, I want the release path (tag → cargo-dist → installer) to be
  the only release path, so that no hand-built artifact can drift from it.
- As a maintainer, I want every dependency in the roadmap to be listed once,
  with the reason it is here, so that adding one later is a visible decision.
- As a maintainer, I want the foundation's rules written where every agent
  reads them, so that a plan cannot silently break the audio or hi-fi contract.

### 1.4 Acceptance criteria
1. Given a clean checkout and `mise install`, when `rustc --version` runs, then
   it reports the toolchain pinned in `mise.toml`, and `cargo fetch --locked`
   exits 0.
2. Given the checkout, when `cargo check --all-targets` runs, then it exits 0.
3. Given the checkout, when `cargo fmt --check` runs, then it exits 0.
4. Given the checkout, when `cargo clippy --all-targets -- -D warnings` runs,
   then it exits 0 with no warnings.
5. Given the checkout, when `cargo test` runs, then it exits 0, no test opens a
   sound card and no test touches the network.
6. Given the checkout, when `cargo run -- --version` runs, then stdout is
   exactly `ampwire 0.1.2` and the exit code is 0.
7. Given the checkout, when `cargo run -- --help` runs, then it lists `--demo`,
   `--dump WxH`, `--frame N`, `--status`, `--ctl`, `--version` and `--help`.
8. Given the checkout, when `cargo run -- --dump 40x3` runs, then the frame is
   byte-identical to `tests/golden/40x3.txt`.
9. Given no running session and a `AMPWIRE_CONTROL_SOCKET` under a temp dir,
   when `cargo run -- --status --json` runs, then it prints JSON with
   `"running": false`, `"state": "stopped"`, `"schema": 1` and exits 1.
10. Given the release config, when `dist plan` and
    `dist generate --mode ci --check` run, then both exit 0 and
    `.github/workflows/release.yml` is unchanged.
11. Given the repository, when `git ls-files` is searched for `config.toml`,
    `.env`, `*.pem` and `*.key`, then none is tracked, and both credential
    types keep a redacted `Debug` (`grep redacted src/config.rs` and
    `src/smb/mod.rs` match). The `testkey-…` constant in
    `src/jellyfin/test_server.rs` is a mock fixture, not a credential.
12. Given a Linux machine, when the documented prerequisite is followed
    (`libasound2-dev` or `alsa-lib`), then `cargo check --all-targets` succeeds;
    on macOS no extra package is required.

### 1.5 Out of scope
The scaffold must not build any feature; it only proves and audits the ground
they stand on.

- `013-aur-publishing` — not built here: no AUR account, no secrets, no
  publish job run. The prepared files stay prepared.
- `01`–`12` (legacy, all done) — not rebuilt, not re-planned, not renumbered.
  Feature zero verifies their combined behavior only through the existing test
  suite and golden frames.
- No new user-facing capability, no new key, no new config key, no new
  dependency, no new source module.
- Windows support, resampling, transcoding and the other product-excluded
  items in `architecture.md §3` are out of scope for the whole roadmap.

### 1.6 Open questions resolved

| # | Question | Answer |
| --- | --- | --- |
| Q1 | The docs root already exists with 12 legacy plan files. Fill the gaps or write elsewhere? | Fill the gaps in `.opencode/docs/`; keep the 12 legacy plans byte-for-byte as read-only history; new work starts at `013`. |
| Q2 | Is feature zero a greenfield scaffold or something else, given the crate already exists at `0.1.2`? | A **conformance audit**: the build doc verifies each foundation commitment against the repository and changes nothing that already conforms. |
| Q3 | Should the foundation draft outlines for the shipped features? | No. They are `✅ done`; an `outline` would invite re-implementation. They are indexed as history only. |
| Q4 | Is there pending product work to draft? | Exactly one item the repository itself calls prepared-but-not-done: AUR publication → `013-aur-publishing`. Everything else on the "not yet" list is a decision against, recorded in `architecture.md §3`. |
| Q5 | What does the toolchain pin actually resolve to? | `mise.toml` pins `rust = "1.99.1"`; CI uses `dtolnay/rust-toolchain@stable`. The divergence is recorded in `architecture.md §2` as a fact to verify, not silently resolved by this feature. |
| Q6 | Does the project charge money or collect analytics? | No. MIT-licensed free software, no accounts, no payments, no telemetry. `architecture.md §1.1` says so. |
| Q7 | Which platforms are in scope? | Linux and macOS, both tested in CI. Windows is untested and unsupported. |
| Q8 | Where do build instructions for later features live? | `builds/NNN-<name>.md`, one per product doc, same number and name. This feature's build doc is `builds/000-project-setup.md`. |

---

## 2. Design decisions

Plain language. The exact commands, files and contents are in the build doc.

### 2.1 Structural choices
- **Single binary crate, no workspace.** The product ships one executable;
  a workspace would add a second version surface with no consumer. Chosen over
  a `core` + `cli` split because the engine and the UI are one lifecycle
  (`architecture.md §5.1`) and integration tests already reach the binary
  through `CARGO_BIN_EXE_ampwire`.
- **No `src/lib.rs`.** Integration tests only need the binary; adding a library
  target would widen the public surface for no consumer. Chosen over the
  profile's default "library + thin main" because nothing outside the crate
  links it.
- **Threads and channels, not async.** The engine owns a `!Send` cpal stream,
  workers report over `std::sync::mpsc`, and the callback is atomics and rings
  only (`architecture.md §5.2`). Chosen over a tokio runtime because the
  hi-fi path is a blocking pull loop, and an async client would fight it.
- **`config.toml` with `toml_edit`, not a database.** The only persistent state
  is user preference and credentials; a comment-preserving file keeps the
  settings reviewable and portable. Chosen over SQLite because there is no
  relational data and no migrations.
- **Ratatui immediate mode with an explicit draw loop.** Chosen over a retained
  widget toolkit because the Winamp skin is hand-drawn cell art, and the
  documented cadence (30/2/1/5 fps) is the idle-CPU contract
  (`architecture.md §6`).
- **cargo-dist for releases.** Chosen over hand-written release jobs because it
  generates the workflow and the shell installer from one config
  (`dist-workspace.toml`), and the generated workflow must not be edited by
  hand.

### 2.2 What the scaffold creates
- **Structure:** one crate at the repository root. `src/main.rs` is the
  entrypoint; modules are `action`, `app`, `audio`, `cache_window`, `config`,
  `control` (`cfg(unix)`), `jellyfin`, `keymap`, `library`, `mpris`
  (`cfg(target_os = "linux")`), `player`, `remote`, `smb`, `ui`.
  `tests/cli.rs` and `tests/golden/` hold the integration and golden tests.
  `docs/` is the published site; `packaging/aur/` is the Arch recipe;
  `.opencode/docs/` is this planning root.
- **Data:** no database. The schema is `config.toml`:
  `[layout]` (`columns`, `playlist_side`, `stack`, `single_order`, `visible`),
  `[theme]` (`preset`, `transparent`, `colors`), `[audio]` (`volume`,
  `balance`, `swap_channels`), `[eq]` (`on`, `preamp`, `bands[10]`),
  `[jellyfin]` (`url`, `api_key`, `api_key_file`, `user`, `mode`,
  `cache_ahead`, `cache_behind`, `cache_dir`), `[smb]` (`username`,
  `password`, `password_file`, `domain`, `mode`, `cache_ahead`, `cache_behind`,
  `cache_dir`), `[keys]` (action → key list). Every section is optional;
  missing keys fall back to defaults with a one-line notice.
- **Screens and routes:** a TUI, not a web surface. The entry points are
  `ampwire [PATH|smb://…]` (real session), `--demo`, `--dump WxH [--frame N]`,
  `--status [--json]`, `--ctl <cmd>`, `--version`, `--help`. Empty state: an
  empty playlist, which is normal. Error states: an unreadable file is
  `skipped <name>: <reason>`; when nothing can play, `no playable tracks:
  <last reason>`; a device that cannot play the format is
  `<device>: cannot play R Hz Nch`; below 40×3 the screen reads
  `terminal too small (need 40×3)`.
- **Access:** single local user, no accounts. The control socket is owner-only
  (`0600`) and local; MPRIS is session-bus only. The scaffold introduces no
  network listener.
- **Configuration:** environment variables `AMPWIRE_CONTROL_SOCKET`,
  `AMPWIRE_NO_CONTROL`, `AMPWIRE_JELLYFIN_API_KEY`, `AMPWIRE_SMB_PASSWORD`,
  `AMPWIRE_SMB_TEST_SERVER`, `AMPWIRE_SMB_TEST_SHARE`,
  `AMPWIRE_SMB_TEST_PATH`. Config path is
  `$XDG_CONFIG_HOME/ampwire/config.toml`, else `~/.config/ampwire/config.toml`
  (macOS included). Missing settings fall back to defaults; a missing secret
  disables only the integration that needs it.
- **Tooling and assets:** `mise.toml` (toolchain), rustfmt + clippy defaults,
  `.github/workflows/ci.yml` (fmt, check, clippy, test on Ubuntu and macOS),
  `dist-workspace.toml` + generated `release.yml`, `.github/workflows/pages.yml`,
  `.github/workflows/aur.yml`, `.github/dependabot.yml`, `Cargo.lock`
  committed, `LICENSE` (MIT), `CHANGELOG.md`, `README.md`, `AGENTS.md`.
  Golden frames are regenerated with `cargo run -- --dump WxH` when intended.

### 2.3 Dependencies
Every package the roadmap needs, already in `Cargo.toml`. A later feature that
adds one is drift against this list.

| Package | Why this one over the alternative | Needed by |
| --- | --- | --- |
| `cpal 0.18.2` | The output backend that speaks ALSA and CoreAudio directly. `rodio` would add a mixer and implicit resampling, which the hi-fi rule forbids. | 000 (03, 09) |
| `symphonia 0.6.1` (`mp3`, `isomp4`, `aac`, `alac`, `flac`, `wav`, `pcm`) | Pure-Rust demux and decode for every supported format, so the crate builds without a C toolchain. FFmpeg bindings would bring transcoding habits and a huge native dependency. | 000 (03) |
| `rtrb 0.4.0` | Lock-free SPSC ring, exactly the callback-safe shape. `ringbuf` is MPMC and heavier than the one-producer/one-consumer contract needs. | 000 (03) |
| `rustfft 6` | The FFT for the spectrum. `realfft` wraps it with no benefit for a 2048-point real transform. | 000 (04) |
| `ratatui 0.30.2` | Immediate-mode TUI with explicit draw calls. `cursive` has a different event model and would fight the 30/2/1/5 fps cadence contract. | 000 (01) |
| `lofty 0.25.4` | One tag reader for FLAC, WAV, M4A and MP3. An ID3-only crate would miss the other formats the product supports. | 000 (02) |
| `walkdir 2.5.0` | Recursive walk with error and symlink control. A hand-rolled `read_dir` recursion would re-implement it worse. | 000 (02) |
| `serde 1` + `serde_json 1.0.154` | The config format, the shared status view and the mock server's JSON. No real alternative in the Rust ecosystem. | 000 (08) |
| `toml 1.2` + `toml_edit 0.25` | Read defaults and write back without destroying comments or formatting. A `serde`-only write would rewrite the user's file. | 000 (05) |
| `unicode-width 0.2` | Correct terminal cell widths for marquee and widget math. Counting `char`s breaks CJK and emoji. | 000 (01) |
| `ureq 3.5.0` | Blocking HTTP for the Jellyfin client on the engine/worker threads. `reqwest` pulls tokio into a thread-based design. | 000 (08) |
| `smb 0.12.1` (`multi_threaded`, `sign`, `encrypt`) | A pure-Rust SMB2/3 client — no `libsmbclient`, no kernel mount, no C dependency. | 000 (10) |
| `zbus 6.2` (Linux only) | MPRIS over the session bus in pure Rust. The `dbus` crate needs `libdbus`. | 000 (MPRIS) |
| `tempfile 3` (dev) | Isolated temp dirs and socket paths in tests. The standard library has no temp-dir type. | 000 (tests) |

Build-only tools, not crates: `mise` (toolchain), `cargo-dist` (release),
`gh` (repository automation), the ALSA development headers on Linux.

### 2.4 External dependencies
- **crates.io** — fetches the crates above; `Cargo.lock` is committed and
  `cargo fetch --locked` is the install path. When it is unreachable, offline
  builds work only with a warm cargo registry cache.
- **Jellyfin server (optional)** — the user configures `[jellyfin]`; the
  client pages the library and streams or downloads originals. When it is
  unreachable, `j` fails with a fixed notice and local playback is unaffected.
- **SMB server (optional)** — the user configures `[smb]`; the walk and
  downloads run on worker threads. When it is unreachable, the load reports a
  fixed `smb: …` line and local playback is unaffected.
- **GitHub Releases + Pages** — the release workflow and the installer/site.
  When they are unavailable, no release is cut; the source build still works.
- **AUR** — not used by the scaffold; it is `013`'s dependency, listed there.

---

## 3. How we verify

| AC | What proves it | Kind |
| --- | --- | --- |
| AC1 | `mise install` then `rustc --version` matches the `mise.toml` pin; `cargo fetch --locked` exits 0 | command |
| AC2 | `cargo check --all-targets` exits 0 | command |
| AC3 | `cargo fmt --check` exits 0 | command |
| AC4 | `cargo clippy --all-targets -- -D warnings` exits 0 | command |
| AC5 | `cargo test` exits 0; the run opens no sound card and makes no network call (the ignored smokes are not run) | test |
| AC6 | `tests/cli.rs::version_prints_exact_line` | test |
| AC7 | `tests/cli.rs::help_contains_usage_and_exits_zero` and `help_lists_status_and_control` | test |
| AC8 | `cargo run -- --dump 40x3` diffed against `tests/golden/40x3.txt` | command |
| AC9 | `tests/cli.rs::status_json_without_a_session_is_stopped` | test |
| AC10 | `dist plan` and `dist generate --mode ci --check` exit 0; `git status --short` shows no change under `.github/workflows/` | command |
| AC11 | `git ls-files` shows no tracked `config.toml`/`.env`/`*.pem`/`*.key`; `grep redacted src/config.rs` and `src/smb/mod.rs` match | command |
| AC12 | `docs/install.html` and `README.md` name the ALSA headers; CI's Linux job installs them | human |

---

## 4. Deviations
Filled by the builder. What was done differently from the build doc: the step,
what it said, what was built instead. One row per deviation. Small ones count —
they are the cheapest signal for the next planner. Write "None — executed
verbatim" if empty.

| # | Build step | Plan said | Built instead |
| --- | --- | --- | --- |

---

## 5. Drifts
Filled by the builder, one entry per deviation in §4. Why the spec and reality
diverged, so the next plan does not repeat it. Each drift has a cause:

- `plan-gap` — the spec did not cover a case the code had to handle.
- `stale-context` — the spec described code or schema that had already changed.
- `convention-conflict` — the spec contradicted a rule in `architecture.md` or
  a pattern in the nearest similar file.
- `infeasible` — the spec could not pass as written (failing constraint,
  missing dependency, library behavior).
- `unclear-instruction` — the build doc left a decision to the executor, or
  could be read two ways.
- `user-decision` — the user changed the requirement during the build.

```
D1
  Cause: {{one of the six}}
  Evidence: {{file, line, and the failure or conflict that exposed it}}
  Why the spec missed it: {{the specific assumption that was wrong}}
  Fix applied: {{what was changed, as the user approved it}}
  Follow-up: {{none | update architecture.md §N | re-plan as NNN}}
```

Set `Status: done` only after §4 and §5 are filled and every step and every
final check in the build doc passed.
