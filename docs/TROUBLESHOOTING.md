---
title: Hidely troubleshooting
description: Fixes for common Hidely problems on Windows, from the SmartScreen warning to a window that still shows in a screen share.
---

# Hidely troubleshooting

## "Windows protected your PC" when installing

The downloads aren't code-signed yet, so Windows SmartScreen shows this warning.
Choose **More info**, then **Run anyway** to continue.

## My antivirus flags Hidely

Hidely runs a small call inside other apps to change their windows, which can look like malware to antivirus software.
Review the open source in [`crates/hidely-core/src/inject.rs`](https://github.com/CodingRule/Hidely/blob/main/crates/hidely-core/src/inject.rs) to see what it does.
To report a false positive, use your antivirus vendor's false-positive submission form and include the Hidely version, detection name and flagged file.

## A window says "Visible to viewers" or shows an error

Apps running as administrator need Hidely to run as administrator too, and games with anti-cheat can block the change.
For an administrator app, choose **Restart as administrator** in Hidely's sidebar, approve the Windows prompt, then try protecting the window again.
Don't use Hidely on games with anti-cheat: it treats the call as tampering and could flag your account.

## The window still shows in my meeting app

Whether a protected window is left out depends on how your meeting app captures the screen.
Open the [test page](https://codingrule.github.io/Hidely/#try), open its harmless test window, and click **Protect** next to that window in Hidely.
Use the test page's screen-share preview and Hidely's **What viewers see** to check that the window is missing from capture.
Then check your meeting app's own preview using the capture mode you intend to share; the browser test only verifies that browser's capture method.
If the window still appears, open a [compatibility report](https://github.com/CodingRule/Hidely/issues/new?template=compatibility_report.yml) with your Windows, Hidely and meeting app versions, capture mode, and what you saw.

## A window stayed hidden after Hidely closed or crashed

If Hidely is forcibly stopped before it can restore a window, Windows keeps that window excluded from capture.
Start Hidely again to restore it, or close and reopen the affected app to clear the setting.

## The browser extension says "Not connected"

The browser connection may not be enabled, or Hidely may have moved since it was enabled.
In Hidely, open **Settings** and switch on **Connect Chrome and Edge**; if it is already on, switch it off and on again.
Click the extension's toolbar button and check that it says **Connected**.
See [EXTENSION.md](EXTENSION.md) for the full setup instructions.

## A shortcut doesn't work

Another app may already own that key combination.
In Hidely's sidebar, press **Edit** next to **Shortcuts** at the bottom left (or press Ctrl+K and choose **Change shortcuts**), then press the new combination.
If Hidely says the new combination is taken, try another; the old shortcut keeps working until a new one is accepted.
