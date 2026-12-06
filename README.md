# VIauncher

**A Windows launcher for Xbox Series titles running on PC through the CNF (larp) or Darner runners.**

![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078d6)
![Language](https://img.shields.io/badge/language-Rust-b7410e)
[![Release](https://img.shields.io/github/v/release/yumi2k/viauncher?label=release&color=8a4fe8)](https://github.com/yumi2k/viauncher/releases/latest)
![Status](https://img.shields.io/badge/status-experimental-orange)

VIauncher is not an emulator. It is a small front end that finds your game folder, starts the runner you pick with the right options, and keeps everything around it in one window: saves and backups, graphics settings, achievements, logs and updates. The runners do the actual work of running the game.

This repo holds **releases only**. VIauncher checks it for updates.

## Contents

- [Status](#status)
- [What it does](#what-it-does)
- [How it works](#how-it-works)
- [Requirements](#requirements)
- [Install](#install)
- [Updating](#updating)
- [Runners](#runners)
- [Where things are kept](#where-things-are-kept)
- [Legal](#legal)

## Status

Experimental, made for a small group of friends. The runners are experimental themselves; expect low frame rates, long first starts and the odd crash. No compatibility promises.

## What it does

- **Play:** one button, with the console (Series X or S), runner and key settings shown underneath, each one click from where it's set.
- **First-start setup:** console, game folder, runner and extras in four short steps.
- **Runners:** lists every CNF and Darner runner on the PC; one click to switch. Can install the official CNF release, checked against its pinned SHA-256.
- **Graphics:** reads CNF's own `settings.ini` (the same file F10 edits in game), or Darner's F1 file, and lays it out with descriptions.
- **Saves:** lists save slots by name, with backups and restore.
- **Achievements (CNF):** unlocks and progress as the game reports them, with an optional pop-up over the game.
- **Warm-up:** shader and pipeline cache sizes, and how long the last start-up compile took.
- **Logs:** every run, its length and its crash log.
- **Self-update:** finds a newer release here and installs it with one click.

## How it works

```
VIauncher.exe
  ├─ reads   viauncher.json (its own settings, next to the exe)
  ├─ starts  CNF\larp.exe run game_scarlett_master.exe   (or a darner*.exe)
  │          with the console, stream budget and intro options you chose
  ├─ watches the runner's log, saves and achievements while you play
  └─ checks  github.com/yumi2k/viauncher/releases for updates
```

Updating:

```
newer release found ─▶ download VIauncher-pack.zip
                    ─▶ check it against VIauncher-pack.zip.sha256
                    ─▶ unpack, swap VIauncher.exe, README.txt and CNF\ (old copies kept until the next start)
                    ─▶ restart
```

If anything fails during the swap, the old files are put back.

## Requirements

- Windows 10 or 11, 64-bit
- Your own copy of the game: the Xbox Series build folder, with `game_scarlett_master.exe` in it
- A DirectX 12 GPU with a recent driver
- Series X mode is suggested at 10 GB+ VRAM and 24 GB+ RAM; below that, Series S

## Install

1. Download `VIauncher-pack.zip` from the [latest release](https://github.com/yumi2k/viauncher/releases/latest).
2. Unzip everything into your game folder, next to `game_scarlett_master.exe`. You should end up with:

   | Path | What it is |
   |---|---|
   | `<game folder>\VIauncher.exe` | the launcher |
   | `<game folder>\CNF\larp.exe` | the CNF runner from the pack |
   | `<game folder>\README.txt` | the short version of this page |

3. Start `VIauncher.exe` and follow the setup.

**Coming from the old Leonida pack:** close Leonida, unzip this pack over the game folder and start `VIauncher.exe` once. It takes over Leonida's settings and shortcuts.

## Updating

When a newer version is out, the Play page says so. Close the game and press **Update now** (also under Settings → Updates).

An update never touches your saves, your F10 settings, your shader cache or `viauncher.json`.

## Runners

| Runner | What it is |
|---|---|
| **CNF (audio)** | Shipped in the pack. A CNF build with fixed phone-call and TV audio, and smoother audio when the frame rate dips. Recommended. |
| **CNF (release)** | The official CNF release, unchanged. Optional; install it from Runners → Available to install. |
| **Darner** | Any `darner*.exe` in the game folder is listed. Not shipped here. |

Every CNF runner shares the same saves, settings and caches, so switching between them loses nothing. Darner keeps its own.

## Where things are kept

| Path | What's there |
|---|---|
| `%LOCALAPPDATA%\larp` | CNF saves, `settings.ini` (F10), shader and pipeline cache, logs |
| `%LOCALAPPDATA%\darner` | Darner saves, F1 settings, logs |
| `%LOCALAPPDATA%\VIauncher\runners` | the official CNF release, if installed |
| `<game folder>\viauncher.json` | VIauncher's own settings |
| `<game folder>\achievement-icons` | achievement pictures, if you fetched them |

## Legal

- No game files are included or downloaded. You need your own copy of the game.
- Achievement pictures aren't shipped; VIauncher can fetch them from a public wiki on request.
- CNF (larp) is licensed GPL-3.0-or-later.
- Game names and trademarks belong to their owners. This project is not affiliated with or endorsed by any game publisher.
