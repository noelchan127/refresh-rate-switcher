# Refresh Rate Switcher: notes for AI agents

Read this first, whichever AI tool you are (Claude, Codex, Gemini, etc.). `CLAUDE.md` and `GEMINI.md` only point here. Keep it up to date when how the repo is built, tested or released changes. `README.md` is for people.

## Working with the owner
- The owner reviews results, not code. Make the changes, test them, push them and report back in plain language; don't ask him to run commands, edit files, merge or tag.
- Several AIs may work on this repo and review each other. Keep commits small and clearly described.
- Commit as `Noel Chan <noelchan127@users.noreply.github.com>`, plus any attribution trailer your tool requires.

## What it is
- A Windows tray app (C#, .NET 10, WinForms) that switches display refresh rate between AC power and battery. Installed with an NSIS installer (`installer.nsi`).
- Not compatible with Windows 11 Dynamic Refresh Rate (DRR); keep that stated in the README.
- Main files: `Program.cs` (entry; `--selftest <dir>` runs built-in checks for CI), `TrayApp.cs`, `TrayMenu.cs`, `SettingsForm.cs`, `Settings.cs`, `NativeDisplay.cs` (Windows display APIs), `DisplayCache.cs`, `SelfTest.cs`.

## Making a change
1. Work on a `feature/...` branch and open a pull request into `main`. CI (`release.yml`) builds the app and installer and runs the Windows end-to-end tests (`.github/scripts/test-windows.ps1`); `hardware-sim.yml` runs virtual-monitor and battery scenarios on pull requests and `test/**` branches. Merge when both are green. Docs-only changes can go straight to `main`.
2. Building needs Windows, so rely on CI; an agent's Linux shell can't build or run it.
3. **Don't change the version** for ordinary changes. Note them in `.github/release-notes.md` for the next release.

## Releasing (only when the owner explicitly says so)
1. Bump the version in `RefreshRateSwitcher.csproj` (`<Version>`) and `installer.nsi` (`!define VERSION`); CI fails if they differ. Update `.github/release-notes.md`.
2. Merge to `main`.
3. Run the "Build and release" workflow by hand (`workflow_dispatch`, input `version`), e.g. `gh api -X POST repos/noelchan127/refresh-rate-switcher/actions/workflows/release.yml/dispatches -f ref=main -f inputs[version]=1.2.5`. It creates tag `v<version>` and the release with the installer, checksums and build provenance.
4. Agent sessions can't push tags or use the releases API; the workflow does both.
5. Check the run succeeded and the release has its files, then tell the owner.

## Gotchas
- Use `gh api` (REST) rather than GraphQL `gh` commands, which may be blocked in agent sessions.
- Dependabot opens update PRs for Actions; they get the same CI.
