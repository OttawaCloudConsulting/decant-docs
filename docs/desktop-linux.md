---
icon: decant/terminal
---

# Decant for Linux

Decant Desktop combines a local package gateway (a proxy that caches public downloads and checks them against vulnerability advisories and your policy rules) with a built-in web console in a single window titled **Decant Desktop**. Launching the app takes you straight to **Home** with local administrator access and no sign-in required. Keep the window open or minimized whenever you install packages, pull container images, or check vulnerabilities—closing the window stops the local gateway (the same behavior as on macOS; see [Decant for macOS](desktop.md)).

Decant for Linux supports `x86_64` (64-bit Intel or Advanced Micro Devices (AMD)) Linux only. It ships as an AppImage (`Decant-Linux-x86_64.AppImage`), a single self-contained file that runs directly without an installer. Each release is tested in clean containers on Ubuntu 22.04, 24.04, and 26.04, Debian 12 and 13, Fedora 43, and Arch Linux.

For a walkthrough of every console page and how to handle blocked packages, see the [Decant Desktop user guide](desktop-guide.md).

## Install and run

### System requirements

Before running the AppImage, make sure your Linux host has two prerequisites:

1. **WebKitGTK 4.1** (the system web view library that renders the console). Decant uses the library provided by your operating system rather than bundling its own copy. Install it through your distribution's package manager:

    - **Debian and Ubuntu:** `sudo apt install libwebkit2gtk-4.1-0`
    - **Fedora:** `sudo dnf install webkit2gtk4.1`
    - **Arch Linux:** `sudo pacman -S webkit2gtk-4.1`
    - **openSUSE:** `sudo zypper install libwebkit2gtk-4_1-0`

    If WebKitGTK 4.1 is not installed, starting the AppImage prints the install command for your distribution, shows it in a dialog when `zenity` or `kdialog` is available, and exits.

2. **Filesystem in Userspace (FUSE)** to mount the AppImage at launch. Mounting requires the `fusermount3` helper from the `fuse3` package; the older `libfuse2` package is not needed. In environments without FUSE, such as containers, set `APPIMAGE_EXTRACT_AND_RUN=1` so the AppImage unpacks into a temporary directory and runs from there:

    ```sh
    APPIMAGE_EXTRACT_AND_RUN=1 ./Decant-Linux-x86_64.AppImage
    ```

### Download and launch

