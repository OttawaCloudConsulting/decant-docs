---
icon: decant/guide
---

# Decant Desktop user guide

Decant Desktop packages a local package gateway and web console into one application for macOS, Linux, and Windows. When a package manager or container client pulls through Decant, the gateway caches downloads from public registries and checks each version against vulnerability advisories and your policy rules before serving it.

A vulnerability advisory is a published report describing a known security flaw in specific versions of a package, its severity (such as low, medium, high, or critical), and usually a version that fixes the flaw. Decant fetches package advisories from the Open Source Vulnerabilities (OSV) database (`osv.dev`) and tracks actively exploited flaws from the United States Cybersecurity and Infrastructure Security Agency (CISA) Known Exploited Vulnerabilities (KEV) catalog.

Decant Desktop proxies nine public sources: npm, the Python Package Index (PyPI), Maven Central, NuGet, the Go module proxy (`proxy.golang.org`), RubyGems (`rubygems.org`), crates.io (`index.crates.io`), Packagist (`repo.packagist.org`), and Docker Hub. This guide covers macOS, Linux, and Windows. The screenshots come from macOS; Linux and Windows use `Ctrl+,` and `Alt+Left`/`Alt+Right` instead of macOS keyboard shortcuts (see [Linux keyboard shortcuts](desktop-linux.md#keyboard-shortcuts) and [Windows keyboard shortcuts](desktop-windows.md#keyboard-shortcuts)). If you have not installed the app yet, follow [Decant for macOS](desktop.md#install), [Decant for Linux](desktop-linux.md#install-and-run), or [Decant for Windows](desktop-windows.md#install-and-run). Decant Desktop shares its web console with Decant server, so this guide notes where server-only concepts such as user roles or Helm charts affect console controls; for the full split between Desktop and server features (Helm, private upstreams, user accounts, tokens, and approval queues), see [Storage and data sources](desktop.md#storage-and-data-sources).

This guide is organized in two parts:

- **Part 1** walks through routing package pulls through Decant Desktop and responding when Decant blocks a package.
- **Part 2** walks through every page of the console in sidebar order, including how to use the **Add Rule** shortcut from **Request lookup**, **Pulled packages**, and **Check a file** to draft and dry-run policy rules.

## Part 1: Route package pulls and respond to blocked packages

### Start Decant and check advisory coverage

Launch Decant Desktop by opening `Decant.app` on macOS, running the AppImage on Linux, or opening **Decant Desktop** from the Start menu on Windows. The app opens straight to **Home** as a local administrator with no sign-in. Keep the window open or minimized whenever you install packages, pull container images, or check vulnerabilities—closing the window or quitting Decant stops the gateway.

The first time Decant starts, it downloads advisory feeds in the background. Watch the **Local gateway** panel on **Home**: each package ecosystem displays `Advisories unavailable` until its feed finishes syncing, then switches to `Advisories complete`. Select the refresh icon in the top bar (`Choose Refresh to check advisory coverage.`) to check again. **Docker Hub example** displays `Scans require Trivy` unless you install and configure Trivy yourself, because Trivy and its vulnerability database are optional and not bundled with Decant Desktop (see Docker Hub setup for [macOS](desktop.md#docker-hub), [Linux](desktop-linux.md#docker-hub), or [Windows](desktop-windows.md#docker-hub), and [Provision Trivy for image scanning](registry.md#provision-trivy-for-image-scanning)).

![Decant Desktop Home page showing the Coding agent panel, Local gateway addresses with advisory coverage status, and the Security watchlist](images/desktop-guide/home.png)

By default, Decant evaluates every requested version against a baseline policy in three steps:

1. **Hard-block classes:** **Malware** is blocked before any custom rule or severity threshold runs (**Vulnerability** is unchecked by default).
2. **Rules:** custom allow, block, and hard-block rules configured on **Rules** run next.
3. **Severity thresholds:** every ecosystem blocks at **High** (refusing `high` and `critical` findings) and warns at **Medium** (allowing `medium` findings while logging a warning).

If advisory or scan data is incomplete—for instance, missing or stale—any known block reason still refuses the download, including a hard-block class, a block rule, or a finding at or above the block threshold. If nothing already blocks the version, the default failure mode (`Fail open (serve)`) lets the download proceed and records the coverage gap.

### Connect your package managers

Decant's gateway listens only on your computer's loopback address (`127.0.0.1:4874`). Any local process on your machine can pull through it without signing in, and Decant never modifies your package manager configuration files. Copy the Uniform Resource Locator (URL) or pull command for each client from **Home → Local gateway**, or use these default addresses:

| Client setting | Default value |
|---|---|
| Docker Hub image | `127.0.0.1:4874/images/library/alpine:3.22` |
| npm registry | `http://127.0.0.1:4874/npm/` |
| pip index URL | `http://127.0.0.1:4874/pypi/simple/` |
| Maven mirror URL | `http://127.0.0.1:4874/maven/` |
| NuGet package source | `http://127.0.0.1:4874/nuget/v3/index.json` |
| Go module proxy (`GOPROXY`) | `http://127.0.0.1:4874/go/` |
| RubyGems source (Bundler / `gem`) | `http://127.0.0.1:4874/rubygems/` |
| Cargo sparse registry | `sparse+http://127.0.0.1:4874/cargo/` |
| Composer repository (PHP) | `http://127.0.0.1:4874/composer/` |

Keep six client-specific settings in mind:

- **NuGet:** set `allowInsecureConnections="true"` on this local package source.
- **Go:** point `GOPROXY` (Go's module proxy setting) at `http://127.0.0.1:4874/go/`—for one command in a Portable Operating System Interface (POSIX) shell on macOS or Linux (`GOPROXY=http://127.0.0.1:4874/go/ go mod download`), for the current PowerShell session on Windows (`$env:GOPROXY = "http://127.0.0.1:4874/go/"; go mod download`), or persistently (`go env -w GOPROXY=http://127.0.0.1:4874/go/`). Never append `|direct` in `GOPROXY`, because `go` falls back to direct fetches on Hypertext Transfer Protocol (HTTP) `403` refusals. Keep `GOSUMDB` (Go's checksum database setting) at its default (`sum.golang.org`); Decant answers `/sumdb/` with HTTP `404` so `go` contacts `sum.golang.org` directly. Private Go modules, upstreams needing credentials, `sumdb` proxying, Go standard library (`stdlib`) and toolchain advisories (`golang.org/toolchain` is served like any other module), and reachability analysis such as `govulncheck` are out of scope. To keep private modules off the proxy, list them in `GOPRIVATE`—or set `GONOPROXY` directly, which controls which modules bypass `GOPROXY` (it defaults to `GOPRIVATE` when unset and overrides `GOPRIVATE` when explicitly set; for example, `GONOPROXY=none` still uses the proxy, and setting `GONOPROXY` alone leaves checksum database lookups enabled).
- **RubyGems (Bundler and `gem`):** configure a project-local Bundler mirror (works in POSIX shells on macOS/Linux and in PowerShell on Windows) with `bundle config set --local mirror.https://rubygems.org http://127.0.0.1:4874/rubygems/`, or run a one-off install in a POSIX shell on macOS or Linux with `env 'BUNDLE_MIRROR__HTTPS://RUBYGEMS__ORG/=http://127.0.0.1:4874/rubygems/' bundle install`. For the `gem` command (POSIX shells and PowerShell), run `gem install --clear-sources --source http://127.0.0.1:4874/rubygems/ <gem>`. Any extra `source` host, `git:` source, or `path:` source in a `Gemfile`—as well as pre-cached gems in `vendor/cache` or a local gem cache—bypasses Decant.
- **Rust (Cargo):** the local sparse index URL `sparse+http://127.0.0.1:4874/cargo/` requires both the `sparse+` prefix and the trailing `/`. To route crates.io pulls through Decant in a project or user `.cargo/config.toml` (Tom's Obvious Minimal Language (TOML)), replace `crates-io` with a `decant` source:

    ```toml
    [source.crates-io]
    replace-with = "decant"

    [source.decant]
    registry = "sparse+http://127.0.0.1:4874/cargo/"
    ```

    To route a single Cargo command without editing `.cargo/config.toml`, pass `--config` flags—in a POSIX shell on macOS or Linux:

    ```sh
    cargo --config 'source.crates-io.replace-with="decant"' --config 'source.decant.registry="sparse+http://127.0.0.1:4874/cargo/"' fetch
    ```

    Or in Windows PowerShell (using single-quoted TOML strings inside double quotes so PowerShell passes the quotes intact):

    ```powershell
    cargo --config "source.crates-io.replace-with='decant'" --config "source.decant.registry='sparse+http://127.0.0.1:4874/cargo/'" fetch
    ```

    Git dependencies (`git = ...`), path dependencies (`path = ...`), direct alternative registries, and crates that Cargo can reuse from its local cache in `CARGO_HOME` for the configured source bypass `[source.crates-io] replace-with = "decant"` (switching from `crates.io` to a replacement registry can still require fresh downloads).
- **PHP (Composer 2):** configure a Composer 2 repository pointing at `http://127.0.0.1:4874/composer/`, disable `packagist.org` (`"packagist.org": false`) so Composer cannot fall back to Packagist directly, and set `"secure-http": false` so Composer accepts the local HTTP gateway. Because Composer applies `secure-http: false` across the entire active Composer configuration scope—permitting HTTP for all repositories in that scope, not only the loopback gateway—use a temporary isolated configuration, restore it afterward, and never commit loopback overrides to shared project files:

    ```json
    {
      "repositories": [
        { "packagist.org": false },
        { "type": "composer", "url": "http://127.0.0.1:4874/composer/" }
      ],
      "config": {
        "secure-http": false
      }
    }
    ```

    Watch out for existing `composer.lock` files: a lockfile generated without Decant embeds upstream `dist` URLs directly, so `composer install` bypasses Decant until you regenerate the lockfile through Decant (for example with `composer update`). Keep private Composer repositories separate, never put credentials in `composer.json`, and do not commit loopback `127.0.0.1:4874` URLs into a shared `composer.lock`.
- **Docker:** keep `/images/` ahead of the Docker Hub image path. If you run Docker through Colima, forward the loopback port as described in [Using Colima](desktop.md#using-colima).

To run Decant on a different port with `-port` or check where local data is stored, see your platform guide: [Decant for macOS](desktop.md), [Decant for Linux](desktop-linux.md), or [Decant for Windows](desktop-windows.md).

To try Decant with npm without touching global settings, pass `--registry` on one command:

```sh
npm ci --registry=http://127.0.0.1:4874/npm/
```

To route every npm command inside a single project through Decant while leaving your global configuration alone, add `registry=http://127.0.0.1:4874/npm/` to a project-level `.npmrc` file. That uses standard npm behavior; Decant neither creates nor edits `.npmrc`.

### Read a blocked download

The walkthrough below uses `cdk-zabbix`, an Amazon Web Services (AWS) Cloud Development Kit (CDK) TypeScript project that deploys Zabbix monitoring on AWS. Its `package.json` pins `"aws-cdk-lib": "2.232.1"`. Your own projects, package names, request IDs, rule IDs, counts, and dates will differ from the examples and screenshots here.

Running `npm ci --registry=http://127.0.0.1:4874/npm/` in `cdk-zabbix` fails with an HTTP 403 response:

```text
npm error code E403
npm error 403 403 Forbidden - GET http://127.0.0.1:4874/npm/aws-cdk-lib/-/aws-cdk-lib-2.232.1.tgz - decant refused aws-cdk-lib@2.232.1 (severity_high), request ID 01a28509c35e7efd93d8ae9ad10f47cd
```

That error gives you three pieces of information:

- **Package and version:** `aws-cdk-lib@2.232.1`
- **Reason:** `severity_high`, meaning a finding reached the `High` block threshold
- **Request ID:** `01a28509c35e7efd93d8ae9ad10f47cd`, which links the client error to the matching record in **Audit trail**

Paste the request ID into the **Request ID** box in the top bar (or open **Request lookup** directly) and select **Inspect** to see the full explanation. Go module refusals work the same way: blocked `.zip` downloads—and `/@latest` requests when every version is withheld—return HTTP `403` `text/plain` naming the module, version, refusal reason, and request ID. For Ruby gems, an unconditional `GET` to Compact Index `/info/<gem>` returns HTTP `200` with blocked versions omitted during resolution so Bundler either picks an allowed version or reports that no matching version exists; if the client sends a matching `If-None-Match` Entity Tag (ETag), Decant returns HTTP `304` with no body, even if `Range` is also sent. A blocked direct `.gem` download (`/gems/<name>-<version>[-<platform>].gem`) returns HTTP `403` `text/plain` naming the gem, version, refusal reason, and request ID. For Rust crates, Decant omits blocked versions from sparse index responses (HTTP `200`) during dependency resolution so Cargo can pick an allowed version; when Cargo requests a blocked `.crate` directly (such as a version pinned in `Cargo.lock`), Decant returns HTTP `403` `text/plain` naming the crate, version, refusal reason, and request ID. For PHP Composer 2, blocked versions are omitted from `p2` metadata during `composer update` (returned with HTTP `200`, so Composer resolves another version or reports no matching version), while a direct archive download for a blocked locked version during `composer install` returns HTTP `403` `application/json` naming the package, version, refusal reason, and request ID. When an enforced rule blocks every version of a package name, Decant refuses requests before contacting upstream instead of returning filtered metadata: package metadata requests return HTTP `404` with the reason and request ID, direct file downloads return HTTP `403` (PyPI redirects to a refusal page), and every Go module request—including `/@v/list`, `.info`, and `.mod`—returns HTTP `403` (see [Reserve internal package names](hardening.md#reserve-internal-package-names)).

![Request lookup showing the refusal for aws-cdk-lib 2.232.1, comparing At request time with Current decision and listing three GitHub Security Advisory findings](images/desktop-guide/request-blocked.png)

Here is what each part of the result tells you:

- **Summary panel:** confirms `aws-cdk-lib 2.232.1`, event `artifact_refused`, consumer `anonymous` (local Desktop pulls use no account), and repository `npm`.
- **At request time vs. Current decision:** `block · baseline` indicates that Decant's default severity thresholds—not a custom rule—refused the download. If policy or advisories changed after the request happened, a yellow banner (`The policy or advisories changed since this request.`) appears so you can compare the historical decision with what Decant would decide right now.
- **Advisories:** lists each finding with its severity, a GitHub Security Advisory (GHSA) identifier (`GHSA-…`) linking to the full record on `osv.dev`, a short summary, and a **Fixed in** version:
    - `low` `GHSA-464c-974j-9xm6` — "AWS CDK CodeBuild S3 Log Encryption Boolean Inversion" — Fixed in `2.253.0`
    - `high` `GHSA-999r-qq7v-r334` — "aws-cdk-lib: OS Command Injection in NodejsFunction Bundling" — Fixed in `2.246.0`
    - `high` `GHSA-vcrf-j523-4mrf` — "aws-cdk-lib: OS Command Injection in NodejsFunction Docker Bundling" — Fixed in `2.260.0`

Read the advisory summaries against your own codebase to judge impact. Because `cdk-zabbix` uses `NodejsFunction` (for example in `lib/zabbix/admin-password-stack.ts` and `configuration-stack.ts`), both high-severity advisories are relevant and worth investigating—even though using `NodejsFunction` by itself does not prove that the exploit conditions apply.

### Check every dependency in the project up front

Package managers such as `npm` abort on the first refused download. Fixing or allowing one package at a time hides every other version that would fail later in the same install.

To inspect every dependency in a lockfile or software bill of materials (SBOM) at once, open **Check a file** (headed **Check a lockfile or SBOM**). Pick the format—`npm package-lock.json`, `pip requirements.txt (== pins)`, or a CycloneDX JavaScript Object Notation (JSON) SBOM (`CycloneDX JSON SBOM`, which supports Go modules via `pkg:golang` package URLs, Ruby gems via `pkg:gem` package URLs, Rust crates via `pkg:cargo` package URLs, and PHP Composer packages via `pkg:composer` package URLs; `go.sum`, `Gemfile.lock`, `Cargo.lock`, and `composer.lock` are not upload formats)—choose your file (up to `8` mebibytes (MiB), sent as it is), and select **Check file**. Decant evaluates every supported entry with a matching selected repository just as it would for your next install, without downloading packages, writing audit events, or retaining the file. Unsupported entries, invalid package names, and entries without exactly one selected repository are skipped.

Checking `package-lock.json` from `cdk-zabbix` reveals all findings in one pass:

![Check a file results for the original cdk-zabbix package-lock.json showing 423 versions by highest severity: 2 critical, 8 high, 7 medium, 1 low, 0 unrated, and 405 none](images/desktop-guide/check-before.png)

Across `423` versions grouped by highest severity, the lockfile contains `2` critical, `8` high, `7` medium, `1` low, `0` unrated, and `405` clean (`none`) versions:

- **Blocked (decision `block`) — 10 versions:** `cross-spawn` `7.0.6` and `handlebars` `4.7.8` (critical), along with `aws-cdk-lib` `2.232.1`, `brace-expansion` `1.1.12`, `browserslist` `4.28.1`, `fast-uri` `3.1.0`, `fast-xml-parser` `5.3.6`, `js-yaml` `3.14.2`, `minimatch` `3.1.2`, and `picomatch` `2.3.1` (high).
- **Warned (decision `warn`) — 7 versions:** medium findings that Decant still serves under the default policy.

### Pick the right response

With the full list of blocked packages and **Fixed in** versions in front of you, choose the response that fits the situation:

- **Upgrade to fixed versions (recommended):** treat **Fixed in** versions as candidates to test rather than guarantees. A newer release can still be vulnerable—fixes may apply only to another release branch, regress later, or pull in other vulnerable dependencies. Verify any upgrade through Decant by running **Check a file** on the updated lockfile, or check a single candidate ahead of time with **Request lookup → Look up a package version** (see [Request lookup](#request-lookup)).
- **Add a temporary allow rule:** use an allow rule only when no fix is available yet or you need breathing room to test an upgrade. Scope it to the exact version, document why you added it, set an expiry date, and remove it once you upgrade. On Decant Desktop, allow rules apply to every client on your computer (**Applies to: Everyone**).
- **Never try to allow malware:** **Malware** is a hard-block class by default, so Decant blocks it before evaluating rules. If a malware finding appears, remove the package and rotate every secret your environment can reach, because installed package code may already have run (see [Fix levels](desktop.md#fix-levels)).
- **Do not weaken Settings for one project:** edits on **Settings**—severity thresholds, failure mode, or report-only mode—affect every request immediately and have no dry-run preview. Use **Rules** for a narrow, previewed exception instead.

### Upgrade to fixed versions (recommended)

In `cdk-zabbix`, the highest **Fixed in** version listed for `aws-cdk-lib` was `2.260.0`. Treat that as a starting candidate and verify it rather than assuming it clears everything.

Change `"aws-cdk-lib": "2.232.1"` to `"aws-cdk-lib": "2.260.0"` in `package.json`, then run `npm update` through Decant so npm refreshes direct dependencies within their `package.json` ranges and transitive dependencies within their allowed ranges:

```sh
npm update --registry=http://127.0.0.1:4874/npm/
```

The install completed and updated the blocked transitive dependencies:

- `picomatch`: `2.3.1` → `2.3.2`
- `minimatch`: `3.1.2` → `3.1.5`
- `cross-spawn`: `7.0.6` → `7.1.2`
- `handlebars`: `4.7.8` → `4.7.10`
- `js-yaml`: `3.14.2` → `3.15.3`
- `browserslist`: `4.28.1` → `4.29.6`
- `brace-expansion`: `1.1.12` → `1.1.22`

Because `npm update` also advances direct dependencies within their `package.json` ranges (for instance, caret ranges such as `"^3.975.0"` and `"^29.7.0"` in `cdk-zabbix`), expect a sizeable `package-lock.json` diff and review it before committing.

Next, upload the updated `package-lock.json` to **Check a file** instead of assuming a green install means zero blocked versions. In `cdk-zabbix`, `aws-cdk-lib` `2.260.0` installed cleanly, yet the second file check still surfaced two blocked versions: `brace-expansion` `5.0.6` and `fast-uri` `3.1.2`, both marked `inBundle` in `package-lock.json`. Bundled dependencies ship *inside* the `aws-cdk-lib` `2.260.0` tarball (`node_modules/aws-cdk-lib/node_modules/...`). Because npm never fetches bundled dependencies as separate downloads, Decant cannot block them during install—but **Check a file** and the coding agent vulnerability skill catch them.

To clear those bundled dependencies, move to a newer candidate—`"aws-cdk-lib": "2.279.0"` (the latest release at the time)—and reinstall through Decant:

```sh
npm install --registry=http://127.0.0.1:4874/npm/
```

Check the new `package-lock.json` in **Check a file**:

![Check a file results after upgrading aws-cdk-lib to 2.279.0 showing 367 versions with 0 critical, 0 high, 1 medium, and 1 low finding](images/desktop-guide/check-after.png)

Down from `423` versions originally, the `367` resolved versions now show `0` critical and `0` high findings, leaving `1` medium (`glob` `7.2.3`, decision `warn`, fixed in `14.0.6`), `1` low (`esbuild` `0.27.7`, decision `allow below threshold`, fixed in `0.28.1`), `0` unrated, and `365` clean (`none`) versions.

Before committing `package-lock.json`, restore its registry URLs. Commands that rewrite the lockfile (`npm update` and `npm install`) write the `--registry` host into each `"resolved"` URL (`http://127.0.0.1:4874/npm/...`). Committing local gateway addresses breaks a clean `npm ci` on a teammate's machine or in continuous integration (CI) where Decant is not running. Because Decant's npm paths mirror `https://registry.npmjs.org/` and serve identical tarballs, the lockfile integrity hashes remain valid when you rewrite those URLs back to the public registry. Run the replacement for your operating system and confirm the final command prints `0`:

On macOS:

```sh
sed -i '' 's#"resolved": "http://127.0.0.1:4874/npm/#"resolved": "https://registry.npmjs.org/#' package-lock.json
grep -c '127.0.0.1:4874' package-lock.json
```

On Linux:

```sh
sed -i 's#"resolved": "http://127.0.0.1:4874/npm/#"resolved": "https://registry.npmjs.org/#' package-lock.json
grep -c '127.0.0.1:4874' package-lock.json
```

On Windows (PowerShell) — writes 8-bit Unicode Transformation Format (UTF-8) without a byte order mark and prints `0` when no local gateway URLs remain:

```powershell
$lock = (Resolve-Path package-lock.json).Path
$text = [IO.File]::ReadAllText($lock).Replace('"resolved": "http://127.0.0.1:4874/npm/', '"resolved": "https://registry.npmjs.org/')
[IO.File]::WriteAllText($lock, $text, [Text.UTF8Encoding]::new($false))
@(Select-String -SimpleMatch '127.0.0.1:4874' $lock).Count
```

Only lockfile-rewriting commands need this cleanup. Running `npm ci --registry=http://127.0.0.1:4874/npm/` against an existing lockfile pointing to `https://registry.npmjs.org/` still routes downloads through Decant while leaving `package-lock.json` unmodified.

While reviewing the `package-lock.json` diff, you may notice that for any version Decant warns about (medium findings under the default policy), npm writes Decant's warning into that entry's `"deprecated"` field in place of any upstream deprecation message—for example, `glob` `7.2.3` records `"deprecated": "decant warns: severity_medium (GHSA-c6wh-w8c3-cv3g)"`—and prints it as a harmless deprecation notice on subsequent installs.

Finish by compiling and testing your project. In `cdk-zabbix`, `npx tsc --noEmit` succeeded; in your own repository, run your build and test suite before committing (for a CDK project, commands such as `npm run build`, `npm test`, and `cdk synth`).

### Add a temporary allow rule and remove it later

When no fixed version exists yet or you need time to test an upgrade before changing `package.json`, add a narrow, expiring allow rule on **Rules**. Using `cdk-zabbix` prior to the upgrade as an example, here is how to allow `aws-cdk-lib` `2.232.1` temporarily and remove the rule afterward.

**Start and dry-run the rule.** You can begin from the **Add Rule** button on **Request lookup**, **Pulled packages**, or **Check a file**. Selecting **Add Rule** on `aws-cdk-lib` `2.232.1` opens **Rules** with **Ecosystem**, **Repository**, **Package match** (`Exact name`), **Package name**, **Versions** (`Exact versions`), and **Exact versions** already filled in, **Action** defaulted to `Block`, and **Expires** defaulted to 30 days from your local time—so you switch **Action** to `Allow`, add a **Reason**, and adjust **Expires** if needed (see [Start a rule with Add Rule](#start-a-rule-with-add-rule) for full details).

You can also open **Rules** directly and fill in **Propose a rule** yourself with the narrowest target that covers your case:

- **Ecosystem:** `npm`, **Repository:** `npm`
- **Package match:** `Exact name`, **Package name:** `aws-cdk-lib`
- **Versions:** `Exact versions`, **Exact versions:** `2.232.1`
- **Action:** `Allow`
- **Reason:** state why the exception is needed and when you plan to delete it
- **Expires:** set a date and time (the screenshot uses `2027-01-15, 12:00 PM` local time, which Decant stores and displays in Coordinated Universal Time (UTC) as `2027-01-15 17:00:00Z`)

![Rules page Propose a rule form filled in for a temporary Allow rule on npm package aws-cdk-lib version 2.232.1 with a reason and expiry](images/desktop-guide/rules-propose-allow.png)

Select **Dry-run**. Decant replays the proposed rule against versions served or refused within the rule's scope during the preceding 30 days—without changing policy—and shows **Dry-run: add this rule** (skipping any account or repository that is no longer available, and returning partial results if the deadline expires during evaluation). Check **Effect before and after** to confirm that `block` → `allow` changes only `1` version (`Unchanged`: `1`) and that the changed-version table lists `aws-cdk-lib` `2.232.1` moving from `block severity high` to `allow rule allow`.

![Dry-run panel showing that adding the allow rule moves aws-cdk-lib 2.232.1 from block severity high to allow rule allow, with the Add rule button](images/desktop-guide/rules-dry-run.png)

**Commit the rule.** Select **Add rule**. Decant confirms `Rule added.` and lists the new rule with **Applies to** `Everyone`, your reason, **Origin** (`manual`, `by desktop`, date, and a rule ID), **Expires**, and a **Delete…** button.

![Rules table listing the active Allow rule for aws-cdk-lib version 2.232.1 with Applies to Everyone, origin, rule ID, UTC expiry, and Delete button](images/desktop-guide/rules-list.png)

**Retry the install.** Run `npm ci --registry=http://127.0.0.1:4874/npm/` again. Decant now serves `aws-cdk-lib@2.232.1`, and npm continues until it encounters the next blocked package in the lockfile:

```text
decant refused picomatch@2.3.1 (severity_high), request ID 01a2850bbac47af1b4d9daaee302df42
```

Because this example's allow rule matches only the single exact version you named (Decant allow rules also support multiple exact versions, version ranges, and all versions), working around many blocked packages would still mean maintaining rules across your dependency tree—another reason to upgrade whenever fixes exist.

**Verify the record in Audit trail.** Open **Audit trail**, filter by **Ecosystem** `npm` and **Package** `aws-cdk-lib`, and select **Apply filters**:

![Audit trail filtered to npm package aws-cdk-lib showing the earlier artifact refused event and the later artifact served event allowed by rule](images/desktop-guide/audit-trail.png)

Both events appear newest first: the earlier `artifact refused` (`block · baseline`, `severity_high`) and the later `artifact served` (`allow · rule`, `rule_allow · Highest severity high`, citing the matching rule ID). The `allow · rule` badge makes clear that the package was served only because an allow rule matched it, not because it is free of advisories. Selecting either request ID opens it in **Request lookup**. In **Pulled packages**, `aws-cdk-lib` `2.232.1` likewise remains listed at severity `high` with decision `allow rule allow`, keeping accepted risk visible (see [Pulled packages](#pulled-packages)).

**Delete the rule once you upgrade.** On **Rules**, select **Delete…** on the rule row to open **Remove a rule** (select **Propose a new rule instead** if you want to cancel). Select **Dry-run** to preview **Dry-run: delete this rule** (`allow` → `block` for `1` version, moving `aws-cdk-lib` `2.232.1` back to `block severity high`), then select **Delete rule**. Decant reports `Rule deleted.`.

![Rules page showing Remove a rule and Dry-run: delete this rule moving aws-cdk-lib 2.232.1 from allow rule allow back to block severity high, with the Delete rule button](images/desktop-guide/rules-remove-dry-run.png)

Rules also stop matching automatically once their **Expires** timestamp passes.

### Hand off checks and fixes to a coding agent

If you work with a coding agent, Decant Desktop includes two built-in skills on **Home → Coding agent**. Select **Copy vulnerability skill** (along with **Copy install skill**, because the vulnerability skill relies on the install skill to reinstall packages through Decant) and paste both into your agent's chat alongside your request.

The vulnerability skill checks your project's resolved public dependencies and container image digests against Decant, prints a findings report, and asks once which fix level to apply (**Fix it for me**, **Critical and High**, or **Triaged fixes**). It never adds allow rules, alters severity thresholds or failure mode, purges the cache, passes `--force`, or deletes lockfiles. For complete instructions and fix-level behavior, see [Coding agent skills](desktop.md#coding-agent-skills).

### Keep watching after you install

Vulnerability advisories change after you install packages, so a version that passed cleanly yesterday can acquire a finding tomorrow:

- Revisit **Pulled packages** periodically to check every version pulled over the last 30 days against *current* advisories and policy.
- On **Home → Security watchlist**, select **Check my pulls** to compare your last 30 days of pulls against recent critical OSV advisories and the CISA KEV catalog.

## Part 2: Console pages in sidebar order

All eight console pages share the same layout:

- **Left sidebar:** lists **Home**, **Request lookup**, **Pulled packages**, **Check a file**, **Audit trail**, **Dashboards**, **Rules**, and **Settings** in order, with **This computer / Local Admin** at the bottom.
- **Top bar:** includes a **Request ID** box and **Inspect** button (so you can open any request from any page) plus a dark mode toggle.
- **Refresh controls:** **Home** places a refresh icon in the top bar; **Pulled packages**, **Dashboards**, and **Rules** place a **Refresh** button beside the page heading; and **Settings** provides **Reload**.

Counts, dates, request IDs, and rule IDs in the screenshots below come from the walkthrough run and will differ on your computer.

### Home

Headed **Dashboard** (shown in [Start Decant and check advisory coverage](#start-decant-and-check-advisory-coverage)), **Home** gathers setup controls, gateway status, and recent security activity in one view:

- **Coding agent:** **Install and pull through Decant** (**Copy install skill**, **Preview install skill**) and **Report and fix vulnerabilities** (**Copy vulnerability skill**, **Preview vulnerability skill**). See [Coding agent skills](desktop.md#coding-agent-skills).
- **Local gateway:** displays the **Listening** badge ("While Decant is open, any app on this computer can pull packages and images without signing in.") and one row per public source (`Cargo registry`, `Composer repository`, `Docker Hub example`, `Go proxy`, `Maven mirror`, `npm registry`, `NuGet source`, `pip index`, `RubyGems source`), each with a **Copy** button and live status (`Advisories complete`, `Advisories unavailable`, or `Advisories stale`; for Docker Hub, `Scans require Trivy`, `Trivy active`, `Trivy database stale`, or `Trivy unavailable`). Select the refresh icon in the top bar to re-check coverage.
- **Enforced blocks** and **Fail-open events:** whenever Decant has recorded enforced blocks or fail-open events during the last 30 days (UTC), **Home** adds a summary card showing the 30-day total, a daily bar chart, and a link to **Dashboards** (**Investigate blocked downloads** or **Check gaps in advisory data**).
- **Security watchlist:** select **Check my pulls** ("Compare both lists with your last 30 days of pulls.") to compare your recent pulls against both feeds and display match counts for advisories and Common Vulnerabilities and Exposures (CVE) records (for example, `0 of 10 advisories matched your pulls.` and `0 of 10 CVEs matched your pulls.`; any match links straight to **Pulled packages**):
    - **Critical package vulnerabilities** (`OSV top 10 by last update`), with each entry linked to `osv.dev`.
    - **Latest from CISA** (`Known exploited vulnerabilities`), showing recent additions to the CISA KEV catalog.

### Request lookup

Use **Request lookup** to inspect why Decant allowed or refused a past download, or to ask what current policy would decide for a package version without pulling it.

![Empty Request lookup page with Inspect a request, Find my recent refusals, and the Look up a package version expander](images/desktop-guide/request-lookup.png)

- **Inspect a request:** paste a request ID from a client error message—or click a request ID in the **Request** column of **Audit trail**—and select **Inspect**.
- **Find my recent refusals:** if a package manager hid the request ID, pick an **Ecosystem**, enter the **Package** name, and select **Find refusals** to list matching recent refusals.
- **Look up a package version:** expand this section, pick a **Repository**, enter a **Package name** and **Version**—or, for a Docker image, its full Secure Hash Algorithm 256 (SHA-256) digest (`sha256:...`)—and select **Explain decision**.

When you inspect a request (shown in [Read a blocked download](#read-a-blocked-download)), the detail pane compares **At request time** against **Current decision**, warns if policy or advisories changed since the original pull, and lists every advisory with its severity, its summary (falling back to the finding class when no summary is supplied), and—when supplied—an `osv.dev` link and **Fixed in** versions. When Decant refuses a request by name alone under an all-versions block rule, the event records no version (a file already in the cache is refused with its version recorded, as before); the page shows the recorded decision and directs you to **Look up a package version** on **Request lookup** to check a single version or request an exception—or, for a Helm chart (which **Look up a package version** does not support), to a **Policy admin** (a server role permitted to manage policy rules; see [Reserve internal package names](hardening.md#reserve-internal-package-names)). Below the decision panels, **Does this decision look wrong? Report a bug** opens the bug report review page with whichever of the recorded and current decision labels is available pre-filled (or no **Package decision** box if neither is available) and no package names or request IDs (see [Report a bug](report-a-bug.md)).

**Starting a rule from Request lookup:** accounts permitted to view and edit policy rules see an **Add Rule** button directly on lookup results:

- On an inspected request (`/requests/<id>`), **Add Rule** appears in the request summary panel for the inspected package and version.
- On a `metadata_filtered` event—an audit event recorded when Decant filters package metadata (such as an npm package metadata document listing available versions) and withholds or passes through multiple versions in one request—switching the **Recorded version** selector updates the **Add Rule** target immediately so it always points to the chosen version.
- Manual lookups under **Look up a package version** also display an **Add Rule** button for each explained version.

Activating **Add Rule** opens **Rules** with the package target pre-filled (for Open Container Initiative (OCI) container images, Decant uses the manifest digest rather than an image tag, and leaves the version unset on `blob_denied` events, which record a denied container image layer blob download—see [Start a rule with Add Rule](#start-a-rule-with-add-rule) for all pre-fill rules, validation behavior, and permissions).

### Pulled packages

**Pulled packages** (`/pulled`) shows every distinct package version you pulled during the last 30 days, re-evaluated against your *current* policy and advisories.

![Pulled packages page showing 457 versions pulled in the last 30 days by highest severity, with aws-cdk-lib 2.232.1 listed as high severity and decision allow rule allow](images/desktop-guide/pulled-packages.png)

Because Decant evaluates past pulls using current advisory data, a version that had no findings when you downloaded it appears here with its new severity if a vulnerability is disclosed later. Versions served under an allow rule also stay visible with their severity and `allow rule allow` decision (as `aws-cdk-lib` `2.232.1` does in the screenshot).

A bar chart at the top summarizes pulled versions by highest severity (`critical`, `high`, `medium`, `low`, `unrated`, `none`). You can filter by **Package** or **Severity**, sort columns, move through pages, and select **Refresh** to reload. The table displays **Package**, **Version**, **Severity**, **Decision**, **Findings**, **Fixed in**, **Last served**, and **Served**.

For accounts permitted to view and edit policy rules, a **Rule** column also appears on the versions table with an **Add Rule** button on every version row for that row's ecosystem, repository, package, and version. The button continues working across sorting, filtering, paging, and **Refresh**, and navigates to **Rules** with that row's target pre-filled (see [Start a rule with Add Rule](#start-a-rule-with-add-rule)).

### Check a file

Headed **Check a lockfile or SBOM**, **Check a file** (`/check`) evaluates a dependency file locally just as Decant would on your next install. It records no audit events and does not store the file.

![Empty Check a file page titled Check a lockfile or SBOM with Format selector, Decide entries in repository mapping, and File chooser](images/desktop-guide/check-a-file.png)

- **Format:** pick `npm package-lock.json`, `pip requirements.txt (== pins)`, or `CycloneDX JSON SBOM`. CycloneDX files support `pkg:golang` package URLs for Go modules, `pkg:gem` package URLs for Ruby gems, `pkg:cargo` package URLs for Rust crates, and `pkg:composer` package URLs for PHP Composer packages (`go.sum`, `Gemfile.lock`, `Cargo.lock`, and `composer.lock` are not upload formats).
- **Decide entries in:** choose which local repository evaluates entries for each ecosystem (`Cargo`, `Composer`, `Go`, `Maven`, `npm`, `NuGet`, `PyPI`, `RubyGems`), or choose to skip an ecosystem's entries.
- **File:** select a file up to `8 MiB`, sent as it is, then select **Check file**.

The results view shows the severity bar chart, **Package** and **Severity** filters, a table with columns **Package**, **Version**, **Severity**, **Decision**, **Findings**, **Fixed in**, and **Lockfile entries**, and an expandable summary of any skipped entries (see the before-and-after results in Part 1).

For accounts permitted to view and edit policy rules, the checked results table also includes a **Rule** column with an **Add Rule** button on every checked row. It stays working across filtering and paging and opens **Rules** with that row's target pre-filled (see [Start a rule with Add Rule](#start-a-rule-with-add-rule)).

### Audit trail

**Audit trail** records local pulls and policy changes, newest first (shown in [Add a temporary allow rule and remove it later](#add-a-temporary-allow-rule-and-remove-it-later)).

- **Filters:** narrow events by **Ecosystem**, **Package**, Request for Comments (RFC) 3339 timestamps (**Since (RFC 3339)** and **Until (RFC 3339)**, such as `2026-12-10T15:04:05Z`), **Events per page**, and **Count matching events**, then select **Apply filters** or **Clear filters**.
- **Kind (this page only):** filter the events currently loaded on the page by kind, such as `artifact refused` or `artifact served`.
- **Table columns:** **Time (UTC)**, **Event**, **Account** (`anonymous` for local pulls), **Package**, **Outcome** (decision, reason, highest severity, matching rule ID when applicable, and advisory IDs), and **Request** (select any request ID to inspect it in **Request lookup**).

### Dashboards

**Dashboards** groups four tabs in Decant Desktop—**Blocks**, **Fail-open**, **Advisory impact**, and **Cache**—with a **Refresh** button beside the heading. The first three tabs cover the last 30 days in UTC; **Cache** tracks completed downloads since Decant started.

#### Blocks

![Dashboards Blocks tab showing 17 enforced blocks, 0 report-only would-blocks, the Daily blocks chart, and the By reason and severity table](images/desktop-guide/dashboards.png)

**Blocks** displays **Enforced blocks** (refused requests) and **Report-only would-blocks** (requests served in report-only mode that would otherwise have been refused), along with a **Daily blocks** chart (and an expandable **Daily counts as a table**), a **By reason and severity** breakdown, and a list of recent refusals with clickable request IDs. As noted on the page, counts reflect requests for artifact files rather than versions hidden from package metadata.

#### Fail-open

**Fail-open** tracks versions allowed through while advisory or scan data was stale, unparseable, or unavailable. It shows total **Fail-open events**, a daily chart and table, a **By reason** table, and recent fail-open events. Versions refused under fail-closed mode appear under **Blocks** instead.

#### Advisory impact

![Dashboards Advisory impact tab showing 457 versions in use, 0 of 457 with incomplete advisory data, and a breakdown of versions in use by severity](images/desktop-guide/dashboards-impact.png)

**Advisory impact** reports **Versions in use** (distinct versions served during the last 30 days), **Incomplete advisory data** (how many of those versions lacked complete advisory or scan data—`0 of 457` in the screenshot), and **Versions in use by severity** (**Severity**, **Chart**, **Count**, and **Share**) computed from current findings.

#### Cache

**Cache** tracks completed artifact downloads since Decant launched (these counters reset when you quit and reopen the app): **Hit rate**, **Hits**, **Misses** (excluding refused and failed downloads), and **Referenced bytes** (each distinct cached artifact or metadata blob counted once and retained across restarts). To check total cache usage on disk or clear cached downloads, see [Purge cache](desktop.md#purge-cache).

### Rules

**Rules** (`/rules`) manages custom allow, block, and hard-block rules (walked through in [Add a temporary allow rule and remove it later](#add-a-temporary-allow-rule-and-remove-it-later)). Rules run after **Hard-block classes** and before **Severity thresholds**. When no rules exist, the page shows: `No rules yet. Versions are decided by the hard-block classes and the severity thresholds.`

- **Rules table:** lists **Target**, **Applies to** (`Everyone` on Desktop), **Action**, **Reason**, **Origin** (`manual`, author, date, and rule ID), **Expires**, and **Change** (**Delete…**).
- **Propose a rule:**
    - **Ecosystem** and **Repository:** limit the rule to one ecosystem and repository, or leave either on any when filling out the blank form.
    - **Package match:** `Exact name`, `Name prefix`, or `Any package`. For Go modules, rules, advisories, and audit events normalize module paths to lower case, so case-only spelling variants share rules and advisories (including allow rules) while cached files remain distinct by exact case. For RubyGems (`rubygems`), gem names are kept as written—they are case-sensitive, and hyphens (`-`) and underscores (`_`) are distinct—and platform-qualified gems are evaluated under their base version. For Rust crates, rules, advisories, and audit events normalize crate names to lower case with `_` converted to `-`, so spelling variants such as `remove_dir_all` and `remove-dir-all` share rules and advisories while upstream requests keep `-` and `_` as published. For Composer, they normalize `vendor/package` names to lower case.
    - **Versions:** `All versions`, `Exact versions`, or `Version range` (**Introduced** `from (inclusive)` and **Fixed** `up to (exclusive)`). Choosing `All versions` with `Block` or `Hard block` also keeps matching internal package names from being sent to upstream registries on enforcing repositories (see [Reserve internal package names](hardening.md#reserve-internal-package-names)). For OCI container images, use `All versions` or exact SHA-256 digests (`sha256:...`), because image tags can move to different images over time.
    - **Action:** `Allow` (permits a version despite severity thresholds, subject to hard-block classes, hard-block rules, and rule precedence), `Block` (refuses matching versions), or `Hard block` (blocks matching versions so no `Allow` rule can override it). An `Allow` rule never waives incomplete advisory or scan data: under `Fail closed (refuse)`, Decant still refuses a version with incomplete data even if an `Allow` rule matches it, and marks the rule as overridden.
    - **Reason** and **Expires:** explain why the rule exists and set an expiry date-time.
- **Dry-run before every change:** selecting **Dry-run** (when adding or deleting a rule) replays that single change against versions seen in the preceding 30 days—including refused versions that were never served—and modifies nothing. Review the before-and-after summary, then select **Add rule** or **Delete rule** (or **Propose a new rule instead** to cancel a removal).

#### Start a rule with Add Rule

Instead of re-typing a package's ecosystem, repository, name, and version on **Rules**, you can launch a pre-filled rule draft with **Add Rule** from three pages:

- **Request lookup** (`/requests/<id>`): in the request summary panel (updating immediately when you change **Recorded version** on a `metadata_filtered` event) and on every explained version returned by **Look up a package version**.
- **Pulled packages** (`/pulled`): in the **Rule** column on every version row, staying active across sorting, filtering, paging, and **Refresh**.
- **Check a file** (`/check`): in the **Rule** column on every checked row, staying active across filtering and paging.

Activating **Add Rule** with either a mouse click or the keyboard navigates inside the app to **Rules** (`/rules`) and carries the target in URL query parameters (`ecosystem`, `repository`, `package`, `version`). Because navigation stays in app history, using your browser or app Back action returns to the page you came from.

**Pre-filled fields and defaults.** When **Rules** opens with a draft, the **Propose a rule** form scrolls into view and receives focus, with these values set:

| Field | Draft value |
|---|---|
| **Ecosystem** | The item's ecosystem |
| **Repository** | The item's repository identifier |
| **Package match** | `Exact name` |
| **Package name** | The package or image name |
| **Versions** | `Exact versions` |
| **Exact versions** | The package version, or for an OCI container image, the exact `sha256:` manifest digest |
| **Action** | `Block` by default (change to `Allow` or `Hard block` before running the dry-run; only an **Admin** or Local Admin can commit a `Hard block` rule) |
| **Expires** | 30 days from your current local time in `YYYY-MM-DDTHH:MM` format |

Opening plain **Rules** (`/rules`) with no draft query parameters keeps the standard blank form. Committing the rule, or choosing **Propose a new rule instead**, resets the form to blank and clears the draft parameters from the URL.

**How OCI image digests and Helm charts are handled.** Decant rules match OCI container images only by their full 64-character lowercase hexadecimal `sha256:` manifest digest (`sha256:...`), never by a mutable image tag:

- When you select **Add Rule** on an OCI entry, Decant passes the version if it is already a valid `sha256:` digest; otherwise it falls back to the resolved manifest digest recorded on the request or decision. It never sends an image tag.
- On a `blob_denied` event—an audit event recorded when Decant denies a container image layer blob download—the event records a layer digest that no rule can match, so Decant leaves the version unset and requires you to enter the image's manifest digest.
- On a Decant server with Helm repositories, Helm charts keep their chart version rather than the coverage digest (the digest summarizing the images a chart references).

**Unresolved draft fields never widen a rule.** In the standard blank **Propose a rule** form, an empty **Ecosystem** or **Repository** means Any, and **Versions** defaults to `All versions`. A draft started with **Add Rule** never silently falls back to Any ecosystem, Any repository, Any package, or All versions:

- If a draft's ecosystem or repository is missing, is not recognized by the server, or names a repository belonging to a different ecosystem, that selector displays `Choose…` instead of Any.
- If a draft's package name is missing or empty, **Package match** stays `Exact name` and **Package name** stays empty with `Choose…`; any supplied package name is kept as-is.
- If a draft's exact version is missing, contains whitespace or commas (which **Exact versions** treats as separators between multiple versions), or is not a full `sha256:` digest for an OCI image, **Versions** stays `Exact versions` and **Exact versions** stays empty with `Choose…`.
- An inline warning lists every field that still needs input (`Before the dry-run, choose: ...`, adding `For an image, enter its full sha256 digest.` whenever an OCI digest is missing).
- **Dry-run** stays disabled until you fill in every missing field—or intentionally pick a broader option such as Any.

**Permissions required.** **Add Rule**—and the **Rule** column on **Pulled packages** and **Check a file**—appears only for console accounts that have both `read_policy` (viewing policy rules) and `write_policy` (adding and deleting policy rules) permissions:

- **Shown for:** Decant Desktop users (who run as Local Admin), **Policy admin**, and **Admin**.
- **Hidden for:** **Developer**, **Viewer**, and read-only **Security analyst** accounts.

**Dry-run is still required.** **Add Rule** never commits a rule automatically and never bypasses **Dry-run**. When every target field resolves, you can run **Dry-run** right away without re-entering package details, inspect the dry-run preview, and select **Add rule** to commit. A **Policy admin** can dry-run a `Hard block` rule, but adding or deleting a `Hard block` rule requires the `administer` (administrator) permission—held by **Admin** accounts and by Local Admin on Decant Desktop. Without `administer`, the commit button (**Add rule** or **Delete rule**) stays disabled.

### Settings

**Settings** manages app updates, the local cache, and global policy defaults. Selecting **Reload** at the top right fetches Decant's active policy settings again (discarding any unsaved edits in the form), displays `Settings reloaded.`, and refreshes the local cache size. **Report a bug** beside the heading—also available in the sidebar footer and, on macOS, as **Report a Bug…** in the application menu—opens the bug report review page (see [Report a bug](report-a-bug.md)).

![Settings page showing Updates, Local cache, Severity thresholds, Report-only repositories, and Hard-block classes](images/desktop-guide/settings.png)

- **Updates:** checks GitHub Releases on macOS, Linux, and Windows, showing **Current version**, **Latest version**, update status (such as `Decant is up to date.`), and **Check again**. When a newer release is available, macOS and Linux offer **Download** and **Install**, whereas Windows keeps **Download** disabled because the Windows app does not update itself—download and run the newer installer from GitHub Releases instead. See [Check for updates](desktop.md#check-for-updates) and [Windows updates](desktop-windows.md#updates).
- **Local cache:** shows **Size on disk** and **Purge cache**. See [Purge cache](desktop.md#purge-cache).

Everything below **Local cache** configures global policy. As the page warns: *Settings apply to every request as soon as they are saved. They are not dry-run: preview a rule change on the **Rules** page instead.*

- **Severity thresholds:** configures **Block at**, **Warn at**, and **Unrated as** globally on the **Default** row (`High`, `Medium`, and `Not set` by default). Check **Own** on an ecosystem row (`cargo`, `composer`, `go`, `maven`, `npm`, `nuget`, `oci`, `pypi`, `rubygems`) to give that ecosystem separate thresholds; leaving **Own** unchecked inherits the **Default** row. For Go modules, Decant syncs `GHSA-`, Go Vulnerability Database (`GO-`), and malicious-package (`MAL-`) records from the OSV `Go` export; `GO-` records without a `GHSA-` twin are **Unrated**. For Rust crates, Decant syncs `GHSA-`, RustSec Advisory Database (`RUSTSEC-`), and `MAL-` records from the OSV `crates.io` export; many `RUSTSEC-` records without a `GHSA-` twin carry no Common Vulnerability Scoring System (CVSS) rating and are **Unrated**. For Composer, Decant syncs `GHSA-`, Drupal Advisory Database (`DRUPAL-CORE-` and `DRUPAL-CONTRIB-`), and `MAL-` records from the OSV `Packagist` export; `DRUPAL-` records without a `GHSA-` twin are **Unrated**. By default, an unrated `GO-`, `RUSTSEC-`, or `DRUPAL-` finding alone triggers neither the warning nor the block threshold unless you set **Unrated as** (globally or on the `go`, `cargo`, or `composer` row), though other rated findings or policy rules on the same version can still warn or block.
- **Report-only repositories:** checkboxes for `cargo`, `composer`, `go`, `images`, `maven`, `npm`, `nuget`, `pypi`, and `rubygems` (all unchecked by default). **Be careful before enabling this:** report-only records every policy decision without enforcing it, hard blocks included. While a repository is in report-only mode, Decant serves malware and versions blocked by hard-block rules and only logs the block, and all-versions block rules do not stop package names from being sent upstream (see [Reserve internal package names](hardening.md#reserve-internal-package-names)). It never bypasses authentication, integrity, or audit failures.
- **Hard-block classes:** a finding in a checked class refuses the version before any rule or severity threshold runs. **Malware** is checked by default; **Vulnerability** is unchecked.
- **Rule precedence:** when two matching rules disagree on the same package version, Decant picks the winner using the first criterion in this list that separates them (**First** through **Fourth**, each listed once). The default order is `More specific target`, `Narrower scope`, `Block over allow`, `Newer rule`.
- **Failure mode:** chooses what Decant does when advisory data is missing or past its maximum age—`Fail open (serve)` by default or `Fail closed (refuse)`—globally or per ecosystem (`Use default`). See [How a package request works](architecture.md) for trade-offs.
- **Maximum advisory data age:** sets how old advisory data can get before Decant considers it stale, written as a Go duration such as `24h` or `168h0m0s`. The overall default is `24h0m0s` (inherited by `cargo`, `composer`, `go`, `npm`, `oci`, `pypi`, and `rubygems`), with longer defaults for `maven` (`168h0m0s`) and `nuget` (`264h0m0s`). Leave an ecosystem blank to inherit the default.
- **Save settings:** replaces the settings as a whole and takes effect immediately on the next request. If policy changed since you loaded the page, Decant refuses to overwrite it and asks you to reload first.
