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

## A quick look

<p align="center">
  <img src="assets/screenshots/play.png" width="880" alt="The Play page: the runner and its settings at a glance, time played and the last two weeks">
</p>

<table>
  <tr>
    <td width="33%"><img src="assets/screenshots/runners.png" alt="Runners: every runner on the PC in one list"></td>
    <td width="33%"><img src="assets/screenshots/settings.png" alt="Settings: the runner's own options, explained"></td>
    <td width="33%"><img src="assets/screenshots/saves.png" alt="Saves: named slots, backups, import and export"></td>
  </tr>
  <tr>
    <td align="center"><sub><b>Runners.</b> Every runner in one list; VIauncher adapts to the one you pick.</sub></td>
    <td align="center"><sub><b>Settings.</b> Each runner's own options, with what they do.</sub></td>
    <td align="center"><sub><b>Saves.</b> Named slots, one-click backups, import and export.</sub></td>
  </tr>
</table>

## Contents

- [A quick look](#a-quick-look)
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
- **Runners.** Every runner on the PC in one list. Switch with a click, see how VIauncher works with each one, and remove the ones you don't need.
- **Settings.** Each runner's own options, laid out clearly with descriptions.
- **Saves.** Named save slots, one-click backups, import and export, and restore.
- **Achievements.** Progress, gamerscore and the latest unlocks as you play, with an optional in-game notification.
- **Warm-up.** Pipeline and cache figures taken from the runner's own logs and folders.
- **Logs.** Every run with its length and any crash report.
- **Self-update.** Installs new releases for you, and can roll back to the previous version.

## Requirements

- Windows 10 or 11, 64-bit
- A DirectX 12 graphics card with a recent driver
- Your own copy of the title's Xbox Series build

Series X mode suits PCs with 10 GB or more of video memory and 24 GB or more of RAM. Below that, choose Series S. Setup recommends one for your PC.

## Installation

1. Download `VIauncher-pack.zip` from the [latest release](https://github.com/yumi2k/viauncher/releases/latest).
2. Unzip it into the game folder, next to the game's executable:

   ```
   <game folder>
   ├── VIauncher.exe        the launcher
   ├── README.txt
   └── CNF\
       └── larp.exe         the bundled CNF runner
   ```

3. Open `VIauncher.exe` and follow the setup.

VIauncher isn't code-signed, so Windows SmartScreen may warn the first time you open it. Choose **More info**, then **Run anyway**.

## Updating

When a new version is available, the Play page says so. Close the game and choose **Update now** (also under *Settings → Updates*). VIauncher downloads the new pack, verifies it against its SHA-256, replaces its files and restarts.

Updates never touch your saves, in-game settings, shader cache or launcher settings. *Settings → Updates → Go back* restores the previous version.

## Runners

| Runner | |
|---|---|
| **CNF (audio)** | Included in the pack. CNF with corrected phone-call and TV audio, smoother sound when the frame rate dips, and achievement recording. Recommended. |
| **CNF (release)** | The official CNF release, unchanged. Optional; install it from the Runners page, where it's verified against its SHA-256. |
| **Darner** | Any Darner build in the game folder is detected automatically. Not included. |

All CNF runners share one set of saves, settings and caches, so you can switch between them freely. Darner keeps its own.

## Where your data lives

| Location | Contents |
|---|---|
| `%LOCALAPPDATA%\larp` | CNF saves and their backups, in-game settings, shader and pipeline cache, logs |
| `%LOCALAPPDATA%\darner` | Darner saves and their backups, settings and logs |
| `%LOCALAPPDATA%\VIauncher\runners` | The official CNF release, if installed |
| `<game folder>\viauncher.json` | VIauncher's own settings |
| `<game folder>\achievement-icons` | Achievement artwork |

## Licence and notices

- No game files are included or downloaded. You need your own copy of the title.
- CNF (larp) is licensed under GPL-3.0-or-later. Each release includes the source changes of the bundled CNF build as `cnf-audio.patch`, which applies to the official CNF source with `git apply`.
- Titles, names and trademarks belong to their respective owners. This project is not affiliated with or endorsed by any publisher or platform holder.
