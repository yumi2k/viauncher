<div align="center">

<img src="assets/icon.png" width="96" alt="VIauncher icon">

# VIauncher

**One window for everything around your Xbox Series titles on PC.**<br>
Pick a runner, press Play, and let it handle the rest.

[![Download](https://img.shields.io/github/v/release/yumi2k/viauncher?label=download&style=for-the-badge&color=8a4fe8)](https://github.com/yumi2k/viauncher/releases/latest)

![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0078d6?style=flat-square)
![Rust](https://img.shields.io/badge/built%20with-Rust-b7410e?style=flat-square)
![Status](https://img.shields.io/badge/status-experimental-orange?style=flat-square)

</div>

---

VIauncher is a **launcher, not an emulator**. It finds your game folder, starts the runner you choose (**CNF** or **Darner**) with the right options, and gathers everything else in one place: saves, graphics settings, achievements, logs and updates.

> [!NOTE]
> This repo holds **releases only**. VIauncher checks it for new versions and updates itself.

<details>
<summary><b>Contents</b></summary>

- [Features](#-features)
- [Getting started](#-getting-started)
- [Updating](#-updating)
- [Runners](#-runners)
- [How it works](#%EF%B8%8F-how-it-works)
- [Where your files live](#-where-your-files-live)
- [Legal](#%EF%B8%8F-legal)

</details>

## ✨ Features

| | |
|---|---|
| ▶️ **Play** | One button, with your console, runner and key settings right underneath, each a click away from where it's set. |
| 🧭 **Guided setup** | Console, game folder, runner and extras in four short steps on first start. |
| 🧩 **Runners** | Every CNF and Darner build on your PC in one list. Switch with a click, or install the official CNF release, verified against its SHA-256. |
| 🎨 **Graphics** | CNF's own settings (the same ones F10 edits in game) or Darner's F1 menu, laid out clearly with descriptions. |
| 💾 **Saves** | Save slots by name, with one-click backups and restore. |
| 🏆 **Achievements** | Unlocks and progress as you play, with an optional pop-up over the game *(CNF)*. |
| ⚡ **Warm-up** | Shader and pipeline cache sizes, and how long the last start-up compile took. |
| 📜 **Logs** | Every run with its length and crash report. |
| 🔄 **Self-update** | Spots a new release and installs it for you. |

## 🚀 Getting started

**You'll need**

- Windows 10 or 11 (64-bit) and a DirectX 12 graphics card with a recent driver
- Your own copy of the game's Xbox Series build

> [!TIP]
> Series X mode suits PCs with **10 GB+ of video memory and 24 GB+ of RAM**. Below that, pick Series S. The setup suggests one for you.

**Install**

1. Download **`VIauncher-pack.zip`** from the [latest release](https://github.com/yumi2k/viauncher/releases/latest).
2. Unzip it into your game folder, next to `game_scarlett_master.exe`:

   ```
   <game folder>
   ├── game_scarlett_master.exe
   ├── VIauncher.exe        ← the launcher
   ├── README.txt
   └── CNF\
       └── larp.exe         ← the bundled CNF runner
   ```

3. Open **`VIauncher.exe`** and follow the setup. That's it.

> [!IMPORTANT]
> **Coming from Leonida?** Close it, unzip this pack over your game folder and open `VIauncher.exe` once. It takes over Leonida's settings and shortcuts and tidies the old files away. This is the last manual update you'll need.

## 🔄 Updating

When a new version is out, the **Play** page lets you know. Close the game and press **Update now** (also under *Settings → Updates*). VIauncher downloads the new pack, verifies it, swaps the files and restarts.

Your saves, in-game settings, shader cache and launcher settings are **never touched** by an update.

## 🧩 Runners

| Runner | |
|---|---|
| **CNF (audio)** ⭐ | Bundled with the pack. CNF with fixed phone-call and TV audio and smoother sound when the frame rate dips. **Recommended.** |
| **CNF (release)** | The official CNF release, unchanged. Optional: install it from *Runners → Available to install*. |
| **Darner** | Any `darner*.exe` in your game folder is picked up automatically. Not bundled. |

All CNF runners share the same saves, settings and caches, so you can switch freely without losing anything. Darner keeps its own.

## ⚙️ How it works

```
VIauncher.exe
 ├─ reads    viauncher.json            your launcher settings
 ├─ starts   CNF\larp.exe  (or darner*.exe)
 │           with your console, stream budget and intro choices
 ├─ follows  the run: logs, saves, achievements
 └─ checks   this repo for updates
```

<details>
<summary><b>What happens when you press Update now</b></summary>

```
new release ─▶ download VIauncher-pack.zip
            ─▶ verify it against VIauncher-pack.zip.sha256
            ─▶ swap in VIauncher.exe, README.txt and CNF\
            ─▶ restart
```

Old files are kept until the next start, and put straight back if anything goes wrong during the swap.

</details>

## 📁 Where your files live

| Location | Contents |
|---|---|
| `%LOCALAPPDATA%\larp` | CNF saves, in-game settings (F10), shader and pipeline cache, logs |
| `%LOCALAPPDATA%\darner` | Darner saves, F1 settings, logs |
| `%LOCALAPPDATA%\VIauncher\runners` | The official CNF release, if you install it |
| `<game folder>\viauncher.json` | VIauncher's own settings |
| `<game folder>\achievement-icons` | Achievement pictures, if you fetch them |

## ⚖️ Legal

> [!WARNING]
> Windows Defender may flag the official CNF release download as `Trojan:Win32/Malgent`, a generic machine-learning label. It's a false positive: VIauncher only ever unpacks the exact file pinned to its SHA-256.

- **No game files** are included or downloaded. You need your own copy.
- **Achievement pictures** aren't bundled. VIauncher can fetch them from a public wiki if you ask it to.
- **CNF (larp)** is licensed GPL-3.0-or-later.
- Game names and trademarks belong to their owners. This project isn't affiliated with or endorsed by any game publisher.

<div align="center">
<sub>Made for friends, with ♥</sub>
</div>
