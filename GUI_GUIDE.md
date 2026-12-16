# ArtCraft-Downloader GUI Guide

Version 0.6.0 · Copyright © 2026 [DoggByte](https://doggbyte.com) · [User guide](USER_GUIDE.md) · [License](LICENSE.txt) · [Changelog](CHANGELOG.md)

The GUI is the optional desktop window of ArtCraft-Downloader. This guide shows every part of it. For the downloader itself (what it downloads, how the folders are organized, every option) see the [user guide](USER_GUIDE.md).

> ArtCraft-Downloader is an independent tool. It is **not affiliated with, endorsed by, or connected to storytold** or the ArtCraft apps. The apps it downloads belong to their authors and remain under their own licenses.

The pictures in this guide follow your GitHub theme: you see the window's light look on a light page and its dark look on a dark page. The GUI has both ([section 5](#5-the-top-of-the-window)).

---

## Contents

1. [What the GUI is](#1-what-the-gui-is)
2. [What you need](#2-what-you-need)
3. [Install and start](#3-install-and-start)
4. [The window at a glance](#4-the-window-at-a-glance)
5. [The top of the window](#5-the-top-of-the-window)
6. [Apps](#6-apps)
7. [Which files](#7-which-files)
8. [Download into](#8-download-into)
9. [Start and Stop](#9-start-and-stop)
10. [Same thing in a terminal](#10-same-thing-in-a-terminal)
11. [Progress](#11-progress)
12. [Log](#12-log)
13. [Closing the window during a download](#13-closing-the-window-during-a-download)
14. [Small windows](#14-small-windows)
15. [Portable: what the GUI keeps](#15-portable-what-the-gui-keeps)
16. [Troubleshooting](#16-troubleshooting)

---

## 1. What the GUI is

The GUI is a form for the command-line program. You tick the apps and the files you want, choose a folder and press *Start*. The GUI then runs the command-line program with the matching options and shows what it does.

- **It downloads nothing itself.** Every download is done by the command-line program, exactly as if you had typed the command. The results are the same, in the same folders.
- **It always shows the command.** You can copy it and run it in a terminal or a scheduled job ([section 10](#10-same-thing-in-a-terminal)).
- **It connects to nothing.** Only the command-line program connects to `github.com`, to read the release lists and download the files.
- **It is portable.** Nothing to install, and it writes nothing on your computer: no settings, no cache ([section 15](#15-portable-what-the-gui-keeps)).

It comes in two forms: the **GUI** alone, which runs the command-line program file next to it, and the **GUI+CLI** file, which has the command-line program built in and needs nothing else. Their windows are the same, except that the GUI+CLI has no *Downloader program* field ([section 5](#5-the-top-of-the-window)).

---

## 2. What you need

- A Linux desktop (X11 or Wayland) on an Intel/AMD PC, **from 2017 or later**: on 64-bit, Ubuntu 18.04, Debian 9, Linux Mint 19, Red Hat Enterprise Linux 8 or any later version; on 32-bit, Ubuntu 18.04 and Debian 9 to 12; and the other distributions listed in [System requirements](USER_GUIDE.md#system-requirements). Nothing has to be installed.
- The GUI for your system: `artcraft-downloader-gui-linux-x64-64bit` on 64-bit Linux, `artcraft-downloader-gui-linux-x86-32bit` on 32-bit Linux (`uname -m` prints `x86_64` on 64-bit, `i686` or `i386` on 32-bit).
- The **command-line program** with the same bit count, version 0.5.0 or newer, from the same release: `artcraft-downloader-linux-x64-64bit` or `artcraft-downloader-linux-x86-32bit`.
- Or, instead of these two files, the **GUI+CLI** file alone: `artcraft-downloader-gui-cli-linux-x64-64bit` on 64-bit Linux, `artcraft-downloader-gui-cli-linux-x86-32bit` on 32-bit Linux.
- For the *Browse…* buttons: the desktop's file dialog service (`xdg-desktop-portal`), which normal desktops already have. Without it you can type the paths instead.

---

## 3. Install and start

Download both programs from the [latest release](https://github.com/DoggByte/artcraft-downloader/releases/latest) into the **same folder**, make them runnable and start the GUI:

```
cd ~/Downloads
chmod +x artcraft-downloader-linux-x64-64bit artcraft-downloader-gui-linux-x64-64bit
./artcraft-downloader-gui-linux-x64-64bit
```

On 32-bit Linux use `artcraft-downloader-linux-x86-32bit` and `artcraft-downloader-gui-linux-x86-32bit` instead.

**How the GUI finds the command-line program:** it looks for `artcraft-downloader`, or for the command-line program's release name with the same bit count as the GUI (`artcraft-downloader-linux-x64-64bit` for the 64-bit GUI, `artcraft-downloader-linux-x86-32bit` for the 32-bit GUI), in its own folder (and a few folders above it), then on your `PATH`. Keeping both files in one folder is the simplest. You can rename the command-line program to `artcraft-downloader` ([user guide 3.2](USER_GUIDE.md#32-give-it-a-simple-name-recommended)); the GUI still finds it. If it finds none, choose it yourself ([section 5](#5-the-top-of-the-window)).

`./artcraft-downloader-gui-linux-x64-64bit --version` (or `./artcraft-downloader-gui-linux-x86-32bit --version`) prints the GUI's version without opening the window.

**The GUI+CLI file** needs no second file:

```
cd ~/Downloads
chmod +x artcraft-downloader-gui-cli-linux-x64-64bit
./artcraft-downloader-gui-cli-linux-x64-64bit
```

It runs its own built-in command-line program, so there is nothing to find. You can also use it as the command-line program in a terminal: put `cli` first, then the options, for example `./artcraft-downloader-gui-cli-linux-x64-64bit cli --apps photocraft` ([user guide 3.6](USER_GUIDE.md#36-the-gui-optional)). `--version` prints the GUI's version, `cli --version` the built-in command-line program's.

---

## 4. The window at a glance

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/gui-ready-dark.png">
  <img src="images/gui-ready-light.png" alt="The GUI window, ready to start: PhotoCraft, VectorCraft and FilmCraft are ticked in the Apps list, the Start button is blue, and below it the matching terminal command and an empty log are shown." width="800">
</picture>

From top to bottom:

| Part | What it is for |
|---|---|
| Title bar of the window | The program's name and version, the *Light* / *Dark* button and *About* ([section 5](#5-the-top-of-the-window)) |
| **Downloader program** | The command-line program the GUI runs ([section 5](#5-the-top-of-the-window)); not in the GUI+CLI file |
| **Apps** | Which Craft apps to download, and which version of each ([section 6](#6-apps)) |
| **Which files** | Which platforms, CPU types and installer types ([section 7](#7-which-files)) |
| **Download into** | The folder for your collection ([section 8](#8-download-into)) |
| **Start** / **Stop** | Run the download, or stop it ([section 9](#9-start-and-stop)) |
| **Same thing in a terminal** | The exact command the GUI runs ([section 10](#10-same-thing-in-a-terminal)) |
| **Progress** | Appears at the top once you start: one row per app ([section 11](#11-progress)) |
| **Log** | Everything the command-line program prints ([section 12](#12-log)) |

The middle part (Apps to Download into) scrolls when the window is too small for it. The command and the log stay at the bottom.

**The first start.** Nothing is ticked until you tick it, so *Start* is greyed out and a red note says *Tick at least one app.*

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/gui-start-dark.png">
  <img src="images/gui-start-light.png" alt="The GUI on its first start: no app is ticked, the Start button is greyed out and a red note next to it says Tick at least one app." width="800">
</picture>

---

## 5. The top of the window

**Name and version.** Next to *ArtCraft-Downloader* the GUI shows the version of the command-line program it uses (when the window is wide enough; otherwise point at the name to see it).

**Light / Dark.** Switches the window between its light and its dark look. The button is named after the look it switches to. The GUI starts dark each time (it saves no settings, [section 15](#15-portable-what-the-gui-keeps)). (It cannot follow your desktop's light or dark setting by itself: Linux does not pass that setting on to the window.)

**About.** Shows the GUI's version, the version and license summary of the command-line program, and the copyright and "not affiliated" notices. *Close* closes it.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/gui-about-dark.png">
  <img src="images/gui-about-light.png" alt="The About window over the GUI: ArtCraft-Downloader GUI 0.6.0, the copyright line, the downloader's version and links, the license summary and the not-affiliated notice, with a Close button." width="800">
</picture>

**Downloader program.** The full path of the command-line program the GUI runs. It is filled in for you when the GUI finds the program ([section 3](#3-install-and-start)). To use another one, type its path and press Enter, or click *Browse…* and choose the file. The GUI then asks that program for its list of apps; if this fails, a red message under the field says why, for example:

- *artcraft-downloader was not found. Choose the CLI binary.*: the GUI found no command-line program. Choose it with *Browse…*.
- *cannot run …*: the file is not a runnable program (did you `chmod +x` it?), or not the command-line program.

The field cannot be changed while a download runs. The GUI+CLI file has no such field: it always runs its own built-in command-line program. If that fails, the red message says why, for example *cannot find this program's own file, which also is the downloader* (the file was moved or deleted while it was running: start it again).

---

## 6. Apps

The list of every app the downloader supports, in two or more columns depending on the window's width.

- **Tick** the apps you want. *Select all* and *Select none* tick or untick all of them.
- **Version field** next to each app: leave it blank (it shows *Latest stable*) for the newest stable release, or type a version such as `0.24.6` to get that one, the same as `--release` in the [user guide](USER_GUIDE.md#62-versions-----release). If the GUI already knows the app's full list of versions and the one you typed is not in it, the text turns yellow and pointing at it tells you so.
- **Magnifier button**: opens the app's versions.

### The versions window

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/gui-versions-dark.png">
  <img src="images/gui-versions-light.png" alt="The PhotoCraft versions window: a Latest box with the newest stable release and the newest nightly build, each with Use and Copy buttons, then a list of the newest ten versions marked S or N, a Show all button, and Refresh and Close at the bottom." width="800">
</picture>

The GUI reads the list from GitHub (through the command-line program) when you open it, and keeps it until you close the GUI.

- Each version is marked **S** (stable release), **R** (release candidate, a test version of the next release) or **N** (nightly build, made every night from the newest code; may be unstable).
- **Latest** at the top shows the newest of each kind. *not among the newest 10* means there is none in the part of the list read so far; *Show all* looks further.
- **Use** puts that version into the app's version field and closes the window. **Copy** copies the version number.
- *latest stable* marks what a blank version field downloads.
- **Show all** reads the older versions too (the window first shows the newest 10). **Refresh** reads the list from GitHub again. **Close** closes the window.

---

## 7. Which files

Each Craft release has many files: installers for Windows, macOS, Linux and FreeBSD, for several CPU types. This part chooses which of them you get.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/gui-files-dark.png">
  <img src="images/gui-files-light.png" alt="The Which files part: buttons This computer, Everything and Clear, then one grid each for Windows, Linux, macOS, FreeBSD and the web build. Windows x64 MSI and Linux x64 deb are ticked. Below are the More targets field, the summary line, the two checkboxes, and the Download into part." width="800">
</picture>

**The grids.** There is one grid per platform. Its rows are the installer types (for example `deb`, `rpm`, `AppImage` for Linux, `MSI` for Windows) and its columns the CPU types (`x64` is 64-bit Intel/AMD, `arm64` 64-bit ARM). Each box is one kind of file. For example, Linux x64 deb is the `.deb` package for 64-bit Intel/AMD PCs.

- Tick a **box** for one kind of file.
- Tick a **row name** (such as *deb*) for that type for every CPU, a **column header** for every type of that CPU, or the **platform name** (such as *Linux*) for all of it. A dash in such a box means part of it is ticked.
- **Web build** is a zip with the browser version of the app, for any platform.

Each box is a `--target` of the command-line program; [user guide 6.8](USER_GUIDE.md#68-exact-combinations-----target) explains them. **Nothing ticked downloads every file** of each release.

**The buttons.**

- **This computer** ticks only what fits the computer the GUI runs on, for example Linux x64 deb on Ubuntu. Point at it to see what that is. It is greyed out if that kind of file is not in the grid.
- **Everything** ticks every box. **Clear** unticks them all.

**More targets.** For files the grid has no box for, type them as `platform/architecture/type`, separated by commas, for example `windows/x86/exe, linux/x64/snap`. A part can be `*` for "any". The downloader reports names it does not know.

**The summary line** under it says in words what will be downloaded, for example *Downloads Windows: x64 MSI; Linux: x64 deb.* A `SHA256SUMS.txt` comes with every release, to check the files.

**Also their signatures and extras.** Adds the signature files (`.asc`, `.sig`) of the ticked files, the signing key, debug symbols and OCI manifests (`--extras`, [user guide 6.9](USER_GUIDE.md#69-signatures-and-extras-----extras)). With nothing ticked these come anyway.

**Re-check checksums of files already downloaded.** Files that are already in your folder are normally skipped. With this ticked, the downloader checks them against the release's checksums and reports damaged ones (`--verify`, [user guide 10](USER_GUIDE.md#10-checking-file-integrity)).

---

## 8. Download into

The folder for your collection. Type it or choose it with *Browse…*. The first time, it is the folder you started the GUI from, so check it before your first download.

Inside it, the files are sorted as `<OS>/<App>/<version>/`, and Linux files go into a folder per installer type in there, for example:

```
Windows/PhotoCraft/0.9.0/photocraft-0.9.0-windows-x64.msi
Linux/PhotoCraft/0.9.0/deb/photocraft-0.9.0-linux-x86_64.deb
```

[User guide section 4](USER_GUIDE.md#4-how-the-downloads-are-organized) explains the layout. Files that are already there are not downloaded again, so you can use the same folder every time to keep your collection up to date.

---

## 9. Start and Stop

**Start** runs the download. It is greyed out while:

- no app is ticked (a red note says *Tick at least one app.*);
- the GUI has no working command-line program ([section 5](#5-the-top-of-the-window));
- the download folder is empty;
- a download is already running.

While it runs, a spinning circle is shown next to *Stop*, the **Progress** part appears at the top ([section 11](#11-progress)), and the form can still be looked at but not changed.

**Stop** ends the run. Files that were not finished stay as `.part` files and continue where they stopped on the next run.

When the run ends, a message next to the buttons (and at the end of the log) says how it went:

| Message | Meaning |
|---|---|
| *Finished: no problems.* | Everything that was wanted is downloaded and checked. |
| *Finished with problems (failed downloads or checksum errors).* | Some files failed. The log and the Progress rows say which. Start again to retry them; the finished ones are skipped. |
| *The CLI rejected the options.* | The command-line program did not accept the command, for example a name in *More targets* it does not know. The log says why. |
| *Stopped. Unfinished downloads stay as .part files and resume on the next run.* | You pressed *Stop*. |

---

## 10. Same thing in a terminal

Under the buttons, the GUI shows the exact command it runs (or would run) for the current choices. It changes as you tick and type. In the GUI+CLI file the command is that file with `cli` after it, so it works without the separate command-line program.

- **Copy** copies it, to paste into a terminal.
- The arrow before the title folds it away or shows it again.

Running the copied command in a terminal does the same as *Start*. It is also the easiest way to set up automatic updates: put the command into a scheduled job as described in [user guide section 8](USER_GUIDE.md#8-keeping-your-collection-up-to-date).

---

## 11. Progress

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/gui-progress-dark.png">
  <img src="images/gui-progress-light.png" alt="A download in progress: the Progress table at the top shows DeckCraft 0.20.0 downloading its deb file with size and speed, GridCraft waiting and SoundCraft 0.21.0 done; the log at the bottom shows the downloader's lines." width="800">
</picture>

Once you start, a table at the top of the window shows one row per app: its name, the version being downloaded, its status and details.

| Status | Meaning |
|---|---|
| waiting | Not started yet; the apps are done one after another. |
| checking | Reading the app's release from GitHub. |
| downloading | Downloading a file. *Detail* shows the file name, how much has arrived and the speed. |
| up to date | All wanted files were already in your folder. Nothing was downloaded. |
| no matching files | This release has none of the files you ticked (for example, no Linux `.deb` package). Nothing to do. |
| done | The wanted files are downloaded and checked. |
| problems | Some files failed to download or did not match their checksum. *Detail* says how many; the log says which. |
| error | The app could not be handled at all, for example the version you typed does not exist. *Detail* gives the reason. |

Long text is cut short; point at it to see all of it.

---

## 12. Log

The bottom part shows everything the command-line program prints, line by line and numbered, with errors in red. It is the same text you would see in a terminal.

- **Copy** copies the whole log, for example to include it in a problem report.
- **Clear** empties it (not while a download runs).
- The arrow before *Log* folds it to one line, which then shows how many lines and how many errors it has.
- Drag the line above the log to make it taller or shorter.

---

## 13. Closing the window during a download

If you close the window while a download is running, the GUI asks first:

*Stop the downloads and quit? Unfinished files stay as .part and resume next time.*

- **Stop and quit** stops the download and closes the GUI.
- **Keep running** goes back to the window; the download continues.

---

## 14. Small windows

The window adapts to its width (down to 480 pixels):

- the apps list uses fewer columns, down to one;
- the platform grids stack in one column;
- the *Downloader program* label moves above its field;
- in the Progress table, *Detail* moves to a second line under each app.

Everything stays usable; there is just more scrolling.

---

## 15. Portable: what the GUI keeps

Nothing. The GUI is portable: it runs from any folder (a USB stick, too), and it writes nothing on your computer besides the downloads the command-line program makes in the folder you choose.

- **No settings.** Every start begins with an empty form: no apps ticked, the dark look, the command and the log open. When you close the GUI, nothing is saved. To repeat a download, copy the command under *Start* ([section 10](#10-same-thing-in-a-terminal)) and keep it.
- **No cache.** The GUI tells the graphics driver not to keep a shader cache in `~/.cache`, which drivers otherwise do for every OpenGL program.
- **Nothing left running.** When the GUI ends during a download, however it ends (closed, killed, crashed), the download stops with it. The unfinished file stays as a `.part` file and resumes the next time.

The GUI+CLI file keeps nothing either: it runs its built-in command-line program straight from its own file, without unpacking anything.

To remove the GUI, delete its file. Versions 0.5.0 and 0.5.1 saved their settings in `~/.local/share/artcraft-downloader/`; that folder is no longer used, and you can delete it.

---

## 16. Troubleshooting

| Problem | What to do |
|---|---|
| Starting the GUI prints an error such as `version 'GLIBC_2.17' not found` or `failed to load libxcb` | Your Linux is too old for the GUI (it needs a desktop from 2017 or later, see [System requirements](USER_GUIDE.md#system-requirements)). Use the command-line program; it runs everywhere. |
| Nothing happens, or an error about the display, when starting it over SSH or on a server | The GUI needs a desktop. Without one, use the command-line program (or the GUI+CLI file with `cli` first): copy the command from the GUI on another computer ([section 10](#10-same-thing-in-a-terminal)). |
| *Browse…* does nothing | Your desktop has no file dialog service (`xdg-desktop-portal`). Type the path into the field instead. |
| *artcraft-downloader was not found. Choose the CLI binary.* | Put the command-line program into the same folder as the GUI, or choose it with *Browse…* next to *Downloader program*. |
| *This artcraft-downloader is older than 0.5.0 and cannot download by these ticks.* | The chosen command-line program is too old for the *Which files* grid. Download the current one and choose it at the top of the window. |
| *This computer* is greyed out | The kind of file that fits your computer has no box in the grid. Tick what you need, or type it in *More targets*. |
| A download fails, or *problems* / *error* in Progress | Read the red lines in the log. The [user guide's troubleshooting](USER_GUIDE.md#11-troubleshooting) explains the downloader's messages. |

To report a problem, include the output of the GUI's `--version` (for example `./artcraft-downloader-gui-linux-x64-64bit --version`) and of the command-line program's `--version` (for the GUI+CLI file: its `cli --version`), and the log (*Copy*). See [user guide section 15](USER_GUIDE.md#15-getting-help).
