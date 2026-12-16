# Decant for macOS

Decant Desktop packages the local gateway and web console into one macOS app. Launching it opens straight to **Home** with local admin access and no sign-in. Keep the window open or minimized while installing packages, pulling images, or checking vulnerabilities—closing the window or quitting Decant stops the gateway.

## Build and launch

You need a Mac running macOS 14 or later, Go (see the version in [go.mod](https://github.com/OttawaCloudConsulting/decant/blob/main/go.mod)), and Xcode Command Line Tools. From the repository root, build and open the app:

```sh
scripts/desktop/build-macos.sh
open dist/Decant.app
```

The build script creates a universal app for Apple silicon and Intel, signs it locally, and writes `dist/Decant-macOS.zip`. This is an ad hoc test build without Apple notarization. You can move the locally built app into Applications. The build packages the checked-in web console, so if you edit files in `web/`, run `npm ci --ignore-scripts` and `npm run build` in `web/` before rebuilding the app.

Decant requires native execution, and the build script verifies both architectures with `lipo`. Open the app normally for runtime testing, and test the Intel build on an Intel Mac. Launching the executable with `arch -x86_64` on Apple silicon bypasses the app's launch settings and can trigger the [macOS 28 Rosetta warning](https://support.apple.com/en-us/102527).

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

To clear cached downloads, choose **Settings → Local cache → Purge cache**, then **Confirm purge**. Decant deletes its cached Docker layers, image manifests, packages, and registry metadata, and reports the size of the files removed. If a download or image scan is in progress, retry after it finishes; new requests wait during cleanup.

Future pulls download files again as needed. Your rules, settings, audit history, advisory database, and published scan findings stay intact. Docker's own image store and package managers' own caches are separate and are not touched.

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
- Decant contacts the five public upstream registries for requested packages, syncs OSV advisory data, and fetches the CISA watchlist. First launch can take time while advisory data loads; refresh **Home** to check coverage. The default policy allows pulls when advisory data is unavailable and records the gap—change this under **Settings**.
- Decant Desktop supports the five public sources listed above. Helm, private upstreams, user administration, token issuance, approval queues, and audit snapshot downloads remain server features.
