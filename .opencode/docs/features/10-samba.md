# Feature: 010 — Native SMB shares

**Status:** done
**Author:** plan agent (legacy plan, retroactively formatted)
**Date:** 2026-10-25
**Architecture version:** commit b38a6f1 of `.opencode/docs/architecture.md`
**Build doc:** `.opencode/docs/builds/10-samba.md`

---

## 1. Product requirements

### 1.1 Problem
Listeners who keep music on a NAS or file server cannot play it in Ampwire without mounting the share outside the app. That adds setup friction, depends on OS mount tools, and breaks the "pass a path and play" workflow. Ampwire needs to accept SMB share locations directly, scan them, and play them with the same controls as local files.

### 1.2 Users and roles
- **Listener (local session user):** can pass an SMB location on the command line or in the load/add prompt, browse it into the playlist, and play tracks.
- **SMB server administrator / share owner:** provides the share and credentials outside Ampwire.
- **Unauthenticated visitor / outsider:** nothing. Ampwire is a local terminal application; there are no remote users or in-app accounts.

### 1.3 User stories
- As a listener, I want to open an `smb://` music folder the same way I open a local folder so that I can play NAS music without mounting it.
- As a listener, I want a single SMB file URL to load one track so that I can play or queue a specific remote file.
- As a listener, I want SMB playback to support seek, EQ, gain, and gapless behavior like local files so that remote files do not feel second-class.
- As a listener, I want SMB credentials to be handled safely so that my password is not shown in logs, notices, or debug output.

### 1.4 Acceptance criteria
1. Given a valid `smb://server/share/path` on the command line, when Ampwire starts, then it treats the input as an SMB load target instead of a local filesystem path.
2. Given a valid SMB directory URL entered in the open or add prompt, when the scan runs, then Ampwire scans the share recursively in the background and adds playable audio tracks to the playlist.
3. Given a valid SMB single-file URL for a supported audio file, when it is loaded, then Ampwire adds that one track to the playlist.
4. Given mixed local paths and SMB URLs in one load request, when loading completes, then both sources contribute tracks without one result wiping out the other.
5. Given a malformed SMB URL or a missing SMB target, when the user submits it, then Ampwire shows a clear `smb:` or `not found` style notice and does not crash.
6. Given SMB credentials configured through supported config/env sources, when Ampwire connects, then the password is used only for SMB authentication and never appears in URLs, notices, errors, or debug output.
7. Given cache mode (the default), when an SMB track is played, then Ampwire downloads original bytes to a private temp cache window and plays from a local cached file.
8. Given stream mode, when an SMB track is played or pre-queued for gapless, then Ampwire reads original bytes over SMB through a seekable source without storing a full cache file.
9. Given a next track that is compatible for gapless playback, when the current SMB track reaches its end, then playback advances without a user-visible transport gap under the same rules as local/Jellyfin gapless.
10. Given a load is already in progress, when the user starts another load, then Ampwire refuses with an `already loading` notice.

### 1.5 Out of scope
- SMB1, DFS referrals, Kerberos/SSO, and symlink/reparse-point following.
- Server-side transcoding or audio resampling.
- Mounting shares through the operating system.
- Browsing shares interactively beyond passing a URL/path to load.
- A parallel scan implementation beyond one worker per SMB URL.
- Real-account SMB credential smoke verification when no real account is available (guest-only verification was recorded).

### 1.6 Open questions resolved

| # | Question | Answer |
| --- | --- | --- |
| Q1 | Where should SMB URLs be accepted? | Everywhere a local path is accepted: CLI positionals, open/replace prompt, and add/append prompt. |
| Q2 | Should Ampwire support both cached and direct SMB playback? | Yes. Cache mode is default for robustness; stream mode is available for seekable direct reads. |
| Q3 | How should credentials be supplied? | Through `[smb]` config and `AMPWIRE_SMB_PASSWORD` / password file / password precedence; never in the URL. |
| Q4 | How should SMB URLs with missing server/share behave? | The URL must always include server and share; missing parts are invalid. |
| Q5 | What SMB client implementation should be used? | Use the pure-Rust `smb` crate (v0.12.1, sync/multi-threaded features) after the spike; reject the `libsmbclient` binding because it cannot provide a safe `'static` seekable source and serializes operations behind a process-wide lock. |
| Q6 | How should concurrent local and SMB loads behave? | Run workers and merge completed results, but refuse a new load while any load is already running. |

---

## 2. Design decisions

### 2.1 Design considered

