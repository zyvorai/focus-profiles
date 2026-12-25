<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/social/focus-profiles-banner-dark.png">
  <img src="docs/social/focus-profiles-banner-light.png" width="840" alt="Focus Profiles: one hotkey, your whole setup. A profile switcher for macOS.">
</picture>

[![Release](https://img.shields.io/github/v/release/zyvorai/focus-profiles?label=release&color=0071e3)](https://github.com/zyvorai/focus-profiles/releases)
[![License: Zyvor Production Licence v2.0](https://img.shields.io/badge/license-Zyvor_Production_Licence_v2.0-0071e3)](LICENSE)

[Quickstart](#quickstart) &nbsp;·&nbsp; [Download](https://github.com/zyvorai/focus-profiles/releases/latest) &nbsp;·&nbsp; [Website](https://zyvorai.github.io/focus-profiles/) &nbsp;·&nbsp; [Documentation](docs/README.md)

</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/ux/editor-dark.png">
  <img alt="The profile editor, rendered from the app with sample data." src="docs/ux/editor-light.png">
</picture>

*Screenshots are renders of the app's own views with sample data (an invented project called "Atlas"), not captures of a live session.*

<a id="download-trial"></a>

## Quickstart

1. Download the DMG from the [latest release](https://github.com/zyvorai/focus-profiles/releases/latest). It is Developer ID signed and notarized, needs macOS 27 or later, and its SHA-256 is in the release notes.
2. Open it and drag **FocusProfiles** to Applications. It lives in the menu bar. [Install](docs/INSTALL.md)
3. Make a profile in the editor and press **Dry Run** to see what a switch would do before anything moves. [Profiles](docs/PROFILES.md)

The app works without a key. A 30-day trial key: **sales@zyvor.dev**.

## What you get

| Feature | What it does |
|---|---|
| **One hotkey per profile** | Switches your setup. Or switch from the menu bar. |
| **Window layout** | Each app's window as a fraction of the main display, with presets and capture of the frontmost window. |
| **Terminals and tabs** | Terminal or iTerm2 windows in a folder running a command, and Safari or Chrome tabs. |
| **VPN and kube context** | Through `scutil --nc` and `kubectl config use-context`. |
| **Plain JSON profiles** | One file each, in `~/Library/Application Support/Focus Profiles/Profiles/`. |
| **Dry run** | Shows what a switch would do and moves nothing. [Dry run](docs/DRY-RUN.md) |
| **Graceful skips** | A step without its permission is skipped and reported; the rest still runs. |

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

## Trial and licence

- Focus Profiles is a paid app with a 30-day trial. **It never disables a feature**: without a key everything works and a status line says so.
- **30-day trial key, or a paid licence: sales@zyvor.dev.** Price: INR 1,999 per Mac, one-time, incl. 18% GST in India and one year of updates (about US$20 excl. tax outside India). Teams of 5 or more Macs: INR 1,699 per Mac (about US$17 excl. tax), minimum 5 Macs (INR 8,495, about US$86), by invoice. Prices: INR incl. 18% GST in India; US dollars excl. tax elsewhere (VAT, GST or sales tax added where applicable). Pay online by UPI, card or netbanking; international cards work (charged in rupees). Orders of USD 5,000 or more and quotes are invoiced in USD through Skydo. Custom pricing: contact sales@zyvor.dev. Buy: [zyvor.dev/buy](https://zyvor.dev/buy#focus-profiles) (30-day trial first).
- Terms: [Zyvor Production Licence v2.0](LICENSE). See also [NOTICE](NOTICE) and [docs/LICENSING.md](docs/LICENSING.md).

## License

**Free, with no order** ([Focus Profiles Free Use Addendum](FREE-USE-ADDENDUM.md)): evaluate on any number of nodes for 60 days (no production use), or run up to 3 nodes, production included. This applies where other text here says a paid order is needed.
