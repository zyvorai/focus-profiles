> **Focus Profiles has moved to [zyvorai/focus](https://github.com/zyvorai/focus).** Get the current download from the [product page](https://zyvorai.github.io/focus/). This repository holds only the earlier 0.1.0 release.

<div align="center">

<img src="docs/assets/hero.svg" width="100%" alt="Focus Profiles: one hotkey, your whole setup. A profile switcher for macOS.">

<p align="center"><b>Switch from one context to another without dragging a single window.</b></p>

[![Release](https://img.shields.io/github/v/release/zyvorai/focus-profiles?label=release&color=0071e3)](https://github.com/zyvorai/focus-profiles/releases)
[![License: Zyvor Production Licence v2.0](https://img.shields.io/badge/license-Zyvor_Production_Licence_v2.0-0071e3)](LICENSE)

[Quickstart](#quickstart) &nbsp;·&nbsp; [Download](https://github.com/zyvorai/focus/releases/latest) &nbsp;·&nbsp; [Website](https://zyvorai.github.io/focus/) &nbsp;·&nbsp; [Documentation](docs/README.md)

</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/ux/editor-dark.png">
  <img alt="The profile editor, rendered from the app with sample data." src="docs/ux/editor-light.png">
</picture>

*Screenshots are renders of the app's own views with sample data (an invented project called "Atlas"), not captures of a live session.*

<a id="download-trial"></a>

## Quickstart

1. Download the DMG from the [latest release](https://github.com/zyvorai/focus/releases/latest). It is Developer ID signed and notarized, needs macOS 27 or later, and its SHA-256 is in the release notes.
2. Open it and drag **FocusProfiles** to Applications. It lives in the menu bar. [Install](docs/INSTALL.md)
3. Make a profile in the editor and press **Dry Run** to see what a switch would do before anything moves. [Profiles](docs/PROFILES.md)

The app works without a key. A 30-day trial key: **sales@zyvor.dev**.

## What you get

<table>
<tr>
<td width="50%" valign="top">

**One hotkey per profile**<br>
Switches your setup. Or switch from the menu bar.

</td>
<td width="50%" valign="top">

**Window layout**<br>
Each app's window as a fraction of the main display, with presets and capture of the frontmost window.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**Terminals and tabs**<br>
Terminal or iTerm2 windows in a folder running a command, and Safari or Chrome tabs.

</td>
<td width="50%" valign="top">

**VPN and kube context**<br>
Through `scutil --nc` and `kubectl config use-context`.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**Plain JSON profiles**<br>
One file each, in `~/Library/Application Support/Focus Profiles/Profiles/`.

</td>
<td width="50%" valign="top">

**Dry run**<br>
Shows what a switch would do and moves nothing. [Dry run](docs/DRY-RUN.md)

</td>
</tr>
<tr>
<td colspan="2" valign="top">

**Graceful skips**<br>
A step without its permission is skipped and reported; the rest still runs.

</td>
</tr>
</table>

## Careful by default

- Only `http` and `https` URLs are opened.
- **Terminal commands are typed exactly as written.** Keep only commands you trust in a profile.
- Two permissions, explained before anything is requested: Accessibility and Automation. See [docs/PERMISSIONS.md](docs/PERMISSIONS.md).
- The only entitlement is `com.apple.security.automation.apple-events`.

## Honest limits

Version 0.1.0 is a first release. Real window moves and the macOS permission prompts were not exercised on a live desktop before release; planning, dry runs, permission skipping, the safety rules and licence checks are covered by the app's self-tests. Window rectangles are fractions of the main display only.

## Documentation

| Topic | Pages |
|---|---|
| Start | [Install](docs/INSTALL.md) · [Profiles](docs/PROFILES.md) · [All pages](docs/README.md) |
| Use | [Dry run](docs/DRY-RUN.md) · [Permissions](docs/PERMISSIONS.md) · [FAQ](docs/FAQ.md) |
| Licence | [Licensing](docs/LICENSING.md) |
| Project | [Changelog](CHANGELOG.md) · [Security](SECURITY.md) |

## Licence

**Free** on up to 3 nodes for your own use, production included.\
**Free to evaluate** for 60 days on any number of nodes (not for production).\
**Anything else** needs a paid order: [pricing](https://zyvor.dev/pricing) · sales@zyvor.dev

Covered by the [Zyvor Production Licence v2.0](LICENSE) with the
[Free Use Addendum](FREE-USE-ADDENDUM.md). Those files are the terms; this is a summary.
Earlier releases keep the licence they shipped with.

The app runs without a key; for a 30-day trial key write to sales@zyvor.dev. No data is lost when it ends.
