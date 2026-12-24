---
icon: decant/terminal
---

# Decant for Linux

Decant Desktop packages the local package gateway (a proxy that caches public packages and checks them against policy) and web console into one app window titled **Decant Desktop**. Launching it opens straight to **Home** with local admin access and no sign-in. Keep the window open or minimized while installing packages, pulling container images, or checking vulnerabilities—closing the window stops the gateway (same as on macOS; see [Decant for macOS](desktop.md)).

Decant for Linux supports `x86_64` (64-bit Intel or AMD) Linux only and ships as an AppImage—a single file (`Decant-Linux-x86_64.AppImage`) that runs without installing. It is tested in clean containers on Ubuntu 22.04, 24.04, and 26.04, Debian 12 and 13, Fedora 43, and Arch Linux.

For a walkthrough of the console pages and policy workflow, see the [Decant Desktop user guide](desktop-guide.md).

## Install and run

### System requirements

Running the AppImage requires two things on the host:

1. **WebKitGTK 4.1** (the system web view library). Decant uses the system copy instead of bundling it. Install it with your distribution's package manager:
    - **Debian and Ubuntu:** `sudo apt install libwebkit2gtk-4.1-0`
    - **Fedora and Red Hat Enterprise Linux (RHEL)-based distributions:** `sudo dnf install webkit2gtk4.1`
    - **Arch Linux:** `sudo pacman -S webkit2gtk-4.1`
    - **openSUSE:** `sudo zypper install libwebkit2gtk-4_1-0`

    If WebKitGTK 4.1 is missing, starting the AppImage prints the matching command for your distribution, displays it in a dialog when `zenity` or `kdialog` is installed, and exits.

2. **Filesystem in Userspace (FUSE)** to mount the AppImage. Mounting needs the `fuse3` package's `fusermount3` helper; the older `libfuse2` package is not needed. In environments without FUSE (such as a container), run the AppImage with `APPIMAGE_EXTRACT_AND_RUN=1` to unpack it into a temporary folder instead:

    ```sh
    APPIMAGE_EXTRACT_AND_RUN=1 ./Decant-Linux-x86_64.AppImage
    ```

### Download and launch

