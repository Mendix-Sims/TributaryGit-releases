# TributaryGit releases

Downloads for **TributaryGit**, a Git client that understands Mendix apps. This repository only holds the release files; TributaryGit installs its updates from here.

**[Download the latest release](https://github.com/Mendix-Sims/TributaryGit-releases/releases/latest)**

| System | File |
|---|---|
| Windows | `tributarygit_<version>.win-x64.zip` (or `win-arm64`): extract the whole zip and run `TributaryGit\TributaryGit.exe` |
| macOS | `tributarygit_<version>.osx-arm64.zip` (Apple Silicon) or `osx-x64.zip` (Intel): move `TributaryGit.app` to Applications |
| Linux | `.deb` (Ubuntu/Debian), `.rpm` (Fedora/RHEL) or `.AppImage` (any distribution), for x64 and arm64; needs glibc 2.34+ |

`SHA256SUMS` lists the checksum of every file (`sha256sum -c SHA256SUMS --ignore-missing`).

**Updating:** in TributaryGit choose *Check for Updates* and **Install and Restart** (Windows zip, macOS app and AppImage). `.deb`/`.rpm` installs: download the new package and install it over the old one.

Builds are not code-signed yet: Windows shows "Unknown publisher" (More info → Run anyway) and macOS asks for confirmation the first time (right-click → Open).

TributaryGit is based on [SourceGit](https://github.com/sourcegit-org/sourcegit) (MIT). Mendix and Studio Pro are trademarks of Mendix Technology B.V.; TributaryGit is not affiliated with Mendix.
