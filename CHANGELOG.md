# Changelog

All notable changes to CPC MInst Launcher. Every published build is listed on [cpcutils.com/changelog](https://cpcutils.com/changelog).

## [1.0.8.69] — 2026-12-29

- Fixed accented character input in the Edit item dialog and UTF-8 caret handling (arrows, Backspace, Delete) in all edit fields.

## [1.0.8.64] — 2026-12-28

- Installer (Setup) package on the software portals; the portable version stays available from cpcutils.com

## [1.0.8.63] — 2026-12-27

- Launcher review fixes L1-L31

## [1.0.8.60] — 2026-12-21

- Activation and renewal restart fix: the restarted instance now waits for the old process to exit (PID-based), so the PRO window starts reliably.

## [1.0.8.59] — 2026-12-21

- Default profile is created at first run from a built-in template (no profiles folder shipped - updates never touch existing profiles). Startup prefers last profile / own profile; default.ini only when nothing else exists.

## [1.0.8.57] — 2026-12-21

- Shipped default profile (profiles\default.ini) in the package: first start loads it automatically, no manual profile needed. Profile rename Title sync (new_profile templates). Auto-restart after activation.

## [1.0.8.56] — 2026-12-21

- Profile rename: Title sync also for new_profile N templates (Title=new_profile). Verified by GUI automation: F7 -> name -> Enter renames the file and the Title in the profiles folder next to the exe.

## [1.0.8.55] — 2026-12-21

- Profile rename keeps the [CPCMInst] Title in sync (new empty profile shows the new name). Licence: automatic restart after successful activation/renewal so the UI switches to PRO. Licence window text fix.

## [1.0.8.53] — 2026-12-21

- Licence window: PRO adds automatic updates and technical support (stale splash text removed). New empty profile can be created when no profile is loaded (profiles folder next to the exe).

## [1.0.8.52] — 2026-12-20

- Update package: the extractor exe now carries the CPC MInst Launcher icon.

## [1.0.8.51] — 2026-12-20

- About page: Check for updates is now a clickable link (accent purple, semi-bold, hover underline and hand cursor) with extra spacing before the Website row.

## [1.0.8.50] — 2026-12-20

- Default UI language English on first run; profile placeholder localized.

## [1.0.8.48] — 2026-12-19

- Nevjegy: kettospontok + kozos ertekoszlop igazitas

## [1.0.8.47] — 2026-12-19

- Nevjegy: GitHub oldal + GitHub Issues + Licenc es kapcsolat sorok

## [1.0.8.46] — 2026-12-18

- Quick search: learned ranking now also lifts word-start matches one band when used often; brackets and punctuation count as word boundaries.

## [1.0.8.45] — 2026-12-18

- Help: packaged help uses the new CPC Utils footer.

## [1.0.8.44] — 2026-12-17

- Help: the Purpose chapter now describes both ways to reach a tool - the grouped list and the Beacon (Ctrl+Q) - and states that the launcher is not a plugin platform: everything is in the single executable.

## [1.0.8.43] — 2026-12-16

- **Ctrl+Q — the Beacon:** quick search over the tool list, virtual folders and the Windows Start menu, with calculator, command mode, paths and Settings pages. The Settings switch is now labelled *Start menu in quick search (Beacon)*; help updated.
- **About:** the licence ID is shown on the licence card and click-to-copy — quote it when you open an issue on GitHub.
- The window caption shows the licence tag (PRO / Unlicensed); the top bar badge was removed.
- `third-party-licenses.txt` is included in the release package.
