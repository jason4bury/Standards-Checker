# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), with versions written as
v<major>.<minor>.

## [Unreleased]

## [1.09] - 2026-12-28

### Added
- **Release zip and folder names match CHANGELOG** (README): the zip (`Name-v1.23.zip`) and release folder (`App Name v1.23`) named in a README's install steps must be the current version. Lines about older versions, such as "Updating from v1.00", are left out.

## [1.08] - 2026-12-26
### Fixed
- **No more false findings for names with & or an apostrophe.** The folder-name and release-zip checks now
  use build.json's `Slug` (or `ZipName`) when the app has one, and otherwise drop `&` and `'` from the
  AppName, the way the builds do: Mix CD & USB Builder, Extended & 12-inch Mix Finder and What's Locking
  This File pass. A folder or zip that really doesn't match is still reported.
- **iPlayer Downloader passes the folder-name check.** A part of a name may be an i-brand written the
  maker's way (iPlayer, iPhone, iPad); other lower-case starts (`iplayer`, `ideas`) still fail.
- **After Hours passes the release-files check.** A `Release.Files` source may be a folder (its `items`
  folder), not only a file; a source that isn't there at all is still a FAIL.
- **Comments don't count in the shared Folder Picker check.** `//`, `#` and `/* */` comments (outside quotes)
  are left out on both sides before comparing, so a copy whose only difference is a note such as
  `// best effort: ...` passes. Any difference in the code itself is still a WARN.

## [1.07] - 2026-12-26
### Added
- **Shared blocks check.** For every tool that carries a copy of the shared Folder Picker
  (`_shared\Folder-Picker\Folder-Picker.ps1`), the checker compares the copy with the shared
  original, from its first line of code to the end. Line endings, indentation, spacing, blank lines
  and a BOM don't count. A copy that differs is a **WARN** (never a FAIL) naming the block, the file
  and the first line that differs. Tools without the block aren't checked.
- The About box and the slim scrollbar are not checked yet: neither has a shared original under
  `_shared` (each app has its own About window, and the scrollbar is pasted with each app's own
  colours).

## [1.06] - 2026-12-13
### Changed
- Private tools are now checked in the `Private` folder beside Home (`E:\Created\Private`), where they moved from
  `Home\Private`.

## [1.05] - 2026-11-21
### Changed
- **Works from any folder.** The Home folder to check is no longer fixed: it is the `Home` folder
  beside the `_shared` folder the checker is kept in (or `-Root`), else the current folder.
- **New `-CopyrightName`** for the LICENSE rule; by default it is your git `user.name`.
- The help example uses `TV-*`.

## [1.04] - 2026-11-21
### Added
- **Standards Checker.cmd** runs the checker in a console window and waits for a key, so the results
  stay on screen. Arguments are passed on. The Home Launcher starts it from its Utilities
  section, which `launcher.json` sets.

## [1.03] - 2026-11-17
### Changed
- **Small joining words allowed in folder names.** The Title-Case-With-Hyphens folder rule now
  accepts the lower-case words `and`, `of`, `the`, `for`, `to`, `in` and `on` as whole parts between
  capitalised parts (never first or last), so a folder named from an AppName such as
  "Disk and NAS Health" (`Disk-and-NAS-Health`) passes. Everything else is unchanged.

## [1.02] - 2026-11-17
### Fixed
- **No more crash on a new tool that isn't on GitHub yet.** Under Windows PowerShell 5.1 the
  checker stopped with a "Checker error" when `git remote get-url origin` found no `origin`
  remote, and the rest of that tool's rules were lost. Git and `gh` messages on stderr no longer
  stop the run: a missing remote is now a normal **FAIL** ("No GitHub origin remote yet") and the
  GitHub About box check shows **SKIP**, and the other rules still run. The same fix covers
  `gh repo view` on a repo that doesn't exist and `gh auth status`.

## [1.01] - 2026-11-15
### Added
- **Script releases (no exe).** A tool whose `build.json` has a `Release` section (the Homelab
  model) gets Release rules instead of Exe rules: `Release.Files` sources exist and include the
  EntryScript, README, CHANGELOG and LICENSE; `Release.Shortcut` names a shortcut maker that ships;
  a start `.cmd` ships; `Build.cmd` is in `Source\` and no exe build script is left; `Builds\`
  has the `<App Name> v<x.yy>` folder for the CHANGELOG version (and it's the newest), its
  `<App-Name>-v<x.yy>.zip` and `<App Name>.lnk` for the Home Launcher; no exe settings or old
  exes are left behind.

### Changed
- A tool still built as an exe gets a WARN: Home tools are moving to script releases because
  antivirus flags PS2EXE exes as false positives. The exe rules themselves are unchanged.

## [1.00] - 2026-11-13
### Added
- First version. Read-only check of every Home and Home\Private tool against the
  Launcher & GitHub Standards Proposal: layout, README headings and badge row, CHANGELOG,
  MIT LICENSE, git hygiene, build.json and launcher.json, exe names and versions, Docker
  files, and the GitHub About box, topics and visibility.
- `-Tool`, `-Offline`, `-FailuresOnly`, `-IncludeShared`, `-CsvPath` and `-PassThru`.
