# Build: 000 — Project setup

<!--
File name: .opencode/docs/builds/000-project-setup.md, same number and name as
the product doc. Written by init-context for an existing, shipped crate.
Executed by implement-feature, top to bottom, with no design decisions of its
own. The status of the feature lives in the product doc only.
-->

**Product doc:** `.opencode/docs/features/000-project-setup.md`
**Planned:** 2026-12-08 at commit `b38a6f1`
**Steps:** 11

---

## 1. Rules for the executor

Copy this section verbatim into every build doc.

1. Do the steps in §4 in order, one at a time. Do not skip, reorder or merge
   steps.
2. Do exactly what a step says. Do not add files, dependencies, refactors or
   improvements that the step does not name.
3. Change only the files that the step lists under **Files**.
4. When a step has tests, write the tests first.
5. After each step, run its **Validate** command and paste the last lines of
   its output.
6. The step passes only when the output matches **Expect**. Any other result
   is a fail.
7. On a fail, read **If it fails**, fix the code you wrote in this step, and
   validate again. After 3 failed attempts, stop and report.
8. To get a pass, never rename or delete a test, weaken an assertion, edit a
   **Validate** command, or change a name or signature that this doc writes
   out.
9. Stop and report, without guessing, when: an instruction is unclear; an
   instruction conflicts with the code you find; a file, function, column or
   route that the step expects does not exist; a step needs a file or a
   dependency it does not list; a validation fails 3 times; a step asks for a
   human check.
10. A report gives: the step number, the instruction, what you found (file and
    line, or the command output), and the smallest change that would fix it.
    Then wait for the user.
11. Function bodies are the only thing you design. Keep them short, readable
    top to bottom, and in the style of the files in §2.2.

## 2. Context

### 2.1 Goal
Feature zero makes the ground Ampwire stands on explicit and proves it still
holds. The crate already exists at `0.1.2`; this build is a **conformance
pass**, not a greenfield scaffold: each step verifies one commitment from
`architecture.md` and stops if reality has drifted. No step adds an
application feature, a dependency or a source module, and the build creates no
files — every file it names already exists at HEAD.

### 2.2 Read before step 1

- `Cargo.toml` — crate name, version, edition, dependency versions and feature
  flags; every version in step 3 is read from here.
- `mise.toml` — the pinned Rust toolchain (`rust = "1.99.1"`).
- `.github/workflows/ci.yml` — the exact verification gate and the Linux ALSA
  header install.
- `dist-workspace.toml` — release targets, installer, the generated workflow.
- `src/main.rs` — the module list and the `#![allow]` block; proves the crate
  kind and the platform gates.
- `AGENTS.md` — the project rules this foundation restates; do not contradict
  it.
- `.opencode/docs/architecture.md` — §1 status table and §2 command list, the
  authority this build validates against.
- `.opencode/docs/features/000-project-setup.md` — the commitments and the
  dependency table this build checks.

### 2.3 Commands

| Purpose | Command | Pass |
| --- | --- | --- |
| Install toolchain | `mise install` | exit 0; `rustc --version` prints the pin |
| Fetch crates | `cargo fetch --locked` | exit 0; `Cargo.lock` unchanged |
| Run one integration file | `cargo test --test cli` | exit 0; all tests in the file pass |
| Run one unit by name | `cargo test <module>::<name>` | exit 0; the named test passes |
| Run all tests | `cargo test` | exit 0; every summary line reads `test result: ok.` |
| List ignored tests | `cargo test -- --list` | output contains `: ignored` lines |
| Lint | `cargo clippy --all-targets -- -D warnings` | exit 0, no warnings |
| Typecheck | `cargo check --all-targets` | exit 0 |
| Format check | `cargo fmt --check` | exit 0, no diff |
| Release plan | `dist plan` | exit 0 |
| Release config check | `dist generate --mode ci --check` | exit 0; no file changes |
| Run the binary | `cargo run -q -- <args>` | exit code and stdout as the step states |