**Option A:** Require users to mount SMB shares with the operating system and keep Ampwire local-file-only. This avoids SMB protocol work but keeps the main user problem unsolved.

**Option B:** Add native SMB URL parsing, scanning, and playback using a seekable SMB source/cache window, reusing the existing remote-track and worker patterns. This solves the problem inside Ampwire and keeps the playback pipeline consistent.

**Chosen:** B, because the product goal is "pass `smb://` anywhere a file path works" with no kernel mount. It follows the architecture rules that network/disk work runs off the audio/UI threads, the player owns transport state, and source-specific integrations live behind module boundaries (`architecture.md §4`, §5).

### 2.2 What changes
- **Data:** Tracks can come from an SMB source identified by a canonical SMB URL. SMB credentials are represented separately from tracks and are never stored in playlist rows.
- **Behavior and rules:** Input parsing accepts local paths and SMB URLs. SMB scans run on worker threads, reuse the existing scan message flow, and produce playlist tracks. Playback supports cache and stream modes. Cache mode keeps a rolling window of SMB tracks and plays cached local files; stream mode opens a seekable SMB source. Gapless pre-queue supports SMB tracks. A connect failure with no SMB config gives a clear configuration hint.
- **Screens and routes:** No new screens. The existing CLI positional arguments and the existing open/add prompt accept SMB URLs. Notices report loading, missing target, already-loading, and SMB errors.
- **Access:** None in-app. SMB authentication uses configured credentials or guest access when no SMB config section exists.
- **Background work:** One scan worker per SMB URL walks the share recursively and reads tags. Cache mode uses a downloader worker for the rolling SMB window. Stream mode opens SMB sources on the engine thread. Temp cache directories are private and stale SMB cache dirs are swept.
- **Configuration:** A new optional `[smb]` section controls username, password sources, optional domain, mode (`cache` or `stream`), cache window size, and optional cache directory parent. No `server` or `share` config keys are used because the URL always carries them.

### 2.3 External dependencies
**SMB2/3 file server (real Samba/NAS share):** Ampwire relies on it for directory listing, file metadata, and positioned reads of original audio bytes. If the server is unreachable, denies access, or a path is missing, the user sees a fixed `smb:` error or not-found notice and existing playback state remains safe. The SMB module owns connection, scan, source reads, and cache downloads.

### 2.4 Assumptions and risks
- Assumes the selected pure-Rust SMB crate can list directories and perform positioned reads against real SMB2/3 servers; this was verified by a spike against a real Samba server.
- Assumes guest access or configured credentials are sufficient; Kerberos/SSO is out of scope.
- Risk: tag reading over SMB is latency-bound (measured around 0.7 s/file on the tested server), so scans announce loading immediately and progress updates may arrive in chunks.
- Risk: only guest login was smoke-verified against the real server; password-authenticated accounts use the same connect call but were not real-server verified.
- Risk: malformed `smb://` input is treated as a local-path fallback by the parser in the CLI/prompt path where that preserves the existing "not found" behavior; invalid SMB URLs that are explicitly parsed as SMB still produce SMB errors.

---

## 3. How we verify

| AC | What proves it | Kind |
| --- | --- | --- |
| AC1 | CLI/load-input parsing tests accept `smb://` URLs as SMB inputs and keep mixed local+SMB arguments routable. | test |
| AC2 | SMB scan tests walk a fixture tree recursively, ignore non-audio/AppleDouble entries, emit progress, and produce tracks. | test |
| AC3 | SMB scan/load tests accept a single audio file URL and produce one track. | test |
| AC4 | App load tests show mixed local and SMB results merge without the later result clearing the earlier one; a second load while busy is refused. | test |
| AC5 | Parser/app tests show malformed or missing SMB targets produce the expected fixed notice/not-found result. | test |
| AC6 | Config tests prove password precedence/redaction and save-preservation; code inspection confirms no password/URL secret is emitted in notices/errors/debug. | test + command |
| AC7 | SMB cache tests prove rolling-window download, `.part` files are never ready, eviction works, and stale/private cache dirs are handled. | test |
| AC8 | SMB source/decoder tests prove seekable reads and decode over the SMB source; engine/player tests cover SMB load/queue behavior. | test |
| AC9 | Player/engine tests prove compatible queued SMB tracks advance by boundary and incompatible cases fall back to the normal skip path. | test |
| AC10 | App tests prove a load started while scan work is pending returns `already loading`. | test |

---

## 4. Deviations

