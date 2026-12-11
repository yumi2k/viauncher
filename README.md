<div align="center">

<img src="assets/icon.png" width="96" alt="VIauncher icon">

# VIauncher

**A Windows launcher for Xbox Series titles on PC.**<br>
Choose a runner, press Play, and VIauncher handles the rest.

[![Download](https://img.shields.io/github/v/release/yumi2k/viauncher?label=download&style=for-the-badge&color=8a4fe8)](https://github.com/yumi2k/viauncher/releases/latest)

![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0078d6?style=flat-square)
![Rust](https://img.shields.io/badge/built%20with-Rust-b7410e?style=flat-square)
![Status](https://img.shields.io/badge/status-experimental-orange?style=flat-square)

</div>

---

VIauncher is a launcher, not an emulator. It starts the runner you choose with the right options and keeps everything around it in one place: saves, settings, achievements, cache and updates. Each runner works differently, and VIauncher adapts its pages to the one you pick.

This repository publishes releases. VIauncher checks it for new versions and updates itself.

## Contents

- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
- [Updating](#updating)
- [Runners](#runners)
- [Where your data lives](#where-your-data-lives)
- [Licence and notices](#licence-and-notices)

## Features

- **Play.** One button, with the runner, console mode and key settings shown underneath, each linking to where it's changed. Time played, recent sessions and achievement progress at a glance.
- **Guided setup.** Console mode, game folder, runner and extras in four short steps on first start.
- **Runners.** Add a local runner, configure it and see which one Play will use. The launcher distinguishes unlinking an external runner from deleting an installed copy.
- **Settings.** Filter categories by name or keyword. Adjust graphics, return to console defaults or restore custom settings.
- **Saves.** Manage save slots, name and favourite backups, import saves, export ZIPs and restore backups.
- **Photos.** Browse thumbnails, check file sizes and open the menu under each photo to reveal it in Explorer or move it to the Recycle Bin.
- **Achievements.** Progress, gamerscore and the latest unlocks as you play, with an optional in-game notification.
- **Shader cache.** See pipeline counts, typical preparation time, recent starts and disk usage for CNF.
- **Logs.** Every run with its length and any crash report.
- **Self-update.** Installs new releases for you, and can roll back to the previous version.

## Requirements

- Windows 10 or 11, 64-bit
- A DirectX 12 graphics card with a recent driver
- Your own copy of the title's Xbox Series build
- A compatible runner supplied separately

Series X mode suits PCs with 10 GB or more of video memory and 24 GB or more of RAM. Below that, choose Series S. Setup recommends one for your PC.

## Installation

1. Download `VIauncher-pack.zip` from the [latest release](https://github.com/yumi2k/viauncher/releases/latest).
2. Unzip it into the game folder, next to the game's executable:

   ```
   <game folder>
   ├── VIauncher.exe        the launcher
   └── README.txt
   ```

3. Open `VIauncher.exe` and follow setup. To add CNF, select **Runners → Add runner** and choose a ZIP, a folder or `larp.exe`.

VIauncher is unsigned. Windows SmartScreen may display a warning on first launch.

## Updating

When a new version is available, the Play page says so. Close the game and choose **Update now** (also under *Settings → Updates*). VIauncher downloads the new pack, verifies it against its SHA-256, replaces its files and restarts.

Updates never touch your saves, in-game settings, shader cache or launcher settings. *Settings → Updates → Go back* restores the previous version.

## Runners

- **CNF.** VIauncher extracts ZIPs into its own runners directory. If you select a folder or executable, the runner stays in its original location. Unlinking it removes the entry and leaves the original files in place.
- **Darner.** VIauncher detects compatible Darner builds in the game folder.

Close the game before switching runners. Launcher updates leave your runners in place.

## Where your data lives

| Location | Contents |
|---|---|
| `%LOCALAPPDATA%\larp` | CNF saves and their backups, in-game settings, shader and pipeline cache, logs |
| `%LOCALAPPDATA%\darner` | Darner saves and their backups, settings and logs |
| `%LOCALAPPDATA%\VIauncher\runners` | Runner registrations and builds installed from ZIPs |
| `<game folder>\viauncher.json` | VIauncher's own settings |
| `<game folder>\achievement-icons` | Achievement artwork |

## Licence and notices

- No game files are included or downloaded. You need your own copy of the title.
- Titles, names and trademarks belong to their respective owners. This project is not affiliated with or endorsed by any publisher or platform holder.
