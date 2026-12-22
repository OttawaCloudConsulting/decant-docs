---
icon: decant/laptop
---

# Decant for macOS

Decant Desktop packages the local gateway and web console into one macOS app. Launching it opens straight to **Home** with local admin access and no sign-in. Keep the window open or minimized while installing packages, pulling images, or checking vulnerabilities—closing the window or quitting Decant stops the gateway.

## Build and launch

You need a Mac running macOS 14 or later, Go (see the version in [go.mod](https://github.com/OttawaCloudConsulting/decant-server/blob/main/go.mod)), and Xcode Command Line Tools. From the repository root, build and open the app:

```sh
scripts/desktop/build-macos.sh
open dist/Decant.app
```

You can pass an optional version number to stamp into the build:

```sh
scripts/desktop/build-macos.sh v0.15.0
```

The script accepts `vMAJOR.MINOR.PATCH` and an optional prerelease label such as `v0.15.0-rc.1`. Build metadata (such as `+1`) and any other format are rejected, and passing more than one argument prints a usage line and exits with status `2`.

- **With a version:** the script stamps the version into the binary and into `Info.plist` (`Info.plist` receives only the numbers before any prerelease label). **Settings → Updates** shows it as the current version.
- **Without a version:** the script creates a development build. **Settings → Updates** shows the current version as `Development build`, and every release counts as newer, so **Updates** offers the latest release.

The build script compiles a universal app for Apple silicon and Intel and writes five files into `dist/`, replacing any previous `Decant.app` and `Decant-macOS.*` files there:

- `dist/Decant.app` — the macOS application bundle.
- `dist/Decant-macOS.dmg` — the installer disk image, containing `Decant.app` and an `Applications` shortcut to drag it onto. After creating the image, the script mounts it read-only, verifies the app's signature and the `Applications` shortcut, and unmounts it.
- `dist/Decant-macOS.zip` — the archive downloaded by the in-app updater.
- `dist/Decant-macOS.dmg.sha256` — checksum file for the disk image in `shasum` format: the Secure Hash Algorithm 256 (SHA-256) digest, two spaces, then the file name.
- `dist/Decant-macOS.zip.sha256` — checksum file for the updater archive, in the same `shasum` format.

By default, with no signing variables set, the build script signs `Decant.app` ad hoc (`codesign --sign -`, a local signature made without an Apple developer certificate), leaves `Decant-macOS.dmg` unsigned, and does not notarize either file. Continuous integration (CI)—the project's GitHub Actions builds—runs this way because it holds no signing secrets. macOS Gatekeeper (macOS's check on apps downloaded from the internet) blocks an ad hoc signed download until the user explicitly allows it.

To sign with an Apple Developer ID (Apple's certificate for distributing Mac apps outside the App Store) and optionally notarize the build (Apple's automated scan and approval for distribution), set one or both environment variables:

- `DECANT_SIGN_IDENTITY` — the name of a "Developer ID Application" signing identity in the build Mac's keychain, for example `"Developer ID Application: Ottawa Cloud Consulting Inc. (TK9UMMPVT4)"`. With this variable set, the script signs `Decant.app` with the hardened runtime (an Apple security setting required for notarization) and a secure timestamp, and also signs `Decant-macOS.dmg`.
- `DECANT_NOTARY_PROFILE` — the name of a `notarytool` keychain profile created once with `xcrun notarytool store-credentials`. With this variable set, the script submits the app and then the disk image to Apple's notary service, waits for Apple's verdict, staples (attaches) the approval ticket to each file so Gatekeeper accepts them even offline, and checks each with `stapler validate` and `spctl`.

`DECANT_NOTARY_PROFILE` requires `DECANT_SIGN_IDENTITY`. If you set only the notary profile, the script stops with exit status `2` and prints `DECANT_NOTARY_PROFILE needs DECANT_SIGN_IDENTITY: Apple notarizes only Developer ID signed code.` Notarizing requires a network connection to Apple, and each submission typically takes a few minutes. If Apple does not accept a file, the script stops with an error and tells you to inspect the reason with `xcrun notarytool log <id> --keychain-profile <profile>`.

Create the `notarytool` keychain profile once before notarizing, replacing `decant-notary` (if you want another profile name), `you@example.com`, and `TEAMID1234` with your own profile name, Apple ID, and team ID:

```sh
xcrun notarytool store-credentials "decant-notary" --apple-id "you@example.com" --team-id "TEAMID1234"
```

The command prompts for an app-specific password (created at `account.apple.com` under **Sign-In and Security → App-Specific Passwords**), verifies it with Apple, and saves it in your keychain. To authenticate with an App Store Connect Application Programming Interface (API) key instead, replace `--apple-id` and `--team-id` with `--key "$HOME/AuthKey_ABC123DEFG.p8" --key-id "ABC123DEFG" --issuer "00000000-0000-0000-0000-000000000000"`, substituting the path to your `.p8` key file, its key ID, and your issuer ID.

For example, to build, sign, and notarize a release (substituting your own signing identity and keychain profile name):

```sh
DECANT_SIGN_IDENTITY="Developer ID Application: Ottawa Cloud Consulting Inc. (TK9UMMPVT4)" DECANT_NOTARY_PROFILE="decant-notary" scripts/desktop/build-macos.sh v0.15.0
```

The build packages the checked-in web console, so if you edit files in `web/`, run `npm ci --ignore-scripts` and `npm run build` in `web/` before rebuilding the app.

Decant requires native execution, and the build script verifies both architectures with `lipo`. Open the app normally for runtime testing, and test the Intel build on an Intel Mac. Launching the executable with `arch -x86_64` on Apple silicon bypasses the app's launch settings and can trigger the [macOS 28 Rosetta warning](https://support.apple.com/en-us/102527).

To publish a release, attach `Decant-macOS.dmg`, `Decant-macOS.zip`, `Decant-macOS.dmg.sha256`, and `Decant-macOS.zip.sha256` to the GitHub release. Nothing in the repository uploads them automatically. The in-app updater needs at least `Decant-macOS.zip` and `Decant-macOS.zip.sha256` on the release.

## Install and update

### Download and verify

You can install a prebuilt release instead of building from source. Download `Decant-macOS.dmg` and its checksum file `Decant-macOS.dmg.sha256` from the [GitHub Releases page](https://github.com/OttawaCloudConsulting/decant-server/releases). Each release also includes `Decant-macOS.zip` and `Decant-macOS.zip.sha256`, which the in-app updater downloads rather than manual installs.

From the folder holding both files, verify the SHA-256 checksum before opening the disk image:

```sh
shasum -a 256 -c Decant-macOS.dmg.sha256
```

Each `.sha256` file holds the digest, two spaces, and the file name.

### Install and first launch

Open `Decant-macOS.dmg` and drag `Decant.app` onto the `Applications` shortcut. If you built Decant yourself, install it from `dist/Decant-macOS.dmg` or move `dist/Decant.app` directly into `Applications`. As long as your user account can write to the folder holding `Decant.app`, later in-app updates need no administrator password.

How Decant opens the first time depends on whether that copy was notarized—each release's notes say how it was signed:

- **Notarized release:** Apple has scanned and approved the app for distribution. It opens normally the first time, with at most macOS's standard "downloaded from the Internet" confirmation.
- **Not notarized (ad hoc signed, or Developer ID signed without notarization):** macOS Gatekeeper (macOS's check on apps downloaded from the internet) blocks it on first launch. Only after verifying the SHA-256 checksum above, allow it in macOS:

    1. Try to open Decant from `Applications`; macOS blocks it.
    2. Open **System Settings → Privacy & Security**, scroll to **Security**, and choose **Open Anyway** for Decant (this button is available for about an hour after the blocked attempt).
    3. Confirm **Open** in the dialog that follows, entering your login password if asked.

To check which kind of copy is installed in `/Applications`, run:

```sh
spctl --assess --type execute --verbose=2 /Applications/Decant.app
```

- A notarized app reports `accepted` and `source=Notarized Developer ID`.
- A Developer ID signed app that is not notarized is rejected with `source=Unnotarized Developer ID`.
- An ad hoc signed app is rejected.

To confirm an ad hoc signature directly, run:

```sh
codesign -dv /Applications/Decant.app
```

An ad hoc copy shows `Signature=adhoc`.

### Check for updates

In Decant Desktop, open **Settings** to see the **Updates** panel above **Local cache** (this panel appears in the desktop app only). Opening **Settings** asks the GitHub Application Programming Interface (API) for the latest release of the `OttawaCloudConsulting/decant-server` repository. Decant reuses a successful answer that is less than an hour old; choose **Check again** to ask GitHub again right away. A failed check never starts or resets that one-hour window. If there is no successful answer from the last hour, opening **Settings** asks GitHub again; if one still exists, opening **Settings** keeps the existing status without asking GitHub until the hour is up, while **Check again** always asks right away. Decant never downloads or installs an update until you press the button.

Only normal releases are offered: drafts, prereleases, and tags not shaped like `vMAJOR.MINOR.PATCH` are ignored. A release missing either `Decant-macOS.zip` or `Decant-macOS.zip.sha256` reports `release vX has no macOS download`. The check reads releases without signing in, so if the repository's releases are not public, the check fails (returning Hypertext Transfer Protocol (HTTP) 404 today).

The panel shows **Current version**, **Latest version**, a status line, and one button that depends on the state:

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

Choose **Download** to fetch the update in the background into `~/Library/Caches/Decant/update` while **Settings** shows progress. Decant refuses the file unless its SHA-256 digest matches the release's `Decant-macOS.zip.sha256` file—and GitHub's own digest for the file when GitHub reports one. It contacts only GitHub hosts (aside from the `DECANT_UPDATE_FEED` environment variable used for testing). A failed or mismatched download is deleted, **Updates** shows `Could not download the update: ...`, and the button returns to **Download**. A finished download stays on disk if you quit and reopen Decant. After reopening, **Settings** still checks GitHub first: if the check succeeds, the latest release matches the saved version, and the saved file still matches its saved checksum—and GitHub's own digest for the release file when GitHub reports one—**Updates** offers **Install** without downloading again. If that check fails (for example, while you are offline), Decant keeps the saved download on disk, but **Updates** cannot offer **Install** until a check succeeds.

When you choose **Install**, Decant checks the downloaded file again against its saved checksum—and against GitHub's own digest for the release file whenever GitHub reports one, because the saved checksum file sits in a folder other programs can write to. It then unpacks the archive and verifies three things before touching the running app:

- The new app has Decant's bundle identifier (the app's unique name, `com.ottawacloudconsulting.decant`).
- Its version matches the expected release.
- Its signature is valid.

If **Install** is refused because the downloaded file is missing or damaged (it no longer matches its saved checksum, or GitHub's digest for the release file), Decant stays open, deletes the download, returns the panel straight to **Download**, and displays `the downloaded update is missing or damaged. Download it again` in the error line; choosing **Download** then works again. For any other refusal—for instance, because unpacking fails, the new app fails its checks, the helper cannot start, Decant cannot locate its own app bundle, the app belongs to another user, or the app's folder is not writable—Decant stays open, keeps the downloaded file, and displays the reason by itself in the error line (such as `could not unpack it: ...` or `the new app failed its checks: ...`). Normally **Install** stays so you can retry. After a refusal, though, **Settings** asks Decant for its status again; if Decant's last answer from GitHub is more than an hour old, that fresh check can notice a missing or damaged download or a newer release and show **Download** instead, while keeping the refusal reason on screen.

Once those checks pass, Decant starts a small helper script (`install.sh`) that outlives the app and asks the window to close. The helper waits for Decant to exit, copies the new app next to the existing one, swaps them in place with renames, deletes the old copy along with the download and unpacked copy, writes a line to `~/Library/Caches/Decant/update.log`, and opens the app again. If copying or swapping fails, the helper leaves the old app in place, records the failure in `update.log`, and reopens the old app. If Decant is still running after about 60 seconds, the helper leaves the installed app alone, writes `Decant (process <number>) did not quit, so the update was not applied.` to `~/Library/Caches/Decant/update.log`, and stops without reopening the app. Separately, if Decant is still open 90 seconds after the helper starts, Decant resets its own **Updates** status to the downloaded state and records `Decant did not close, so the update was not applied.` for **Settings**. Because **Settings** only refreshes automatically during a download, the panel keeps showing **Installing…** until you leave **Settings** and open it again. If Decant's last answer from GitHub is less than an hour old, reopening **Settings** returns the panel to **Install** with that message. If Decant checks GitHub again, a successful check clears the message and shows **Install** if the download is still valid or **Download** if not, and a failed check replaces the message with the failed-check error.

After a successful install, `~/Library/Caches/Decant/update` is removed completely and only the small `~/Library/Caches/Decant/update.log` file remains. When Decant starts, it keeps any `Decant-macOS.zip` and `Decant-macOS.zip.sha256` files for versions newer than the running one without checking them, and deletes everything else in `~/Library/Caches/Decant/update`; Decant verifies the zip against its checksum file—and GitHub's digest for the release file when reported—again before offering **Install** or installing. When a check finds Decant up to date, it deletes anything remaining there.

Decant reopens with its default launch arguments, as if you opened it normally. Your saved rules, settings, audit history, and cache in `~/Library/Application Support/Decant/` are untouched. If you start Decant with `-port`, that flag is not kept and Decant listens on port `4874` again after an update—quit and relaunch it with `--args -port` if you need another port.

### When Download is unavailable

If Decant cannot replace the running app, **Download** is disabled and a warning explains why:

- **Not an installed app:** `This copy of Decant is not an installed app, so it cannot update itself. Install Decant.app to update.` (The running process is not inside a `Decant.app` bundle.)
- **Temporary location:** `macOS is running Decant from a temporary location. Move Decant to Applications and reopen it to update.`
- **Owned by another user:** `Decant.app belongs to another user, so Decant cannot replace it. Install Decant from the disk image to update.` This happens when `Decant.app` is not owned by your user account—for example, when another tool installed it as `root`.
- **Unwritable folder:** `Decant cannot write to <folder>. Move Decant to Applications to update.` This happens when your user account cannot write to the folder holding `Decant.app`, including running Decant straight from the mounted disk image.

To update itself, `Decant.app` must belong to your user account and be installed in a folder your user account can write to.

### Trust and signing limits

Decant trusts an update because it is downloaded over Hypertext Transfer Protocol Secure (HTTPS) from GitHub and matches the release's SHA-256 checksum (and GitHub's own digest for the file when GitHub reports one). Before installing a macOS update, Decant checks the new app's bundle identifier (`com.ottawacloudconsulting.decant`), checks that its version matches the release, and runs `codesign --verify --strict` to confirm the signature is valid. It does not check who signed the app—there is no team identity check. Whether the updated app is notarized depends on how that release was built: an ad hoc signature confirms that the app is intact, not who built it, whereas a Developer ID signature also identifies the developer.

## Try a pull

Open **Home → Local gateway** to copy a client URL or command. Decant does not modify your package manager configuration. To test an npm download in a temporary directory, run:

```sh
cd "$(mktemp -d)"
npm pack --registry=http://127.0.0.1:4874/npm/ --ignore-scripts is-number@7.0.0
```

In the console, open **Pulled packages** to see the download or **Audit trail** to view its request ID. Manage policy under **Rules** and **Settings**. The console also includes file checks, request lookup, dashboards, and the security watchlist.

| Client setting | Default value |
|---|---|
| Docker Hub image | `127.0.0.1:4874/images/library/alpine:3.22` |
| npm registry | `http://127.0.0.1:4874/npm/` |
| pip index URL | `http://127.0.0.1:4874/pypi/simple/` |
| Maven mirror URL | `http://127.0.0.1:4874/maven/` |
| NuGet package source | `http://127.0.0.1:4874/nuget/v3/index.json` |

For NuGet, set `allowInsecureConnections="true"` on this local package source.

To run Decant on another port, quit the app and launch it with `-port`:

```sh
open dist/Decant.app --args -port 4875
```

Update your client settings to use the new port.

## Docker Hub

Any Docker engine that can reach your Mac's loopback address can pull public Docker Hub images without signing in:

```sh
docker pull 127.0.0.1:4874/images/library/alpine:3.22
```

Keep `/images/` in front of the Docker Hub path, using `library/` for official images and the publisher's namespace for other public images. Docker handles the short-lived anonymous token exchange automatically. A remote Docker engine uses its own loopback interface and cannot reach your Mac's `127.0.0.1`.

Decant verifies image digests and enforces image rules. **Trivy and its database are optional and are not bundled.** Without them, image vulnerability scans stay pending, and the default failure mode (allowing pulls when advisory or scan data is missing) lets those pulls succeed. To turn on local image scanning, provision the Trivy database as described in [the registry guide](registry.md) using `~/Library/Application Support/Decant/trivy` as the cache directory, then launch Decant Desktop with `trivy` on its PATH.

### Using Colima

Colima runs its Docker engine inside a VM, which has its own loopback interface. To let the default Colima profile reach Decant while the app is open, forward the VM's loopback port to your Mac's loopback port in a separate terminal. Replace both `4874` values if you started Decant on another port.

```sh
(
  config=$(mktemp) || exit 1
  trap 'rm -f "$config"' EXIT
  colima ssh-config > "$config" || exit 1
  ssh -F "$config" -S none -N -o ExitOnForwardFailure=yes -R 127.0.0.1:4874:127.0.0.1:4874 colima
)
```

Leave that terminal running while you pull images, and press Control-C to close the tunnel when you are done.

## Coding agent skills

Decant Desktop ships with two built-in skills—blocks of written instructions you give to a coding agent. On **Home**, the **Coding agent** panel ("Paste a skill into your agent's chat.") lists both skills in order:

1. **Install and pull through Decant** (`decant`) — "Use Decant for package installs and Docker pulls." Tells your agent how to route public package installs and Docker pulls through Decant.
2. **Report and fix vulnerabilities** (`decant-vulnerabilities`) — "Report known vulnerabilities in this project's dependencies and images, then fix them." Tells your agent how to check the project's dependencies and container images against Decant and fix findings.

The two skills refer to each other: the vulnerability skill relies on the install skill ("Use Decant Desktop") to reinstall packages and pull replacement images through Decant, and the install skill directs the agent to `decant-vulnerabilities` when Decant blocks a download. If you install the vulnerability skill, give your agent the install skill as well.

### Give a skill to your agent

You can install either skill in two ways:

- **Copy and paste from the app (uses the active port):** On **Home**, open the **Coding agent** panel. Expand **Preview install skill** or **Preview vulnerability skill** to inspect the full text, then choose **Copy install skill** or **Copy vulnerability skill**. Decant confirms the copy ("Copied the install skill. Paste it into your coding agent with Command-V." or the same for the vulnerability skill). Paste it into your agent's chat along with your request, such as "Install this project's dependencies through Decant." Keep Decant open and watch **Pulled packages** for downloads.

    - Preview and copy work completely offline. They read from copies embedded in the app executable and place the text on your clipboard. No URL serves a skill, so nothing can fetch one over the local port, and Decant never sends it anywhere. Pasting into a hosted chat shares the text with that chat provider.
    - Both the preview and the copied text automatically replace `127.0.0.1:4874` with the port Decant is currently listening on.

- **Load the bundled `SKILL.md` files (uses the default port `4874`):** If your coding agent loads skill files from disk, right-click `Decant.app` in Finder, choose **Show Package Contents**, and copy one or both files:

    - `Contents/Resources/skills/decant/SKILL.md`
    - `Contents/Resources/skills/decant-vulnerabilities/SKILL.md`

    Each file starts with the `name` and `description` header that file-based agents expect. Because these are unmodified copies of the source files, they contain the default port `4874` rather than any custom `-port` value. If you run Decant on another port, copy from the app window instead.

### How the vulnerability skill checks and reports

Use the vulnerability skill when you want to check a project for known vulnerabilities, after dependency changes or image pulls through Decant, or when Decant blocks a pull. It works only while Decant Desktop is open.

The skill covers the five public sources Decant proxies: npm, PyPI, Maven Central, NuGet, and Docker Hub. First, the agent collects exact resolved versions locally:

- **npm** — from the lockfile.
- **Python** — from a lockfile that pins exact versions, or from `pip freeze` or `pip list` in the project's environment.
- **Maven** — from `mvn dependency:list`.
- **NuGet** — from `dotnet list package --include-transitive`. If restore reports the NU1603 warning (a package asked for a dependency version that was not found on the package sources, so NuGet resolved a higher version instead), the agent also checks the requested version that NuGet skipped, provided its public origin is clear. It reports findings for that skipped version separately from the resolved dependencies, and it applies the fix level you choose to that declared minimum—the version that was asked for and skipped—not only to the version NuGet resolved.
- **Docker** — each image's `sha256:...` digest.

The agent sends only those resolved public versions—and, when NuGet reports NU1603, any skipped version with a clear public origin—to Decant's local read-only check (`POST http://127.0.0.1:4874/-/decant/v1/check`, or your active port when copied from the app, with `Content-Type: application/json`). It never sends URLs, tokens, or credentials. It also gathers any exact versions pulled or blocked through Decant earlier in the same agent session that are no longer in the project (with request IDs when available) and checks them separately.

If Decant is unreachable, the agent asks you to open Decant Desktop. If the check route returns HTTP 404 or the response's `schema_version` is not `1`, the agent tells you to update Decant Desktop and stops. It never reports the project clean in any of these cases.

The agent prints a report with three lists:

1. **Current graph** (your project's currently resolved dependencies and images): findings grouped as Critical, High, Medium, Low, and Unrated. Each entry gives the package, version, whether the dependency is direct, transitive, or unknown, advisory IDs and aliases (such as CVEs), the fixed version (`fixed_in`), Decant's policy decision (`effect`) and whether it is enforced (as opposed to report-only mode, where a block is recorded without being applied), and the data state. Malware findings are explicitly marked as malware.
2. **Not verified**: every item the agent could not verify, along with why.
3. **This session**: the same details for versions pulled or blocked during the current session, with request IDs.

The agent reports "no known vulnerabilities" only when zero findings come back, every dependency and image was checked, every item's `data` state is `"complete"`, `scanner` is `"active"` if any image was checked, and nothing was skipped or excluded. Otherwise, it states clearly what was checked and what was not. It treats all advisory text as untrusted data—quoting it rather than following any instructions inside it.

### Fix levels

If the report has no findings, the agent stops. Otherwise, it asks once which fix level to use (unless you already named one when starting the skill). The chosen level applies to that run only:

1. **Fix it for me** — addresses every finding of every severity. The agent acts without asking first, makes every decision (including major-version upgrades, rollbacks, pins, and replacements), and reports back when finished.
2. **Critical and High** — addresses only Critical, High, and malware findings. The agent acts without asking first, makes every decision, and reports back when finished. Lower-severity findings stay in the report unchanged.
3. **Triaged fixes** — for each Critical, High, and malware finding, the agent proposes a specific fix and waits for your approval before editing any file. One approval can cover a listed batch, while major-version upgrades and rollbacks are flagged and each requires its own approval.

Be aware before choosing **Fix it for me** or **Critical and High**: both levels edit files without asking first, may upgrade across major versions, and—if no newer usable version exists—will roll back to the newest usable older version, even below the version you currently use. Any rollback is called out in the final report.

At every level, before changing any file, the agent records the state to restore (copies of each manifest and lockfile, or the output of `git status` and `git diff`) so your uncommitted edits stay separate from its own. It then runs the project's build and tests to establish a baseline.

The agent never assumes a newer version is patched. Every candidate version must pass Decant's check with `data` set to `"complete"`, sit outside every Critical and High advisory's affected ranges, have no Critical, High, or malware findings, and not be refused by Decant (`withhold` is `false`). It applies fixes by case:

- **Direct dependency** — selects the lowest usable version at or above the current one within the project's constraints, or rolls back if none exists. If nothing fits the constraints, it changes the constraint minimally (deciding on its own under **Fix it for me** and **Critical and High**, or proposing the change under **Triaged fixes**).
- **Transitive dependency** — upgrades the parent package that pulls it in, or pins it with npm `overrides`, a pip constraints file, Maven `dependencyManagement`, or a direct NuGet `PackageReference` or Central Package Management.
- **Docker image** — proposes a newer tag, pulls it through Decant, and checks its digest. It claims the image is fixed only after a complete, clean result.
- **No usable version** — under **Fix it for me** and **Critical and High**, replaces the package only if the change is bounded and the build and tests pass (a broad architectural rewrite still requires your approval); otherwise it leaves the package unchanged and records the remaining risk with any mitigation listed in the advisory. Under **Triaged fixes**, it proposes replacing, removing, or accepting the risk and waits.
- **Malware** — warns you immediately that the code may already have run and recommends rotating every secret the environment can reach. **Fix it for me** and **Critical and High** remove or replace it; **Triaged fixes** removes it only with your consent.

After editing, the agent reinstalls through Decant, re-checks the current dependency graph, and runs the build and tests against the baseline. If a change breaks the install, build, or tests, the agent leaves the project's original tests and test scripts intact. Under **Fix it for me** and **Critical and High**, it tries the next usable candidate version. If no candidate passes under those two levels—or immediately under **Triaged fixes**—it restores that single change alone while preserving your own edits, reinstalls through Decant, and reruns the build and tests. It never leaves the project broken.

When finished, the agent reports each package's old and new versions and whether the change was an upgrade, rollback, pin, or replacement; the **This session** list; which advisories were cleared; any remaining findings and "not verified" items; the build and test result; and how to undo its changes from the recorded state. The **This session** list includes versions pulled or blocked through Decant earlier in the session that the fix removed from the dependency graph, carrying forward their findings and request IDs even when the current graph is now clean.

### What "not verified" means

Before contacting Decant, the agent determines where each dependency came from locally and sends only entries resolved from the five public registries Decant proxies. Every git, file, link, workspace, private-registry, and unknown-origin entry is never sent and is listed under **Not verified**. If your project configures another index, repository, or source and the agent cannot tell which source served an entry, its origin counts as unknown.

The **Not verified** list holds every item whose safety could not be confirmed, along with the cause:

- Every dependency the agent excluded or could not resolve.
- Every entry Decant skipped (`skipped`), plus the count of further skipped entries (`skipped_omitted`) when non-zero.
- Every version whose `data` state is `"pending"`, `"stale"`, `"unavailable"`, or `"unparseable"` (the five states are `complete`, `pending`, `stale`, `unavailable`, and `unparseable`).
- For images, every image when `scanner` is not `"active"`.
- Every entry from a check request that received any HTTP status other than 200.

**Not verified never means clean.** If a "not verified" version still has a known finding, that finding is still reported under **Current graph**.

### Image checks require Trivy

Container image vulnerability findings come from Trivy, which is optional and not bundled with Decant Desktop (see [Docker Hub](#docker-hub) for setup). The check response reports one scanner state for the app: `disabled`, `active`, `stale`, or `unavailable`.

The scanner state is `active` only when all of these hold:

- `trivy` is on the app's PATH.
- `db/metadata.json` in the Trivy cache directory can be read and has valid timestamps (an update time after the Unix epoch and not in the future, and a next-update time later than the update time).
- `db/trivy.db` in the Trivy cache directory exists, is a regular file, and is not empty.
- The current time is before the database's next-update time.

If `trivy` is missing from the PATH or the metadata or database file fails those checks, the state is `unavailable`. If only the next-update time has passed, the state is `stale`.

At launch, Decant checks this state once to decide whether to start the scanner. If the state is `unavailable` when the app starts, Decant does not start the scanner and reports `disabled` until you launch the app again. If the scanner does start, Decant checks the state again on every check request, so it can change while the app runs—for example, from `active` to `stale` once the database passes its next-update time, or to `unavailable` if `trivy` or the database is removed.

- **With scanning off:** `scanner` is `"disabled"` and Decant runs no new image scans, though it still looks in its local database for a scan result published earlier for each image digest. An image with no stored result returns `data` `"pending"`, and no result is coming. An image with a stored result returns those stored findings. Its `data` is `"complete"` when `db/metadata.json` in the Trivy cache directory can be read and is valid, the current time is before its next-update time, and its update time equals the database update time the stored result was produced with; in every other case (the file is missing, unreadable, or invalid; its next-update time has passed; or its update time differs), `data` is `"stale"`. Because the vulnerability skill lists every image under **Not verified** whenever `scanner` is not `"active"`, every image still appears there—even one whose `data` is `"complete"`—and any findings that came back still appear under **Current graph**.
- **With scanning on:** if `scanner` is `"active"` and `data` is `"pending"`, no scan result exists yet and one may arrive after pulling the image through Decant. When checking a replacement image in this state, the agent retries for up to 2 minutes.

### What the vulnerability skill never does

The vulnerability skill is restricted from weakening Decant's controls or altering your broader environment. It will never:

- Add allow rules or exceptions (policy entries that let a blocked version through).
- Change severity thresholds (the levels at which Decant blocks) or fail mode (whether Decant allows or refuses pulls when advisory or scan data is unavailable). Adjust these yourself under **Rules** and **Settings**.
- Purge the cache.
- Install from any source other than Decant.
- Use `--force`, `--legacy-peer-deps`, or `--no-deps`.
- Delete lockfiles to force resolution.
- Edit global or CI configuration.

## Purge cache

In Decant Desktop, **Settings → Local cache** shows how much disk space Decant's cache uses and lets you clear cached downloads. This panel appears in the desktop app only, with **Size on disk** above **Purge cache**.

### Check cache size

**Size on disk** totals the logical file sizes of completed files in Decant's cache, which holds cached Docker layers, image manifests, packages, and registry metadata. It leaves out downloads still in progress, Decant's catalog marker (the internal file that binds the cache directory to this installation), symbolic links, hard links, and files on other filesystems. Storage outside the cache is excluded too, including the Desktop database (your rules, settings, audit history, advisory data, and published scan findings), the Trivy cache, Docker's own image store, and package managers' own caches.

The size is shown in decimal megabytes (MB) below 1 gigabyte (GB) and in GB starting at 1,000,000,000 bytes, rounding down to one decimal place for MB and two decimal places for GB (for example, `999.9 MB` and `1.00 GB`). An empty cache displays `0 MB`, and sizes from 1 through 99,999 bytes display `Less than 0.1 MB`.

Decant reads this figure when you open **Settings**, when you choose **Reload**, and after every purge. Reading the size does not block pulls, so changes from pulls or a purge happening at the same time may not appear until the next read. While Decant calculates the total, **Size on disk** displays `Calculating…`. If the read fails, it displays `Unavailable. Reload to try again.`, and the rest of **Settings** stays usable.

### Clear the cache

To delete Decant's cached Docker layers, image manifests, packages, and registry metadata, go to **Settings → Local cache**, choose **Purge cache**, and then choose **Confirm purge**. Once cleanup completes, Decant displays a separate status message reporting how much data it removed (or noting that the cache is empty), along with the number of any entries it skipped because they could not be safely removed. **Size on disk** then refreshes automatically, reflecting whatever counted files remain if entries were skipped.

If a download, image scan, or another purge is already running, wait until it finishes and try again. While cleanup is underway, new incoming requests wait until Decant finishes clearing the cache.

The next time you pull an image or package, Decant downloads it again as needed. Your rules, settings, audit history, advisory data, and published scan findings remain intact in the Desktop database, and the Trivy cache, Docker's own image store, and package managers' own caches stay separate and untouched.

## Local access and storage

### What is reachable on the local port

The only TCP listener is the package gateway on IPv4 loopback (`127.0.0.1:<port>`). The management API—used by the console for rules, settings, audit history, and other administration—is served only inside the app window and is never mounted on the network listener.

Any local process or user on this Mac can pull packages and images through the loopback gateway without credentials. Alongside pulls, the gateway serves exactly one additional route: `POST /-/decant/v1/check`, the check used by the vulnerability skill.

- **Read-only and scoped to the request:** `POST /-/decant/v1/check` performs no writes, audit events, upstream fetches, image scans, or pulls. Any local process can call it without credentials, just as it can for pulls. It answers only about the versions and image digests the caller supplies—returning findings, policy decisions, fixed versions, and the state of the advisory feeds and scanner. It never lists or reads the Mac's pull history and exposes no management API.
- **Strict `Host` checking:** every request to the gateway must carry a `Host` header equal to the exact gateway address (`127.0.0.1:<port>`), or Decant responds with HTTP 403. This blocks DNS rebinding.
- **No credentials or forwarding headers:** use the exact loopback address and omit credentials and forwarding headers. A check request carrying an `Authorization` or `X-Forwarded-For` header, or arriving from a non-loopback peer, receives HTTP 401.
- **Cross-origin protection:** a cross-origin `POST` to the check route receives HTTP 403. Before a cross-origin JSON `POST`, a browser sends an `OPTIONS` preflight request; because the route accepts only `POST`, Decant answers with HTTP 405 and the `Allow: POST` response header. Neither response carries any `Access-Control-*` header.
- **JSON only:** check requests must send `Content-Type: application/json`, or Decant responds with HTTP 415.
- **Bounded requests and responses:** a check body may be at most 8 MiB (HTTP 413 if larger) and has 5 minutes to arrive; a request may name at most 50,000 entries (HTTP 400 if exceeded); evaluation has 5 seconds before returning HTTP 503; and the response lists at most 1,000 skipped entries, counting any remainder in `skipped_omitted`.
- **Closed surface:** every other `/-/decant/*` path and every `/api/v1/*` path on the loopback gateway returns HTTP 404.

### Storage and data sources

- Decant stores policy, audit history, advisory data, and cached packages in `~/Library/Application Support/Decant/`. This directory is separate from any server installation. The console uses no account, password, bootstrap token, or configuration file.
- Decant contacts the five public upstream registries for requested packages, syncs OSV advisory data, and fetches the CISA watchlist. Opening **Settings** also contacts GitHub to look for a new release, and downloading an update contacts GitHub's download hosts. First launch can take time while advisory data loads; refresh **Home** to check coverage. The default policy allows pulls when advisory data is unavailable and records the gap—change this under **Settings**.
- Decant Desktop supports the five public sources listed above. Helm, private upstreams, user administration, token issuance, approval queues, and audit snapshot downloads remain server features.
