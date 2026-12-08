<p align="center">
  <img src="src-tauri/icons/128x128.png" width="96" height="96" alt="Hidely logo: a red ghost" />
</p>

<h1 align="center">Hidely</h1>

<p align="center"><strong>Interview cheating and screen sharing</strong><br />Can a candidate read an answer while sharing their entire desktop?</p>

<p align="center">
  <a href="https://github.com/CodingRule/Hidely/actions/workflows/ci.yml"><img src="https://github.com/CodingRule/Hidely/actions/workflows/ci.yml/badge.svg" alt="CI status" /></a>
  <img src="https://img.shields.io/badge/platform-Windows%2010%202004%2B%20%C2%B7%20x64-blue" alt="Windows 10 2004 or later, x64" />
  <img src="https://img.shields.io/badge/built%20with-Rust%20%2B%20Tauri%202-orange" alt="Built with Rust and Tauri 2" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green" alt="MIT license" /></a>
</p>

<p align="center"><a href="https://github.com/CodingRule/Hidely/releases/latest"><strong>Download for Windows</strong></a> · <a href="https://codingrule.github.io/Hidely/">Test your screen share</a> · <a href="docs/COMPATIBILITY.md">View tested versions</a></p>

<p align="center">
  <img src="docs/images/demo.gif" width="900" alt="Screen recording: a music player sits next to Hidely. Clicking Protect makes the music player vanish from the recording while Hidely shows Protection applied, and clicking Unprotect brings it back." />
</p>

**Yes.** Hidely is a free, open-source Windows app that can leave a selected window out of a screen share while it stays visible to the person at the keyboard. In a coding interview, the interviewer could watch a candidate type in an editor while the candidate reads a suggested solution in another window.

## When does that count as cheating?

Suppose the interviewer allows language documentation and asks the candidate to solve the problem independently. Looking up a function signature fits those rules. Reading a solution supplied by a friend or an AI assistant and presenting it as independent work breaks them. Hidely changes which windows appear in the capture. The candidate still needs a separate source for the answer.

## What the demo shows

Watch the music player in the GIF above. It disappears from the recording when protection starts and reappears when protection ends. On the local monitor, the player remains visible throughout. The same difference between the two views can apply to a window containing interview notes.

A recording can show the code a candidate wrote, but it cannot establish on its own how they arrived at it. To probe a specific decision, an interviewer could ask, “You used a hash map here. What would you change if the input were already sorted?” The follow-up gives the candidate a chance to explain a trade-off in their own code.

## Compatibility

Hidely runs from the system tray on 64-bit Windows 10 (version 2004 or later) and Windows 11. The project has tested Zoom, Microsoft Teams, Google Meet, and Discord on Windows 11. See the [compatibility record](docs/COMPATIBILITY.md) for the versions tested.

Capture behavior depends on the app and version. A newly opened window can briefly appear in the share before protection takes effect.

## Credits and license

Hidely builds on [DWMShield](https://github.com/ahossu/DWMShield) by Alexandru Hossu. His kernel driver is included with permission under its own MIT license.

[MIT License](LICENSE) © 2026 Elure