Dependency install commands (reference — **do not run**; the crate already
declares every one of these at the pinned version). They are recorded so a
future clean checkout reproduces `Cargo.toml` exactly:

```
cargo add cpal@0.18.2
cargo add symphonia@0.6.1 --features mp3,isomp4,aac,alac,flac,wav,pcm
cargo add rtrb@0.4.0 rustfft@6
cargo add ratatui@0.30.2 lofty@0.25.4 walkdir@2.5.0
cargo add serde@1 --features derive
cargo add serde_json@1.0.154
cargo add toml@1.2 toml_edit@0.25 unicode-width@0.2 ureq@3.5.0
cargo add smb@0.12.1 --no-default-features --features multi_threaded,sign,encrypt
cargo add zbus@6.2 --target 'cfg(target_os = "linux")'
cargo add tempfile@3 --dev
```

A step that would need any command from this block is out of scope; stop and
report instead.

Tokens to register: **none**. This build registers no secret and touches no
environment. The AUR secrets (`AUR_SSH_PRIVATE_KEY`, `AUR_USERNAME`) belong to
`013-aur-publishing.md`, not to the scaffold.

### 2.4 Conventions

1. **No new dependency.** Every crate in `Cargo.toml` is listed in the product
   doc §2.3. A missing crate is a stop, not an install.
2. **No code change on a pass.** A conforming step changes nothing; a clean
   `git status --short` at the end is the expected outcome. A failing step
   stops and reports; it does not rewrite working code.
3. **The generated release workflow is read-only.** `.github/workflows/
   release.yml` is produced by `dist generate`; never hand-edit it.
4. **Linux-only code is not proved by a macOS run.** `src/mpris.rs` and the
   `zbus` dependency are `cfg(target_os = "linux")`; run the Linux checks on a
   Linux machine (CI or a container), not only on macOS.
5. **Secrets stay redacted.** `JellyfinConfig` and `SmbClientCfg` must keep
   their manual `Debug` printing `"<redacted>"`; a grep for `redacted` in
   `src/config.rs` and `src/smb/mod.rs` must match.
6. **The golden frames run the mock player.** `--dump` never opens a sound
   card; a real playback change must not move `tests/golden/`.
7. **Test names are the contract.** Never rename or delete a test to make a
   step pass.

## 3. Preconditions
Check these before step 1. If one fails, stop and report. Do not fix it.

| Check | Command | Expect |
| --- | --- | --- |
| Clean working tree | `git status --short` | empty output — commit the foundation docs first; this build changes nothing |
| The crate exists | `grep -m1 '^name = "ampwire"' Cargo.toml` | prints `name = "ampwire"` |
| The lockfile is tracked | `git ls-files --error-unmatch Cargo.lock` | exits 0 |
| Toolchain manager present | `mise --version` | prints a version |
| Rust compiler present | `cargo --version` | prints `cargo 1.` |
| Release tool present | `dist --version` | prints a version |
| ALSA headers (Linux only) | `pkg-config --exists alsa` | exits 0 on Linux; skipped on macOS |

## 4. Steps

### Step 1 — Toolchain and fetch
**Covers:** AC1
**Files:**
- none

**Do:**
1. Run `mise install`.
2. Read the pinned version from `mise.toml` with
   `grep -E '^rust = ' mise.toml`.
3. Run `cargo fetch --locked`.
4. Run `git status --short Cargo.lock`; the output must be empty.

**Validate:** `test "$(rustc --version | cut -d' ' -f2)" = "$(grep -E '^rust = ' mise.toml | cut -d'"' -f2)" && cargo fetch --locked && test -z "$(git status --short Cargo.lock)" && echo "toolchain ok"`
**Expect:** prints `toolchain ok`; the compiler version equals the `mise.toml`
pin and `Cargo.lock` is unchanged.
**If it fails:** `mise install` fetches the pinned toolchain — check network and
the `mise.toml` syntax. A modified `Cargo.lock` means the lockfile was not
honored: stop and report, do not regenerate it.

