---
icon: decant/monitor
---

# Decant for Windows

Decant Desktop combines a local package gateway (a proxy that caches public downloads and checks them against vulnerability advisories and your policy rules) with a built-in web console in a single window titled **Decant Desktop**. Launching the app takes you straight to **Home** as Local Admin with no sign-in required. Keep the window open or minimized whenever you install packages, pull container images, or check vulnerabilities—closing the window stops the local gateway (the same behavior as on macOS and Linux; see [Decant for macOS](desktop.md) and [Decant for Linux](desktop-linux.md)).

Decant for Windows supports 64-bit (`x86_64` / `amd64`) Windows only, on Windows 10 version 1809 (build 17763) or later and Windows 11. Each release is tested in continuous integration on Windows Server 2025, covering the signed installer, `Decant.exe`, `unins000.exe`, installation, a live package request, uninstall refusal while running, and a clean uninstall that preserves user data.

For a walkthrough of every console page and how to handle blocked packages, see the [Decant Desktop user guide](desktop-guide.md).

## Install and run

### System requirements

Before installing Decant Desktop on Windows, confirm your machine meets two requirements:

1. **64-bit Windows 10 version 1809 (build 17763) or later, or Windows 11.** Only 64-bit (`x86_64` / `amd64`) Windows is supported.
2. **Microsoft Edge WebView2 Runtime** (the Windows web view component that renders the built-in console). Windows 11 includes WebView2 Runtime by default; on Windows 10, install it if it is not already present.

### Download and verify

