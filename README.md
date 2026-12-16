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
- Portable: nothing is installed, and none of the program files writes anything on your computer except the downloads in the folder you choose; to remove it, delete the file
- An optional GUI: tick the apps, pick the files in a grid per platform, and watch the progress; it shows the exact command it runs, so you can repeat it in a terminal
- Or both in one file: the GUI+CLI file opens the window, and works as the command-line program when you put `cli` first
- Script-friendly exit codes for scheduled updates
- No analytics, telemetry or tracking, and no connection to anything but `github.com` (see [Privacy](#privacy))
- Free to use, including at work (see [License](#license))

## Download

From the **[latest release](https://github.com/DoggByte/artcraft-downloader/releases/latest)** (Linux on Intel/AMD PCs, 64-bit and 32-bit). Pick the files for your system: `uname -m` prints `x86_64` on 64-bit Linux, and `i686` or `i386` on 32-bit Linux.

| File | What it is |
|---|---|
| `artcraft-downloader-linux-x64-64bit` | The command-line program for **64-bit** Linux. A single static program with no other software required; runs on any 64-bit Intel/AMD Linux distribution. |
| `artcraft-downloader-linux-x86-32bit` | The command-line program for **32-bit** Linux. The same program, for any 32-bit Intel/AMD Linux distribution. |
| `artcraft-downloader-gui-linux-x64-64bit` | The optional GUI for **64-bit** Linux. Put it in the same folder as the command-line program, which it runs for you. Needs only a Linux desktop from 2017 or later (see below). How to use it: [GUI guide](GUI_GUIDE.md). |
| `artcraft-downloader-gui-linux-x86-32bit` | The optional GUI for **32-bit** Linux, next to the 32-bit command-line program. Same requirements. |
| `artcraft-downloader-gui-cli-linux-x64-64bit` | The GUI and the command-line program **in one file**, for **64-bit** Linux: nothing else to download. Run it for the window, or with `cli` first as the command-line program (`./artcraft-downloader-gui-cli-linux-x64-64bit cli --apps photocraft`). Same requirements as the GUI, also when used as the command-line program. |
| `artcraft-downloader-gui-cli-linux-x86-32bit` | The same for **32-bit** Linux. |

Compare your downloads with `SHA256SUMS.txt` from the same release if you want to verify them. Versions 0.3.0 and earlier also had builds for Windows, macOS and Linux on ARM; these are no longer made, and those versions are no longer available for download. Versions 0.5.0 and 0.5.1 had only the 64-bit programs, named `artcraft-downloader-linux-x86_64` and `artcraft-downloader-gui-linux-x86_64`.

### System requirements

- **Command-line program:** any Linux distribution on an Intel/AMD PC: the 64-bit file on 64-bit Linux (`uname -m` prints `x86_64`), the 32-bit file on 32-bit Linux (`i686` or `i386`; the CPU needs SSE2, which every Pentium 4, Pentium M, Athlon 64 and newer has). Nothing else to install, and no desktop needed: it also runs over SSH, on servers and in scheduled jobs.
- **GUI:** a Linux desktop (X11 or Wayland) from 2017 or later; nothing to install, it uses what every desktop already has. 64-bit: Ubuntu 18.04+ and the distributions based on it (Linux Mint 19+, Pop!_OS 18.04+, Zorin OS 15+, elementary OS 5+), Debian 9+, Red Hat Enterprise Linux, AlmaLinux and Rocky Linux 8+, current Fedora, and current Arch Linux, Manjaro, EndeavourOS and openSUSE Tumbleweed. 32-bit: Ubuntu 18.04, Debian 9 to 12, and the 32-bit distributions based on them (for example MX Linux 17 to 23, antiX 17 to 23).
- **GUI+CLI file:** as the GUI: its window needs the same desktop. Used as the command-line program (`cli` first) it needs no desktop, so it also runs over SSH and on servers, but only on Linux with glibc 2.17 or newer (practically every distribution since 2014, not Alpine Linux).
- **Too old for the GUI:** Ubuntu 16.04, Debian 8, Red Hat Enterprise Linux and CentOS 7 and older, and Alpine Linux (no glibc). The command-line program works there.

Details and how to check your computer: [System requirements](USER_GUIDE.md#system-requirements) in the user guide.

## Quick start

1. Download the command-line program for your system (`artcraft-downloader-linux-x64-64bit` or `artcraft-downloader-linux-x86-32bit`) and (optionally) rename it to `artcraft-downloader`.
2. Make it runnable once: `chmod +x artcraft-downloader`.
3. In a terminal, in the folder where you want your collection, run it:

   ```
   ./artcraft-downloader --list                 # see the app names
   ./artcraft-downloader --apps photocraft      # download one app
   ./artcraft-downloader                        # download everything (well over 17 GB)
   ```

Prefer a window? Download the GUI for your system into the same folder (`artcraft-downloader-gui-linux-x64-64bit`, or `artcraft-downloader-gui-linux-x86-32bit` on 32-bit Linux), `chmod +x` it, and run it, for example `./artcraft-downloader-gui-linux-x64-64bit`. Or take only the GUI+CLI file (`artcraft-downloader-gui-cli-linux-x64-64bit` or `-x86-32bit`), which has the command-line program built in. The **[GUI guide](GUI_GUIDE.md)** shows how to use it.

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

This repository publishes the compiled programs (in [Releases](https://github.com/DoggByte/artcraft-downloader/releases)) and their documentation. The source code is not published here. To report a problem or suggest a feature, open an issue on this repository and include the output of `artcraft-downloader --version` (and the GUI's `--version`, for example `artcraft-downloader-gui-linux-x64-64bit --version`, for the GUI), your operating system, and the command you ran.

## Privacy

ArtCraft-Downloader collects nothing. It has **no analytics, telemetry, crash reporting or tracking**, needs **no account**, and no program file keeps **settings, cache or log files**: the GUI starts with an empty form each time and writes nothing to your computer. The GUI makes no network connections itself, it only runs the command-line program (the GUI+CLI file runs its own built-in one). It connects only to `github.com`, to read the public release pages and download the files, just as a web browser would; it never contacts DoggByte and does not check for updates of itself. Like any download, GitHub can see your IP address, the files you request, and a user-agent label with this program's name and version. The details, including what `--native` looks at on your computer, are in the [user guide](USER_GUIDE.md#16-privacy). The apps you download are separate programs with their own privacy practices.

## License

ArtCraft-Downloader (the command-line program and the GUI, separately or in one file) is **free to use** for any purpose, including commercial and business use, and you may share unmodified copies for free. You **may not sell or resell it**, or put it behind a paywall. If you include it in your own product, package or documentation that you share with others, **credit the author** ("Includes ArtCraft-Downloader by DoggByte (https://doggbyte.com)"). It comes with **no warranty**, and the author is not liable for any damage. The full, binding terms are in [`LICENSE.txt`](LICENSE.txt).

## Notice

ArtCraft-Downloader is an independent tool by DoggByte. It is not affiliated with, or endorsed by, storytold or the ArtCraft apps. It downloads files that storytold publishes publicly on GitHub; those files remain subject to their own terms.

Copyright © 2026 DoggByte. Free to use, not for sale; see the [license](LICENSE.txt) and [COPYRIGHT.md](COPYRIGHT.md).
