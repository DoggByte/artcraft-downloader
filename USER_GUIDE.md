# ArtCraft-Downloader User Guide

Version 0.5.1 · Copyright © 2026 [DoggByte](https://doggbyte.com) · [License](LICENSE.txt) · [Changelog](CHANGELOG.md) · [Copyright and notices](COPYRIGHT.md)

---

## Contents

1. [What it does](#1-what-it-does)
2. [Getting started in five minutes](#2-getting-started-in-five-minutes)
3. [Installing](#3-installing)
   - [System requirements](#system-requirements)
4. [How the downloads are organized](#4-how-the-downloads-are-organized)
5. [Command reference](#5-command-reference)
6. [Choosing what to download](#6-choosing-what-to-download)
7. [Recipes](#7-recipes)
8. [Keeping your collection up to date](#8-keeping-your-collection-up-to-date)
9. [Reading the output](#9-reading-the-output)
10. [Checking file integrity](#10-checking-file-integrity)
11. [Troubleshooting](#11-troubleshooting)
12. [Limitations](#12-limitations)
13. [Frequently asked questions](#13-frequently-asked-questions)
14. [Uninstalling](#14-uninstalling)
15. [Getting help](#15-getting-help)
16. [Privacy](#16-privacy)
17. [License](#17-license)

---

## 1. What it does

ArtCraft-Downloader is a small command-line program, with an optional desktop window (the GUI, [section 3.6](#36-the-gui-optional) and the [GUI guide](GUI_GUIDE.md)), that downloads the installers and archives of the **Craft apps** published by storytold on GitHub, and files them into a tidy folder tree: one folder per operating system, then one per app, then one per version.

The 18 supported apps (the 17 Craft apps and the ArtCraft Launcher, which is released from storytold's `craft-launcher` repository; its name works as `artcraft-launcher` or `craft-launcher`):

| App | App | App |
|---|---|---|
| PhotoCraft | DesignCraft | WordCraft |
| VectorCraft | FigCraft | DeckCraft |
| FilmCraft | TextureCraft | CADCraft |
| LightCraft | MaterialCraft | GridCraft |
| PdfCraft | SoundCraft | Craft-Anything |
| EffectCraft | AniCraft | ArtCraft-Launcher |

App names ignore capitals, hyphens and spaces, so `Craft-Anything` can also be written `craft-anything`, `craftanything` or `"Craft Anything"` (with quotes in a terminal).

What you get:

- **One command to fetch everything**, or just the apps, versions, operating systems and CPU types you choose.
- **Safe to run again and again.** Anything you already have is skipped; only new releases are downloaded.
- **Resumable.** If your connection drops, run it again and it continues where it stopped.
- **Verified.** New downloads are checked against the checksums published with each release.
- **A single file.** No installer, no Python, no other software needed.
- **A window if you prefer.** The optional GUI lets you tick the apps and the files you want and watch the progress, and shows the exact command it runs ([section 3.6](#36-the-gui-optional), [GUI guide](GUI_GUIDE.md)).
- **Private.** No analytics, telemetry or tracking, no accounts, and no connection to anything but `github.com` ([section 16](#16-privacy)).
- **Free.** Free to use for any purpose, including at work (see [section 17](#17-license)). It is not for sale.

What it does *not* do: it does not install the apps for you, it does not modify your system, and it does not delete anything. It only creates folders and downloads files into the folder you point it at. (The GUI also saves your choices in one settings folder, `~/.local/share/artcraft-downloader/`; see [3.6](#36-the-gui-optional).)

> **Independent tool.** ArtCraft-Downloader is made by DoggByte and is not affiliated with storytold or the ArtCraft apps. It downloads files that storytold publishes publicly on GitHub; those files remain subject to their own terms. See [COPYRIGHT.md](COPYRIGHT.md).

---

## 2. Getting started in five minutes

1. **Download the program** (`artcraft-downloader-linux-x86_64`) from the [Releases page](https://github.com/DoggByte/artcraft-downloader/releases/latest) and make it runnable ([section 3](#3-installing)).
2. **Open a terminal** in a folder where you want the downloads to go, and make sure you have free disk space (the full set of all 18 apps is well over **17 GB**).
3. **Run it.** For example, to download only PhotoCraft:

   ```
   artcraft-downloader --apps photocraft
   ```

   You will usually type `./artcraft-downloader`; [section 3](#3-installing) explains why.

4. **Wait for it to finish.** You will see lines like:

   ```
   [PhotoCraft] v0.9.0: 26 assets
   [PhotoCraft] downloading SHA256SUMS.txt
   [PhotoCraft] downloading photocraft-0.9.0-freebsd-x86_64.tar.gz
   ...
   [PhotoCraft] done: 0 failed downloads, 0 checksum problems
   ```

5. **Look in the folder.** You now have `Windows/PhotoCraft/0.9.0/`, `Linux/PhotoCraft/0.9.0/`, and so on, filled with the release files.

To download all 18 apps, run it with no options:

```
artcraft-downloader
```

To see every option: `artcraft-downloader --help`.

---

## 3. Installing

There is nothing to install. ArtCraft-Downloader is one file. You just download it, make it runnable, and run it. The optional GUI is a second file that you put next to it ([3.6](#36-the-gui-optional)).

ArtCraft-Downloader runs on Linux on a 64-bit Intel/AMD computer; the command-line program on any distribution, the GUI on most current ones (see the requirements below). Versions up to 0.3.0 also included programs for Windows, macOS and Linux on ARM; these are no longer made, and those versions are no longer available for download. (The program can still *download* the Craft apps for every platform, see [section 6.3](#63-platforms-----os).)

### System requirements

| | Command-line program | GUI (optional) |
|---|---|---|
| Computer | 64-bit Intel/AMD PC (`x86_64`) | 64-bit Intel/AMD PC (`x86_64`) |
| Linux distribution | **Any.** It is a single static program that brings everything it needs, including the certificates for secure connections, so nothing else has to be installed. It needs Linux kernel 3.2 or newer, which every distribution of the last ten years has. | One with **glibc 2.35 or newer**: see the list below. |
| Desktop | Not needed. It runs in a terminal, over SSH, on servers and in scheduled jobs. | A graphical desktop (X11 or Wayland) with working OpenGL graphics, as every normal desktop installation has. |
| Also needed | Internet access to `github.com` (HTTPS), and disk space for the downloads (the full set is well over 17 GB). | The command-line program, in the same folder ([3.6](#36-the-gui-optional)). |

**Distributions the GUI runs on** (glibc 2.35 or newer):

- Ubuntu 22.04 or newer, and the distributions based on it: the Ubuntu flavors (Kubuntu, Xubuntu and the others) 22.04 or newer, Linux Mint 21 or newer, Pop!_OS 22.04 or newer, Zorin OS 17 or newer, elementary OS 7 or newer
- Debian 12 or newer, and LMDE 6 or newer
- Fedora 36 or newer
- Red Hat Enterprise Linux, AlmaLinux and Rocky Linux 10 or newer
- Rolling distributions that are kept up to date: Arch Linux, Manjaro, EndeavourOS, openSUSE Tumbleweed

**Too old for the GUI:** Ubuntu 20.04 and older, Linux Mint 20 and older, Debian 11 and older, Red Hat Enterprise Linux, AlmaLinux and Rocky Linux 9 and older (glibc 2.34), and distributions without glibc, such as Alpine Linux. The command-line program works on all of them.

**Check your computer**

```
uname -m                          # must print x86_64 (both programs)
ldd --version | head -1           # the last number is the glibc version: 2.35 or higher for the GUI
grep PRETTY_NAME /etc/os-release  # your distribution and its version
```

For example, `ldd (GNU libc) 2.35` or `ldd (Ubuntu GLIBC 2.35-0ubuntu3) 2.35` means glibc 2.35. If the line says `musl libc` instead, your distribution has no glibc (Alpine Linux, for example): use the command-line program.

### 3.1 Which file do I need?

Every release on the [Releases page](https://github.com/DoggByte/artcraft-downloader/releases) contains these files:

| File | Use it on |
|---|---|
| `artcraft-downloader-linux-x86_64` | The command-line program, for any Linux distribution on an Intel/AMD 64-bit PC. This is the one you need. |
| `artcraft-downloader-gui-linux-x86_64` | The optional GUI (a desktop window), for the same computers with a Linux desktop and glibc 2.35 or newer (see [System requirements](#system-requirements)). It needs the command-line program too. |
| `SHA256SUMS.txt` | The checksums of both programs (see [3.4](#34-optional-verify-your-download)) |
| `LICENSE.txt` | The license ([section 17](#17-license)) |

Not sure what CPU you have? Run `uname -m`: it must print `x86_64`. There are no builds for ARM (`aarch64`), 32-bit or RISC-V computers.

### 3.2 Give it a simple name (recommended)

The examples in this guide use the short name `artcraft-downloader`. After downloading, rename the file to that. Keep the long name if you prefer; just use it wherever the guide says `artcraft-downloader`.

### 3.3 Make it runnable

```
cd ~/Downloads
mv artcraft-downloader-linux-x86_64 artcraft-downloader
chmod +x artcraft-downloader          # makes the file runnable (needed once)
./artcraft-downloader --version
```

> **Why `./`?** Your shell only runs programs it finds in your `PATH`. The current folder is not in it, so you must say where the file is: `./` means "in this folder". If you forget it you get `command not found`.

To run it from anywhere without `./`, put it in a folder that is on your `PATH`:

```
mkdir -p ~/.local/bin
mv artcraft-downloader ~/.local/bin/
artcraft-downloader --version         # now works from any folder
```

(On most distributions `~/.local/bin` is already on your `PATH` after you log in again. If not, add `export PATH="$HOME/.local/bin:$PATH"` to `~/.bashrc`.)

### 3.4 (Optional) Verify your download

The release includes `SHA256SUMS.txt`. To make sure your copy is exactly what was published, compare its SHA-256 fingerprint with the one in that file.

```
sha256sum -c SHA256SUMS.txt      # in the download folder, before renaming the file
```

It prints `artcraft-downloader-linux-x86_64: OK` (and the same for the GUI) when the files are intact. If you downloaded only one of the two programs, add `--ignore-missing` so the other one is not reported as missing. You can also run `sha256sum artcraft-downloader-linux-x86_64` and compare the long hexadecimal string with the line in `SHA256SUMS.txt`. Do this *before* renaming the file.

### 3.5 Where should I run it from?

The program writes into the **current folder** by default: it creates `Windows`, `Linux`, `macOS`, `FreeBSD` and `Cross-Platform` there. Either `cd` to the folder where you want your collection, or point it somewhere with `--dest`:

```
artcraft-downloader --dest /mnt/storage/artcraft
```

Choose a drive with enough room: the full set is well over 17 GB, and every new version adds more.

### 3.6 The GUI (optional)

The GUI is a desktop window for ArtCraft-Downloader. It does not download anything itself: it builds the command line from what you tick, runs the command-line program, and shows its progress. The exact command is always shown and can be copied, so anything you do in the window can be repeated in a terminal or a scheduled job ([section 8](#8-keeping-your-collection-up-to-date)).

**What it needs**

- A Linux desktop (X11 or Wayland) on a 64-bit Intel/AMD PC, with glibc 2.35 or newer: Ubuntu 22.04, Debian 12, Fedora 36, Linux Mint 21 or any later version. The full list of distributions, and how to check yours, is in [System requirements](#system-requirements).
- The command-line program. The GUI looks for it next to itself (as `artcraft-downloader` or `artcraft-downloader-linux-x86_64`) and then on your `PATH`, so the simplest is to keep both files in the same folder.
- For the *Browse…* buttons: the desktop's file dialog service (`xdg-desktop-portal`), which normal desktops already have. Without it, type the path into the field instead.

**Start it**

```
cd ~/Downloads
chmod +x artcraft-downloader-linux-x86_64 artcraft-downloader-gui-linux-x86_64
./artcraft-downloader-gui-linux-x86_64
```

(You can rename the command-line program to `artcraft-downloader` as in [3.2](#32-give-it-a-simple-name-recommended); the GUI still finds it.) `./artcraft-downloader-gui-linux-x86_64 --version` prints the GUI's version without opening the window.

**How to use it**

The **[GUI guide](GUI_GUIDE.md)** explains every part of the window, with pictures: choosing apps and versions, the *Which files* grids, the folder, *Start* and *Stop*, the progress table and its statuses, the log, the light and dark look, and what to do when something goes wrong.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/gui-ready-dark.png">
  <img src="images/gui-ready-light.png" alt="The GUI window with three apps ticked and the matching terminal command shown under the Start button." width="640">
</picture>

**What it remembers**

Your ticks, versions, folders, the light or dark look and the window size are saved when you close the GUI, in `~/.local/share/artcraft-downloader/`, and loaded the next time. That folder is the only thing the GUI writes besides the downloads; delete it to start fresh ([section 14](#14-uninstalling)).

---

## 4. How the downloads are organized

Everything is filed as:

```
<OS folder>/<App>/<version>/<release files>
```

Linux files go one level deeper, into a folder per installer type: `deb`, `rpm`, `AppImage`, `Flatpak`, `Arch` (the `.pkg.tar.zst` packages), `Snap`, `tar` and `CLI`. A signature (`.asc`, `.sig`) goes into the same folder as the file it signs, and the AppImage update files (`.zsync`) go with the AppImages. Linux files that have no installer type (OCI manifests) stay in the version folder itself. Linux files downloaded by version 0.3.0 or earlier straight into the version folder are moved into their type folder on the next run, not downloaded again.

For example, after downloading PhotoCraft 0.9.0:

```
Windows/
  PhotoCraft/
    0.9.0/
      photocraft-0.9.0-windows-x64.msi
      photocraft-0.9.0-windows-x64-portable.zip
      photocraft-0.9.0-windows-arm64.msi
      ...
Linux/
  PhotoCraft/
    0.9.0/
      AppImage/
        photocraft-0.9.0-linux-x86_64.AppImage
      deb/
        photocraft-0.9.0-linux-x86_64.deb
      rpm/
        photocraft-0.9.0-linux-aarch64.rpm
      ...
macOS/
  PhotoCraft/
    0.9.0/
      photocraft-0.9.0-macos-universal.dmg
      photocraft-cli-0.9.0-macos-universal.zip
FreeBSD/
  PhotoCraft/
    0.9.0/
      photocraft-0.9.0-freebsd-x86_64.tar.gz
Cross-Platform/
  PhotoCraft/
    0.9.0/
      photocraft-web-0.9.0.zip
      SHA256SUMS.txt
```

### What goes in each OS folder

| Folder | What is in it |
|---|---|
| `Windows` | `.msi` installers and portable `.zip` builds (x64, x86, arm64) |
| `Linux` | `.AppImage` (with a `.zsync` update file), `.deb`, `.rpm`, `.flatpak` and `.tar.gz` for x86_64 and aarch64, plus `.tar.gz`/`.deb`/`.rpm` for riscv64 |
| `macOS` | the universal `.dmg` installer, and a command-line `.zip` |
| `FreeBSD` | a `.tar.gz` for x86_64 |
| `Cross-Platform` | the web build (`.zip`) and the release's `SHA256SUMS.txt` |

The exact set varies a little between apps (some apps have an extra server package, some lack a RISC-V `.deb` or `.rpm`). The program simply downloads whatever the release contains.

### Good to know

- **Version folders sit side by side.** When a new version comes out, it gets its own folder (`0.10.0` next to `0.9.0`). Old versions are never touched or deleted by this program.
- **The version has no leading `v`.** The GitHub release `v0.9.0` is stored as `0.9.0`.
- **The checksum file lives in `Cross-Platform`**, even though it describes files that are stored in the other folders.
- **Folder names are fixed.** `Windows`, `Linux`, `macOS`, `FreeBSD`, `Cross-Platform` and the app names always use this exact capitalization. On Linux (case-sensitive file systems) a differently spelled folder such as `windows` would be treated as a different folder.
- **The program creates all folders itself**, as it needs them. You can start in an empty folder.

---

## 5. Command reference

```
artcraft-downloader [options] [App ...]
```

With no options, it downloads the **latest release of all 18 apps**, for **every platform and architecture**, into the **current folder**.

### Options

| Option | What it does |
|---|---|
| `-a`, `--apps LIST` | Download only these apps. A comma-separated list; can be repeated. Names are not case-sensitive. `--apps=photocraft` also works. |
| `App ...` | App names written without an option do the same as `--apps`: `artcraft-downloader photocraft figcraft`. |
| `-r`, `--release VERSION` | Download this version instead of the latest, for example `0.8.2` or `v0.8.2`, or a release candidate or nightly build such as `0.24.6-nightly.20261215.49467935417.1.gf488dbacd4bb`. Needs `--apps`. A version can also be set per app as `App=VERSION`. |
| `-o`, `--os LIST` | Download only the files for these platforms: `windows`, `linux`, `macos`, `freebsd`, `cross-platform`. Alias: `--platform`. |
| `--arch LIST` | Download only the files for these CPU types: `x64`, `arm64`, `x86`, `riscv64`, `universal`. Alias: `--architecture`. |
| `--format LIST` | Download only these installer types: `deb`, `rpm`, `appimage`, `flatpak`, `pacman`, `snap`, `msi`, `exe`, `portable`, `dmg`, `pkg`, `tar`, `web`, `cli`. Alias: `--type`. |
| `--native` | Download only what fits the computer you run it on: its platform, CPU type and installer type ([6.6](#66-this-computer-----native)). |
| `--target LIST` | Download exactly these combinations of platform, CPU type and installer type, such as `linux/arm64/pacman,windows/x64/msi` ([6.8](#68-exact-combinations-----target)). Not combined with `--os`, `--arch`, `--format` or `--native`. |
| `--extras` | With `--format` or `--target`: also download the signatures of the chosen files, the release's signing key and other extras ([6.9](#69-signatures-and-extras-----extras)). |
| `--print-native` | Print the `--target` that fits this computer, for example `linux/x64/deb`, and exit. |
| `--dest DIR` | The folder to write into (default: the current folder). It is created if it does not exist. |
| `--verify` | Re-check every selected file against the release's checksums, even if nothing new was downloaded. |
| `--list` | Print the 18 app names and exit. |
| `--versions LIST` | Print the stable releases of these apps, newest first, and exit (nothing is downloaded). These are versions `--release` accepts ([6.2](#62-versions-----release)). |
| `--pre-releases` | With `--versions`: also list release candidates and nightly builds, each line marked `S` (stable), `R` (release candidate) or `N` (nightly). |
| `--limit N` | With `--versions`: list only the newest N versions. Quicker, because fewer pages are read from GitHub. |
| `-V`, `--version` | Print the program version and copyright, then exit. |
| `-h`, `--help` | Print a summary of the options, then exit. |

Options that take a value accept either a space or an equals sign: `--dest D:\Archive` and `--dest=D:\Archive` are the same. Short options (`-a`, `-r`, `-o`) need a space.

### Lists

`--apps`, `--os`, `--arch`, `--format` and `--target` accept several values separated by commas, and you can also repeat the option:

```
--apps photocraft,figcraft
--apps photocraft --apps figcraft
```

Spaces after the commas are fine if you put the whole list in quotes (`--apps "photocraft, figcraft"`). Naming something twice is harmless. The word `all` for `--os`, `--arch` or `--format` means "no filter".

### Platform names

| You type | Meaning |
|---|---|
| `windows` (or `win`) | files in the `Windows` folder |
| `linux` | files in the `Linux` folder |
| `macos` (or `mac`, `osx`, `darwin`) | files in the `macOS` folder |
| `freebsd` (or `bsd`) | files in the `FreeBSD` folder |
| `cross-platform` (or `cross`, `web`) | the web build and checksum file in `Cross-Platform` |

### Architecture names

| You type | Meaning |
|---|---|
| `x64` (or `x86_64`, `amd64`) | 64-bit Intel/AMD |
| `arm64` (or `aarch64`) | 64-bit ARM (Apple Silicon, Raspberry Pi, Windows on ARM) |
| `x86` (or `i386`, `i686`, `32bit`) | 32-bit Intel/AMD (Windows only) |
| `riscv64` (or `riscv`) | 64-bit RISC-V (Linux only) |
| `universal` | the macOS universal build |

### Installer type names

| You type | Meaning |
|---|---|
| `deb` (or `debian`) | Debian, Ubuntu and similar: `.deb` packages |
| `rpm` | Fedora, openSUSE and similar: `.rpm` packages |
| `appimage` | Linux AppImages (and their `.zsync` update files) |
| `flatpak`, `snap` | Flatpak and Snap packages |
| `pacman` (or `arch`, `archlinux`, `zst`) | Arch Linux, Manjaro and similar: `.pkg.tar.zst` packages |
| `msi`, `exe` | Windows installers |
| `portable` (or `zip`) | The portable Windows `.zip` builds, and the `.zip` archives of nightly builds |
| `dmg`, `pkg` | macOS disk images and installer packages |
| `tar` (or `tarball`, `tar.gz`, `tgz`) | Linux and FreeBSD `.tar.gz` archives |
| `web` | The web build |
| `cli` | The macOS command-line zip |

### Exit codes

| Code | Meaning |
|---|---|
| `0` | Everything succeeded (including "nothing to do"). |
| `1` | At least one download failed, a checksum did not match, or a release/version could not be found. |
| `2` | The command line was wrong (unknown option, app, platform, architecture or installer type, a missing value, or `--release` without `--apps`). Nothing was downloaded. |

---

## 6. Choosing what to download

You can combine any of the switches; each one narrows the result further.

### 6.1 Apps - `--apps`

```
artcraft-downloader --apps photocraft
artcraft-downloader -a photocraft,figcraft,gridcraft
artcraft-downloader photocraft figcraft          # same as above, without the option name
```

Run `artcraft-downloader --list` to see the exact names. An unknown name is rejected before anything is downloaded.

### 6.2 Versions - `--release`

By default you get the **latest stable** release: the one GitHub marks as the latest, which is never a release candidate or nightly build. (Should GitHub ever mark one of those as the latest, the program takes the newest stable release instead.) To get a specific version instead:

```
artcraft-downloader --apps photocraft --release 0.8.2
artcraft-downloader -a photocraft -r v0.8.2           # the leading v is optional
```

`--release` always needs `--apps`, because version numbers differ from app to app (PhotoCraft is at 0.9.0 while FigCraft is at 0.6.0). For different versions of several apps, write the version after the name:

```
artcraft-downloader -a pdfcraft=0.7.1 -a deckcraft=0.6.1
artcraft-downloader -a pdfcraft=0.7.1,photocraft          # photocraft = latest
```

To see which versions exist, use `--versions` (nothing is downloaded):

```
artcraft-downloader --versions soundcraft              # one version per line, newest first
artcraft-downloader --versions photocraft,figcraft     # one line per app
```

It lists the stable releases only. Add `--pre-releases` to also see release candidates and nightly builds, each marked with a letter, and `--limit` to see only the newest few:

```
artcraft-downloader --versions photocraft --pre-releases --limit 4
N 0.24.6-nightly.20261215.49467935417.1.gf488dbacd4bb
S 0.24.6
S 0.24.5
N 0.24.4-nightly.20261210.48476547521.1.g08e3be08bbe5
```

`S` is a stable release, `R` a release candidate (a test version of the next release, such as `0.1.1-rc.5`) and `N` a nightly build (built every night from the newest code, not tested like a release; may be unstable). If you ask `--release` for a version that does not exist, the program stops and lists every release tag of that app, pre-releases included:

```
[SoundCraft] ERROR release '9.9.9' not found. Available: v0.7.0, v0.6.1, v0.5.0, v0.4.0, v0.3.0
```

Release candidates and nightly builds download like any other version: give the version exactly as `--versions --pre-releases` prints it, for example `--release 0.1.1-rc.5` or `-a photocraft=0.24.6-nightly.20261215.49467935417.1.gf488dbacd4bb`. They get their own version folder with that name. Nightly builds have no web build, and their Windows and macOS builds are `.zip` archives (`--format portable`). "Latest" never picks a release candidate or a nightly build.

### 6.3 Platforms - `--os`

```
artcraft-downloader --os windows
artcraft-downloader --os linux,macos
```

Only the folders you choose are created. The release's `SHA256SUMS.txt` is always downloaded too (it is tiny) so your files can be verified, which means a `Cross-Platform/<App>/<version>/` folder holding just that file will also appear.

### 6.4 CPU architecture - `--arch`

```
artcraft-downloader --arch x64
artcraft-downloader --arch arm64
```

Things to know:

- `x64` means 64-bit only. 32-bit Windows files are `x86` and are *not* included by `x64`; ask for them explicitly (`--arch x64,x86`).
- macOS *universal* files run on both Intel and Apple Silicon, so they are kept whether you ask for `x64`, `arm64` or `universal`.
- Files that mention no CPU type at all, namely the web build in `Cross-Platform`, are *not* removed by `--arch`. To leave them out as well, add `--os windows,linux,macos` (or whichever platforms you want).
- If a release has nothing that matches (for example `--os freebsd --arch arm64`), that app is reported and skipped; it is not an error.

### 6.5 Installer types - `--format`

```
artcraft-downloader --format deb
artcraft-downloader --format deb --arch x64
artcraft-downloader --format rpm,appimage
```

Use this when you only want one kind of installer, for example the `.deb` packages for a Debian or Ubuntu computer. The first line fetches the Debian packages of every app, for every CPU type; the second only the 64-bit Intel/AMD ones.

Things to know:

- Files of any other type are skipped, including signatures (`.asc`, `.sig`) and files whose type the program does not recognise; add `--extras` to get the signatures and extras of the chosen files ([6.9](#69-signatures-and-extras-----extras)). `SHA256SUMS.txt` is always fetched so the downloads can be verified.
- `--format` looks at the file type only. It does not pick a platform for you, but each type belongs to one platform anyway (`deb` is always Linux, `msi` always Windows).
- An AppImage's `.zsync` update file counts as `appimage`.
- Which types exist depends on the app. If a release has none of the type you asked for, that app is reported and skipped; it is not an error.

### 6.6 This computer - `--native`

```
artcraft-downloader --native
```

Looks at the computer it is running on and downloads only the files that fit it, for every app. The program prints what it chose, for example `native: Linux, x64, deb`.

| Running on | Platform | Installer type |
|---|---|---|
| Debian, Ubuntu, Linux Mint and other Debian-based Linux | `linux` | `deb` |
| Fedora, RHEL, CentOS, openSUSE and similar | `linux` | `rpm` |
| Arch Linux, Manjaro, EndeavourOS and similar | `linux` | `pacman` |
| Any other Linux | `linux` | `appimage` |

The CPU type is the one of the computer (`x64`, since the program runs only on 64-bit Intel/AMD Linux).

Things to know:

- It is a shortcut for typing `--os`, `--arch` and `--format` yourself. Anything you give explicitly wins: `--native --format appimage` downloads AppImages instead of `.deb` files, and `--native --arch all` keeps every CPU type.
- If you name another platform with `--os`, the installer type is not guessed, because it would not fit that platform.
- The Linux type comes from `/etc/os-release`. If that file cannot be read, you get AppImages, which run on any distribution.
- If the program cannot tell what your computer is, it stops with a message and downloads nothing.

### 6.7 Combining them

```
artcraft-downloader --os windows --arch x64
artcraft-downloader -a photocraft -r 0.8.2 --os linux,macos --arch arm64
```

The first line fetches the 64-bit Windows files of the latest release of every app. The second fetches the Linux and macOS files for ARM of PhotoCraft 0.8.2.

You can add more later: running the same command again with another platform adds its files to the same version folder and does not re-download what you already have.

`--os`, `--arch` and `--format` always apply together, to every file: `--os linux,windows --format deb,msi` works because each type belongs to one platform, but "the arm64 `.deb` and the x64 `.msi`" cannot be said this way. Use `--target` for that ([6.8](#68-exact-combinations-----target)).

### 6.8 Exact combinations - `--target`

```
artcraft-downloader --target linux/arm64/pacman,windows/x64/msi
artcraft-downloader --target 'linux/*/deb,macos/universal/dmg,web'
artcraft-downloader --target native,linux/arm64/deb
```

Each target is `platform/architecture/type`, using the names from [section 5](#5-command-reference). A file is downloaded if it matches **any** of the targets. The first line fetches the 64-bit ARM Arch Linux packages and the 64-bit Windows installers; the second the `.deb` packages for every CPU type, the macOS universal disk images and the web build.

Things to know:

- A part can be `*` for "any", and trailing parts can be left out: `linux/x64` is every 64-bit Linux file, `freebsd` every FreeBSD file. Put a list containing `*` in quotes, as above, so your shell does not treat it as a file pattern. A target with no installer type also takes the signatures and other untyped files of its platform.
- `web` is the web build, and `native` is what `--native` would pick for this computer (`--print-native` shows it).
- macOS universal files run on Intel and Apple Silicon, so `macos/arm64/dmg` and `macos/x64/dmg` include them; `macos/universal/dmg` takes only them.
- `--target` cannot be combined with `--os`, `--arch`, `--format` or `--native`; write those choices as targets instead.

### 6.9 Signatures and extras - `--extras`

```
artcraft-downloader --target linux/x64/deb --extras
```

Besides the installers, releases contain signatures (`.asc`, `.sig`), the release's signing key (`release-signing-key.asc`), a signature of the checksum file (`SHA256SUMS.txt.asc`), Windows debug symbols (`-symbols.zip`) and OCI manifests. With no filter at all they are downloaded like everything else. As soon as you choose installer types (`--format` or `--target`), they are skipped unless you add `--extras`, which brings:

- the signature of each chosen file (for example the `.deb.asc` of a chosen `.deb`, but not the `.rpm.asc`);
- the signing key and `SHA256SUMS.txt.asc`;
- the other extras (debug symbols, OCI manifests) with the same platform and CPU type as a chosen file, for example the 64-bit Windows debug symbols when a 64-bit Windows installer is chosen.

---

## 7. Recipes

**Download everything, once**

```
artcraft-downloader --dest /mnt/storage/artcraft
```

**Download the files for a 64-bit Windows PC** (all apps)

```
artcraft-downloader --os windows --arch x64
```

**Download the Linux installers for a Raspberry Pi**

```
artcraft-downloader --os linux --arch arm64
```

**Get an older version of one app**

```
artcraft-downloader --apps photocraft --release 0.8.2
```

**Get several apps at pinned versions**

```
artcraft-downloader -a pdfcraft=0.7.1 -a deckcraft=0.6.1 -a gridcraft=0.6.1
```

**Update my collection** (fetch only releases I do not have yet)

```
artcraft-downloader --dest /mnt/storage/artcraft
```

**Check that nothing in my collection is damaged**

```
artcraft-downloader --verify --dest /mnt/storage/artcraft
```

**See what would be available before committing disk space**

```
artcraft-downloader --versions photocraft
```

Lists the versions you can ask for with `--release`, without downloading anything. Add `--pre-releases` to include release candidates and nightly builds.

**Mirror to an external drive**

```
artcraft-downloader --dest /media/$USER/Backup/artcraft
```

---

## 8. Keeping your collection up to date

Run the same command whenever you like. For each app it asks GitHub for the latest release, and:

- if you already have it, it says `already downloaded, skipped` and moves on (this takes a second or two per app);
- if there is a newer version, it creates a new version folder and downloads the files.

Older versions stay where they are.

### Run it automatically

Always give the scheduled job a full path and an explicit `--dest`, because scheduled tasks do not start in your usual folder.

**cron**: run `crontab -e` and add a line such as this one, which checks every Sunday at 03:00 and keeps a log:

```
0 3 * * 0  /home/me/.local/bin/artcraft-downloader --dest /mnt/storage/artcraft >> /home/me/artcraft-downloader.log 2>&1
```

Use the exit code to detect problems: `0` means all good, anything else means look at the log (see [section 5](#exit-codes)).

---

## 9. Reading the output

Each app prints a short report. Here is what the lines mean.

| Line | Meaning |
|---|---|
| `[App] v0.9.0: 26 assets` | The release found, and how many files it contains. |
| `[App] v0.9.0: 26 assets, 12 for x64` | Same, with how many files match your `--os`/`--arch` filters (and the filters, as in `2 for Windows, arm64`). |
| `[App] downloading <file>` | A file is being downloaded. Large files take a while; there is no progress bar. |
| `[App] moved <file> into deb/` | A Linux file downloaded by an earlier version straight into the version folder was moved into its type folder ([section 4](#4-how-the-downloads-are-organized)). |
| `[App] 0.9.0 already downloaded, skipped` | Everything you asked for is already in place. Nothing was done. |
| `[App] 0.9.0 has no files for the selected platform, architecture and installer type, skipped` | The release exists but contains nothing matching your filters. |
| `[App] done: 0 failed downloads, 0 checksum problems` | The app finished and was checked. This is the "all good" line after a download. |
| `[App] FAILED <file>: <reason>` | A file could not be downloaded even after several attempts. Run the program again. |
| `[App] CHECKSUM PROBLEM <file>` | The file is missing or does not match the published checksum. See [section 10](#10-checking-file-integrity). |
| `[App] no SHA256SUMS.txt, skipped verification` | The release does not include a checksum file, so nothing could be verified. |
| `[App] ERROR <message>` | The app could not be processed (for example the release was not found). The other apps continue. |

If one app fails, the program carries on with the others and exits with code `1` at the end.

---

## 10. Checking file integrity

Every release publishes a `SHA256SUMS.txt` listing the expected fingerprint of each file. ArtCraft-Downloader checks your files against it:

- **automatically**, whenever it downloaded something new for an app, and
- **on demand**, for everything you select, with `--verify`.

```
artcraft-downloader --verify                       # whole collection, latest versions
artcraft-downloader --verify -a photocraft -r 0.8.2
```

`--verify` reads every selected file completely, so it takes a while on a big collection.

If a file is reported as a **CHECKSUM PROBLEM**:

1. Delete that file.
2. Run the same command again. The program notices the file is missing and downloads it fresh.

It does not delete or replace a damaged file by itself. A file that exists is always trusted unless you use `--verify`.

When you used `--os`/`--arch`, only the files you selected are checked; files you chose not to download are not reported as missing.

---

## 11. Troubleshooting

| Problem | Likely cause and fix |
|---|---|
| `command not found` | The current folder is not on your `PATH`. Run it as `./artcraft-downloader`, or move it to a folder on your `PATH` ([3.3](#33-make-it-runnable)). |
| `Permission denied` | The file is not marked runnable: `chmod +x artcraft-downloader`. If it still fails, the file may be on a drive mounted without permission to run programs (a USB stick, or a `noexec` mount). Copy it to your home folder. |
| `cannot execute binary file` / `Exec format error` | The program only runs on 64-bit Intel/AMD Linux. Check with `uname -m`; it must print `x86_64` ([3.1](#31-which-file-do-i-need)). |
| `unknown app 'xyz'` | A typo in an app name. `artcraft-downloader --list` shows the valid names. |
| `unknown platform` / `unknown architecture` / `unknown installer type` | Use one of the names in [section 5](#platform-names). |
| `--release needs --apps` | Version numbers differ per app, so say which app: `-a photocraft -r 0.8.2`. |
| `release '1.2.3' not found. Available: ...` | That version does not exist for that app. Pick one from the list shown. |
| `latest release lookup failed` or `asset listing failed` (mentioning status code 429 or 403) | GitHub is limiting your requests (often after many runs in a short time, or on a shared network). Wait a few minutes and run again. |
| `latest release lookup failed` with a connection error | No internet connection, a firewall, or a proxy. The program connects directly to `github.com` and does not use proxy settings ([12](#12-limitations)). |
| `FAILED <file>` | A network problem or timeout. Run the program again; finished files are kept and the interrupted one resumes. |
| It stops with an error about writing a file | Usually the disk is full or the folder is read-only. Free some space or pick a different `--dest`. |
| `<file>.part` files are left over | A download was interrupted. Run the program again to finish it; the `.part` file is renamed when complete. You can delete leftover `.part` files if you do not want them. |
| `CHECKSUM PROBLEM` | See [section 10](#10-checking-file-integrity). |
| It says `skipped` but I expected a download | You already have that version. To see what is on GitHub, run `artcraft-downloader --versions <app>` ([6.2](#62-versions-----release)). |
| A file I want is missing from the folder | It may be filtered out by `--os`/`--arch`, or the release simply does not contain it. Run once without filters, or look at the release on GitHub. |
| Nothing happens for a long time | Large files (hundreds of MB) take a while and there is no progress bar. Watch the folder: a growing `.part` file means it is working. |

---

## 12. Limitations

Being upfront about what version 0.5.0 does not do:

- **No proxy support.** The program needs a direct connection to `github.com`. Proxy environment variables (`HTTPS_PROXY` and similar) are ignored.
- **One download at a time.** Files are fetched one after another. You can run separate copies for different apps in different terminals if you want parallel downloads, but give each one *different apps* and do not point two copies at the same app and folder at the same time.
- **No free-space check.** The program does not check your disk before downloading. The full set is well over 17 GB.
- **No progress bar.** In a terminal you see a line per file, not a percentage. The GUI shows the size and speed of the file being downloaded, but no total.
- **Fixed list of apps.** Only the 18 apps in [section 1](#1-what-it-does) are supported.
- **Existing files are trusted.** A file that is already in place is not re-downloaded, even if it is damaged, unless you delete it ([section 10](#10-checking-file-integrity)).
- **It does not delete.** Old versions and leftover files are never removed.
- **Linux x86_64 only.** The program itself runs only on 64-bit Intel/AMD Linux (it still downloads the Craft apps for every platform). The GUI also needs a Linux desktop with glibc 2.35 or newer ([System requirements](#system-requirements)); on older systems use the command-line program.
- **No self-update.** To update ArtCraft-Downloader itself, download the new version from the Releases page and replace the file. See the [Changelog](CHANGELOG.md) for what changed.

---

## 13. Frequently asked questions

**Is it really free? Can I use it at work?**
Yes to both. It is free for any purpose, including commercial and business use, and you may share unmodified copies for free. What you may not do is sell it. Section 17 has the details.

**Can I put it in my own tool, installer or documentation?**
Yes, if you credit the author ("Includes ArtCraft-Downloader by DoggByte (https://doggbyte.com)") and do not sell it as a product of its own. Using it only for yourself or inside your own organization needs no credit. See [section 17](#17-license).

**Is this safe to run?**
It only creates folders and files inside the folder you point it at, and downloads from `github.com`. It does not install anything, change your system's settings, or delete files. The GUI additionally saves its own settings in `~/.local/share/artcraft-downloader/`. You can read the checksums of the program itself in the release's `SHA256SUMS.txt`.

**Does it collect any data about me?**
No. There are no analytics, telemetry, accounts or tracking, and it connects only to `github.com`, as a web browser would to download the same files. Section 16 explains exactly what it does and does not do.

**Does it install the apps?**
No. It only downloads their installers and archives. You install them the usual way afterwards (double-click the `.msi`, open the `.dmg`, install the `.deb`, and so on).

**Do I need a GitHub account or a token?**
No. The files are public, and the program does not log in.

**Why are the files not named like the folders?**
The file names are exactly as published by the app's authors. The folders around them are the organization this tool adds.

**Can I move or rename the folders afterwards?**
You can move the whole collection anywhere. If you rename folders (`Windows` → `windows`, or a version folder), the program will not recognize them and will download those files again next time.

**Can I download only one file?**
Not a single file, but you can narrow it to one app, one version, one platform and one CPU type, which in practice is a handful of files, for example `-a photocraft -r 0.9.0 --os windows --arch x64`.

**Why does `--arch x64` still give me a `.zip` from `Cross-Platform`?**
That file (the web build) has no CPU type in its name, so `--arch` cannot judge it. Add `--os windows,linux,macos` to exclude it.

**What does "latest" mean exactly?**
The newest stable release of that app, which is the release GitHub marks as the latest. Release candidates, nightly builds and drafts are never "latest" (if GitHub ever marks one as the latest, the newest stable release is used instead); ask for them by version if you need one.

**Can I run it on a server without a screen?**
Yes. It is a plain command-line program with text output and meaningful exit codes ([section 8](#8-keeping-your-collection-up-to-date)).

**Where do I report a bug or ask for a feature?**
See [section 15](#15-getting-help).

---

## 14. Uninstalling

Delete the `artcraft-downloader` file, and the GUI file if you have it. The command-line program installs nothing and keeps no settings; the GUI keeps its settings in `~/.local/share/artcraft-downloader/`, so delete that folder too. Your downloaded collection is just ordinary files and folders; delete or keep them as you like. If you added the program's folder to your `PATH`, remove that entry too.

---

## 15. Getting help

- **Website:** <https://doggbyte.com>
- **Releases, documentation and issue reports:** <https://github.com/DoggByte/artcraft-downloader>

When reporting a problem, please include the output of `artcraft-downloader --version` (and `artcraft-downloader-gui-linux-x86_64 --version` for a problem with the GUI), your operating system and CPU type, the exact command you ran, and the text of any error lines.

---

## 16. Privacy

ArtCraft-Downloader does not collect or send any information about you or your computer, and the command-line program stores none. The only thing kept on your computer is the GUI's settings file (your ticks, versions, folders and window size), which never leaves it. There is no tracking of any kind.

**What it does not do**

- No analytics, telemetry, usage statistics, crash reports or advertising.
- No accounts, sign-in, registration or license keys.
- No contact with DoggByte or any server other than GitHub. It never connects to `doggbyte.com`, and it does not check for new versions of itself.
- No cookies, tokens or stored identifiers, and no personal information is read or sent. It does not read your environment variables or your files other than the downloads it checks.

**What it does on the network**

It connects only to `github.com`, to read the public releases pages of the apps and to download their files (GitHub may hand the download over to its own file servers). This is the same as opening those pages and clicking the download links in a web browser. Like any program or browser, it therefore reveals to GitHub your IP address, which files you ask for, and a user-agent label naming this program and its version, for example `ArtCraft-Downloader/0.5.0 (+https://doggbyte.com)`. What GitHub does with that is covered by GitHub's own privacy statement.

**What it does on your computer**

- It writes only the files you ask for, into the folders you choose (`<OS>/<App>/<version>/`), plus a temporary `<file>.part` while a download is in progress.
- The command-line program creates no settings file, cache, log, registry entry or hidden file. Its output is only the text it prints in your terminal.
- The GUI saves your choices in `~/.local/share/artcraft-downloader/` so it can show them again next time ([3.6](#36-the-gui-optional)). That file stays on your computer. The GUI itself makes no network connections: it only runs the command-line program, which it looks for next to itself and on your `PATH`. (Like any desktop program it talks to your desktop, and for *Browse…* to the desktop's file dialog service.)
- It reads the files it downloaded to check their SHA-256 checksums.
- With `--native`, `--target native` or `--print-native` it looks at the operating system, the CPU type and, on Linux, the `/etc/os-release` file to choose which files fit your computer. This stays on your computer and is not sent anywhere.

**Check it yourself**

The source code is not published, so you do not have to take this on trust. A network monitor or firewall will show that the program connects to `github.com` and nothing else, and that it sends no data beyond the ordinary web requests for the pages and files.

**What this does not cover**

The apps you download (PhotoCraft, FilmCraft, the ArtCraft Launcher and the rest) are separate programs by storytold. Whether they collect data is up to them and their own terms, not this tool. The same goes for the websites `github.com` and `doggbyte.com`.

---

## 17. License

ArtCraft-Downloader is Copyright © 2026 [DoggByte](https://doggbyte.com) and is released under the **ArtCraft-Downloader Free Use License**. It covers both programs, the command-line program and the GUI, and their documentation, together or each on its own. The full terms are in [`LICENSE.txt`](LICENSE.txt), which is what counts; this is a plain-language summary.

**You may**

- use it for any purpose, including at work and for commercial projects, at no cost;
- install it on as many computers as you like;
- give unmodified copies to other people for free, as long as you include the license and copyright notices;
- run it as part of your own paid work (for example, to prepare downloads for a client), as long as you are not charging for the tool itself.

**You may not**

- sell, resell, rent, or lease it, or charge for it or for access to it;
- put it behind a paywall, subscription, or a download that requires payment;
- remove or alter the copyright and license notices, or pass it off as your own work;
- say or imply that the author endorses your product.

**If you include it in something you share**

If you bundle, embed, or ship ArtCraft-Downloader as part of another product, package, installer, script collection, service or documentation that you make available to others (free or paid), you must credit the author somewhere reasonably visible (an About or Credits screen, a README, or a download page), with wording at least as clear as:

> Includes ArtCraft-Downloader by DoggByte (https://doggbyte.com)

and keep the license with it. If the larger product is sold, ArtCraft-Downloader must not be the main thing being sold or be priced as a separate item. Using it only for yourself or inside your own organization needs no credit.

**No warranty, no liability**

The software is provided "as is", without warranty of any kind. The author is not responsible for any damage or loss that results from using it, including lost or corrupted files, full disks, data or bandwidth charges, or lost profit. You use it at your own risk.

**Not covered by this license**

- The apps the tool downloads belong to their owners and are subject to their own terms; you are responsible for complying with them.
- ArtCraft-Downloader is not affiliated with, or endorsed by, storytold or the ArtCraft apps.
- The open-source libraries inside the program are licensed to you under their own terms; see [THIRD_PARTY_LICENSES.txt](THIRD_PARTY_LICENSES.txt).

If you would like to do something the license does not allow (for example, to sell or bundle the tool commercially), contact the author through <https://doggbyte.com>.

See also [COPYRIGHT.md](COPYRIGHT.md).