Open the [GitHub Releases page](https://github.com/OttawaCloudConsulting/decant-server/releases) and download two files from the latest release:

- `Decant-Linux-x86_64.AppImage` — the Linux AppImage.
- `Decant-Linux-x86_64.AppImage.sha256` — the Secure Hash Algorithm 256 (SHA-256) checksum file used to verify the download.

![GitHub Releases Assets list highlighting Decant-Linux-x86_64.AppImage as the Linux AppImage and Decant-Linux-x86_64.AppImage.sha256 as its SHA-256 checksum](images/desktop-linux/releases-download.png)

In a terminal, change to the folder containing both files and check the download against its checksum before running it:

```sh
sha256sum -c Decant-Linux-x86_64.AppImage.sha256
```

A matching download prints `Decant-Linux-x86_64.AppImage: OK`.

Store `Decant-Linux-x86_64.AppImage` in a folder your user account owns and can write to so in-app updates can replace it in place. Newly downloaded AppImages are not executable by default, so mark the file executable and launch it:

```sh
chmod +x Decant-Linux-x86_64.AppImage
./Decant-Linux-x86_64.AppImage
```

You can also open the AppImage from your file manager. Decant does not register an entry in your desktop application menu.

Only one instance of Decant can run per user at a time. Launching a second copy fails because the active instance holds a lock on the cache directory (`cache: cannot lock blob directory ... resource temporarily unavailable`, also displayed in a dialog when `zenity` or `kdialog` is installed).

### Command-line options

Usage: `Decant [-port number] [-version]`

- `-port number` — binds the local gateway to a port other than the default `4874`:

    ```sh
    ./Decant-Linux-x86_64.AppImage -port 4875
    ```

    Update your package manager and Docker settings to point to the new port.

- `-version` — prints the version number and exits.

### Keyboard shortcuts

The Linux app has no menu bar and uses Linux keyboard shortcuts instead of macOS `Command` shortcuts:

- **Open Settings:** `Ctrl+,` (macOS uses `Command-,`)
- **Back and Forward:** `Alt+Left` and `Alt+Right` (macOS uses `Command-[` and `Command-]`)

Copy confirmation notices inside the console also refer to `Ctrl+V` and `Ctrl+C` rather than `Command-V` and `Command-C` (for example, `Copied the install skill. Paste it into your coding agent with Ctrl+V.`).

## Try a pull

Open **Home → Local gateway** to confirm the gateway badge shows `Listening` and to check advisory coverage, then copy a client Uniform Resource Locator (URL) or pull command. Decant listens on `127.0.0.1:4874` by default and serves the same nine public ecosystem addresses as macOS (such as `http://127.0.0.1:4874/npm/` for npm, `http://127.0.0.1:4874/go/` for Go modules, `http://127.0.0.1:4874/rubygems/` for RubyGems, `sparse+http://127.0.0.1:4874/cargo/` for Rust crates, and `http://127.0.0.1:4874/composer/` for Composer; see the full table in [Try a pull](desktop.md#try-a-pull)).

![Decant Desktop on Linux Home page showing the Local gateway Listening badge, advisory coverage statuses, the npm registry address with its Copy button, and Pulled packages and Audit trail in the left sidebar](images/desktop-linux/home-local-gateway.png)

To verify an npm pull in a temporary directory without editing your global npm configuration, run:

```sh
cd "$(mktemp -d)"
npm pack --registry=http://127.0.0.1:4874/npm/ --ignore-scripts is-number@7.0.0
```

Back in Decant, open **Pulled packages** in the left sidebar to confirm the package was recorded, or open **Audit trail** to inspect its request ID.

## Docker Hub

When Docker Engine runs directly on the Linux host, you can pull public Docker Hub images through Decant without changing daemon settings:

```sh
docker pull 127.0.0.1:4874/images/library/alpine:3.22
```

Keep `/images/` ahead of the Docker Hub image path—use `library/` for official images, or the publisher's namespace for other public images—just as on macOS (see [Docker Hub](desktop.md#docker-hub)). A Docker engine running inside a virtual machine or on another host has its own loopback address and cannot reach `127.0.0.1` on this machine.

**Trivy and its database are optional and are not bundled.** To enable local container image vulnerability scanning, provision the Trivy database into `~/.cache/decant/trivy`—or `$XDG_CACHE_HOME/decant/trivy`, following X Desktop Group (XDG) base directory variables—as described in [Provision Trivy for image scanning](registry.md#provision-trivy-for-image-scanning), then launch Decant with `trivy` on its `PATH`. Scanner states and scanning behavior match macOS (see [Docker Hub](desktop.md#docker-hub) and [Image checks require Trivy](desktop.md#image-checks-require-trivy)).

## Go modules

Decant proxies public Go module downloads from `https://proxy.golang.org/` at `http://127.0.0.1:4874/go/`. Set `GOPROXY` for a single command in your shell:

```sh
GOPROXY=http://127.0.0.1:4874/go/ go mod download
```

Or configure `GOPROXY` persistently with `go env`:

```sh
go env -w GOPROXY=http://127.0.0.1:4874/go/
```

If you launched Decant with `-port`, replace `4874` with your chosen port.

Keep `GOSUMDB` at its default so `go` verifies module checksums directly against `sum.golang.org`, and do not append `|direct` to `GOPROXY` (for example, `http://127.0.0.1:4874/go/|direct`), because `go` falls back to direct fetches from source repositories on Hypertext Transfer Protocol (HTTP) `403` refusals. Leave private modules in `GOPRIVATE` or `GONOPROXY`; those modules bypass Decant.

## RubyGems

Decant proxies public RubyGems downloads from `https://rubygems.org/` at `http://127.0.0.1:4874/rubygems/`.

To route a single Bundler command through Decant without modifying Bundler configuration files, pass the mirror environment variable through `env` (the trailing `/` on `RUBYGEMS__ORG/` is required by Bundler 4.1.4):

```sh
env 'BUNDLE_MIRROR__HTTPS://RUBYGEMS__ORG/=http://127.0.0.1:4874/rubygems/' bundle install
```

If your project already defines a mirror for `https://rubygems.org` in its local Bundler configuration (`.bundle/config`), that local setting takes precedence over the environment variable.

To configure the mirror persistently for the current project, run:

```sh
bundle config set --local mirror.https://rubygems.org http://127.0.0.1:4874/rubygems/
```

Pass `--global` instead of `--local` to apply the mirror across projects.

To install a gem directly with the `gem` command-line interface (CLI), clear the default sources and point `gem` at Decant:

```sh
gem install --clear-sources --source http://127.0.0.1:4874/rubygems/ rake
```

If you launched Decant with `-port`, replace `4874` with your chosen port. In a `Gemfile`, extra `source` blocks pointing to URLs outside the configured `https://rubygems.org` mirror and `git:` gems bypass Decant and fetch directly from those remotes, while `path:` gems bypass Decant by reading local files instead of fetching over the network.

## Rust crates (Cargo)

Decant proxies public Rust crate index metadata from `https://index.crates.io/` and crate downloads from `https://static.crates.io/crates/` through a Cargo sparse registry index at `sparse+http://127.0.0.1:4874/cargo/`. Cargo requires both the `sparse+` prefix and the trailing slash.

To route a single Cargo command through Decant without changing your configuration files, pass `--config`:

```sh
cargo --config 'source.crates-io.replace-with="decant"' \
  --config 'source.decant.registry="sparse+http://127.0.0.1:4874/cargo/"' \
  fetch
```

To use Decant across Cargo commands, add the same source replacement to a project's `.cargo/config.toml` or your user-level `~/.cargo/config.toml`:

```toml
[source.crates-io]
replace-with = "decant"

[source.decant]
registry = "sparse+http://127.0.0.1:4874/cargo/"
```

If you launched Decant with `-port`, replace `4874` with your chosen port.

Git dependencies, path dependencies, and other `[registries]` entries bypass Decant.

## Composer (PHP)

Decant proxies public PHP Composer 2 downloads from Packagist (`https://repo.packagist.org/`) and GitHub package archives (`https://codeload.github.com/`) at `http://127.0.0.1:4874/composer/`. It works with both Composer 2.11+ and Composer 2.2 Long-Term Support (LTS).

To route a project's Composer downloads through Decant Desktop, disable `packagist.org`, add Decant as a `composer` repository, and set `"secure-http": false` in `composer.json`:

```json
{
  "repositories": [
    {"packagist.org": false},
    {
      "type": "composer",
      "url": "http://127.0.0.1:4874/composer/"
    }
  ],
  "config": {
    "secure-http": false
  }
}
```

You can also apply the same settings with `composer config`:

```sh
composer config repositories.packagist false
composer config repositories.decant composer http://127.0.0.1:4874/composer/
composer config secure-http false
```

If you launched Decant with `-port`, replace `4874` with your chosen port.

Because Composer applies `"secure-http": false` across the entire configuration scope—permitting plain HTTP for all repositories in that scope, not just the loopback gateway—keep it in an isolated temporary configuration rather than setting it globally or committing it into shared projects. Never commit temporary local overrides or put credentials in `composer.json`. If your project already has a `composer.lock` file generated without Decant, that lockfile embeds upstream `dist` URLs directly and bypasses Decant during `composer install`. Run `composer update --lock` through Decant first to refresh metadata and lockfile hashes while keeping currently locked package versions; a full `composer update` also refreshes the URLs, but can upgrade dependency versions.

## Coding agent skills

Decant Desktop includes the same two built-in coding agent skills—written instructions you hand to a coding agent—as on macOS, covering all nine supported public sources (including RubyGems, Bundler, Cargo, and Composer). On **Home → Coding agent**, expand **Preview install skill** or **Preview vulnerability skill** to read either skill offline, or choose **Copy install skill** or **Copy vulnerability skill** and paste the text into your agent with `Ctrl+V`. See [Coding agent skills](desktop.md#coding-agent-skills) for how both skills work, the available fix levels, and what the vulnerability skill checks and never does.

![Decant Desktop on Linux Home page Coding agent panel highlighting Copy install skill, Copy vulnerability skill, Preview install skill, and Preview vulnerability skill](images/desktop-linux/coding-agent-skills.png)

If your coding agent loads `SKILL.md` files from disk, extract a copy of the AppImage using its `--appimage-extract` option:

```sh
./Decant-Linux-x86_64.AppImage --appimage-extract
```

This creates a `squashfs-root/` directory in your current folder. Inside the extracted tree, the skill files are located at:

- `usr/share/decant/skills/decant/SKILL.md`
- `usr/share/decant/skills/decant-vulnerabilities/SKILL.md`

As on macOS, these bundled files reference the default port `4874`. If you launch Decant on a different port, copy the skill from the app window instead.

## Updates

**Settings** includes the **Updates** panel, which checks GitHub Releases, shows update status, enforces checksum verification, and handles check intervals the same way as on macOS. See [Updates](desktop.md#updates) ([Check for updates](desktop.md#check-for-updates) and [Download and install](desktop.md#download-and-install)) for shared behavior.

![Decant Desktop on Linux Settings Updates panel showing Current version 0.22.0, Latest version 0.22.3, Version 0.22.3 is available., and the Download and Release notes controls](images/desktop-linux/settings-updates.png)

Linux-specific behavior:

- **Download and verification:** Decant saves the downloaded `Decant-Linux-x86_64.AppImage` in the XDG cache directory `$XDG_CACHE_HOME/decant/update` (default `~/.cache/decant/update`) and verifies it against both `Decant-Linux-x86_64.AppImage.sha256` and GitHub's digest for the release asset when reported. Before installing, Decant confirms the downloaded file is an AppImage and runs it with `-version` to verify it matches the expected release version.
- **In-place replacement:** A helper process waits for Decant to exit, replaces the AppImage file in place (keeping its current file name and folder), logs the outcome to `$XDG_CACHE_HOME/decant/update.log` (default `~/.cache/decant/update.log`), and starts the new AppImage. As on macOS, a custom `-port` argument is not carried over when Decant reopens.
- **Release requirements:** A GitHub release must include both `Decant-Linux-x86_64.AppImage` and `Decant-Linux-x86_64.AppImage.sha256` for Linux updates. If either asset is missing, Decant reports `Could not check for updates: release vX has no Decant-Linux-x86_64.AppImage` (where `vX` is the release tag).

### When Download is unavailable

If Decant cannot replace the running AppImage, **Download** is disabled and **Settings** displays the specific reason:

- **Not running from its AppImage:** `This copy of Decant is not running from its AppImage, so it cannot update itself. Download Decant-Linux-x86_64.AppImage to update.`
- **Owned by another user:** `The AppImage belongs to another user, so Decant cannot replace it. Download Decant-Linux-x86_64.AppImage to a folder you own to update.`
- **Unwritable folder:** `Decant cannot write to <folder>. Move the AppImage to a folder you own to update.`

### Trust and signing

The Linux AppImage does not carry a code signature. Trust relies on Hypertext Transfer Protocol Secure (HTTPS) downloads from GitHub, verification against the release's SHA-256 checksum and GitHub's digest, and the `-version` check before replacement.

## Purge cache

Open **Settings → Local cache** to see how much disk space Decant's cache uses (**Size on disk**), refresh that figure (**Reload**), or clear cached packages and container image layers (**Purge cache**) without affecting your rules, settings, or audit history. For details on how cache size is measured and what purging removes, see [Purge cache](desktop.md#purge-cache).

![Decant Desktop on Linux Settings Local cache panel below Updates, highlighting the Reload button, Size on disk showing Less than 0.1 MB, and the Purge cache button](images/desktop-linux/settings-local-cache.png)

## Local access and storage

### Where Decant keeps its files

Decant follows the XDG Base Directory conventions:

- **Database and package cache:** `desktop.db` and `blobs/` in `$XDG_DATA_HOME/decant` (default `~/.local/share/decant`). On first load of the full Open Source Vulnerabilities (OSV) `Go` export (10,299 records on 2026-12-30), the `BenchmarkPerfOSVGoFirstLoad` benchmark measured 4.39 mebibytes (MiB) of SQLite advisory database growth for Go modules in a fresh database (including SQLite's write-ahead log and shared-memory files). For RubyGems, `BenchmarkPerfOSVRubyGemsFirstLoad` measured `3.24 MiB` (`3.238 MiB`) of average first-load SQLite advisory database growth per operation in a fresh database (including remaining Write-Ahead Logging (WAL) and Shared Memory (SHM) files). For Rust crates, `BenchmarkPerfOSVCargoFirstLoad` measured `1.20 MiB` (`1.195 MiB`) of average first-load SQLite advisory database growth per operation in a fresh database (including remaining Write-Ahead Logging (WAL) and Shared Memory (SHM) files). For PHP Composer, `BenchmarkPerfOSVComposerFirstLoad` measured `16.17 MiB` of average first-load SQLite advisory database growth per operation in a fresh database (including remaining WAL and SHM files).
- **Trivy database cache:** `$XDG_CACHE_HOME/decant/trivy` (default `~/.cache/decant/trivy`).
- **Update downloads and log:** downloaded updates in `$XDG_CACHE_HOME/decant/update` (default `~/.cache/decant/update`) and the update log at `$XDG_CACHE_HOME/decant/update.log` (default `~/.cache/decant/update.log`).

WebKitGTK (the window's web view) also stores its own cache files under `$XDG_CACHE_HOME/decant` (default `~/.cache/decant`). To reset Decant to a fresh state, quit the app and remove both `$XDG_DATA_HOME/decant` and `$XDG_CACHE_HOME/decant`.

The AppImage packages Decant's licence and third-party notice files under `usr/share/doc/decant` (unpack the AppImage with `--appimage-extract` to read them).

### Local access and data sources

Local gateway access rules, the read-only vulnerability check route, upstream data sources, and the list of server-only features match macOS, using the Linux storage and Trivy paths listed above. See [Local access and storage](desktop.md#local-access-and-storage) ([What is reachable on the local port](desktop.md#what-is-reachable-on-the-local-port) and [Storage and data sources](desktop.md#storage-and-data-sources)).
