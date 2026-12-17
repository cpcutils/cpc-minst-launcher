# CPC MInst Launcher

**One grouped, searchable tool list for Windows and WinPE.** Type a few letters, press Enter — and the same profile travels with your USB stick from Windows into WinPE. No installer, no runtime.

[![Latest release](https://img.shields.io/github/v/release/cpcutils/cpc-minst-launcher?label=latest)](https://github.com/cpcutils/cpc-minst-launcher/releases/latest)
[![License](https://img.shields.io/badge/license-proprietary-blue)](LICENSE.md)
[![Platform](https://img.shields.io/badge/platform-Windows%2064--bit%20%2F%20WinPE-informational)](#system-requirements)

![CPC MInst Launcher docked to the right edge of the desktop](media/launcher-dock.webp)

## What it is

CPC MInst Launcher shows the portable tools you carry on a USB stick or in a PE image as a grouped list, starts any of them with one click, and keeps the whole list in a `.ini` profile that travels with the stick.

It was built for a service bench: the tools are already there, the list should not be rebuilt every time the media is prepared, and starting a program must not depend on a Start menu that may not exist.

It is a **launcher**, not an installer. It reads and writes the MInstAll profile format, so an existing collection opens as it is — and fields the launcher does not use are preserved when it saves.

## Features

- **Groups, not folders** — create, rename, reorder, sort or hide groups. An item belongs to a group because the profile says so, not because of where the file sits on disk.
- **Virtual folders and drag & drop** — collect related items in collapsible virtual folders; drag items to reorder them inside a group or move them to another group; drop files, shortcuts or whole folders from Explorer onto the list and they become items (a folder becomes a virtual folder; nothing is copied — an item points at the file where it is).
- **No plugins** — there are no plugins to download, install or configure: everything the launcher does is in the single executable, and the whole list is one `.ini` profile.
- **Type to find** — typing narrows the list immediately, without pressing Enter; matching is accent-insensitive (`lemezkep` finds Lemezkép); Backspace widens it again; groups collapse to the matches.
- **Ctrl+Q — the Beacon** — quick search over your tool list, virtual folders and the Windows Start menu at once. Ranked results, localized names with English aliases (`szamitogep` and `computer` both find Számítógép-kezelés), monogram search (`tc` → Total Commander, `hds` → Hard Disk Sentinel), a built-in calculator (Enter copies the result), `>` command mode with 251 built-in templates plus your own `commands.txt`, paths, Settings pages and built-in tools (`cmd`, `regedit`, `windows update` …), network adapters with IP/MAC, and it learns from use (`usage.dat`).
- **Profiles** — load, duplicate, rename, delete, import and export; switch with the top bar or `Ctrl+P`. Plain `.ini` files in the MInstAll format: one stick, two benches, two PE images.
- **Same list in WinPE** — flag items for WinPE or 64-bit only; autorun items start in order, skipping anything whose OS does not match; settings that make no sense in PE are disabled instead of failing silently.
- **Icons and shortcuts** — icon from the program itself, the icon library (`iconapp.dll`) or a file you pick; desktop and Start-menu shortcuts are generated and removed with the item.
- **Safe editing** — every save writes a timestamped backup first; if the backup cannot be written, nothing is saved and you are told why; the last ten backups are kept.
- **Keyboard first** — F10 runs, F2 edits, F3 opens the side bar, Del removes, the arrow keys move an item inside its group.
- **Command line** — profile path, `--patch`, `--size`, `--filter`, `--lang`, `--autorun` / `/autorun`, `--startup`.
- **Start with Windows** — the **With Windows** setting starts the launcher hidden in the tray with the system (a per-user Run entry); in WinPE the setting is disabled and marked as not applicable.
- **Small** — one portable exe (about 1.3 MB), settings next to it, 12 interface languages.

## Screenshots

| | |
|---|---|
| ![The main window docked](media/launcher-dock.webp) | ![The item editor](media/launcher-editor-purple.webp) |
| The docked tool list | The item editor: icon, name, target, arguments and switches |
| ![Groups](media/launcher-groups.webp) | ![Profiles](media/launcher-profiles-window.webp) |
| The group manager | Profiles: switch, copy, rename, import and export |
| ![The Beacon over the desktop](media/launcher-search-startmenu.webp) | ![A calculation in the Beacon](media/launcher-search-calc.webp) |
| Ctrl+Q — the Beacon: Start menu results, Settings pages and the web row | The Beacon doubles as a calculator |

![Beacon results from the profile and from the Start menu](media/launcher-search-profile.webp)

*Each row shows where it comes from: the target path for a profile item, "Start menu: …" for a Windows program.*

## Quick start

1. Download the latest release and unpack the `.7z` package to a folder or a USB stick.
2. Start `MInst.exe`. Load your existing MInstAll `.ini` profile — or start from a new one.
3. Press **Ctrl+Q** anywhere for the Beacon.

## Editions

| | Free | PRO — from $9.90 |
|---|---|---|
| Tool list, editor, groups, profiles | yes | yes |
| Icons, shortcuts, WinPE support | yes | yes |
| Update check from the About window | — | yes |
| Update check frequency (weekly, monthly, never) | fixed at weekly | selectable |

PRO is a lifetime licence, personal to the licensed user (one technician), covering their primary workstation and the portable USB drives and WinPE rescue environments they operate on client machines. The three tiers ($9.90, $14.90, $19.90) grant the same PRO access. See the [pricing page](https://cpcutils.com/buy) and the [Licence and updates chapter](https://cpcutils.com/docs/launcher/en/09-licence-and-updates).

## Download

- **Latest release (this repository):** [github.com/cpcutils/cpc-minst-launcher/releases/latest](https://github.com/cpcutils/cpc-minst-launcher/releases/latest)
  - `cpc-minst-launcher_<version>_<date>.7z` — the full portable package (`MInst.exe`, languages, help)
  - `MInst-update-<version>.exe` — the self-extracting update package
- **Product page:** [cpcutils.com/launcher](https://cpcutils.com/launcher)
- **Download page:** [cpcutils.com/download](https://cpcutils.com/download)

Every release carries its SHA-256 checksums in the release notes.

## Documentation

Full guide (9 chapters): [cpcutils.com/docs/launcher/en/01-what-is-it](https://cpcutils.com/docs/launcher/en/01-what-is-it)

<details>
<summary>Chapters</summary>

1. [Purpose of the Application](https://cpcutils.com/docs/launcher/en/01-what-is-it)
2. [The window at a glance](https://cpcutils.com/docs/launcher/en/02-interface)
3. [Groups](https://cpcutils.com/docs/launcher/en/03-groups)
4. [Search](https://cpcutils.com/docs/launcher/en/04-search)
5. [Profiles](https://cpcutils.com/docs/launcher/en/05-profiles)
6. [Icons and shortcuts](https://cpcutils.com/docs/launcher/en/06-icons)
7. [WinPE](https://cpcutils.com/docs/launcher/en/07-winpe)
8. [Command line and files](https://cpcutils.com/docs/launcher/en/08-command-line)
9. [Licence and updates](https://cpcutils.com/docs/launcher/en/09-licence-and-updates)

</details>

## Reporting an issue

Open an issue on the [issue tracker](https://github.com/cpcutils/cpc-minst-launcher/issues). The templates ask for the version, the edition (Free or PRO), your Windows version and the steps to reproduce.

**Licence ID (PRO):** the About window shows `Licence ID: CPC-PRO-…` — click it to copy. Paste it into the Licence ID field. **Issues that quote a valid Licence ID are handled first.** The ID is a reference, not the key — never post your licence key or licence files.

## Support

- E-mail: support@cpcutils.com
- Changelog: [cpcutils.com/changelog](https://cpcutils.com/changelog) · [CHANGELOG.md](CHANGELOG.md)

## License

Proprietary software © 2026 Central PC Service Bt. — see [LICENSE.md](LICENSE.md) and the [End User License Agreement](https://cpcutils.com/legal/eula). Bundled third-party components are listed in [THIRD-PARTY-LICENSES.txt](THIRD-PARTY-LICENSES.txt).

This repository holds release downloads, documentation links and the issue tracker. The source code is not published.