### Step 2 — Crate shape and entrypoints
**Covers:** AC2
**Files:**
- none

**Do:**
1. Confirm the edition and crate kind:
   `grep -m1 '^edition = ' Cargo.toml` prints `edition = "2024"`.
2. Confirm the binary entrypoint exists and there is no library target:
   `test -f src/main.rs && test ! -f src/lib.rs`.
3. Confirm every module is declared exactly once in `src/main.rs`:
   `for m in action app audio cache_window config control jellyfin keymap library mpris player remote smb ui; do grep -q "^mod $m;" src/main.rs || { echo "missing mod $m"; exit 1; }; done`
4. Run `cargo check --all-targets`.

**Validate:**
```
test "$(grep -m1 '^edition = ' Cargo.toml)" = 'edition = "2024"' \
  && test -f src/main.rs && test ! -f src/lib.rs \
  && for m in action app audio cache_window config control jellyfin keymap library mpris player remote smb ui; do grep -q "^mod $m;" src/main.rs || { echo "missing mod $m"; exit 1; }; done \
  && cargo check --all-targets
```
**Expect:** exit 0; no warnings or errors.
**If it fails:** a missing module or a compile error means the code moved since
this doc was written. Stop and report with the exact error; do not add a module
or a dependency.

### Step 3 — Dependency set
**Covers:** AC1
**Files:**
- none

**Do:**
1. Confirm every runtime crate from the product doc §2.3 is declared:
   `for p in cpal symphonia rtrb rustfft ratatui lofty walkdir serde serde_json toml toml_edit unicode-width ureq smb zbus tempfile; do grep -q "^$p " Cargo.toml || grep -q "^$p = " Cargo.toml || { echo "missing $p"; exit 1; }; done`
2. Confirm the release profile is the documented one:
   `grep -q '^\[profile.dist\]' Cargo.toml`.

**Validate:** the loop from step 1 followed by `echo "deps ok"`
**Expect:** prints `deps ok` and exits 0.
**If it fails:** a missing crate is drift against the product doc §2.3. Stop and
report the crate name; do not `cargo add` it.

### Step 4 — Format and lint
**Covers:** AC3, AC4
**Files:**
- none

**Do:**
1. Run `cargo fmt --check`.
2. Run `cargo clippy --all-targets -- -D warnings`.

**Validate:** `cargo fmt --check && cargo clippy --all-targets -- -D warnings`
**Expect:** both exit 0; clippy prints no warnings (the crate-level `#![allow]`
for the four cast lints in `src/main.rs` is the only allowed exception).
**If it fails:** formatting is fixed with `cargo fmt` (that changes files — treat
it as a deviation and report it). A clippy warning is fixed in the code that
caused it, never by adding an `#[allow]` or editing the crate-level block.

### Step 5 — Test suite
**Covers:** AC5
**Files:**
- none

**Do:**
1. Run `cargo test`.
2. Confirm the ignored smoke tests still exist:
   `cargo test -- --list | grep -c ': ignored'` prints a number greater than 0.
   The documented ignored set is the visual dump, the three audio-device
   smokes, the real-server Jellyfin smoke, the Samba smokes and the MPRIS
   session-bus smoke.
3. Confirm no test process opened a sound card or the network: plain
   `cargo test` must finish without device or DNS errors. The ignored tests are
   the only ones allowed to need hardware, and they did not run.

**Validate:** `cargo test && cargo test -- --list | grep -q ': ignored' && echo "tests ok"`
**Expect:** prints `tests ok`; every summary line reads `test result: ok.`; no
line contains `FAILED`; at least one summary line reports `ignored` (proving
the smokes did not run).
**If it fails:** a failing test is a real regression. Stop and report the test
name and output; do not mark it `#[ignore]` or delete it.

