# Changelog

All notable changes to ArtCraft-Downloader are recorded here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.6.0] - 2026-12-16

### Added
- **GUI+CLI in one file:** `artcraft-downloader-gui-cli-linux-x64-64bit` and `artcraft-downloader-gui-cli-linux-x86-32bit` are the GUI with the command-line program built in, so one file is all you need. Started plainly it opens the window, which runs its own built-in downloader (it has no *Downloader program* field, and nothing is unpacked or written to disk); with `cli` first it is the command-line program (`./artcraft-downloader-gui-cli-linux-x64-64bit cli --apps photocraft`), which needs no desktop. It has the GUI's system requirements (glibc 2.17 or newer). The separate command-line program and GUI stay as they are.
- **32-bit Linux:** the command-line program and the GUI are now also made for 32-bit Intel/AMD Linux (`uname -m` prints `i686` or `i386`; the CPU needs SSE2, as every Pentium 4, Pentium M, Athlon 64 and newer has). The 32-bit command-line program runs on any 32-bit distribution, the 32-bit GUI on Ubuntu 18.04 and Debian 9 to 12 and the distributions based on them.
- **Fully portable:** both programs run from any folder, need nothing installed, and write nothing on your computer except the downloads in the folder you choose. Removing them means deleting the files.

### Changed
- **The GUI runs on much older systems:** every desktop Linux from 2017 or later (Ubuntu 18.04+, Debian 9+, Linux Mint 19+, Red Hat Enterprise Linux, AlmaLinux and Rocky Linux 8+), instead of only those with glibc 2.35 or newer (Ubuntu 22.04+, Debian 12+).
- **The GUI no longer saves settings.** It starts with an empty form every time and writes nothing when it closes, so it leaves no trace (until 0.5.1 it kept your choices in `~/.local/share/artcraft-downloader/`; that folder is no longer used and can be deleted). To repeat a download, keep the command it shows.
- The GUI asks the graphics driver not to keep a shader cache in `~/.cache` (Mesa and NVIDIA otherwise do for every OpenGL program).
- When the GUI ends during a download in any way (also when it is killed or crashes), the download now stops with it instead of running on unseen. Its `.part` file resumes on the next run, as after *Stop*.
- **New file names** that say plainly which programs are 64-bit and which are 32-bit. The old name `...-linux-x86_64` could be read as "x86 and 64-bit", as if one file covered both:

  | Up to 0.5.1 | From 0.6.0 |
  |---|---|
  | `artcraft-downloader-linux-x86_64` | `artcraft-downloader-linux-x64-64bit` |
  | (none) | `artcraft-downloader-linux-x86-32bit` |
  | `artcraft-downloader-gui-linux-x86_64` | `artcraft-downloader-gui-linux-x64-64bit` |
  | (none) | `artcraft-downloader-gui-linux-x86-32bit` |

- The GUI looks for the command-line program of its own bit count next to it: `artcraft-downloader-linux-x64-64bit` (the 64-bit GUI also still finds the old name `artcraft-downloader-linux-x86_64`) or `artcraft-downloader-linux-x86-32bit`, as before after the plain name `artcraft-downloader`.

## [0.5.1] - 2026-12-16

