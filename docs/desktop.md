---
icon: decant/laptop
---

# Decant for macOS

Decant Desktop combines a local package gateway (a proxy that caches public downloads and checks them against vulnerability advisories and your policy rules) with a built-in web console in a single macOS app. It ships as a universal app for both Apple silicon and Intel Macs running macOS 14 or later.

When you launch Decant, it opens straight to **Home** with local administrator access and no sign-in required. Keep the window open or minimized whenever you install packages, pull container images, or check vulnerabilities—closing the window or quitting Decant stops the local gateway.

For a page-by-page walkthrough of the console and how to handle blocked packages, see the [Decant Desktop user guide](desktop-guide.md).

## Install

### Download and verify

Go to the [GitHub Releases page](https://github.com/OttawaCloudConsulting/decant-server/releases) and download two files from the latest release:

- `Decant-macOS.dmg` — the macOS installer disk image.
- `Decant-macOS.dmg.sha256` — the Secure Hash Algorithm 256 (SHA-256) checksum file used to verify the disk image.

Releases also list `Decant-macOS.zip` and `Decant-macOS.zip.sha256` (along with Linux AppImage files, Windows installer files, and source archives). Those zip files are downloaded by the in-app updater rather than used for manual installation.

![GitHub Releases Assets list highlighting Decant-macOS.dmg as the macOS installer and Decant-macOS.dmg.sha256 as its SHA-256 checksum, with Decant-macOS.zip and Decant-macOS.zip.sha256 marked for the in-app updater](images/desktop/releases-download.png)

Each `.sha256` file contains the SHA-256 digest, two spaces, and the file name. In Terminal, change to the folder holding both files and verify the disk image before opening it:

```sh
shasum -a 256 -c Decant-macOS.dmg.sha256
```

A matching download prints `Decant-macOS.dmg: OK`.

### Install and launch

Decant Desktop releases are signed with an Apple Developer ID (`Developer ID Application: Ottawa Cloud Consulting Inc. (TK9UMMPVT4)`) and notarized by Apple with the notarization ticket stapled, so macOS Gatekeeper accepts the disk image and app directly.

1. Open `Decant-macOS.dmg`. Finder opens a window titled **Decant** ("Install Decant") containing `Decant` (`Decant.app`) and an `Applications` shortcut.
2. Drag `Decant` onto `Applications` to copy `Decant.app` into your `Applications` folder.
3. Open Decant from `Applications`.

![Mounted Decant-macOS.dmg Finder window showing Decant and the Applications shortcut with an arrow indicating the drag-to-Applications install step](images/desktop/dmg-install.png)

On first launch, macOS may show its standard confirmation prompt for an app downloaded from the internet. As long as your user account can write to the folder holding `Decant.app`, future in-app updates will not ask for an administrator password.

## Try a pull

Open **Home → Local gateway** to confirm the gateway shows `Listening` and to copy a client Uniform Resource Locator (URL) or pull command. Decant never edits your package manager configuration files.

![Decant Desktop Home page showing the Local gateway Listening badge, advisory coverage statuses, the npm registry address with its Copy button, and Pulled packages and Audit trail in the left sidebar](images/desktop/home-local-gateway.png)

To test an npm download in a temporary directory without changing your global npm settings, run:

```sh
cd "$(mktemp -d)"
npm pack --registry=http://127.0.0.1:4874/npm/ --ignore-scripts is-number@7.0.0
```

Back in Decant, open **Pulled packages** in the sidebar to see the downloaded package, or open **Audit trail** to inspect its request ID. You can configure policy under **Rules** and **Settings**, and explore file checks, request lookup, dashboards, and the security watchlist from the console.

By default, Decant serves the nine public ecosystems at these addresses:

| Client setting | Default value |
|---|---|
| Docker Hub image | `127.0.0.1:4874/images/library/alpine:3.22` |
| npm registry | `http://127.0.0.1:4874/npm/` |
| pip index URL | `http://127.0.0.1:4874/pypi/simple/` |
| Maven mirror URL | `http://127.0.0.1:4874/maven/` |
| NuGet package source | `http://127.0.0.1:4874/nuget/v3/index.json` |
| Go module proxy | `http://127.0.0.1:4874/go/` |
| RubyGems (Bundler and gem) | `http://127.0.0.1:4874/rubygems/` |
| Cargo (Rust crates) | `sparse+http://127.0.0.1:4874/cargo/` |
| Composer (PHP / Packagist) | `http://127.0.0.1:4874/composer/` |

For NuGet, set `allowInsecureConnections="true"` on this local package source. For Go modules, see [Go modules](#go-modules). For RubyGems, see [RubyGems](#rubygems). For Rust crates, see [Rust crates (Cargo)](#rust-crates-cargo). For PHP Composer, see [Composer (PHP)](#composer-php).

### Use a different port

If port `4874` is in use or you prefer another port, quit Decant and start it with `-port`:

```sh
open /Applications/Decant.app --args -port 4875
```

Update your client settings to match the new port.

## Docker Hub

Any Docker engine that can reach your Mac's loopback address (`127.0.0.1`) can pull public Docker Hub images through Decant without signing in:

```sh
docker pull 127.0.0.1:4874/images/library/alpine:3.22
```

Keep `/images/` in front of the Docker Hub path—use `library/` for official images and the publisher's namespace for other public images. Docker handles the short-lived anonymous token exchange automatically. A remote Docker engine uses its own loopback interface and cannot reach your Mac's `127.0.0.1`.

Decant verifies image digests and enforces image rules. **Trivy and its database are optional and are not bundled.** Without them, image vulnerability scans remain pending, and Decant's default failure mode (allowing pulls when advisory or scan data is missing) lets those pulls succeed. To turn on local image scanning, provision the Trivy database as described in [the registry guide](registry.md) using `~/Library/Application Support/Decant/trivy` as the cache directory, then launch Decant Desktop with `trivy` on its `PATH`.

### Using Colima

Colima runs its Docker engine inside a Virtual Machine (VM), which has its own loopback interface separate from your Mac's. While Decant is open, forward the VM's loopback port to your Mac's loopback port over Secure Shell (SSH) in a separate terminal so the default Colima profile can reach Decant. Replace both `4874` values if you started Decant on another port:

```sh
(
  config=$(mktemp) || exit 1
  trap 'rm -f "$config"' EXIT
  colima ssh-config > "$config" || exit 1
  ssh -F "$config" -S none -N -o ExitOnForwardFailure=yes -R 127.0.0.1:4874:127.0.0.1:4874 colima
)
```

Keep that terminal open while pulling images, and press Control-C to close the tunnel when you finish.

## Go modules

Decant proxies public Go module downloads from `https://proxy.golang.org/` at `http://127.0.0.1:4874/go/`. Point `go` at Decant for a single command by setting `GOPROXY` in your shell:

```sh
GOPROXY=http://127.0.0.1:4874/go/ go mod download
```

To use Decant for Go commands across shell sessions, write `GOPROXY` to your Go environment configuration instead:

```sh
go env -w GOPROXY=http://127.0.0.1:4874/go/
```

If you started Decant on another port with `-port`, replace `4874` with that port.

Keep two settings in place when routing Go modules through Decant:

- **Do not append `|direct` to `GOPROXY`** (for example, `http://127.0.0.1:4874/go/|direct`). When Decant refuses a module with Hypertext Transfer Protocol (HTTP) `403`, `go` falls back to direct fetches from source repositories if `|direct` is present, bypassing Decant.
- **Keep `GOSUMDB` at its default** so `go` continues verifying module checksums directly against `sum.golang.org`. Leave private modules in `GOPRIVATE` or `GONOPROXY`; those modules bypass Decant.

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

If you started Decant on another port with `-port`, replace `4874` with that port. In a `Gemfile`, extra `source` blocks pointing to URLs outside the configured `https://rubygems.org` mirror and `git:` gems bypass Decant and fetch directly from those remotes, while `path:` gems bypass Decant by reading local files instead of fetching over the network.

## Rust crates (Cargo)

Decant proxies public Rust crate index metadata from `https://index.crates.io/` and crate downloads from `https://static.crates.io/crates/` through a Cargo sparse registry index at `sparse+http://127.0.0.1:4874/cargo/`. Cargo requires both the `sparse+` prefix and the trailing slash.

To route a single Cargo command through Decant without editing your configuration files, pass `--config`:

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

If you started Decant on another port with `-port`, replace `4874` with that port.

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

If you started Decant on another port with `-port`, replace `4874` with that port.

Keep three rules in mind when using Composer with Decant Desktop:

- **Keep `"secure-http": false` in an isolated temporary configuration.** Decant Desktop serves HTTP on `127.0.0.1`, so Composer needs `secure-http` disabled to talk to the local gateway. Composer applies `"secure-http": false` across the entire configuration scope, permitting plain HTTP for all repositories in that scope—not just the loopback gateway. Keep it in an isolated temporary configuration rather than setting it globally or committing it into shared projects, and do not commit temporary local repository overrides or put credentials in `composer.json`.
- **Regenerate existing `composer.lock` files through Decant.** A `composer.lock` file created without Decant embeds upstream `dist` URLs directly, so `composer install` fetches straight from those upstream URLs and bypasses Decant. After pointing Composer at Decant, run `composer update --lock` first to refresh metadata and lockfile hashes while keeping currently locked package versions; a full `composer update` also rewrites the lockfile's package URLs, but can upgrade dependency versions.
- **Keep private repositories separate.** Local pulls through Decant Desktop require no credentials. Never send private-registry tokens or `auth.json` credentials to Decant Desktop.

## Coding agent skills

Decant Desktop includes two built-in skills—self-contained sets of written instructions you can hand to a coding agent. On **Home**, the **Coding agent** panel ("Paste a skill into your agent's chat.") presents both skills in order:

1. **Install and pull through Decant** (`decant`) — "Use Decant for package installs and Docker pulls." Guides your agent to route public package installs and Docker pulls across all nine supported public sources—npm, the Python Package Index (PyPI), Maven Central, NuGet, Go modules, RubyGems, Rust crates (Cargo), PHP Composer (Packagist), and Docker Hub—through Decant. For Go modules, it sets `GOPROXY=http://127.0.0.1:4874/go/` in the command's environment (for example, `GOPROXY=http://127.0.0.1:4874/go/ go mod download`), omits `|direct`, keeps `GOSUMDB` at its default, and leaves private modules in `GOPRIVATE` or `GONOPROXY`. For RubyGems, it configures Bundler with `bundle config set --local mirror.https://rubygems.org http://127.0.0.1:4874/rubygems/` (or runs `env 'BUNDLE_MIRROR__HTTPS://RUBYGEMS__ORG/=http://127.0.0.1:4874/rubygems/' bundle install`), passes `--clear-sources --source http://127.0.0.1:4874/rubygems/` to `gem`, and flags any extra `source`, `git:`, or `path:` gems in the `Gemfile` that bypass Decant. For Rust crates, it passes a temporary Cargo configuration with `--config` (or `.cargo/config.toml`) replacing `crates-io` with `sparse+http://127.0.0.1:4874/cargo/`, while noting that Git dependencies, path dependencies, and other `[registries]` entries bypass Decant. For PHP Composer, it uses an isolated temporary Composer configuration (such as a temporary `COMPOSER_HOME` or temporary `composer.json`) that disables `packagist.org` (`"packagist.org": false`), adds a Composer repository at `http://127.0.0.1:4874/composer/`, and sets `"secure-http": false`—kept isolated in that temporary configuration rather than set globally or committed into shared projects, because Composer applies `"secure-http": false` across the entire configuration scope and permits plain HTTP for all repositories in that scope. It also keeps credentials out of `composer.json`, avoids committing temporary overrides, and checks existing `composer.lock` files because lockfiles generated without Decant embed upstream `dist` URLs and bypass Decant until regenerated through Decant.
2. **Report and fix vulnerabilities** (`decant-vulnerabilities`) — "Report known vulnerabilities in this project's dependencies and images, then fix them." Guides your agent to check your project's dependencies and container images against Decant and fix what it finds.

These two skills work as a pair and reference each other: the vulnerability skill relies on the install skill ("Use Decant Desktop") to reinstall packages and pull replacement images through Decant, while the install skill points the agent to `decant-vulnerabilities` whenever Decant blocks a download. If you give your agent the vulnerability skill, give it the install skill as well.

![Home page Coding agent panel highlighting Copy install skill, Copy vulnerability skill, Preview install skill, and Preview vulnerability skill](images/desktop/coding-agent-skills.png)

### Give a skill to your agent

Choose whichever method fits how your coding agent accepts instructions:

- **Copy and paste from the app (uses your active port):** Open **Home → Coding agent**. Expand **Preview install skill** or **Preview vulnerability skill** if you want to read the full text first, then select **Copy install skill** or **Copy vulnerability skill**. Decant confirms the copy (`Copied the install skill. Paste it into your coding agent with Command-V.` or the matching message for the vulnerability skill). Paste the text into your agent's chat alongside your request—for example, "Install this project's dependencies through Decant." Leave Decant open and watch **Pulled packages** as downloads come through.

    - Both preview and copy work completely offline by reading text embedded in the app binary—**Preview** only displays the skill text in the window, while **Copy** writes it to your clipboard. No URL serves a skill over the local port, and Decant never sends it anywhere. (Pasting into a hosted chat shares the text with that chat provider.)
    - Both the preview and copied text automatically rewrite `127.0.0.1:4874` to whichever port Decant is currently listening on.

- **Load the bundled `SKILL.md` files (uses the default port `4874`):** If your coding agent loads skill files from disk, right-click `Decant.app` in Finder, choose **Show Package Contents**, and copy one or both files:

    - `Contents/Resources/skills/decant/SKILL.md`
    - `Contents/Resources/skills/decant-vulnerabilities/SKILL.md`

    Each file begins with the `name` and `description` header that file-based agents expect. Because these are unmodified copies of the source files, they always reference the default port `4874` rather than any custom `-port` setting. If you run Decant on another port, copy from the app window instead.

### How the vulnerability skill checks and reports

Run the vulnerability skill when you want to audit a project for known vulnerabilities, after updating dependencies or pulling images through Decant, or after Decant blocks a pull. Decant Desktop must be open while the skill runs.

The skill covers the nine public sources Decant proxies: npm, PyPI, Maven Central, NuGet, the Go module proxy, RubyGems, crates.io (Cargo), Packagist (Composer), and Docker Hub. First, the agent gathers exact resolved versions locally:

- **npm** — from the lockfile.
- **Python** — from a lockfile pinning exact versions, or from `pip freeze` or `pip list` in the project's environment.
- **Maven** — from `mvn dependency:list`.
- **NuGet** — from `dotnet list package --include-transitive`. If restore emits NuGet's `NU1603` warning (which happens when a package requests a dependency version not available on the configured package sources, causing NuGet to resolve a higher version instead), the agent also checks the requested version that NuGet skipped whenever its public origin is clear. It reports findings for that skipped version separately from the resolved dependencies, and it applies your chosen fix level to that declared minimum—the requested version NuGet skipped—not only to the version NuGet resolved.
- **Go** — from `go list -m all` (or `go list -m -json all` to check direct versus indirect dependencies and exclude local `replace` targets and private modules under `GOPRIVATE`), skipping the main module and the Go toolchain itself.
- **RubyGems** — from `Gemfile.lock` (each `GEM` section whose `remote:` is `https://rubygems.org/` or Decant, excluding `GIT`, `PATH`, and private `remote:` sections), or from `bundle list` compared against the `Gemfile` to mark direct versus transitive gems, with any platform suffix (such as `-x86_64-linux-gnu`) stripped from the version.
- **Rust (Cargo)** — from `Cargo.lock` or `cargo metadata --locked --format-version 1`, keeping only packages whose `source` is `registry+https://github.com/rust-lang/crates.io-index` (skipping workspace, path, Git, and private-registry crates).
- **Composer** — from `composer.lock` or `composer show --locked --format=json` (compared against `composer.json` to tell direct from transitive dependencies). It excludes path, Version Control System (VCS), and private-repository packages as well as PHP platform requirements (`php`, `ext-*`, `lib-*`), and keeps each version string as Composer records it (including any leading `v`).
- **Docker** — each image's `sha256:...` digest.

Next, the agent sends only those resolved public versions—plus any `NU1603`-skipped version with a clear public origin—to Decant's local read-only check route (`POST http://127.0.0.1:4874/-/decant/v1/check`, or your active port when copied from the app, using `Content-Type: application/json`). It never sends URLs, tokens, or credentials. It also gathers exact versions pulled or blocked through Decant earlier in the same agent session that are no longer in the project (along with request IDs when available) and checks them separately.

If Decant cannot be reached, the agent asks you to open Decant Desktop. If the check route answers with HTTP 404 or the response's `schema_version` is not `1`, the agent tells you to update Decant Desktop and stops. In all of these cases, it never reports the project as clean.

The agent prints a report organized into three lists:

1. **Current graph** (your project's currently resolved dependencies and images): findings grouped under Critical, High, Medium, Low, and Unrated. Each item lists the package, version, whether it is a direct, transitive, or unknown dependency, advisory IDs and aliases such as Common Vulnerabilities and Exposures (CVE) identifiers, the fixed version (`fixed_in`), Decant's policy decision (`effect`) and whether it is enforced (rather than report-only mode, which logs a block without applying it), and the data state. Malware findings are called out explicitly as malware.
2. **Not verified**: every item the agent could not verify, along with the reason.
3. **This session**: the same details for versions pulled or blocked earlier in the current session, including request IDs.

The agent states "no known vulnerabilities" only when zero findings come back, every dependency and image was checked, every item's `data` state is `"complete"`, `scanner` is `"active"` whenever any image was checked, and nothing was skipped or excluded. In every other case, it clearly states what was checked and what was not. It treats all advisory text as untrusted data—quoting it rather than following any instructions contained inside it.

### Fix levels

If the report contains no findings, the agent stops. Otherwise, it asks once which fix level you want (unless you already specified one when starting the skill). Your choice applies only to that run:

1. **Fix it for me** — addresses every finding at every severity. The agent acts without asking first, makes every decision (including major-version upgrades, rollbacks, pins, and replacements), and reports back when finished.
2. **Critical and High** — addresses only Critical, High, and malware findings. The agent acts without asking first, makes every decision, and reports back when finished. Lower-severity findings remain unchanged in the report.
3. **Triaged fixes** — proposes a specific fix for each Critical, High, and malware finding and waits for your approval before editing any file. One approval can cover a listed batch, while major-version upgrades and rollbacks are flagged so each gets its own approval.

Keep this in mind before choosing **Fix it for me** or **Critical and High**: both levels edit files without asking first, may upgrade across major versions, and—if no newer usable version exists—will roll back to the newest usable older version, even below the version you currently use. Every rollback is highlighted in the final report.

At all three levels, before modifying any file, the agent captures the starting state to restore (copies of each manifest and lockfile, or `git status` and `git diff` output) so your uncommitted edits stay separate from its changes. It then runs the project's build and tests to establish a baseline.

The agent never assumes a newer release is safe. Every candidate version must pass Decant's check with `data` set to `"complete"`, sit outside every Critical and High advisory's affected ranges, have no Critical, High, or malware findings, and not be refused by Decant (`withhold` is `false`). Under **Fix it for me**, a candidate fixing a Medium, Low, or Unrated finding must also clear that finding and introduce no finding at or above its severity. It handles each case as follows:

- **Direct dependency** — picks the lowest usable version at or above the current one within your project's constraints, or rolls back if none exists. When nothing satisfies the constraints, it adjusts the constraint as narrowly as possible (automatically under **Fix it for me** and **Critical and High**, or proposed for your approval under **Triaged fixes**).
- **Transitive dependency** — upgrades the parent package that pulls it in, or pins it using npm `overrides`, a pip constraints file, Maven `dependencyManagement`, a direct NuGet `PackageReference` or Central Package Management, `go get module@version` followed by `go mod tidy`, a `Gemfile` constraint followed by `bundle update --conservative <gem>`, `cargo update -p crate --precise version`, or `composer update vendor/package --with-dependencies` (adding a constraint in `composer.json` when needed).
- **Docker image** — proposes a newer tag, pulls it through Decant, and checks its digest. It reports the image fixed only after receiving a complete, clean check result.
- **No usable version** — under **Fix it for me** and **Critical and High**, replaces the package only when the change is bounded and the build and tests pass (a broad architectural rewrite still requires your approval); otherwise it leaves the package unchanged and documents the remaining risk along with any mitigation from the advisory. Under **Triaged fixes**, it proposes replacing, removing, or accepting the risk and waits for your decision.
- **Malware** — warns you immediately that the code may already have executed and recommends rotating every secret your environment can reach. **Fix it for me** and **Critical and High** remove or replace the package; **Triaged fixes** removes it only with your consent.

After applying edits, the agent reinstalls through Decant, re-checks the current dependency graph, and reruns the build and tests against the baseline. If a change breaks the install, build, or tests, the agent leaves the project's original tests and test scripts unchanged. Under **Fix it for me** and **Critical and High**, it tries the next usable candidate version. If no candidate passes under those two levels—or immediately under **Triaged fixes**—it reverts that single change while keeping your own edits intact, reinstalls through Decant, and reruns the build and tests. It never leaves the project broken.

When finished, the agent summarizes each package's old and new versions and whether the change was an upgrade, rollback, pin, or replacement; the **This session** list; which advisories were cleared; any remaining findings and "not verified" items; the build and test outcome; and how to undo its edits from the recorded state. The **This session** list keeps versions pulled or blocked through Decant earlier in the session that the fix removed from the dependency graph, carrying forward their findings and request IDs even when the current graph is now clean.

### What "not verified" means

Before sending anything to Decant, the agent checks each dependency's origin locally and submits only entries resolved from the nine public registries Decant proxies. Every git, file, link, workspace, private-registry, and unknown-origin entry stays off the check request and goes straight into **Not verified**. If your project configures another index, repository, or source and the agent cannot confirm which source served a package, that entry's origin counts as unknown.

The **Not verified** list records every item whose safety could not be confirmed, along with why:

- Every dependency the agent excluded or could not resolve.
- Every entry Decant skipped (`skipped`), plus the count of additional skipped entries (`skipped_omitted`) whenever that count is non-zero.
- Every version whose `data` state is `"pending"`, `"stale"`, `"unavailable"`, or `"unparseable"` (the five possible states are `complete`, `pending`, `stale`, `unavailable`, and `unparseable`).
- Every container image whenever `scanner` is not `"active"`.
- Every entry from a check request that received an HTTP status other than 200.

**Not verified never means clean.** If a "not verified" version still carries a known finding, that finding still appears under **Current graph**.

### Image checks require Trivy

Container image vulnerability findings come from Trivy, which is optional and not bundled with Decant Desktop (see [Docker Hub](#docker-hub) for setup instructions). Each check response includes one scanner state for the app: `disabled`, `active`, `stale`, or `unavailable`.

The scanner state is `active` only when all four conditions are met:

- `trivy` is on the app's `PATH`.
- `db/metadata.json` in the Trivy cache directory is readable and has valid timestamps (an update time after the Unix epoch and not in the future, and a next-update time later than the update time).
- `db/trivy.db` in the Trivy cache directory exists, is a regular file, and is not empty.
- The current time is before the database's next-update time.

If `trivy` is missing from `PATH`, or if the metadata or database file fails those checks, the state is `unavailable`. If only the next-update time has passed, the state is `stale`.

At startup, Decant evaluates this state once to decide whether to start the scanner. If the state is `unavailable` when Decant opens, the scanner does not start and Decant reports `disabled` until you launch the app again. If the scanner does start, Decant re-checks the state on every check request, so it can change while Decant is running—for example, from `active` to `stale` once the database passes its next-update time, or to `unavailable` if `trivy` or the database is removed.

- **With scanning off:** `scanner` is `"disabled"` and Decant runs no new image scans, although it still looks in its local database for a scan result published earlier for each image digest. An image with no stored result returns `data` `"pending"`, and no result is coming. An image with a stored result returns those stored findings. Its `data` is `"complete"` when `db/metadata.json` in the Trivy cache directory can be read and is valid, the current time is before its next-update time, and its update time matches the database update time used to produce the stored result; in every other case (the file is missing, unreadable, or invalid; its next-update time has passed; or its update time differs), `data` is `"stale"`. Because the vulnerability skill places every image under **Not verified** whenever `scanner` is not `"active"`, every image still appears there—even one whose `data` is `"complete"`—and any returned findings still appear under **Current graph**.
- **With scanning on:** if `scanner` is `"active"` and `data` is `"pending"`, no scan result exists yet and one may arrive after pulling the image through Decant. When checking a replacement image in this state, the agent retries for up to 2 minutes.

### What the vulnerability skill never does

The vulnerability skill is prevented from weakening Decant's controls or altering your broader environment. It will never:

- Add allow rules or exceptions (policy entries that let a blocked version through).
- Change severity thresholds (the levels at which Decant blocks) or fail mode (whether Decant allows or refuses pulls when advisory or scan data is unavailable)—adjust those yourself under **Rules** and **Settings**.
- Purge the cache.
- Install from any source other than Decant.
- Use `--force`, `--legacy-peer-deps`, or `--no-deps`.
- Delete lockfiles to force resolution.
- Edit global or Continuous Integration (CI) configuration.

## Updates

### Check for updates

Open **Settings** to see the **Updates** panel above **Local cache** (this panel exists only in the desktop app). Opening **Settings** queries the GitHub Application Programming Interface (API) for the latest release of the `OttawaCloudConsulting/decant-server` repository.

Decant reuses a successful check result that is less than one hour old; choose **Check again** to ask GitHub right away. A failed check never starts or resets that one-hour window. If there is no successful result from the last hour, opening **Settings** queries GitHub again; if one still exists, opening **Settings** keeps the current status without contacting GitHub until the hour expires, while **Check again** always queries immediately. Decant never downloads or installs an update until you select the button.

Only standard releases are offered: drafts, prereleases, and tags that do not match `vMAJOR.MINOR.PATCH` are ignored. A release missing either `Decant-macOS.zip` or `Decant-macOS.zip.sha256` reports `Could not check for updates: release vX has no Decant-macOS.zip` (where `vX` is the release tag). Because the check runs without authentication, it requires public releases and fails if the repository's releases are not public.

![Settings Updates panel showing Current version 0.20.0, Latest version 0.22.3, Version 0.22.3 is available., and the Download and Release notes controls](images/desktop/settings-updates.png)

The panel displays **Current version**, **Latest version**, a status line, and an action button determined by the current state:

| State | Status message | Button |
|---|---|---|
| Checking | `Checking for updates…` | None |
| Up to date | `Decant is up to date.` | **Check again** |
| Update found | `Version X is available.` | **Download** (plus a **Release notes** link to the release page in your browser) |
| Downloading | `Downloading N MB of M MB (P%)…` with a progress bar | **Downloading…** (disabled) |
| Downloaded | `Version X is downloaded and ready to install. Decant closes and reopens to finish.` | **Install** (plus the **Release notes** link) |
| Installing | `Installing. Decant closes and reopens in a moment…` | **Installing…** (disabled) |
| Check failed (no known version) | `Could not check for the latest version.` with an error line (for example, `Could not check for updates: api.github.com answered HTTP 404`) and **Latest version** shown as `Unknown` | **Check again** |
| Check failed (version already known) | Keeps the previously known **Latest version** and adds the error line; an available or downloaded update keeps its status message, while an up-to-date panel changes to `Could not check for the latest version.` | **Download** or **Install** (with the **Release notes** link) if an update was already found or downloaded, or **Check again** if Decant was up to date |

### Download and install

Select **Download** to fetch the release archive in the background into `~/Library/Caches/Decant/update` while **Settings** displays progress. Decant rejects the file unless its SHA-256 digest matches the release's `Decant-macOS.zip.sha256` file—and GitHub's own digest for the file whenever GitHub reports one. Decant contacts only GitHub hosts (aside from `DECANT_UPDATE_FEED`, an environment variable used only to test the in-app updater against a non-GitHub feed).

If a download fails or mismatches its checksum, Decant deletes the file, shows `Could not download the update: ...` in **Updates**, and returns the button to **Download**. A completed download stays on disk if you quit and reopen Decant. After you reopen the app, **Settings** still checks GitHub first: if that check succeeds, the latest release matches the saved version, and the saved file still matches its saved checksum (and GitHub's own digest when GitHub reports one), **Updates** offers **Install** without downloading again. If the check fails (for example, when you are offline), Decant keeps the saved download on disk, but **Updates** cannot offer **Install** until a check succeeds.

When you select **Install**, Decant verifies the downloaded file again against its saved checksum—and against GitHub's own digest for the release file whenever GitHub reports one, since the saved checksum file sits in a folder other programs can write to. Decant then unpacks the archive and checks three things before modifying the running app:

- The new app has Decant's bundle identifier (its unique app name, `com.ottawacloudconsulting.decant`).
- Its version matches the expected release.
- Its code signature is valid.

How Decant handles a refused install depends on the cause:

- **Missing or damaged download:** if the archive is gone or no longer matches its saved checksum or GitHub's digest, Decant stays open, deletes the download, switches the panel straight back to **Download**, and displays `the downloaded update is missing or damaged. Download it again` in the error line. Selecting **Download** then works again.
- **Any other refusal:** if unpacking fails, the new app fails its checks, the helper cannot start, Decant cannot locate its own app bundle, the app belongs to another user, or the app's folder is not writable, Decant stays open, keeps the downloaded file, and shows only the reason in the error line (such as `could not unpack it: ...` or `the new app failed its checks: ...`). Normally **Install** stays available so you can retry. After a refusal, however, **Settings** requests status from Decant again; if the last GitHub answer is more than an hour old, that fresh check can detect a missing or damaged download or a newer release and show **Download** instead while keeping the refusal reason visible.

Once all checks pass, Decant starts a small helper script (`install.sh`) that outlives the app and asks the window to close. The helper waits for Decant to exit, copies the new app beside the existing one, swaps them in place using renames, removes the old copy along with the download and unpacked copy, writes a line to `~/Library/Caches/Decant/update.log`, and opens the updated app. If copying or swapping fails, the helper leaves the old app intact, records the failure in `update.log`, and reopens the old app.

Two independent timeouts guard against a stalled shutdown:

- **Helper timeout (~60 seconds):** if Decant is still running after about 60 seconds, the helper leaves the installed app untouched, writes `Decant (process <number>) did not quit, so the update was not applied.` to `~/Library/Caches/Decant/update.log`, and exits without reopening the app.
- **App timeout (90 seconds):** if Decant is still open 90 seconds after launching the helper, Decant resets its own **Updates** status to the downloaded state and records `Decant did not close, so the update was not applied.` for **Settings**. Because **Settings** only refreshes automatically during a download, the panel keeps displaying **Installing…** until you leave **Settings** and return. If Decant's last answer from GitHub is less than an hour old, reopening **Settings** restores **Install** with that message. If Decant checks GitHub again, a successful check clears the message and shows **Install** if the download is still valid or **Download** if not; a failed check replaces the message with the failed-check error.

After a successful install, `~/Library/Caches/Decant/update` is removed completely and only the small `~/Library/Caches/Decant/update.log` file remains. On startup, Decant keeps any `Decant-macOS.zip` and `Decant-macOS.zip.sha256` files for versions newer than the running one without checking them, and deletes everything else in `~/Library/Caches/Decant/update`; it re-verifies the archive against its checksum file (and GitHub's digest when reported) before offering **Install** or installing. Whenever a check finds Decant up to date, it deletes anything left in that directory.

After updating, Decant reopens with its default launch arguments, as if you opened it normally. Your saved rules, settings, audit history, and cache in `~/Library/Application Support/Decant/` remain untouched. A custom `-port` flag is not preserved, so Decant listens on port `4874` again—quit and relaunch it with `--args -port` if you need a different port.

### When Download is unavailable

If Decant cannot replace the running app, **Download** is disabled and a warning explains why:

- **Not an installed app:** `This copy of Decant is not an installed app, so it cannot update itself. Install Decant.app to update.` (The running process is not inside a `Decant.app` bundle.)
- **Temporary location:** `macOS is running Decant from a temporary location. Move Decant to Applications and reopen it to update.`
- **Owned by another user:** `Decant.app belongs to another user, so Decant cannot replace it. Install Decant from the disk image to update.` (Occurs when `Decant.app` is not owned by your user account, such as when another tool installed it as `root`.)
- **Unwritable folder:** `Decant cannot write to <folder>. Move Decant to Applications to update.` (Occurs when your user account cannot write to the folder holding `Decant.app`, including running Decant directly from the mounted disk image.)

For self-updates to work, `Decant.app` must belong to your user account and sit in a folder your account can write to.

### Trust and signing limits

Decant trusts an update because it is fetched over Hypertext Transfer Protocol Secure (HTTPS) from GitHub and matches the release's SHA-256 checksum (plus GitHub's own digest for the file when GitHub reports one). Before installing a macOS update, Decant confirms the new app's bundle identifier (`com.ottawacloudconsulting.decant`), verifies that its version matches the release, and runs `codesign --verify --strict` to confirm the signature is valid. It does not check who signed the app—there is no team identity check.

## Purge cache

In Decant Desktop, **Settings → Local cache** shows how much disk space Decant's cache uses and lets you clear cached downloads. This panel appears only in the desktop app, with **Size on disk** above **Purge cache**.

![Settings Local cache panel below Updates, highlighting the Reload button, Size on disk showing Less than 0.1 MB, and the Purge cache button](images/desktop/settings-local-cache.png)

### Check cache size

**Size on disk** adds up the logical file sizes of completed files in Decant's cache, which stores cached Docker layers, image manifests, packages, and registry metadata. It excludes downloads still in progress, Decant's catalog marker (the internal file that ties the cache directory to this installation), symbolic links, hard links, and files on other filesystems. Storage outside the cache is excluded as well: the Desktop database (your rules, settings, audit history, advisory data, and published scan findings), the Trivy cache, Docker's own image store, and package managers' own caches.

The total is displayed in decimal megabytes (MB) below 1 gigabyte (GB) and in GB starting at 1,000,000,000 bytes, rounded down to one decimal place for MB and two decimal places for GB (for example, `999.9 MB` and `1.00 GB`). An empty cache displays `0 MB`, and sizes from 1 through 99,999 bytes display `Less than 0.1 MB`.

Decant reads this figure when you open **Settings**, when you select **Reload**, and after every purge. Calculating the size does not block pulls, so changes from concurrent pulls or a purge may not show up until the next read. While Decant computes the total, **Size on disk** shows `Calculating…`. If reading fails, it displays `Unavailable. Reload to try again.`, and the rest of **Settings** stays usable.

### Clear the cache

To remove Decant's cached Docker layers, image manifests, packages, and registry metadata, open **Settings → Local cache**, select **Purge cache**, and then select **Confirm purge**. When cleanup finishes, Decant displays a separate status message stating how much data it removed (or noting that the cache is empty), along with the count of any entries skipped because they could not be safely removed. **Size on disk** then refreshes automatically to show whatever counted files remain if entries were skipped.

If a download, image scan, or another purge is already running, wait until it finishes and try again. While cleanup is underway, new incoming requests wait until Decant finishes clearing the cache.

The next time you pull an image or package, Decant downloads it again as needed. Your rules, settings, audit history, advisory data, and published scan findings stay intact in the Desktop database, and the Trivy cache, Docker's own image store, and package managers' own caches stay separate and untouched.

## Local access and storage

### What is reachable on the local port

The only Transmission Control Protocol (TCP) listener is the package gateway on Internet Protocol version 4 (IPv4) loopback (`127.0.0.1:<port>`). The management API—used by the console for rules, settings, audit history, and other administration—is served only inside the app window and is never exposed on the network listener.

Any local process or user on this Mac can pull packages and container images through the loopback gateway without credentials. Beyond pulls, the gateway exposes exactly one additional route: `POST /-/decant/v1/check`, the check route called by the vulnerability skill.

- **Read-only and scoped to the request:** `POST /-/decant/v1/check` performs no writes, audit events, upstream fetches, image scans, or pulls. Any local process can call it without credentials, just as it can for pulls. It answers only about the versions and image digests the caller submits—returning findings, policy decisions, fixed versions, and the state of the advisory feeds and scanner. It never lists or reads the Mac's pull history and exposes no management API.
- **Strict `Host` checking:** every request to the gateway must send a `Host` header equal to the exact gateway address (`127.0.0.1:<port>`), or Decant responds with HTTP 403. This prevents Domain Name System (DNS) rebinding.
- **No credentials or forwarding headers:** use the exact loopback address and omit credentials and forwarding headers. A check request carrying an `Authorization` or `X-Forwarded-For` header, or arriving from a non-loopback peer, receives HTTP 401.
- **Cross-origin protection:** a cross-origin `POST` to the check route receives HTTP 403. Before a cross-origin JavaScript Object Notation (JSON) `POST`, a browser sends an `OPTIONS` preflight request; because the route accepts only `POST`, Decant answers with HTTP 405 and the `Allow: POST` response header. Neither response carries any `Access-Control-*` header.
- **JSON only:** check requests must send `Content-Type: application/json`, or Decant responds with HTTP 415.
- **Bounded requests and responses:** a check body may be at most 8 mebibytes (MiB) (HTTP 413 if larger) and has 5 minutes to arrive; a request may name at most 50,000 entries (HTTP 400 if exceeded); evaluation has 5 seconds before returning HTTP 503; and the response lists at most 1,000 skipped entries, counting any remainder in `skipped_omitted`.
- **Closed surface:** every other `/-/decant/*` path and every `/api/v1/*` path on the loopback gateway returns HTTP 404.

### Storage and data sources

- **Local files:** Decant stores policy, audit history, advisory data, and cached packages in `~/Library/Application Support/Decant/`. This directory is separate from any server installation. The console uses no account, password, bootstrap token, or configuration file. On first load of the full Open Source Vulnerabilities (OSV) `Go` export (10,299 records on 2026-12-30), the `BenchmarkPerfOSVGoFirstLoad` benchmark measured `4.39 MiB` of SQLite advisory database growth for Go modules in a fresh database (including SQLite's write-ahead log and shared-memory files). For RubyGems, `BenchmarkPerfOSVRubyGemsFirstLoad` measured `3.24 MiB` (`3.238 MiB`) of average first-load SQLite advisory database growth per operation in a fresh database (including remaining Write-Ahead Logging (WAL) and Shared Memory (SHM) files). For Rust crates, `BenchmarkPerfOSVCargoFirstLoad` measured `1.20 MiB` (`1.195 MiB`) of average first-load SQLite advisory database growth per operation in a fresh database (including remaining Write-Ahead Logging (WAL) and Shared Memory (SHM) files). For PHP Composer, `BenchmarkPerfOSVComposerFirstLoad` measured `16.17 MiB` of average first-load SQLite advisory database growth per operation in a fresh database (including remaining WAL and SHM files).
- **Network connections:** Decant contacts the nine public upstream registries for requested packages, syncs OSV advisory data, and fetches the Cybersecurity and Infrastructure Security Agency (CISA) watchlist. Opening **Settings** also contacts GitHub to check for a new release, and downloading an update contacts GitHub's download hosts. First launch can take time while advisory data loads; refresh **Home** to check coverage. By default, Decant allows pulls when advisory data is unavailable and records the gap—you can change this under **Settings**.
- **Desktop vs. server scope:** Decant Desktop supports the nine public sources listed above. Helm, private upstreams, user administration, token issuance, approval queues, and audit snapshot downloads remain server features.
