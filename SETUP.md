# X Game Loader — Setup Guide

Installation and build instructions for X Game Loader.

Created by XDroid2026 & Gameworld. All rights reserved.

## Requirements

- macOS 13+ (Ventura or later)
- Xcode 15.2+ — only needed to build from source; the deployed app is
  standalone and needs no toolchain

## Install

From the project directory containing this guide, build the Release app:

```bash
xcodebuild -project XGameLoader.xcodeproj -target XGameLoader \
    -configuration Release CONFIGURATION_BUILD_DIR="$PWD/build/Release" build
```

Quit the running launcher and copy `build/Release/XGameLoader.app` from
**this project** into Applications using Finder. Use Get Info on the installed
app to check its version: **1.2 (build 3)** includes Sega wrapper detection.
Open the copy in Applications and let the scan finish. Older copies can
overwrite the shared library cache when opened; press Command-R in the current
version to rebuild it without removing profiles or play history.

For a debug build during development:

```bash
xcodebuild -project XGameLoader.xcodeproj -target XGameLoader \
    -configuration Debug build
open build/Debug/XGameLoader.app
```

## How games are found

The launcher scans `pkgutil` package receipts for `.app` bundles whose
category is `public.app-category.games` (or that look like games by package
ID / install path). It also sweeps `/Applications`, `/Applications/Games`,
`~/Applications`, and `~/Games` (two levels deep) for game wrappers —
PS1 (`PS1GameFile` plist key, `ps1game` bundle ID) and Mega Pack
(`MegaPackHDAudio` key, `megapack` bundle ID), plus any app with an
explicit console name tag like `(PS1)` or `(MegaPack)` — so drag-installed
games are found without a receipt. Only games are shown — utility apps
are filtered out. PS1 and Mega Drive games get their own tabs in the
sidebar and still appear in the main Games list.

- Sega Genesis and Sega Mega Drive share the **Mega Drive** tab. For a
  standalone game wrapper, use a filename such as `Sonic (Sega Genesis).app`
  or `Sonic (Sega Mega Drive).app`. `(Genesis)`, `(Mega Drive)`, and `(MD)`
  also work. The launcher opens the `.app`; it does not emulate raw ROMs.
- Game names come from the bundle's `CFBundleDisplayName`/`CFBundleName`
- Cover art is each app's own icon
- A `(PS2)`/`(Xbox)`-style suffix or the package ID sets the platform tag

Press ⌘R or the refresh button to rescan. A rescan also happens
automatically on every launch.

## First run

On launch the app:

1. Shows the boot banner (`<profile> · USER ACTIVE`)
2. Rescans package receipts to pick up new games
3. Polls for game controllers (Xbox One, DualShock 4, DualSense / PS5,
   standard gamepads)

If no games appear, check that your games were installed via `.pkg`
installers — drag-installed apps don't leave pkg receipts.

## Data locations

- Library cache: `~/Library/Application Support/XGameLoader/library-cache.json`
- Profiles & play history: `~/Library/Application Support/XGameLoader/profiles.json`
- Dev-mode launch log: `~/Library/Application Support/XGameLoader/launch-log.json`
- Selected theme / active profile / view mode / dev mode: `NSUserDefaults`
  (bundle ID `com.xgameloader.app`)

## Debugging

Preview the controller-connect animations without a pad:

```bash
open build/Debug/XGameLoader.app --args --flash-xbox
open build/Debug/XGameLoader.app --args --flash-ps
open build/Debug/XGameLoader.app --args --flash-ps5
open build/Debug/XGameLoader.app --args --flash-generic
```

Developer mode (launch log, system stats, simulate-connect, live state) is
available in the app — see the **Developer mode** section of `README.md` for
how to unlock it.

## Project layout

```
XGameLoader/
├── XGameLoaderApp.swift          App entry, window config
├── ContentView.swift             Shell, menus, list view, status bar
├── CoverFlowView.swift           3D cover carousel + input handling
├── ControllerService.swift       GameController framework polling
├── ControllerConnectOverlay.swift Brand connect animations
├── GameLibrary.swift             Store: scan, launch, profiles, themes
├── PackageScanner.swift          pkgutil receipt -> .app discovery
├── Game.swift / Profile.swift    Models
├── GameCardView.swift            PlatformPill badge
├── Artwork.swift / Theme.swift   Icon cache, blur, colors
├── SystemStats.swift             RAM / CPU / GPU sampling
├── Avatars/                      Profile avatar PNGs
└── wallpaper.png                 4K background art
```