### Added
- GUI: a **Light / Dark** button next to *About* switches the window between a light and a dark look. The choice is saved with the other settings; the GUI starts dark as before. (It cannot follow the desktop's own setting, which Linux does not pass on to the window.) The status colours have darker shades in the light look, so they stay readable.
- **[GUI guide](GUI_GUIDE.md)**: a complete guide to the GUI, with screenshots of every part of the window in both looks.

### Fixed
- GUI: lines in the log that are shorter than the log's width were shown centred; they are now left-aligned.
- GUI: the message for a command-line program older than 0.5.0 said to choose a newer one "below"; the field is at the top of the window.

### Documentation
- New **System requirements** section (user guide section 3 and README): which computers and Linux distributions the command-line program and the GUI run on, which ones are too old for the GUI, and how to check yours.

## [0.5.0] - 2026-12-16

### Added
- **The GUI**, `artcraft-downloader-gui-linux-x86_64`: an optional desktop window for the downloader, now part of the release. Put it in the same folder as `artcraft-downloader-linux-x86_64`. It builds the command line from a form, runs the command-line program and shows its progress; the exact command is always shown and can be copied, so anything done in the window can be repeated in a terminal. It has:
  - the list of apps (none is ticked until you tick it), each with a version field (blank = the newest stable release). The magnifier button next to it opens the app's versions: the newest stable release, release candidate and nightly build first, each with *Use* and *Copy*, then the list marked S (stable), R (release candidate) or N (nightly), with *Show all* for the older ones;
  - *Which files*: a grid per platform (Windows, Linux, macOS, FreeBSD and the web build) in which each cell is one platform, CPU type and installer type. *This computer*, *Everything* and *Clear* buttons, a *More targets* field for any other `--target`, a checkbox for signatures and extras, and a summary of what will be downloaded;
  - the download folder, *Start* and *Stop*, a progress table with each app's status and the size and speed of the file being downloaded, and the full log with line numbers. The command and the log can be folded away;
  - your choices, folders and window size are remembered between sessions, in `~/.local/share/artcraft-downloader/`.

  It needs a Linux desktop (X11 or Wayland) with glibc 2.35 or newer: Ubuntu 22.04, Debian 12, Fedora 36, Linux Mint 21 or later. `--version` prints its version. See [section 3.6 of the user guide](USER_GUIDE.md#36-the-gui-optional).
- Four more apps: AniCraft, TextureCraft, MaterialCraft and Craft-Anything (storytold's `craft-anything` repository), so 18 in all (17 Craft apps and the ArtCraft Launcher). They are included when no apps are named. App names now ignore hyphens, underscores and spaces as well as capitals, so `"Craft Anything"` and `craftanything` work too.
- `--versions LIST`: prints the stable releases of the named apps, newest first, without downloading anything. With `--pre-releases` it also lists release candidates and nightly builds, each marked `S`, `R` or `N`; `--limit N` lists only the newest N.
- Release candidates and nightly builds can be downloaded with `--release` like any other version ("latest" stays the newest stable release; should GitHub ever mark a nightly build or release candidate as its latest release, the newest stable release is used instead). The `.zip` archives of nightly builds count as `--format portable`.
- `--target LIST`: download exact combinations of platform, CPU type and installer type, such as `--target linux/arm64/pacman,windows/x64/msi,web`. A file matching any of them is downloaded, so mixes that `--os`/`--arch`/`--format` cannot express (they always apply together) are possible. A part may be `*`, trailing parts may be left out, and `native` stands for this computer. It cannot be combined with `--os`, `--arch`, `--format` or `--native`.
- Arch Linux packages (`.pkg.tar.zst`) are recognised as the installer type `pacman` (also `arch`), so `--format pacman` and `--target linux/x64/pacman` select them. Before, they could not be chosen by type.
- `--extras`: with `--format` or `--target`, also download the signatures (`.asc`, `.sig`) of the chosen files, the release's signing key, `SHA256SUMS.txt.asc` and the other extras (Windows debug symbols, OCI manifests) with the same platform and CPU type as a chosen file. Without it these are skipped once installer types are chosen, as before.
- `--print-native`: prints the `--target` that fits this computer, for example `linux/x64/deb`.

### Changed
- Prebuilt programs are now made for Linux x86_64 only: the command-line program `artcraft-downloader-linux-x86_64` and the GUI. The Windows (x64, arm64), macOS (universal) and Linux aarch64 builds are discontinued. The program can still download the Craft apps for every platform (`--os windows`, `--os macos` and so on are unchanged). The user guide's Windows and macOS installation sections were removed, and the later sections of its chapter 3 renumbered.
- Linux files now go into a folder per installer type inside their version folder: `Linux/<App>/<version>/deb/`, `rpm/`, `AppImage/`, `Flatpak/`, `Arch/`, `Snap/`, `tar/`, `CLI/`. Signatures and AppImage update files go with their package; Linux files with no installer type stay in the version folder. Files already downloaded into the version folder by earlier versions are moved into their type folder on the next run, not downloaded again. Other platforms are unchanged.
- `--native` on Arch Linux, Manjaro, EndeavourOS and other Arch-based systems now picks `pacman` packages instead of AppImages.
- When `--release` names a version that does not exist, the error now lists all of the app's releases, not only the newest ten.
- The message for an app with nothing to download now names the installer type too ("has no files for the selected platform, architecture and installer type").
- Releases 0.1.0, 0.2.0 and 0.3.0 were withdrawn and are no longer available for download; 0.5.0 replaces them. Their history is kept below.
- License: version 1.1 of the ArtCraft-Downloader Free Use License says that it covers the GUI as well as the command-line program (and each of them on its own). The terms are otherwise unchanged.
- Documentation: added a privacy statement to the user guide (new section 16, so License is now section 17) and the README. The program itself is unchanged: it has no analytics or telemetry and only connects to `github.com`.

### Fixed
- Some release tags on GitHub's release list pages are written inside embedded data, and were read with a stray `\` at the end, so the "not found" error could list such a tag twice or wrongly.

## [0.3.0] - 2026-10-15

### Added
- `--format` (alias `--type`): download only some installer types: `deb`, `rpm`, `appimage`, `flatpak`, `snap`, `msi`, `exe`, `portable`, `dmg`, `pkg`, `tar`, `web`, `cli`. For example `--format deb` fetches only the Debian packages.
- `--native`: download only the files that fit the computer the program runs on (its platform, CPU type and installer type: `deb` on Debian-based Linux, `rpm` on Fedora and openSUSE, `appimage` on other Linux, `msi` on Windows, `dmg` on macOS, `tar` on FreeBSD). `--os`, `--arch` and `--format` given with it take precedence.

## [0.2.0] - 2026-10-15

### Added
- The ArtCraft Launcher (storytold's `craft-launcher` repository) is now a 14th app. It downloads like the others into `<OS>/ArtCraft-Launcher/<version>/`, and can be selected as `ArtCraft-Launcher`, `artcraft-launcher` or `craft-launcher`. It is included when no apps are named.

## [0.1.0] - 2026-10-15

First release.

### Added
- Downloads the latest release of the 13 Craft apps from storytold's public GitHub releases: PhotoCraft, VectorCraft, FilmCraft, LightCraft, PdfCraft, EffectCraft, DesignCraft, FigCraft, WordCraft, SoundCraft, DeckCraft, CADCraft and GridCraft.
- Organizes everything as `<OS>/<App>/<version>/` (`Windows`, `Linux`, `macOS`, `FreeBSD`, `Cross-Platform`) and creates the folders itself.
- `--apps` / `-a` (also plain app names): download only the apps you name. `--list` prints the valid names.
- `--release` / `-r`: download a specific version instead of the latest, either for all named apps or per app with `App=VERSION`. An unknown version prints the versions that exist.
- `--os` / `-o`: download only the files for some platforms (`windows`, `linux`, `macos`, `freebsd`, `cross-platform`).
- `--arch`: download only the files for some CPU architectures (`x64`, `arm64`, `x86`, `riscv64`, `universal`).
- `--dest`: choose the folder the files are written into.
- `--verify`: check downloaded files against each release's `SHA256SUMS.txt`. Checking also happens automatically after anything new is downloaded.
- `--version` / `-V` and `--help` / `-h`.
- Skips releases that are already downloaded, so rerunning the tool only fetches what is new.
- Interrupted downloads resume where they stopped (files are written as `.part` and renamed when complete), and each file is attempted up to 5 times automatically.
- Exit codes for scripting: `0` success, `1` a download, checksum, or release lookup failed, `2` invalid command line.
- Released under the ArtCraft-Downloader Free Use License (`LICENSE.txt`): free to use, including at work; free to share unmodified; credit the author when including it in your own work; not for sale; no warranty.
- Prebuilt single-file programs for Linux (x86_64 and aarch64), macOS (universal, Intel and Apple Silicon), and Windows (x64 and arm64), with no other software required.

### Known limitations
- Proxy settings are not used; the tool needs a direct connection to github.com.
- Downloads run one at a time, and free disk space is not checked beforehand.
- The Windows and macOS programs are not code-signed, so Windows SmartScreen and macOS Gatekeeper may ask you to confirm the first run.
- Only the 13 apps above are supported.

[Unreleased]: https://github.com/DoggByte/artcraft-downloader/releases
[0.6.0]: https://github.com/DoggByte/artcraft-downloader/releases/tag/v0.6.0
[0.5.1]: https://github.com/DoggByte/artcraft-downloader/releases/tag/v0.5.1
[0.5.0]: https://github.com/DoggByte/artcraft-downloader/releases/tag/v0.5.0