### Step 6 — CLI contract and golden frames
**Covers:** AC6, AC7, AC8
**Files:**
- none

**Do:**
1. Version: `cargo run -q -- --version` must equal
   `ampwire $(grep -m1 '^version' Cargo.toml | cut -d'"' -f2)`.
2. Help: `cargo run -q -- --help` must contain `--demo`, `--dump`, `--frame`,
   `--status`, `--ctl`, `--version` and `--help`.
3. Golden frame: `cargo run -q -- --dump 40x3` must be byte-identical to
   `tests/golden/40x3.txt`.
4. Repeat the golden diff for `52x12`, `80x24`, `104x18` and `160x45`.

**Validate:**
```
test "$(cargo run -q -- --version)" = "ampwire $(grep -m1 '^version' Cargo.toml | cut -d'"' -f2)" \
  && cargo run -q -- --help | grep -q -- '--status' \
  && cargo run -q -- --help | grep -q -- '--ctl' \
  && for s in 40x3 52x12 80x24 104x18 160x45; do cargo run -q -- --dump "$s" | diff - "tests/golden/$s.txt" || exit 1; done \
  && echo "cli ok"
```
**Expect:** prints `cli ok`; each `diff` prints nothing and exits 0.
**If it fails:** a version mismatch means the product doc's `0.1.2` is stale —
stop and report. A golden diff means the visible UI changed: stop and report;
never edit a golden file to make this step pass.

### Step 7 — Control surface without a session
**Covers:** AC9
**Files:**
- none

**Do:**
1. Run `cargo test --test cli`.
2. Confirm the CLI tests include the no-session status contract:
   `cargo test --test cli -- --list | grep -q 'status_json_without_a_session_is_stopped'`.

**Validate:** `cargo test --test cli`
**Expect:** exit 0; the `status_json_without_a_session_is_stopped` and
`ctl_without_a_session_fails_cleanly` tests pass; no test needs a running
session.
**If it fails:** the control protocol or the socket path changed. Stop and
report; do not start a session to make it pass.

### Step 8 — Release pipeline
**Covers:** AC10
**Files:**
- none

**Do:**
1. Run `dist plan`.
2. Run `dist generate --mode ci --check`.
3. Run `git status --short .github/workflows`; the output must be empty.

**Validate:** `dist plan && dist generate --mode ci --check && git status --short .github/workflows`
**Expect:** both `dist` commands exit 0; the last command prints no lines
(the generated workflow is current).
**If it fails:** a diff under `.github/workflows/` means `release.yml` is stale
relative to `dist-workspace.toml`. Stop and report; do not hand-edit the
generated file.

### Step 9 — Secret hygiene
**Covers:** AC11
**Files:**
- none

**Do:**
1. Confirm no user config or private key material is tracked:
   `git ls-files | grep -E '(^|/)(config\.toml|\.env)$|\.(pem|key)$'` prints no
   lines. `src/jellyfin/test_server.rs`'s `testkey-…` fixture is a mock-server
   constant, not a credential; it is excluded by the file pattern above.
2. Confirm the redacted `Debug` impls still exist:
   `grep -q 'redacted' src/config.rs` and `grep -q 'redacted' src/smb/mod.rs`.
3. Confirm the Jellyfin key is not placed in a URL:
   `grep -rn 'MediaBrowser Token=' src` matches only the header construction in
   `src/jellyfin/mod.rs`.

**Validate:**
```
test -z "$(git ls-files | grep -E '(^|/)(config\.toml|\.env)$|\.(pem|key)$')" \
  && grep -q 'redacted' src/config.rs \
  && grep -q 'redacted' src/smb/mod.rs \
  && echo "secrets ok"
```
**Expect:** prints `secrets ok`.
**If it fails:** a tracked `config.toml` or key file is a real leak. Stop and
report the path; do not `git rm` it without the user's instruction.

### Step 10 — Documentation paths
**Covers:** AC12
**Files:**
- none