Download `Decant-Linux-x86_64.AppImage` and its checksum file `Decant-Linux-x86_64.AppImage.sha256` from the [GitHub Releases page](https://github.com/OttawaCloudConsulting/decant-server/releases). From the folder holding both files, verify the Secure Hash Algorithm 256 (SHA-256) checksum:

![GitHub Releases Assets list highlighting Decant-Linux-x86_64.AppImage as the Linux AppImage and Decant-Linux-x86_64.AppImage.sha256 as its SHA-256 checksum](images/desktop-linux/releases-download.png)

```sh
sha256sum -c Decant-Linux-x86_64.AppImage.sha256
```

Place `Decant-Linux-x86_64.AppImage` in a folder your user account owns and can write to, which in-app updates require. A downloaded AppImage is not executable by default; mark it executable and run it:

```sh
chmod +x Decant-Linux-x86_64.AppImage
./Decant-Linux-x86_64.AppImage
```

You can also open the file from a file manager. Decant does not add itself to the application menu.

Only one copy of Decant can run at a time per user. Starting a second copy fails because the running copy holds a lock on the cache directory (`cache: cannot lock blob directory ... resource temporarily unavailable`, shown in a dialog when `zenity` or `kdialog` is installed).

### Command-line options

Usage: `Decant [-port number] [-version]`

- `-port number` — runs the local gateway on another port instead of the default `4874`:

    ```sh
    ./Decant-Linux-x86_64.AppImage -port 4875
    ```

    Update your client settings to use the new port.

- `-version` — prints the version and exits.

### Keyboard shortcuts

The Linux app has no menu bar and uses Linux shortcuts instead of macOS `Command` shortcuts:

- **Open Settings:** `Ctrl+,` (macOS uses `Command-,`)
- **Back and Forward:** `Alt+Left` and `Alt+Right` (macOS uses `Command-[` and `Command-]`)

Copy confirmations in the console also reference `Ctrl+V` and `Ctrl+C` instead of `Command-V` and `Command-C` (for example, `Copied the install skill. Paste it into your coding agent with Ctrl+V.`).

## Try a pull

Open **Home → Local gateway** to copy a client Uniform Resource Locator (URL) or command. Decant listens on `127.0.0.1:4874` by default and uses the same client addresses as macOS (such as `http://127.0.0.1:4874/npm/` for npm; see the full table in [Try a pull](desktop.md#try-a-pull)).

![Decant Desktop on Linux Home page showing the Local gateway Listening badge, advisory coverage statuses, the npm registry address with its Copy button, and Pulled packages and Audit trail in the left sidebar](images/desktop-linux/home-local-gateway.png)

To test an npm pull in a temporary directory without changing your global settings:

```sh
cd "$(mktemp -d)"
npm pack --registry=http://127.0.0.1:4874/npm/ --ignore-scripts is-number@7.0.0
```

## Docker Hub

Docker Engine running directly on the Linux host can pull public Docker Hub images through Decant with no daemon configuration:

```sh
docker pull 127.0.0.1:4874/images/library/alpine:3.22
```

Keep `/images/` in front of the Docker Hub path (`library/` for official images, or the publisher's namespace for other public images), as on macOS (see [Docker Hub](desktop.md#docker-hub)). A Docker engine inside a virtual machine or on another computer has its own loopback address and cannot reach `127.0.0.1` on this computer.

**Trivy and its database are optional and are not bundled.** To turn on local container image scanning, provision the Trivy database into `~/.cache/decant/trivy` (or `$XDG_CACHE_HOME/decant/trivy`) as described in [Provision Trivy for image scanning](registry.md#provision-trivy-for-image-scanning), then start Decant with `trivy` on its `PATH`. Scanner states and scan behavior match macOS (see [Docker Hub](desktop.md#docker-hub) and [Image checks require Trivy](desktop.md#image-checks-require-trivy)).

## Coding agent skills

Decant Desktop ships with the same two built-in coding agent skills as on macOS. Copy them from **Home → Coding agent** (and paste with `Ctrl+V`). See [Coding agent skills](desktop.md#coding-agent-skills) for how both skills work, fix levels, and what the vulnerability skill checks and never does.

![Decant Desktop on Linux Home page Coding agent panel highlighting Copy install skill, Copy vulnerability skill, Preview install skill, and Preview vulnerability skill](images/desktop-linux/coding-agent-skills.png)

To read the bundled `SKILL.md` files from disk instead, unpack a copy of the AppImage using its `--appimage-extract` runtime option:

```sh
./Decant-Linux-x86_64.AppImage --appimage-extract
```

This writes `squashfs-root/` in the current folder. Inside the AppImage, the skill files sit at:

- `usr/share/decant/skills/decant/SKILL.md`
- `usr/share/decant/skills/decant-vulnerabilities/SKILL.md`

As on macOS, those bundled files contain the default port `4874`. If you run Decant on another port, copy from the app window instead.

## Updates

**Settings** (the app's settings screen) includes the **Updates** panel, which checks GitHub Releases, displays update states, enforces checksum rules, and handles timing the same way as on macOS. See [Updates](desktop.md#updates) ([Check for updates](desktop.md#check-for-updates) and [Download and install](desktop.md#download-and-install)) for shared behavior.

![Decant Desktop on Linux Settings Updates panel showing Current version 0.22.0, Latest version 0.22.3, Version 0.22.3 is available., and the Download and Release notes controls](images/desktop-linux/settings-updates.png)

Linux differences:

- **Download and checks:** Decant downloads `Decant-Linux-x86_64.AppImage` into the X Desktop Group (XDG) cache folder `$XDG_CACHE_HOME/decant/update` (default `~/.cache/decant/update`) and checks it against `Decant-Linux-x86_64.AppImage.sha256` and GitHub's digest for the release file when reported. Before installing, Decant confirms the downloaded file is an AppImage and runs it with `-version` to verify that it matches the release version.
- **In-place replacement:** A helper waits for Decant to close, replaces the AppImage file in place (keeping its current file name and folder), records the result in `$XDG_CACHE_HOME/decant/update.log` (default `~/.cache/decant/update.log`), and starts the new AppImage. As on macOS, a custom `-port` argument is not kept when Decant reopens.
- **Release requirements:** A GitHub release must include both `Decant-Linux-x86_64.AppImage` and `Decant-Linux-x86_64.AppImage.sha256` for Linux updates.

### When Download is unavailable

If Decant cannot replace the running AppImage, **Download** is disabled and **Settings** displays the reason:

- **Not running from its AppImage:** `This copy of Decant is not running from its AppImage, so it cannot update itself. Download Decant-Linux-x86_64.AppImage to update.`
- **Owned by another user:** `The AppImage belongs to another user, so Decant cannot replace it. Download Decant-Linux-x86_64.AppImage to a folder you own to update.`
- **Unwritable folder:** `Decant cannot write to <folder>. Move the AppImage to a folder you own to update.`

### Trust and signing

The Linux AppImage has no code signature. Trust rests on Hypertext Transfer Protocol Secure (HTTPS) downloads from GitHub, verification against the release's SHA-256 checksum and GitHub's digest, and the `-version` check before install.

## Local access and storage

### Where Decant keeps its files

Decant follows the XDG Base Directory conventions:

- **Database and package cache:** `desktop.db` and `blobs/` in `$XDG_DATA_HOME/decant` (default `~/.local/share/decant`).
- **Trivy database cache:** `$XDG_CACHE_HOME/decant/trivy` (default `~/.cache/decant/trivy`).
- **Update downloads and log:** update downloads in `$XDG_CACHE_HOME/decant/update` (default `~/.cache/decant/update`) and the update log at `$XDG_CACHE_HOME/decant/update.log` (default `~/.cache/decant/update.log`).

The window's web view (WebKitGTK) also keeps its own cache files under `$XDG_CACHE_HOME/decant` (default `~/.cache/decant`). To start over with a clean state, quit Decant and delete both `$XDG_DATA_HOME/decant` and `$XDG_CACHE_HOME/decant`.

To inspect cache size or clear cached packages and image layers without deleting your rules, settings, or audit history, use **Settings → Local cache** (see [Purge cache](desktop.md#purge-cache)).

![Decant Desktop on Linux Settings Local cache panel below Updates, highlighting the Reload button, Size on disk showing Less than 0.1 MB, and the Purge cache button](images/desktop-linux/settings-local-cache.png)

The AppImage carries Decant's licence and third-party notice files in `usr/share/doc/decant` (unpack with `--appimage-extract` to read them).

### Local access and data sources

Local gateway access rules, the read-only vulnerability check route, upstream data sources, and the list of server-only features are the same as on macOS—with the Linux storage and Trivy paths above. See [Local access and storage](desktop.md#local-access-and-storage) ([What is reachable on the local port](desktop.md#what-is-reachable-on-the-local-port) and [Storage and data sources](desktop.md#storage-and-data-sources)).

## Build from source

To build Decant for Linux yourself instead of downloading a release, you need an `x86_64` Linux machine with Docker. From the root of a `decant-server` checkout, run:

```sh
scripts/desktop/build-linux.sh
```

To stamp a version into the build, pass a version tag (`scripts/desktop/build-linux.sh [vMAJOR.MINOR.PATCH]`):

```sh
scripts/desktop/build-linux.sh v0.15.0
```

The script accepts `vMAJOR.MINOR.PATCH` with an optional prerelease label (such as `v0.15.0-rc.1`). With a version tag, the app reports that version; without one, it creates a development build and **Settings → Updates** offers every release.

The script builds inside a pinned Ubuntu 22.04 container and writes two files to `dist/`:

- `dist/Decant-Linux-x86_64.AppImage` — the AppImage executable. Move it to a folder your user account owns and can write to if you want in-app updates to replace it in place.
- `dist/Decant-Linux-x86_64.AppImage.sha256` — checksum file in `sha256sum` format: the SHA-256 digest, two spaces, then the file name.

To verify a build locally, run `scripts/desktop/test-linux.sh`. It checks the checksum file and runs the AppImage in throwaway Docker containers on Ubuntu 22.04, 24.04, and 26.04, Debian 12 and 13, Fedora 43, and Arch Linux.

To publish a release, attach both `Decant-Linux-x86_64.AppImage` and `Decant-Linux-x86_64.AppImage.sha256` to the GitHub release. Linux in-app updates require both files.
