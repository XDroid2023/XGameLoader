# X Game Loader

A native macOS game launcher with a USB Loader GX / Cover Flow–style 3D
carousel. It discovers games installed via installer packages (.pkg receipts)
— plus a filesystem sweep for drag-installed PS1 and Mega Drive game
wrappers, shown in their own sidebar tabs — and presents them as a
browsable cover-flow wall.

Created by XDroid2026 & Gameworld. All rights reserved.

## Features

- **3D cover-flow carousel** — front cover centered, side covers tilted in
  perspective with edge fades, platform badges and a selected-glow ring
- **Auto-hiding side menus** — the game menu (left) and settings menu (right)
  slide in when you hover the window edges or press the controller, and tuck
  away when you're not using them
- **Full menu navigation** — every menu works with keyboard arrows + Return
  *and* the controller stick + A/✕; no mouse needed
- **Direct launching** — games are launched straight from the loader (the
  app's own executable), with a "LAUNCHING" overlay that holds the loader on
  screen until the game appears
- **Profiles** — named profiles with picture avatars, per-profile play
  history, play counts, and total play time per game (Wii-style)
- **Controller support** — Xbox One, DualShock 4, and DualSense / PS5 (plus
  other standard gamepads) over Bluetooth or USB, with brand-matched connect
  animations
- **Themes** — five menu themes (Xbox Green, Steam Navy, Midnight,
  PlayStation Blue, Crimson) applied to both side menus and the status bar
- **Extras** — 4K background wallpaper, live clock, boot greeting banner,
  search / sort / platform filters, list view, rescan on demand

## Setup guide

Build and installation instructions live in [SETUP.md](SETUP.md).

## Controls

### Mouse / keyboard

| Input | Action |
|---|---|
| Drag / scroll wheel | Flip through covers |
| Click a side cover | Bring it to the front |
| Click the front cover, Return, Space, or PLAY | Launch the game |
| ← / → arrows | Step through covers |
| ↑ / ↓ arrows | Move the focus ring inside an open menu |
| Return / Space (in a menu) | Activate the focused row |
| Mouse to the left window edge | Open the game menu |
| Mouse to the right window edge | Open the settings menu |
| ⌘R | Rescan the library |

### Game controller

| Input | Action |
|---|---|
| Left stick ← / → | Analog scroll (tilt to creep, push to fly) |
| Left stick ↑ / ↓ | Move the focus ring inside an open menu |
| D-pad ◀ / ▶ | Step one cover (hold to repeat) |
| D-pad ▲ | Toggle the right settings menu |
| D-pad ▼ | Toggle the left game menu |
| LB / RB, LT / RT | Jump ±5 covers |
| A / Cross (or Menu) | Launch the game — or activate the focused menu row |
| B / Circle | Close the open menu — else back to Games, clear filters |
| Right stick click (R3) | Exit developer mode |
| DualSense touchpad click | Confirm / launch |
| DualSense Create button | Back out |

## Settings menu

Hover the right edge or press D-pad ▲:

- **THEME** — recolors both menus and the status bar; persists across launches.
  Use ↑/↓ (or stick) + Return (or A/✕) to pick without a mouse
- **HELP** — quick-reference tips built into the panel
- Copyright footer at the bottom

## Developer mode

A hidden admin mode, deliberately **not** inside the settings panel.

- **Trigger**: the small `DEV` chip at the right end of the status bar —
  click it to open the login dialog
- **Credentials**: username `admin`, password `admin`
- The state persists across restarts until you log out

Once unlocked, a `DEV MODE` section appears at the bottom of the game menu
(sidebar — it scrolls when the section overflows the window) with:

- **Launch log** — every game launched through the loader, newest first,
  with the time it was launched (persisted, keeps the last 200)
- **Force rescan** — re-runs the pkgutil scan
- **Open data folder** — reveals `~/Library/Application Support/XGameLoader`
  in Finder
- **Simulate connect** — Xbox / PS4 / PS5 / generic connect animations
  without a physical pad
- **System stats** — live RAM (Activity Monitor convention), CPU busy %, and
  GPU utilization, resampled every 2 seconds
- **Live state** — active play sessions, connected controller, in-flight
  launch, scan progress
- **Exit developer mode** — clears the flag (DEV chip dims back).
  Controller-only alternative: click the right stick (R3) anywhere in
  cover-flow view to exit instantly, no menu needed

Note: `admin`/`admin` is a local convenience gate, not a security boundary —
anyone with the credentials (or filesystem access to UserDefaults) can
unlock it.

## Profiles menu

Open the profile card in the sidebar (click, Enter on the focused row, or
A/✕) to switch profiles, pick one of the four avatar icons, create a new
profile, or delete the active one (delete is hidden when only one profile
remains). Every row is reachable with ↑/↓ + Enter.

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
