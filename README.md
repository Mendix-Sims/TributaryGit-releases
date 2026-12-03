<p align="center">
  <img src="tributarygit.png" width="128" height="128" alt="TributaryGit icon">
</p>

<h1 align="center">TributaryGit</h1>

<p align="center"><b>A Git client that understands Mendix apps.</b><br>
Windows · macOS · Linux — free (MIT license).</p>

<p align="center"><a href="https://github.com/Mendix-Sims/TributaryGit-releases/releases/latest"><b>⬇ Download the latest release</b></a></p>

---

## Contents

- [What is TributaryGit?](#what-is-tributarygit)
- [Features](#features)
- [Download and install](#download-and-install)
- [First launch](#first-launch)
- [Sign in to Mendix Team Server](#sign-in-to-mendix-team-server)
- [Updates](#updates)
- [Working with Studio Pro](#working-with-studio-pro)
- [Settings and data](#settings-and-data)
- [Known limitations](#known-limitations)
- [License and credits](#license-and-credits)

---

## What is TributaryGit?

A **tributary** is a stream that flows into a larger river — just like branches of work flowing back into the main
line of an app. TributaryGit is a full Git client that runs **alongside Studio Pro** and makes the history of a Mendix
app readable: which documents changed, what exactly changed in them, and how the branches flowed together.

It does not replace Studio Pro's version control; it complements it with a clear history, Studio Pro-style model
diffs and merges that work the way Studio Pro does.

---

## Features

### Made for Mendix apps

- **Readable changes** — model documents are shown as *Model › module › Page 'Home'* instead of
  `mprcontents/05/18/<guid>.mxunit`. Other files are tagged: *Java*, *JavaScript action*, *Theme*, *Widget*, *Library*…
- **Studio Pro-style model diff** — click a changed page, microflow or other document to see the same two tables as
  Studio Pro: the changed **elements** (*Data view 'dataView2' — Moved*, *Button 'save' — Added*) and, for each one,
  the **properties** before and after. Purely visual changes (layout positions) can be shown or hidden.
- **Model changes per commit** — every commit lists the documents it added, modified, moved or deleted.
- **Open in Studio Pro** — double-click a changed document in a commit, or right-click any Mendix item
  → **Open in Studio Pro**. Works for pages, microflows, nanoflows, snippets, message definitions, mappings, domain
  models, module and app settings, security, navigation, styling (`.scss`) files and Java/JavaScript actions —
  including Marketplace modules. If the app isn't open yet, TributaryGit opens it with the right Studio Pro version
  first. *(Windows)*
- **Jump to the changed element** — double-click an element in the model diff and Studio Pro opens the document
  with that element selected. *(Windows)*
- **Merges like Studio Pro** — when a merge, pull, rebase or cherry-pick stops only on what Git can't merge but Studio
  Pro can (the `.mpr` model index and `theme-cache`), TributaryGit resolves it automatically, element by element, the
  same way Studio Pro does. You only see an error when something really needs your attention — for example the same
  element changed on both branches.
- **Clear merge status** — the band at the top is **red** while conflicts are left (with a **Resolve** button that
  takes you to the first one) and **green** once everything is resolved.
- **Mendix Portal ready** — commits get the same Studio Pro metadata Studio Pro writes, so the Portal shows their
  Mendix version and can build packages from them. Missing metadata is added automatically when you push.
- **App badge** — the toolbar shows the app's Studio Pro version, with shortcuts to open the app in Studio Pro or the
  Mendix Portal.

### Everything you expect from a Git client

- **Commit graph** with coloured branch lanes, collapsible merges and a hover preview of what a merge brought in.
- **Stage, unstage and discard** whole files, hunks or single lines; amend, stash, cherry-pick, revert, reset,
  interactive rebase, tags, Git-Flow, bisect, worktrees, submodules and Git LFS.
- **Diffs** side by side or unified, with syntax highlighting; image diffs; your own external diff/merge tool.
- **Fetch, pull and push** with multiple remotes, SSH keys per remote and auto-fetch.
- **Search** commits by message, author, file or content; file history and blame; compare any two revisions.
- **Workspaces**, custom actions, open in your editor (VS Code, Visual Studio, JetBrains IDEs, …) or a terminal.
- **Optional AI commit messages** from your staged changes (bring your own OpenAI-compatible provider, e.g. Claude).
- Dark and light themes that follow your system; interface in 17 languages.

---

## Download and install

Download the file for your system from the
**[latest release](https://github.com/Mendix-Sims/TributaryGit-releases/releases/latest)** — no GitHub account needed.
All releases are listed under [Releases](https://github.com/Mendix-Sims/TributaryGit-releases/releases).

**Requirement for every system:** [Git](https://git-scm.com/) 2.25.1 or newer (on Windows: Git for Windows).

### Windows

1. Download `tributarygit_<version>.win-x64.zip` (or `win-arm64` for ARM PCs).
2. Extract the **whole** zip to a folder you own, for example `Documents\TributaryGit` — keep all files together;
   the program needs the DLLs next to it.
3. Run `TributaryGit\TributaryGit.exe`. Pin it to the taskbar or Start menu if you like.

Windows may show **"Windows protected your PC" / Unknown publisher**, because the app isn't code-signed yet: choose
**More info → Run anyway**.

> Tip for Mendix apps: run `git config --global core.longpaths true` once — Mendix apps contain very long paths.

### macOS

1. Download `tributarygit_<version>.osx-arm64.zip` (Apple Silicon: M1/M2/M3/M4) or `osx-x64.zip` (Intel Macs).
2. Unzip it and move **TributaryGit.app** to *Applications*.
3. The first time, open it with **right-click → Open** (or *System Settings → Privacy & Security → Open Anyway*),
   because the app isn't notarized yet.

### Linux

Needs glibc 2.34 or newer (Ubuntu 22.04+, Debian 12+, Fedora 35+, RHEL 9+). Choose **amd64 / x86_64** for normal PCs
and **arm64 / aarch64** for ARM machines (`uname -m` tells you which).

**Ubuntu / Debian** — `.deb` (adds TributaryGit to the app menu):

```sh
sudo apt install ./tributarygit_<version>-1_amd64.deb
```

**Fedora / RHEL** — `.rpm`:

```sh
sudo dnf install ./tributarygit-<version>-1.x86_64.rpm
```

**Any distribution, no installation** — AppImage:

```sh
chmod +x tributarygit-<version>.linux.amd64.AppImage
./tributarygit-<version>.linux.amd64.AppImage
```

If the AppImage reports a FUSE error, install `libfuse2` (`libfuse2t64` on Ubuntu 24.04) or run it with
`--appimage-extract-and-run`.

### Check a download (optional)

Every release includes `SHA256SUMS`. In the download folder run `sha256sum -c SHA256SUMS --ignore-missing`
(Linux/macOS) or `Get-FileHash <file>` (Windows PowerShell) and compare.

---

## First launch

1. Start TributaryGit.
2. Click **Open Local Repository** and choose your Mendix app's folder (the one with the `.mpr` file) — or drag the
   folder onto the window. Apps Studio Pro has downloaded are usually in `Documents\Mendix`.
3. To get an app that isn't on your machine yet, use **Clone** with the app's Team Server URL
   (`https://git.api.mendix.com/<App ID>.git`).

TributaryGit recognises Mendix apps automatically and shows the **Mendix** badge with the Studio Pro version in the
toolbar.

---

## Sign in to Mendix Team Server

There is no separate login screen — Git asks the first time TributaryGit talks to Team Server:

1. In the Mendix Portal create a **personal access token** (avatar → *User Settings* → *Personal Access Tokens*) with
   the **Model Repository read and write** scopes. Copy it — it is shown only once.
2. In TributaryGit open the app and click **Fetch**.
3. In the sign-in window enter your **Mendix e-mail** as user name and the **token** as password.

Your computer remembers it for every Mendix app.

---

## Updates

TributaryGit checks for a new version when it starts. When one is available, a red **Update available** button
appears in the toolbar and the update window opens (at most once a day) with the release notes:

- **Install and Restart** — downloads the new version, verifies it and restarts TributaryGit in a few seconds. Your
  repositories and settings are not touched. *(Windows zip install, macOS app, Linux AppImage)*
- **Download** — opens the release page, for `.deb`/`.rpm` installs (install the new package over the old one) or when
  TributaryGit is in a folder it can't write to, such as Program Files.
- **Skip This Version** — no more reminders for that version.

You can also check any time from the app menu → **Check for Updates**.

---

## Working with Studio Pro

- **Close the app in Studio Pro before** merging, rebasing, pulling with conflicts, aborting a merge or discarding
  model changes. Studio Pro keeps the model in memory; if it stays open, it doesn't see the merge and may save its
  older version over it. Reopen the app afterwards — Studio Pro then shows the merge and all its changes.
- When the **same model element was changed on both branches**, TributaryGit stops and tells you which ones — resolve
  that merge in Studio Pro.
- **Commits made in TributaryGit** get Studio Pro's metadata, so the Mendix Portal shows their version and can build
  packages from them.
- **Never rebase commits that are already on Team Server.**

---

## Settings and data

| System | Folder |
|---|---|
| Windows | `%APPDATA%\TributaryGit` |
| macOS | `~/Library/Application Support/TributaryGit` |
| Linux | `~/.config/TributaryGit` (settings) and `~/.cache/TributaryGit` (avatars, logs) |

To start fresh, close TributaryGit and delete that folder.

---

## Known limitations

- **Not code-signed yet:** Windows shows "Unknown publisher" and macOS asks for confirmation the first time.
- **Opening items in Studio Pro** (double-click / *Open in Studio Pro*) works on **Windows** only. Studio Pro has no
  way for other programs to open a document, so TributaryGit uses Studio Pro's own *Go to* and search for you — you
  will see them flash for a second.
- The Mendix features rely on Studio Pro's file formats, verified with Studio Pro 9, 10 and 11. Mendix does not
  officially support repositories changed by third-party tools — when in doubt, merge in Studio Pro.

---

## License and credits

TributaryGit is free and licensed under the **MIT License**. It is based on the open-source Git client
[SourceGit](https://github.com/sourcegit-scm/sourcegit) (MIT) and uses
[Fluent UI System Icons](https://github.com/microsoft/fluentui-system-icons) (MIT).

*Mendix and Studio Pro are trademarks of Mendix Technology B.V. (Siemens). TributaryGit is an independent project and
is not affiliated with or endorsed by Mendix or Siemens.*
