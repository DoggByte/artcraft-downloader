# ArtCraft-Downloader

**Download the latest releases of the ArtCraft "Craft" apps and keep them neatly organized, with one command.**

ArtCraft-Downloader is a small command-line program for Linux (64-bit Intel/AMD), with an optional desktop window (GUI). It fetches the installers and archives of the Craft apps that storytold publishes on GitHub and files them as `OS / App / Version`, so you always know what you have, can pick exactly the platform and CPU type you need, and can keep older versions side by side.

By [DoggByte](https://doggbyte.com) · Copyright © 2026 DoggByte · [Changelog](CHANGELOG.md) · [User guide](USER_GUIDE.md)

```
$ artcraft-downloader --apps photocraft --os windows --arch x64
[PhotoCraft] v0.9.0: 26 assets, 2 for Windows, x64
[PhotoCraft] downloading SHA256SUMS.txt
[PhotoCraft] downloading photocraft-0.9.0-windows-x64-portable.zip
[PhotoCraft] downloading photocraft-0.9.0-windows-x64.msi
[PhotoCraft] done: 0 failed downloads, 0 checksum problems
```

## Supported apps

PhotoCraft · VectorCraft · FilmCraft · LightCraft · PdfCraft · EffectCraft · AniCraft · DesignCraft · FigCraft · TextureCraft · MaterialCraft · SoundCraft · WordCraft · DeckCraft · CADCraft · GridCraft · Craft-Anything · ArtCraft-Launcher

## Features

- Latest release of every app with one command, or only the apps you name
- Any specific older version (`--release 0.8.2`), including different versions per app
- Only the platforms (`--os`), CPU types (`--arch`) and installer types (`--format`, for example just the `.deb` packages or the Arch Linux `pacman` packages) you need, exact combinations of them (`--target linux/arm64/pacman,windows/x64/msi`), or `--native` to pick what fits your own computer; `--extras` adds the signatures of the chosen files
- Skips what you already have; rerun it any time to pick up new releases
- Resumes interrupted downloads and verifies files against the published SHA-256 checksums
- One self-contained file: no installer, no Python, nothing else required
- An optional GUI: tick the apps, pick the files in a grid per platform, and watch the progress; it shows the exact command it runs, so you can repeat it in a terminal
- Script-friendly exit codes for scheduled updates
- No analytics, telemetry or tracking, and no connection to anything but `github.com` (see [Privacy](#privacy))
- Free to use, including at work (see [License](#license))

## Download

From the **[latest release](https://github.com/DoggByte/artcraft-downloader/releases/latest)** (Linux, Intel/AMD 64-bit):

| File | What it is |
|---|---|
| `artcraft-downloader-linux-x86_64` | The command-line program. A single static program with no other software required; runs on any 64-bit Intel/AMD Linux distribution. |
| `artcraft-downloader-gui-linux-x86_64` | The optional GUI. Put it in the same folder as the command-line program, which it runs for you. Needs a Linux desktop with glibc 2.35 or newer (see below). How to use it: [GUI guide](GUI_GUIDE.md). |

Compare your downloads with `SHA256SUMS.txt` from the same release if you want to verify them. Versions 0.3.0 and earlier also had builds for Windows, macOS and Linux on ARM; these are no longer made, and those versions are no longer available for download.

### System requirements

- **Command-line program:** any Linux distribution on a 64-bit Intel/AMD PC (`uname -m` prints `x86_64`). Nothing else to install, and no desktop needed: it also runs over SSH, on servers and in scheduled jobs.
- **GUI:** a Linux desktop (X11 or Wayland) on a 64-bit Intel/AMD PC with glibc 2.35 or newer: Ubuntu 22.04+ and the distributions based on it (Linux Mint 21+, Pop!_OS 22.04+, Zorin OS 17+, elementary OS 7+), Debian 12+, Fedora 36+, Red Hat Enterprise Linux, AlmaLinux and Rocky Linux 10+, and current Arch Linux, Manjaro, EndeavourOS and openSUSE Tumbleweed.
- **Too old for the GUI:** Ubuntu 20.04, Debian 11, RHEL/AlmaLinux/Rocky 9 and older, and Alpine Linux (no glibc). The command-line program works there.

Details and how to check your computer: [System requirements](USER_GUIDE.md#system-requirements) in the user guide.

## Quick start

1. Download the file and (optionally) rename it to `artcraft-downloader`.
2. Make it runnable once: `chmod +x artcraft-downloader`.
3. In a terminal, in the folder where you want your collection, run it:

   ```
   ./artcraft-downloader --list                 # see the app names
   ./artcraft-downloader --apps photocraft      # download one app
   ./artcraft-downloader                        # download everything (well over 17 GB)
   ```

Prefer a window? Download `artcraft-downloader-gui-linux-x86_64` into the same folder, `chmod +x` it, and run `./artcraft-downloader-gui-linux-x86_64`. The **[GUI guide](GUI_GUIDE.md)** shows how to use it.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/gui-ready-dark.png">
  <img src="images/gui-ready-light.png" alt="The ArtCraft-Downloader GUI: a list of the Craft apps to tick, each with a version field, a Start button, and the matching terminal command." width="720">
</picture>

## Common commands

```
artcraft-downloader                                         # latest of all apps
artcraft-downloader --apps photocraft,figcraft              # only these apps
artcraft-downloader --os windows --arch x64                 # only 64-bit Windows files
artcraft-downloader --format deb --arch x64                 # only the 64-bit .deb packages
artcraft-downloader --native                                # only what fits this computer
artcraft-downloader --target linux/arm64/pacman,windows/x64/msi --extras   # exact combinations, with signatures
artcraft-downloader --versions photocraft                   # which versions exist
artcraft-downloader --versions photocraft --pre-releases    # including release candidates (R) and nightlies (N)
artcraft-downloader -a photocraft -r 0.8.2                  # a specific older version
artcraft-downloader -a pdfcraft=0.7.1 -a deckcraft=0.6.1    # different versions per app
artcraft-downloader --dest /mnt/storage/artcraft            # choose where files go
artcraft-downloader --verify                                # re-check files against checksums
artcraft-downloader --help                                  # every option
```

## Documentation

- **[User guide](USER_GUIDE.md)**: installation on each system, every option, recipes, scheduling, troubleshooting, limitations, FAQ
- **[GUI guide](GUI_GUIDE.md)**: the optional desktop window, every part of it with screenshots
- **[Changelog](CHANGELOG.md)**: what changed in each version
- **[License](LICENSE.txt)** (free to use, not for sale, credit the author if you include it in your own work), **[copyright and notices](COPYRIGHT.md)**, and **[third-party licenses](THIRD_PARTY_LICENSES.txt)**

## About this repository

This repository publishes the compiled programs (in [Releases](https://github.com/DoggByte/artcraft-downloader/releases)) and their documentation. The source code is not published here. To report a problem or suggest a feature, open an issue on this repository and include the output of `artcraft-downloader --version` (and `artcraft-downloader-gui-linux-x86_64 --version` for the GUI), your operating system, and the command you ran.

## Privacy

ArtCraft-Downloader collects nothing. It has **no analytics, telemetry, crash reporting or tracking**, needs **no account**, and the command-line program keeps **no settings, cache or log files**. The GUI remembers your choices in one settings file on your computer (`~/.local/share/artcraft-downloader/`), which is never sent anywhere; it makes no network connections itself, it only runs the command-line program. It connects only to `github.com`, to read the public release pages and download the files, just as a web browser would; it never contacts DoggByte and does not check for updates of itself. Like any download, GitHub can see your IP address, the files you request, and a user-agent label with this program's name and version. The details, including what `--native` looks at on your computer, are in the [user guide](USER_GUIDE.md#16-privacy). The apps you download are separate programs with their own privacy practices.

## License

ArtCraft-Downloader (both the command-line program and the GUI) is **free to use** for any purpose, including commercial and business use, and you may share unmodified copies for free. You **may not sell or resell it**, or put it behind a paywall. If you include it in your own product, package or documentation that you share with others, **credit the author** ("Includes ArtCraft-Downloader by DoggByte (https://doggbyte.com)"). It comes with **no warranty**, and the author is not liable for any damage. The full, binding terms are in [`LICENSE.txt`](LICENSE.txt).

## Notice

ArtCraft-Downloader is an independent tool by DoggByte. It is not affiliated with, or endorsed by, storytold or the ArtCraft apps. It downloads files that storytold publishes publicly on GitHub; those files remain subject to their own terms.

Copyright © 2026 DoggByte. Free to use, not for sale; see the [license](LICENSE.txt) and [COPYRIGHT.md](COPYRIGHT.md).
