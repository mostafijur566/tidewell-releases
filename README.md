# Tidewell releases

Installers for **Tidewell**, a Mac app that cleans, protects and speeds up your Mac.
This repository holds only release files; there is no source code here.

**Website:** https://www.mostafijur-rahman.com/tidewell/

## Download

**[Download Tidewell.dmg](https://github.com/mostafijur566/tidewell-releases/releases/latest/download/Tidewell.dmg)** (always the newest version), or pick a version on the [Releases](https://github.com/mostafijur566/tidewell-releases/releases) page.

Requires macOS 14 Sonoma or later, on Apple Silicon or Intel.

## Install

1. Open `Tidewell.dmg`.
2. Drag Tidewell onto the Applications folder.
3. Open Tidewell. The first time, macOS asks you to confirm it:
   - **macOS 15 Sequoia and newer:** click **Done** on the warning, open
     **System Settings → Privacy & Security**, scroll down and click **Open Anyway**.
   - **macOS 14 Sonoma:** right-click Tidewell in Applications, choose **Open**, then **Open** again.

If macOS says the app is "damaged", run this in Terminal, then open Tidewell again:

```sh
xattr -dr com.apple.quarantine /Applications/Tidewell.app
```

For a complete scan, give Tidewell Full Disk Access when it asks
(**System Settings → Privacy & Security → Full Disk Access**).

## Problems

Email me@mostafijur-rahman.com.

---

Made by [Mostafijur Rahman](https://www.mostafijur-rahman.com/).
