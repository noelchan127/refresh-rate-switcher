Windows tray app that sets the display refresh rate automatically when you plug in or unplug.

### What's new in 1.2.4
- **Faster switching.** The rate now changes about half a second after you plug in or unplug, instead of 1.5–3 seconds.
- **The tray icon updates straight away**, before the notification appears.
- **Installer and Task Manager → Startup apps:** if you turned the app off there, upgrading keeps it off (the option shows unticked). Ticking "start with Windows" in the installer really turns it back on.
- **Identical monitors on different cables** (e.g. one HDMI, one DisplayPort) keep their (1) and (2) names after a restart.
- **A newly connected monitor** gets its own retries if its driver is slow to report refresh rates.
- **Copy system info** now says Windows 11 on Windows 11.

Earlier changes are listed in the [previous releases](https://github.com/noelchan127/refresh-rate-switcher/releases).

### Install
Download the **RefreshRateSwitcher-Setup** installer below and run it. It installs just for your account (no admin), and upgrading keeps your settings. Windows SmartScreen may warn because the installer isn't code-signed: click **More info**, then **Run anyway**. To check your download, compare it with `SHA256SUMS.txt` (see the README).

Requires Windows 10 (1903+) or 11. Not compatible with Windows 11 Dynamic refresh rate (DRR). Licensed under GNU GPL v3 (or later). Problems and suggestions: use the repository's private reporting form (Security tab → Report a vulnerability).

### For the next release
- About section: new link to all my apps at [noelchan127.github.io](https://noelchan127.github.io/)