| # | Build step | Plan said | Built instead |
| --- | --- | --- | --- |
| D1 | Step 1 / Config | `[smb]` would include `server` and `share` defaults for partial URLs. | `SmbConfig` has no `server`/`share` because URLs must always include server and share; strict URL validation makes those keys unreachable. |
| D2 | Step 4 | `SmbConfig::is_complete()` would gate missing config. | `is_complete()` was removed; missing SMB config is reported as a connect-failure hint (`smb: add [smb] credentials to config.toml`) while guest/no-config connections can still work. |
| D3 | Step 3 | Reuse `library::ScanMsg` (`Progress`/`Done`) directly. | `ScanMsg` gained `Failed { reason }` so a worker that cannot start can report a fixed error line; local scan never sends it. |
| D4 | Step 3 | `App::poll_smb` might mirror existing pollers; concurrent local+SMB handling was left as an implementation choice. | No `poll_smb` was added. Local and SMB workers share one `mpsc` channel; `poll_scan` drains it until `scan_pending` reaches 0. First non-empty `Done` applies requested mode, later `Done`s append; re-entrant loads are refused as `already loading`. |
| D5 | Step 3 | Progress notices would arrive every 50 files. | The SMB URL is announced immediately as `loading… <canonical>` before the first 50-file progress tick because tag reads are latency-bound. |
| D6 | Step 3 | Tags could be read with `lofty::read_from` over any `Read + Seek`. | Tags are read with `lofty::probe::Probe::new(reader).guess_file_type()?.read()` because `read_from` takes `std::fs::File`. |
| D7 | Step 4 / Spike | Guest username default was `guest`. | Guest login retries spellings `""`, `/GUEST`, `guest`, `GUEST`; configured accounts are tried once. |
| D8 | Step 5 | `RealPlayer::new` would take SMB config and create cache in cache mode. | `RealPlayer::new` takes `(jellyfin, smb)` and SMB cache is created lazily on first SMB track; stale-dir sweep still runs in every mode. |
| D9 | Step 5 | Copy Jellyfin temp-dir helpers. | Jellyfin temp-dir helpers were parameterized by prefix (`ampwire-jellyfin-`, `ampwire-smb-`) so private-dir/sweep logic exists once. |
| D10 | Step 2 | Make `is_remote()` true for SMB. | `is_remote()` remains Jellyfin-or-SMB; Jellyfin-only rules use `is_jellyfin()` and SMB window selection uses `is_smb()`. |
| D11 | Step 6 | Use a fake SMB backend for source tests. | `SmbFileSource` reads through a `PositionedFile` trait (real `smb::File` in production, in-memory bytes in tests); a real-server smoke proves an open source outlives its client. |
| D12 | Steps 6-7 | Steps were listed separately. | Steps 6 and 7 landed together in one commit (`2eeff57`) after both were green. |
| D13 | Step 1 | `canonical()` text suggested trailing slash except root. | `canonical()` never ends with `/`; `smb://server/share` is the canonical root form and parse/canonical round-trips. Percent-decoding happens per component before validation. |
| D14 | Step 8 | README status note was unspecified. | README status headline moved to "Phase 7 — native SMB shares", matching existing phase convention. |
| D15 | Step 0 | A user/pass login was not verified. | Only guest login was real-server verified; password auth remains an unverified real-server case, documented as a known gap. |
| D16 | All | Out of scope remained out of scope. | No SMB1, DFS, Kerberos/SSO, symlink following, server transcoding, resampling, or parallel scan beyond one worker per URL was added. |

### Original deviation notes (preserved)
- Concurrent local + SMB loads run together over one channel; first non-empty `Done` applies requested mode and later ones append. Re-entrant load while workers run is refused.
- `ScanMsg::Failed { reason }` exists for worker startup/connect/root errors.
- SMB URL is announced as `loading… <canonical>` before 50-file progress ticks because tag reads were measured around 0.7 s/file on the tested server.
- `lofty::probe::Probe` is used because `lofty::read_from` needs `std::fs::File`.
- Guest login tries `""`, `/GUEST`, `guest`, `GUEST`; configured account is tried once.
- `RealPlayer::new` takes `(jellyfin, smb)` and SMB cache dir is lazy.
- Jellyfin/SMB temp-dir helpers are shared by prefix.
- `is_remote()` split into Jellyfin/SMB-specific predicates for Jellyfin-only rules.
- `SmbFileSource` uses `PositionedFile` trait for real tests and in-memory backends.
- Steps 6 and 7 committed together as `2eeff57`.
- `canonical()` never ends with `/`; authority rejects ports/credentials/IPv6 literals.
- Real-server smoke used Samba 4.25 guest access at `smb://hyperion.local`.

