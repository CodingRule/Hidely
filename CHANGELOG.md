# Changelog

All notable changes to Hidely are listed here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and versions follow
[Semantic Versioning](https://semver.org/).

## [0.4.2] - 2026-11-30

### Fixed

- Hidely now tells its window's browser engine (WebView2) when it goes to the tray, so the
  engine pauses instead of carrying on as if the window were on screen. Hidely's total CPU
  in the tray went from about 0.42% to 0.26% of one core in our measurement.
- Text that was too faint to read comfortably now meets the WCAG AA contrast level: the
  keyboard hints under the window list, the Settings and Diagnostics links, the count on
  the selected filter, and the LIVE badge on the website.

## [0.4.1] - 2026-11-30

### Fixed

- Hidely kept re-reading the window list every two seconds while it was closed to the tray,
  because the window's page was never told it had been hidden. It now goes quiet in the tray
  and catches up the moment it opens. "What viewers see" also closes when Hidely goes to the
  tray.
- Running `Hidely.exe --quit` or `--end-session` when Hidely wasn't open started Hidely
  instead of doing nothing. These now exit straight away, like `--protect-window` already did.

## [0.4.0] - 2026-11-25

### Added

- **What viewers see.** A picture of your screen as Windows screen capture returns it on
  this PC, refreshed once a second while it is open. Protected windows are missing from it.
  The picture stays in memory: it is never saved or sent. Meeting apps can capture
  differently, so the test page is still the check for a real share.
- **Protected windows are re-checked.** During a session Hidely keeps reading back each
  window's setting. If an app resets it, Hidely says so, protects the window again (up to
  three times) and counts it in the session summary. Each row shows when it was last checked.
- **Session summary.** Ending a session shows how long it ran, how many windows were hidden,
  how many were caught as they opened, and anything that went wrong.
- **Meeting app offer.** When Zoom, Teams, OBS or Webex opens and no session is on, Hidely
  offers to start one. It only offers; it never starts by itself. It can be turned off in
  Settings.
- **Keyboard-first window list.** Arrow keys select, Enter protects, P pins, `/` searches.
- **Command palette.** Ctrl+K lists everything Hidely can do, with its shortcut.
- **First-run tour.** Three short steps the first time Hidely opens: protect a window, see it
  missing on the test page, learn the shortcut. It can be skipped, and replayed from Settings.
- "What viewers see" in the tray menu, and a reminder after two hours that a session is
  still on.

### Changed

- A refreshed look: clearer rows and status chips, settings as cards with switches, and small
  animations that only run when something changes.
- Status wording says what viewers get: "Hidden from capture" and "Visible to viewers".
- Protect and Unprotect respond at once. If Windows refuses, the row says so and stays put.
- The tray tooltip counts what is hidden, applying or visible to viewers.
- "Restore default shortcuts" moved from the tray menu to the Shortcuts dialog.

### Fixed

- A session with only pinned or hand-picked windows was never re-checked after it started.
- The "applying" spinner no longer animates forever, and the window list stops refreshing
  while Hidely is hidden in the tray.

## [0.3.1] - 2026-11-24

### Changed

- The browser extension installed from the Chrome Web Store can connect to Hidely, as well
  as the copy loaded from source. Browsers connected by 0.3.0 are updated automatically when
  Hidely starts.

## [0.3.0] - 2026-11-24

### Added

- **Browser extension for Chrome and Edge.** Mark a tab or a site private, and Hidely
  protects that browser window while it is showing and releases it when you switch away.
  See [docs/EXTENSION.md](docs/EXTENSION.md). Tested in Edge.
- **Connect Chrome and Edge** in Settings, which lets the extension reach Hidely.
- Settings dialog.
- Start Hidely when you sign in to Windows (opt-in). It opens in the tray.
- Check for a new version: a **Check now** button, and an opt-in check at startup. Off by
  default, so Hidely still makes no network connection by itself.
- The window remembers its size and position between launches.
- `Hidely.exe --minimized` and `Hidely.exe --quit`.

### Fixed

- A settings file saved by Notepad or PowerShell (with a byte-order mark) was treated as
  unreadable and replaced with defaults. It now loads normally.