**Do:**
1. Confirm every file the foundation names exists:
   `for f in Cargo.toml Cargo.lock mise.toml dist-workspace.toml src/main.rs src/audio/engine.rs src/player/real.rs src/jellyfin/mod.rs src/smb/mod.rs docs/install.sh packaging/aur/PKGBUILD .github/workflows/ci.yml tests/golden/40x3.txt .opencode/docs/architecture.md; do test -e "$f" || { echo "missing $f"; exit 1; }; done`
2. Confirm the Linux prerequisite is documented:
   `grep -q 'libasound2-dev' README.md` and
   `grep -q 'alsa-lib' README.md`.

**Validate:** the loop from step 1 followed by `echo "docs ok"`
**Expect:** prints `docs ok`.
**If it fails:** a missing path means `architecture.md §4` names code that
moved. Stop and report the path; the fix is a doc edit in a later step, not a
new file.

### Step 11 — Update architecture.md
**Covers:** docs
**Files:**
- edit `.opencode/docs/architecture.md` — only if a status row or a command is
  wrong

**Do:**
1. Confirm the §1 table marks the shipped areas `built` and the two pending
   areas `not started`:
   `grep -n 'AUR package publication | not started' .opencode/docs/architecture.md`
   and
   `grep -n 'Windows support (WASAPI) | not started' .opencode/docs/architecture.md`.
2. Confirm the §2 command block carries the verification gate:
   `grep -c 'cargo clippy --all-targets -- -D warnings' .opencode/docs/architecture.md`
   prints a number greater than 0.
3. If step 1 or 2 printed nothing, edit the row or command to the value the
   repository proves. Make no other edit.

**Validate:** `grep -n 'AUR package publication | not started' .opencode/docs/architecture.md && grep -n 'Windows support (WASAPI) | not started' .opencode/docs/architecture.md`
**Expect:** both lines print, each ending in `not started`.
**If it fails:** after the edit the lines still do not print — stop and report
the section that differs.

## 5. Final validation
Run every check in order after the last step. All must pass. Paste the summary
line of each.

| # | Command | Expect |
| --- | --- | --- |
| 1 | `cargo fmt --check` | exit 0, no diff |
| 2 | `cargo check --all-targets` | exit 0 |
| 3 | `cargo clippy --all-targets -- -D warnings` | exit 0, no warnings |
| 4 | `cargo test` | exit 0; every summary line `test result: ok.` |
| 5 | `git status --short` | empty output (a conformance pass changes nothing) |

Acceptance criteria. Each one must be proven by a check that passed. Same
mapping as the product doc §3, with the exact commands.

| AC | Proven by | Command | Expect |
| --- | --- | --- | --- |
| AC1 | Toolchain + locked fetch | `rustc --version && cargo fetch --locked` | the pin prints; exit 0 |
| AC2 | Typecheck | `cargo check --all-targets` | exit 0 |
| AC3 | Format | `cargo fmt --check` | exit 0 |
| AC4 | Lint | `cargo clippy --all-targets -- -D warnings` | exit 0 |
| AC5 | Suite | `cargo test` | exit 0, ignored smokes not run |
| AC6 | `version_prints_exact_line` | `cargo test --test cli` | passes |
| AC7 | `help_contains_usage_and_exits_zero`, `help_lists_status_and_control` | `cargo test --test cli` | pass |
| AC8 | Golden `40x3` diff | `cargo run -q -- --dump 40x3 \| diff - tests/golden/40x3.txt` | no output |
| AC9 | `status_json_without_a_session_is_stopped` | `cargo test --test cli` | passes |
| AC10 | Release plan + generated config | `dist plan && dist generate --mode ci --check` | exit 0, no file changes |
| AC11 | Secret hygiene | step 9 validation | prints `secrets ok` |
| AC12 | human check: read the Linux prerequisites in `README.md` and `docs/install.html` | — | both name `libasound2-dev` / `alsa-lib` |
