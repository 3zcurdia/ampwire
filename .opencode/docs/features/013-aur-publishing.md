# Feature: 013 — AUR publishing

<!--
File name: .opencode/docs/features/013-aur-publishing.md
Drafted by init-context from the product interview. Expanded in place by
plan-feature, which replaces every line below with the full feature-template
sections and writes the build doc at builds/013-aur-publishing.md. This file is
never renumbered and never deleted.
-->

**Status:** outline
**Drafted by:** init-context, 2026-12-08
**Architecture version:** commit `b38a6f1` of `.opencode/docs/architecture.md`

---

## Intent
Arch Linux users who prefer a package manager over the curl installer have no
official Ampwire package today: the recipe, desktop entry, icon and publish
workflow are prepared, but nothing is on the AUR. This feature makes
`paru -S ampwire` / `yay -S ampwire` a supported install path and removes the
"coming soon" caveat from every page that carries it.

## Roles touched
- **Owner (Arch user):** installs and upgrades Ampwire with their AUR helper,
  reads the AUR page for the version and the build.
- **Project owner (maintainer):** holds the AUR account and the CI secrets,
  triggers the publish, and bumps the recipe on each release.
- **Ordinary member, outsider, unauthenticated visitor:** nothing — the AUR is
  a public package index with no accounts on Ampwire's side.

## Candidate user stories
- As an Arch user, I want `paru -S ampwire` to install a working Ampwire, so
  that I do not have to build from source or trust a curl script.
- As an Arch user, I want the AUR package to track each release, so that an
  upgrade gives me the current version.
- As the maintainer, I want the publish to run from CI with a dedicated key, so
  that no personal credential sits on a laptop.
- As the maintainer, I want the package to build and test offline from the
  committed lockfile, so that a build failure is reproducible.

## Candidate acceptance criteria
1. Given an Arch machine with an AUR helper, when `paru -S ampwire` runs, then
   the package installs and `ampwire --version` prints the released version.
2. Given the installed package, when the desktop entry is opened, then a
   terminal Ampwire session starts.
3. Given a new Ampwire release, when the version bump is published, then the
   AUR page shows the new version and an upgrade installs it.
4. Given the AUR page, when it is read, then the package name, description,
   license, URL and dependencies are the released values.
5. Given `README.md`, `docs/index.html` and `docs/install.html`, when they are
   read, then the "coming soon" AUR caveat is gone and the `paru`/`yay`
   commands are shown.
6. Given the publish workflow, when it runs on a commit that is not a release,
   then it validates the recipe without publishing.

## Out of scope
- Packaging for distributions other than Arch (no `.deb`, `.rpm`, Flatpak or
  Homebrew formula).
- Publishing to the official Arch repositories (`extra`); this is AUR only.
- Changing the release pipeline, the version scheme or the binaries.
- Windows support and any playback behavior.
- Registering the AUR account or generating the maintainer's key — those are
  human steps the runbook in `docs/AUR.md` already describes.

## Depends on
- `000-project-setup.md` §2.2: the crate, the committed `Cargo.lock`, the
  release tags and the generated release artifacts.
- `000-project-setup.md` §2.3: the runtime and build-only dependencies the
  recipe declares.
- The package assets already in `packaging/aur/` and the runbook in
  `docs/AUR.md`; this outline does not re-plan them, it finishes them.

## Notes for the planner
- This is the only pending item the repository itself names. `docs/AUR.md`
  records it as **prepared, not published**, blocked on AUR account
  registration; the outline exists so the work is tracked, not because the
  engineering is open.
- Open question for the planner: what the runbook's step 4 (drop the caveats)
  means for the published site's version stamp, and whether the first publish
  should wait for the `0.2.0` tag that `docs/AUR.md` says the Omarchy plugin
  needs.
- Open question for the planner: which AUR account and repository secrets are
  in place at build time. If they are not, the build doc must stop at the
  validation steps rather than attempt a publish.
- Release order: after `000`, independent of any other feature. It ships
  distribution only; no playback code changes.