---

## 5. Drifts

D1
  Cause: plan-gap
  Evidence: `src/smb/mod.rs` / config shape and URL parser require server+share in every URL; plan config block proposed unreachable `server`/`share` defaults.
  Why the plan missed it: the URL grammar and config example were written separately, so the "partial URL" case survived despite being impossible.
  Fix applied: removed `server`/`share` config keys and kept strict URL validation.
  Follow-up: none.

D2
  Cause: plan-gap
  Evidence: `src/smb/mod.rs` and player connection path; guest mode must work with no `[smb]` section.
  Why the plan missed it: it assumed missing config always meant unusable SMB, but guest shares are valid with no config.
  Fix applied: dropped `is_complete()` and emitted a config hint only when connect fails and no SMB config exists.
  Follow-up: none.

D3
  Cause: infeasible
  Evidence: `src/library/mod.rs` scan message flow and SMB worker startup/connect failures.
  Why the plan missed it: it reused the local scan protocol without covering "worker cannot start" as distinct from "scan found no audio".
  Fix applied: added `ScanMsg::Failed { reason }` for startup/connect/root errors.
  Follow-up: none.

D4
  Cause: unclear-instruction
  Evidence: `src/app.rs` scan loading path; mixed local+SMB loads and re-entrant loads.
  Why the plan missed it: it left concurrent-load behavior as an implementation choice.
  Fix applied: merged worker results over one channel and kept `already loading` for re-entrancy.
  Follow-up: none.

D5
  Cause: plan-gap
  Evidence: real-server measurement in deviation notes (~0.7 s/file tag reads on Samba share).
  Why the plan missed it: it assumed 50-file progress ticks would appear quickly enough.
  Fix applied: announce `loading… <canonical>` immediately when SMB load starts.
  Follow-up: none.

D6
  Cause: infeasible
  Evidence: `src/smb/scan.rs` tag reading; lofty 0.25.4 `read_from` takes `std::fs::File`.
  Why the plan missed it: it over-generalized lofty's reader API.
  Fix applied: used `Probe::new(reader).guess_file_type()?.read()`.
  Follow-up: none.

D7
  Cause: plan-gap
  Evidence: real Samba guest login behavior (`/GUEST` accepted; spellings vary).
  Why the plan missed it: guest-account naming differs across Samba builds.
  Fix applied: retry guest spellings only for guest mode; never retry configured credentials.
  Follow-up: none.

D8
  Cause: plan-gap
  Evidence: `src/player/real.rs` SMB cache lifecycle.
  Why the plan missed it: eager cache creation would create temp dirs for sessions that never play SMB tracks.
  Fix applied: lazily create SMB cache dir on first SMB track; keep stale sweep at startup.
  Follow-up: none.

D9
  Cause: convention-conflict
  Evidence: `src/jellyfin/cache.rs` and `src/smb/cache.rs` temp-dir helpers.
  Why the plan missed it: it suggested copy/paste where the codebase already had an audit-hardened pattern worth sharing.
  Fix applied: parameterized existing temp-dir helpers by prefix.
  Follow-up: none.

D10
  Cause: plan-gap
  Evidence: `src/player/mod.rs` / app reload and cache-window rules; Jellyfin-only behaviors were keyed off `is_remote()`.
  Why the plan missed it: it treated "remote" as one category even though Jellyfin and SMB have different reload/window/bypass rules.
  Fix applied: kept `is_remote()` broad but added/used `is_jellyfin()` and `is_smb()` for source-specific rules.
  Follow-up: none.

D11
  Cause: unclear-instruction
  Evidence: `src/smb/source.rs` tests and real-server smoke.
  Why the plan missed it: "fake SMB backend" did not specify an interface boundary.
  Fix applied: introduced `PositionedFile` trait so tests exercise real `Read`/`Seek` logic.
  Follow-up: none.

D12
  Cause: user-decision
  Evidence: commit `2eeff57` contains step 6 and 7 work.
  Why the plan missed it: implementation sequencing was adjusted during execution.
  Fix applied: landed engine/player stream and gapless changes together after validation.
  Follow-up: none.

D15
  Cause: infeasible
  Evidence: spike notes against `smb://hyperion.local`; only guest access available.
  Why the plan missed it: environment lacked a real password-authenticated SMB account.
  Fix applied: recorded guest-only real-server verification as a known gap; kept code path unchanged.
  Follow-up: run a real password-auth SMB smoke when credentials are available.