## [0.2.1] - 2026-11-23

### Added

- 32-bit apps are now supported.
- **Restart as administrator**, for protecting windows of apps that run as administrator.
- Compatibility record: three Windows capture methods, window capture, and screen sharing
  in Chrome and Edge are now tested, with how each was checked.

### Changed

- New demo recording showing the current design.

## [0.2.0] - 2026-11-23

### Added

- Privacy sessions with Start and End. Ending a session makes every window Hidely changed
  capturable again and reports any it could not restore.
- Meeting profiles: named sets of apps, with create, rename, duplicate, delete and select.
  Starting a session shows which apps it will affect and which are not running.
- During a session with a profile, windows those apps open later are protected as well.
- Per-window status: Unprotected, Applying, Protection applied, Unsupported or Error, shown
  with words and a distinct icon, with the reason for failures.
- Shortcuts can be changed. A combination that is taken is refused and the previous one
  keeps working. Restore defaults from the window or the tray.
- Tray menu: status line, start or end session, make everything capturable again.
- Optional local diagnostics report, shown in full before saving.
- The mouse pointer stays a plain arrow while it is over a protected window, so its shape
  cannot reveal the window in a capture.
- `hidely-cli watch` runs a session from a terminal.
- `Hidely.exe --toggle-session` and `--end-session` control the running app from a script.
- Test page: a harmless test window to protect, and a clear statement of what the preview
  does and does not verify.
- [Compatibility record](docs/COMPATIBILITY.md) of tested capture apps and measured behaviour.

### Changed

- "Protection applied" is only reported after Windows confirms the setting by reading it back.
- A window that an app already excludes from capture itself is left alone and never
  "restored" by Hidely.
- Recovery records now include the process start time, so a reused window handle or process
  id can never cause an unrelated window to be changed.
- Hide and Show are now Protect and Unprotect. The hide/show shortcut now starts and ends a
  session.
- The README no longer lists capture apps that have not been tested.

## [0.1.2] - 2026-11-22

### Changed

- New look: a borderless, rounded, see-through black window with its own title bar.
- The window list is now a table with App and Status columns.

### Added

- Search box, and sidebar filters for All, Pinned and Hidden windows with live counts.
- A status pill in the title bar showing how many windows are hidden.

### Removed

- The light theme. Hidely is dark only for now.

## [0.1.1] - 2026-11-22

### Added

- Hidely's own window now appears first in the list, so it can be hidden from capture and pinned
  like any other window.

## [0.1.0] - 2026-11-22

First release.

### Added

- Tray app with a list of open windows and a Hide button for each.
- Pins, with <kbd>Win</kbd> + <kbd>Shift</kbd> + <kbd>H</kbd> to hide or show all pinned windows.
- Panic key <kbd>Win</kbd> + <kbd>Shift</kbd> + <kbd>U</kbd> to show everything.
- Tray icon that turns red while windows are hidden.
- On-screen confirmation that is itself excluded from capture.
- Automatic restore of hidden windows on quit, on crash, and on the next launch after a kill.
- `hidely-cli` with `list`, `hide`, `show` and `restore`.
- Screen-share test page.
- Windows installer and portable executable.

[0.4.2]: https://github.com/CodingRule/Hidely/releases/tag/v0.4.2
[0.4.1]: https://github.com/CodingRule/Hidely/releases/tag/v0.4.1
[0.4.0]: https://github.com/CodingRule/Hidely/releases/tag/v0.4.0
[0.3.1]: https://github.com/CodingRule/Hidely/releases/tag/v0.3.1
[0.3.0]: https://github.com/CodingRule/Hidely/releases/tag/v0.3.0
[0.2.1]: https://github.com/CodingRule/Hidely/releases/tag/v0.2.1
[0.2.0]: https://github.com/CodingRule/Hidely/releases/tag/v0.2.0
[0.1.2]: https://github.com/CodingRule/Hidely/releases/tag/v0.1.2
[0.1.1]: https://github.com/CodingRule/Hidely/releases/tag/v0.1.1
[0.1.0]: https://github.com/CodingRule/Hidely/releases/tag/v0.1.0
