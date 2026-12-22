![The Kinevo window: a timeline, Effect Controls, the Program monitor and Gemini](screenshot.png)

# Kinevo releases

Downloads for Kinevo, a video editor where AI edits on a real timeline and every change it makes stays yours to undo or move.

**[Download](https://kinevo-app.pages.dev/download/)** ·
[All releases](https://github.com/me-sayanghosh/kinevo-releases/releases) ·
[Website](https://kinevo-app.pages.dev/)

## What each release holds

| File | For |
| --- | --- |
| `Kinevo-macos.dmg` | macOS 12 or later, Apple silicon |
| `Kinevo-windows.zip` | Windows 10 or later, 64-bit |
| `Kinevo-linux.tar.gz` | Linux, x86-64 |

Every file has a `.sha256` beside it.

## Install

Kinevo uses [FFmpeg](https://ffmpeg.org/download.html) from your computer. Install it first:

```sh
brew install ffmpeg            # macOS
winget install Gyan.FFmpeg     # Windows
sudo apt install ffmpeg        # Debian and Ubuntu
```

**macOS.** Open `Kinevo-macos.dmg` and drag Kinevo into Applications. The first time, macOS stops it because it is not yet notarised by Apple: go to System Settings → Privacy & Security and click **Open Anyway**.

**Windows.** Unzip `Kinevo-windows.zip` and run `Kinevo.exe`. Keep the `pack` folder beside it. If SmartScreen warns you, click **More info**, then **Run anyway**.

**Linux.** Unpack `Kinevo-linux.tar.gz` and run `kinevo/kinevo`.

To check a download:

```sh
shasum -a 256 Kinevo-macos.dmg   # compare with Kinevo-macos.dmg.sha256
```

This repository holds only the downloads; the source is elsewhere. Releases are published from the app's repository by `packaging/release.sh`.