Open the [GitHub Releases page](https://github.com/OttawaCloudConsulting/decant-server/releases) and download two files from the latest release:

- `Decant-Windows-x86_64-Setup.exe` — the signed Windows installer.
- `Decant-Windows-x86_64-Setup.exe.sha256` — the Secure Hash Algorithm 256 (SHA-256) checksum file used to verify the download.

![GitHub Releases Assets list highlighting Decant-Windows-x86_64-Setup.exe as the Windows installer and Decant-Windows-x86_64-Setup.exe.sha256 as its SHA-256 checksum](images/desktop-windows/releases-download.png)

In PowerShell, change to the folder containing both files and verify the installer's SHA-256 checksum before running it:

```powershell
Get-FileHash Decant-Windows-x86_64-Setup.exe
```

Compare the returned `Hash` (case-insensitive) against the digest in `Decant-Windows-x86_64-Setup.exe.sha256` (for example, run `Get-Content Decant-Windows-x86_64-Setup.exe.sha256`, which lists the lowercase hexadecimal digest followed by two spaces and `Decant-Windows-x86_64-Setup.exe`).

The installer (`Decant-Windows-x86_64-Setup.exe`), the app (`Decant.exe`), and the uninstaller (`unins000.exe`) are all signed by `Ottawa Cloud Consulting Inc.` with a Request for Comments (RFC) 3161 timestamp (`http://timestamp.acs.microsoft.com`, issued through Azure Artifact Signing). Verify the Authenticode code signature in PowerShell:

```powershell
Get-AuthenticodeSignature Decant-Windows-x86_64-Setup.exe | Format-List Status, SignerCertificate, TimeStamperCertificate
```

Confirm that `Status` is `Valid`, `SignerCertificate` names `Ottawa Cloud Consulting Inc.`, and `TimeStamperCertificate` is not empty (which confirms the signature carries a timestamp).

### Install and launch

Run `Decant-Windows-x86_64-Setup.exe`. It is a per-user installer that installs into `%LocalAppData%\Programs\Decant` and needs no administrator privileges. Setup creates a **Decant Desktop** Start menu shortcut, offers an optional desktop shortcut (unchecked by default), and offers to launch Decant Desktop when installation finishes.

![Windows Setup wizard on the Select Destination Location step, highlighting the per-user folder path C:\Users\user\AppData\Local\Programs\Decant and the Next button](images/desktop-windows/setup-install.png)

Because Decant Desktop runs as a Windows graphical application without an attached console window, startup errors (such as a port already in use or a lock conflict) appear in a native Windows error dialog titled **Decant Desktop**.

Only one instance of Decant can run per user at a time. The active instance holds an exclusive file lock on `.decant-lock` inside `%LocalAppData%\Decant\blobs`; starting a second copy fails with `cache: cannot lock blob directory ...` shown in an error dialog.

For security, Decant restricts Windows dynamic-link library (DLL) loading for system libraries to `System32`.

### Command-line options

Usage: `Decant.exe [-port number] [-version]`

- `-port number` — binds the local gateway to a port other than the default `4874` (valid range `1` to `65535`):

    ```powershell
    & "$env:LOCALAPPDATA\Programs\Decant\Decant.exe" -port 4875
    ```

    Update your package manager and Docker settings to match the new port.

- `-version` — writes the version to standard output and exits. Because `Decant.exe` runs as a Windows graphical application without an attached console window, running `Decant.exe -version` directly or with `>` redirection in Windows PowerShell produces no output (a zero-byte file). Pipe the command to `Out-String` to capture and print the version:

    ```powershell
    & "$env:LOCALAPPDATA\Programs\Decant\Decant.exe" -version | Out-String
    ```

    The easiest ways to check the version on Windows are **Settings → Updates** (**Current version**) and the file properties of `Decant.exe`.

### Keyboard shortcuts

Like Linux, the Windows app has no menu bar and uses Windows and Linux keyboard shortcuts instead of macOS `Command` shortcuts:

- **Open Settings:** `Ctrl+,` (macOS uses `Command-,`)
- **Back and Forward:** `Alt+Left` and `Alt+Right` (macOS uses `Command-[` and `Command-]`)

Copy confirmation notices inside the console also name `Ctrl+V` and `Ctrl+C` (for example, `Copied the install skill. Paste it into your coding agent with Ctrl+V.`).

## Try a pull

Open **Home → Local gateway** to confirm the badge shows `Listening` and to check advisory coverage, then copy a client Uniform Resource Locator (URL) or pull command. Decant listens on `127.0.0.1:4874` by default and serves the same nine public ecosystem addresses as macOS (such as `http://127.0.0.1:4874/npm/` for npm, `http://127.0.0.1:4874/go/` for Go modules, `http://127.0.0.1:4874/rubygems/` for RubyGems, `sparse+http://127.0.0.1:4874/cargo/` for Rust crates, and `http://127.0.0.1:4874/composer/` for Composer; see the full table in [Try a pull](desktop.md#try-a-pull)).

![Decant Desktop on Windows Home page showing the Local gateway Listening badge, advisory coverage statuses, the npm registry address with its Copy button, and Pulled packages and Audit trail in the left sidebar](images/desktop-windows/home-local-gateway.png)

To test an npm pull in a temporary directory without editing your global npm settings, run in PowerShell:

```powershell
$tmp = Join-Path ([IO.Path]::GetTempPath()) ("decant-try-" + [guid]::NewGuid().ToString("N").Substring(0, 8))
New-Item -ItemType Directory $tmp | Out-Null
Push-Location $tmp
npm pack --registry=http://127.0.0.1:4874/npm/ --ignore-scripts is-number@7.0.0
Pop-Location
```

If PowerShell blocks `npm.ps1` under its default `Restricted` execution policy (`running scripts is disabled on this system`), run `npm.cmd pack --registry=http://127.0.0.1:4874/npm/ --ignore-scripts is-number@7.0.0` instead without changing your execution policy.

Back in Decant, open **Pulled packages** in the left sidebar to confirm the package was recorded, or open **Audit trail** to inspect its request ID.

## Docker Hub

Any Docker engine that can reach the Windows host's loopback address (`127.0.0.1:4874`) can pull public Docker Hub images through Decant without signing in:

```powershell
docker pull 127.0.0.1:4874/images/library/alpine:3.22
```

Keep `/images/` ahead of the Docker Hub image path—use `library/` for official images, or the publisher's namespace for other public images—just as on macOS (see [Docker Hub](desktop.md#docker-hub)). A Docker engine running inside a separate virtual machine or on another host has its own loopback interface and cannot reach `127.0.0.1` on the Windows host unless port forwarding or host loopback access is configured.

**Trivy and its database are optional and are not bundled.** To enable local container image vulnerability scanning, provision the Trivy database into `%LocalAppData%\Decant\trivy` (see [Provision Trivy for image scanning](registry.md#provision-trivy-for-image-scanning)):

```powershell
trivy image --cache-dir "$env:LOCALAPPDATA\Decant\trivy" --download-db-only
```

Then launch Decant Desktop with `trivy` on its `PATH`. Decant runs Trivy scans in the background without opening console windows. Scanner states and scanning behavior match macOS (see [Docker Hub](desktop.md#docker-hub) and [Image checks require Trivy](desktop.md#image-checks-require-trivy)).

## Go modules

Decant proxies public Go module downloads from `https://proxy.golang.org/` at `http://127.0.0.1:4874/go/`. In PowerShell, set `GOPROXY` for the current session:

```powershell
$env:GOPROXY = "http://127.0.0.1:4874/go/"
go mod download
```

Or configure `GOPROXY` persistently with `go env`:

```powershell
go env -w GOPROXY=http://127.0.0.1:4874/go/
```

If you launched Decant with `-port`, replace `4874` with your chosen port.

Keep `GOSUMDB` at its default so `go` verifies module checksums directly against `sum.golang.org`, and do not append `|direct` to `GOPROXY` (for example, `http://127.0.0.1:4874/go/|direct`), because `go` falls back to direct fetches from source repositories on Hypertext Transfer Protocol (HTTP) `403` refusals. Leave private modules in `GOPRIVATE` or `GONOPROXY`; those modules bypass Decant.

Local pulls through Decant Desktop require no credentials. If you also connect `go` to a remote Hypertext Transfer Protocol Secure (HTTPS) Decant Server that requires authentication, `go` looks for `_netrc` first on Windows and falls back to `.netrc` if `_netrc` is not present.

## RubyGems

Decant proxies public RubyGems downloads from `https://rubygems.org/` at `http://127.0.0.1:4874/rubygems/`.

In PowerShell, set the Bundler mirror environment variable for the current session using PowerShell's braced variable syntax (the variable name includes `://` and a trailing `/` on `RUBYGEMS__ORG/`, which Bundler 4.1.4 requires):

```powershell
${env:BUNDLE_MIRROR__HTTPS://RUBYGEMS__ORG/} = "http://127.0.0.1:4874/rubygems/"
bundle install
```

If your project already defines a mirror for `https://rubygems.org` in its local Bundler configuration (`.bundle/config`), that local setting takes precedence over the environment variable.

To configure the mirror persistently for the current project instead, run:

```powershell
bundle config set --local mirror.https://rubygems.org http://127.0.0.1:4874/rubygems/
```

Pass `--global` instead of `--local` to apply the mirror across projects.

To install a gem directly with the `gem` command-line interface (CLI), clear the default sources and point `gem` at Decant:

```powershell
gem install --clear-sources --source http://127.0.0.1:4874/rubygems/ rake
```

If you launched Decant with `-port`, replace `4874` with your chosen port. In a `Gemfile`, extra `source` blocks pointing to URLs outside the configured `https://rubygems.org` mirror and `git:` gems bypass Decant and fetch directly from those remotes, while `path:` gems bypass Decant by reading local files instead of fetching over the network.

## Rust crates (Cargo)

Decant proxies public Rust crate index metadata from `https://index.crates.io/` and crate downloads from `https://static.crates.io/crates/` through a Cargo sparse registry index at `sparse+http://127.0.0.1:4874/cargo/`. Cargo requires both the `sparse+` prefix and the trailing slash.

To route Cargo through Decant across commands, add the source replacement to a project's `.cargo\config.toml` or your user-level `%USERPROFILE%\.cargo\config.toml`:

```toml
[source.crates-io]
replace-with = "decant"

[source.decant]
registry = "sparse+http://127.0.0.1:4874/cargo/"
```

To route a single command without editing `.cargo\config.toml`, save those lines to a temporary file (for example, `decant-cargo.toml`) and pass it with `--config` in PowerShell:

```powershell
cargo --config .\decant-cargo.toml fetch
```

If you launched Decant with `-port`, replace `4874` with your chosen port.

Git dependencies, path dependencies, and other `[registries]` entries bypass Decant. Local pulls through Decant Desktop require no credentials.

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

You can also apply the same settings in PowerShell with `composer config`:

```powershell
composer config repositories.packagist false
composer config repositories.decant composer http://127.0.0.1:4874/composer/
composer config secure-http false
```

If you launched Decant with `-port`, replace `4874` with your chosen port.

Because Composer applies `"secure-http": false` across the entire configuration scope—permitting plain HTTP for all repositories in that scope, not just the loopback gateway—keep it in an isolated temporary configuration rather than setting it globally or committing it into shared projects. Never commit temporary local overrides or put credentials in `composer.json`. If your project already has a `composer.lock` file generated without Decant, that lockfile embeds upstream `dist` URLs directly and bypasses Decant during `composer install`. Run `composer update --lock` through Decant first to refresh metadata and lockfile hashes while keeping currently locked package versions; a full `composer update` also refreshes the URLs, but can upgrade dependency versions.

Local pulls through Decant Desktop require no credentials. If you also connect Composer to a remote HTTPS Decant Server that requires authentication, store `http-basic` credentials in `auth.json` (or the `COMPOSER_AUTH` environment variable) and never commit credentials into `composer.json` or source control.

## Coding agent skills

Decant Desktop includes the same two built-in coding agent skills—written instructions you hand to a coding agent—as on macOS and Linux, covering all nine supported public sources (including RubyGems, Bundler, Cargo, and Composer). On **Home → Coding agent**, expand **Preview install skill** or **Preview vulnerability skill** to inspect either skill offline, or select **Copy install skill** or **Copy vulnerability skill** and paste the text into your agent with `Ctrl+V`. See [Coding agent skills](desktop.md#coding-agent-skills) for how both skills work, the available fix levels, and what the vulnerability skill checks and never does.

![Decant Desktop on Windows Home page Coding agent panel highlighting Copy install skill, Copy vulnerability skill, Preview install skill, and Preview vulnerability skill](images/desktop-windows/coding-agent-skills.png)

For coding agents that load `SKILL.md` files from disk, the installer places unmodified copies directly in the install directory:

- `%LocalAppData%\Programs\Decant\skills\decant\SKILL.md`
- `%LocalAppData%\Programs\Decant\skills\decant-vulnerabilities\SKILL.md`

As on macOS and Linux, these bundled files reference the default port `4874`. If you run Decant on another port, copy the skill from the app window instead.

## Updates

**Settings → Updates** checks GitHub Releases for `OttawaCloudConsulting/decant-server`, displays **Current version** and **Latest version**, reuses a successful check for up to one hour, provides **Check again**, and shows a **Release notes** link when a newer standard release (`vMAJOR.MINOR.PATCH`) is available. See [Check for updates](desktop.md#check-for-updates) for shared check behavior.

Unlike macOS and Linux, the Windows app does not download or install updates itself. When a newer release is found, **Download** stays disabled and **Settings** displays:

`Decant cannot update itself on this system. Download the new version from the release page.`

![Decant Desktop on Windows Settings Updates panel showing Current version 0.23.0, Latest version 0.24.0, Version 0.24.0 is available., the warning that Decant cannot update itself on this system with Download disabled, and the Release notes link](images/desktop-windows/settings-updates.png)

### How to upgrade

1. Close Decant Desktop.
2. Download the newer `Decant-Windows-x86_64-Setup.exe` and `Decant-Windows-x86_64-Setup.exe.sha256` from the [GitHub Releases page](https://github.com/OttawaCloudConsulting/decant-server/releases).
3. Verify the SHA-256 checksum (and optionally the Authenticode signature) as shown in [Download and verify](#download-and-verify).
4. Run the installer.

The installer upgrades the existing per-user installation in `%LocalAppData%\Programs\Decant` (cleaning obsolete module licence files under `licences\modules`), while keeping your rules, settings, audit history, and cache in `%LocalAppData%\Decant`.

### Trust and signing

Because upgrades on Windows are manual, verify each downloaded installer with its SHA-256 checksum and Authenticode signature (`Ottawa Cloud Consulting Inc.`, with a timestamp) before running it.

## Purge cache

Open **Settings → Local cache** to see how much disk space Decant's cache uses (**Size on disk**), refresh that figure (**Reload**), or clear cached packages and container image layers (**Purge cache**) without affecting your rules, settings, or audit history. For details on how cache size is measured and what purging removes, see [Purge cache](desktop.md#purge-cache).

Unlike macOS and Linux, **Size on disk** on Windows counts hard-linked files in the cache. Because **Purge cache** leaves hard-linked files in place and reports them as skipped, their size remains in **Size on disk** after purging.

![Decant Desktop on Windows Settings Local cache panel below Updates, highlighting the Reload button, Size on disk showing Less than 0.1 MB, and the Purge cache button](images/desktop-windows/settings-local-cache.png)

## Uninstall

Close Decant Desktop first, then remove **Decant Desktop** from Windows **Installed apps** (or run `%LocalAppData%\Programs\Decant\unins000.exe`). If Decant Desktop is still running, the uninstaller refuses with `Close Decant Desktop, then uninstall it again.`.

Uninstalling removes `%LocalAppData%\Programs\Decant` and its shortcuts, while keeping your data in `%LocalAppData%\Decant`.

## Local access and storage

### Where Decant keeps its files

- **Installed application, skills, and licence files:** `%LocalAppData%\Programs\Decant` — holds `Decant.exe`, `unins000.exe`, `skills\`, and licence and notice files (`LICENSE`, `NOTICE`, `THIRD_PARTY_NOTICES.md`, `LICENSES\`, and `licences\`).
- **User data:** `%LocalAppData%\Decant` — Decant uses `%LocalAppData%` instead of `%AppData%` so local cache and database files do not roam to other computers:
    - **Database and package cache:** `desktop.db` and `blobs\` (with `.decant-lock` inside `blobs\`). On first load of the full Open Source Vulnerabilities (OSV) `Go` export (10,299 records on 2026-12-30), the `BenchmarkPerfOSVGoFirstLoad` benchmark measured 4.39 mebibytes (MiB) of SQLite advisory database growth for Go modules in a fresh database (including SQLite's write-ahead log and shared-memory files). For RubyGems, `BenchmarkPerfOSVRubyGemsFirstLoad` measured `3.24 MiB` (`3.238 MiB`) of average first-load SQLite advisory database growth per operation in a fresh database (including remaining Write-Ahead Logging (WAL) and Shared Memory (SHM) files). For Rust crates, `BenchmarkPerfOSVCargoFirstLoad` measured `1.20 MiB` (`1.195 MiB`) of average first-load SQLite advisory database growth per operation in a fresh database (including remaining Write-Ahead Logging (WAL) and Shared Memory (SHM) files). For PHP Composer, `BenchmarkPerfOSVComposerFirstLoad` measured `16.17 MiB` of average first-load SQLite advisory database growth per operation in a fresh database (including remaining WAL and SHM files).
    - **Trivy database cache:** `%LocalAppData%\Decant\trivy`.
    - **WebView2 browser profile:** `%LocalAppData%\Decant\webview`.
    - **Update folder:** `%LocalAppData%\Decant\update` (not used for downloads on Windows).

To reset Decant to a fresh state, close Decant Desktop and remove `%LocalAppData%\Decant`.

### Local access and data sources

Local gateway access rules, the read-only vulnerability check route (`POST /-/decant/v1/check`), upstream data sources (the nine public registries, OSV advisories, the Cybersecurity and Infrastructure Security Agency (CISA) Known Exploited Vulnerabilities (KEV) watchlist, plus GitHub Application Programming Interface (API) checks when opening **Settings**), and the list of server-only features match macOS, using the Windows storage and Trivy paths listed above. See [Local access and storage](desktop.md#local-access-and-storage) ([What is reachable on the local port](desktop.md#what-is-reachable-on-the-local-port) and [Storage and data sources](desktop.md#storage-and-data-sources)).
