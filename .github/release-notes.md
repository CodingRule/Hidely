Hidely asks Windows to leave the windows you choose out of screen capture, while they stay visible to you.

## What's new in 0.4.2

Another small fix release.

- **Lighter in the tray.** Hidely now pauses its window's browser engine when it goes to the tray. Its CPU use there went from about 0.42% to 0.26% of one core in our measurement.
- **Easier to read.** The keyboard hints, the Settings and Diagnostics links, and the count on the selected filter were too faint. They now meet the WCAG AA contrast level.

0.4.1 fixed Hidely re-reading the window list every two seconds while in the tray, and `Hidely.exe --quit` opening Hidely when it wasn't running.

Everything else is the same as 0.4.0: "What viewers see", protection that is re-checked during a session, the session summary, the meeting app offer, the keyboard-first window list and Ctrl+K command palette, and the first-run tour. See the [changelog](https://github.com/CodingRule/Hidely/blob/main/CHANGELOG.md).

## Please read before relying on it

- **Check your meeting app first.** Zoom, Teams, Discord, Google Meet, OBS, Firefox, Chrome and Edge are confirmed on Windows 11, each in one version; Windows 10 has not been checked yet. Use the [test page](https://codingrule.github.io/Hidely/) and your app's own preview. The [compatibility record](https://github.com/CodingRule/Hidely/blob/main/docs/COMPATIBILITY.md) lists what has been tested.
- **"What viewers see" shows what Windows returns.** A meeting app can capture differently, so the test page is still the check for a real share.
- **A private tab can be seen for a moment** when you switch to it, before the window is protected.
- **Don't use it on games with anti-cheat** such as Roblox. The change is blocked there and it could flag your account.
- It only affects screen capture. It does not conceal a window from someone looking at your monitor, or from software that lists running programs.

## Install

Pick one of the app downloads below. Neither needs Rust, Node or any other developer tools.

| File | What it is |
|---|---|
| **Hidely_0.4.2_x64-setup.exe** | Installer. Adds Hidely to the Start menu and installs Microsoft's WebView2 runtime for you if it is missing. Recommended. |
| **Hidely_0.4.2_x64-portable.exe** | Single file, no install. Just run it. Needs the WebView2 runtime, which Windows 11 already has. |
| **hidely-extension_0.4.2.zip** | The browser extension, to unzip and load in Chrome or Edge if you don't use the store version. Optional. |
| **hidely-cli_0.4.2_x64.exe** | Optional command-line tool for scripts. |

Requires Windows 10 version 2004 or later, 64-bit Windows. Hidely is Windows-only.

Windows will show a "Windows protected your PC" warning because the downloads are not code-signed yet. Choose **More info**, then **Run anyway**. Some antivirus products may also flag Hidely, because it has to run a small call inside other apps to change their windows. The source is open if you want to check what it does.

See the [README](https://github.com/CodingRule/Hidely#readme) for how it works, and the [changelog](https://github.com/CodingRule/Hidely/blob/main/CHANGELOG.md) for earlier versions.
