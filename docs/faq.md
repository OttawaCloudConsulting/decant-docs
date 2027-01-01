---
icon: decant/guide
---

# Frequently Asked Questions (FAQ) and comparisons

Decant is a package gateway you run yourself—either as a single-host Linux container or through the Decant Desktop app—that sits between package clients and upstream registries, checking downloads against known findings and your policy rules. This page gives direct answers about how Decant behaves, where its limits are, and how it compares to other tools.

## Enforcement and scanning

### Does Decant hold back newly published versions?

No. Decant does not enforce a release-age or cooldown window on new releases. It evaluates each request using known vulnerability and malware findings, your policy rules, and your severity thresholds. If you want to delay newly published packages, package managers such as npm, pnpm, and uv have their own minimum release-age settings that you can use alongside Decant.

### Does Decant block every route to a package?

No. Some paths fall outside install-time blocking:

- **Direct Uniform Resource Locator (URL) and Git dependencies (npm):** Decant's npm adapter leaves dependency fields in package metadata untouched. If an allowed npm package declares a direct URL or Git dependency, the npm client downloads it straight from that external host without a Decant policy check. Wherever enforcement matters, block direct outbound internet access from build hosts and developer machines so package traffic can travel only through Decant. See [Block direct egress](hardening.md#block-direct-egress-to-prevent-npm-url-and-git-dependency-bypasses).
- **Bundled npm dependencies:** Packages bundled inside another package's tarball are never requested separately during install, so Decant cannot refuse them at install time. You can still catch findings in bundled dependencies by running **Check a file** (the console tool that checks a lockfile or Software Bill of Materials (SBOM)).
- **Go proxy fallbacks and private modules:** Never append `|direct` to `GOPROXY` (Go's module proxy setting), because the `go` command treats a pipe (`|`) as a fallback on any error—including Decant's Hypertext Transfer Protocol (HTTP) `403` refusal—and will fetch blocked modules straight from their source repositories. Modules matched by `GONOPROXY` also bypass `GOPROXY`: `GONOPROXY` defaults to `GOPRIVATE` when unset and overrides `GOPRIVATE` when explicitly set (for example, `GONOPROXY=none` still routes through the proxy, and setting `GONOPROXY` alone leaves checksum database lookups enabled).
- **Ruby and Bundler bypasses:** Gems declared with `git:` or `path:` sources in a `Gemfile`, gems pulled from another `source "..."` host that does not match your configured `mirror.https://rubygems.org` setting, `gem install --source` commands pointing elsewhere, and pre-cached gems (such as `vendor/cache` or a local gem cache) do not pass through Decant.
- **Cargo non-registry sources and local cache:** Replacing `crates-io` with `[source.crates-io] replace-with = "decant"` routes only crates.io downloads through Decant. Git dependencies (`git = ...`), path dependencies (`path = ...`), direct alternative registries, and crates that Cargo can reuse from its local cache in `CARGO_HOME` for the configured source bypass Decant (switching from `crates.io` to a replacement registry can still require fresh downloads).
- **PHP Composer lockfiles, repositories, and client caches:**
  - **Pre-existing `composer.lock` files:** A `composer.lock` generated without Decant embeds upstream `dist.url` addresses directly. Running `composer install` against that lockfile fetches archives straight from those upstream URLs until you regenerate the lockfile through Decant.
  - **Leaving Packagist enabled:** If you omit `"packagist.org": false` from `composer.json`, `repo.packagist.org` remains available as a fallback whenever higher-priority canonical repositories do not have a package. Disabling it with `"packagist.org": false` prevents that fallback, while Decant still preserves upstream `security-advisories` and `filter` URLs in `packages.json`.
  - **Version Control System (VCS), `path`, and `artifact` repositories:** Packages resolved from `vcs`, `path`, or `artifact` repositories declared in `composer.json` do not travel through Decant.
  - **Source installs (`--prefer-source`):** Passing `--prefer-source` tells Composer to clone directly from Git or another VCS instead of downloading dist archives through Decant whenever source metadata is available—for example, from another configured repository or a pre-existing `composer.lock` that retains `source` fields. Decant strips `source` from the `p2` package metadata it serves, so `--prefer-source` only bypasses Decant when Composer gets `source` metadata elsewhere.
  - **Pre-cached archives (`COMPOSER_CACHE_DIR`):** Archives already stored in Composer's local cache directory are reused without contacting Decant.

### What does Decant check for Go modules, and what is out of scope?

Decant proxies the Go module proxy protocol (configured against `https://proxy.golang.org/` at `http://127.0.0.1:4874/go/` by default in Decant Desktop) and evaluates module versions against the Open Source Vulnerabilities (OSV) `Go` export—GitHub Security Advisory (`GHSA-`), Go Vulnerability Database (`GO-`), and malicious-package (`MAL-`) records, with a 24-hour default maximum advisory data age:

- **Refusals:** Blocked `.zip` downloads—and `/@latest` requests when every version is withheld—return HTTP `403` `text/plain` naming the module, version, refusal reason, and request identifier (ID) that you can paste into **Request lookup**. When an enforced rule blocks every version of a module, Decant refuses every request for that module—including `/@v/list`, `.info`, and `.mod`—with HTTP `403` before contacting upstream (see [Reserve internal package names](hardening.md#reserve-internal-package-names)).
- **Unrated `GO-` advisories:** `GO-` records without a matching `GHSA-` record carry no severity rating (**Unrated**). Under the default policy, an unrated `GO-` finding on its own triggers neither the warning nor the block threshold unless you configure **Unrated as** (globally or on the `go` ecosystem row in **Settings**). Other rated findings or policy rules on the same version can still trigger a warning or a block.
- **Case normalization:** Rules, advisories, and audit events normalize Go module paths to lower case, so case-only spelling variants share rules and advisories (including allow rules) while cached files remain distinct by exact case.
- **Checksum verification (`GOSUMDB`):** Keep `GOSUMDB` (Go's checksum database setting) at its default (`sum.golang.org`). Decant does not proxy the checksum database; it answers `/sumdb/` requests with HTTP `404` so `go` contacts `sum.golang.org` directly.
- **Out of scope:** Private Go modules and upstreams that require credentials, checksum database (`sumdb`) proxying, Go standard library (`stdlib`) and toolchain advisories (`golang.org/toolchain` is proxied and cached like any other module), direct `go.sum` upload in **Check a file** (upload a CycloneDX JavaScript Object Notation (JSON) SBOM containing `pkg:golang` package URLs instead), and call-graph reachability analysis such as `govulncheck` (Decant decides from module versions and advisories, not whether your code calls a vulnerable function).

### What does Decant check for Ruby gems, and what is out of scope?

Decant proxies `https://rubygems.org/` (at `http://127.0.0.1:4874/rubygems/` by default in Decant Desktop), covering Compact Index endpoints (`/versions`, `/names`, and `/info/<gem>`) and `.gem` archive downloads (`/gems/<name>-<version>[-<platform>].gem`), and verifies each downloaded `.gem` against the Secure Hash Algorithm 256 (SHA-256) checksum published in `/info/<gem>`. It evaluates gem versions against the OSV `RubyGems` export—`GHSA-` and `MAL-` records, with a 24-hour default maximum advisory data age:

- **Metadata withholding and download refusals:** An unconditional `GET` to `/info/<gem>` returns HTTP `200` `text/plain` with withheld versions omitted (leaving only the `---` header if findings or version-specific rules withhold every version; when an enforced rule blocks every version of the gem, Decant instead returns HTTP `404` before contacting upstream—see [Reserve internal package names](hardening.md#reserve-internal-package-names)), so Bundler resolves around blocked versions or reports that no matching version exists. If the client sends a matching `If-None-Match` Entity Tag (ETag), Decant returns HTTP `304` with no body, even if `Range` is also sent. A blocked `/gems/<name>-<version>[-<platform>].gem` download returns HTTP `403` `text/plain` naming the gem, version, refusal reason, and request ID that you can paste into **Request lookup**.
- **Case-sensitive gem names:** RubyGems names are kept as written with no normalization. Names are case-sensitive, and hyphens (`-`) and underscores (`_`) are distinct (`rack-cors` and `rack_cors` are separate gems).
- **Platform-qualified gems:** Platform-specific archives (such as `<name>-<version>-x86_64-linux-gnu.gem` or `-java.gem`) are evaluated under their base version, so advisories and policy rules on a version apply across all of its platform variants.
- **Out of scope:** Metadata filtering for legacy Marshal index files (`/specs.4.8.gz`, `/latest_specs.4.8.gz`, `/prerelease_specs.4.8.gz`, and `/quick/Marshal.4.8/<file>.gemspec.rz`—Decant streams these through without per-version filtering so `gem` can resolve versions, except that `/quick/Marshal.4.8/<file>.gemspec.rz` is refused before contacting upstream when an enforced rule blocks every version of that gem; otherwise policy is enforced when the `.gem` file is downloaded), retired `/api/v1/dependencies` and gem publishing endpoints, private gem servers requiring upstream credentials, `git:` and `path:` gems, and direct `Gemfile.lock` upload in **Check a file** (upload a CycloneDX JSON SBOM containing `pkg:gem` package URLs instead).

### What does Decant check for Rust crates, and what is out of scope?

Decant proxies the Cargo sparse registry protocol—reading crate index metadata from `https://index.crates.io/` and downloading `.crate` archives from `https://static.crates.io/crates/`, exposed at `sparse+http://127.0.0.1:4874/cargo/` by default in Decant Desktop—and evaluates crate versions against the OSV `crates.io` export: `GHSA-`, RustSec Advisory Database (`RUSTSEC-`), and `MAL-` records, with a 24-hour default maximum advisory data age (`max_data_age`):

- **Sparse index withholding and `.crate` refusals:** Sparse index responses omit withheld versions while returning HTTP `200` `text/plain`, so Cargo selects an allowed version when the dependency range permits one. When an enforced rule blocks every version of a crate, sparse index requests instead return HTTP `404` before contacting upstream (see [Reserve internal package names](hardening.md#reserve-internal-package-names)). Direct `.crate` downloads for a blocked version (such as a version pinned in `Cargo.lock`) return HTTP `403` `text/plain` naming the crate, version, refusal reason, and request ID that you can paste into **Request lookup**.
- **Unrated `RUSTSEC-` advisories:** Many `RUSTSEC-` records without a matching `GHSA-` record carry no Common Vulnerability Scoring System (CVSS) severity rating (**Unrated**). Under the default policy, an unrated finding on its own triggers neither the warning nor the block threshold unless you configure **Unrated as** (globally or on the `cargo` ecosystem row in **Settings**). Other rated findings or policy rules on the same version can still trigger a warning or a block.
- **Crate name normalization:** Rules, advisories, and audit events normalize crate names to lower case with underscores (`_`) converted to hyphens (`-`), so spelling variants such as `remove_dir_all` and `remove-dir-all` share rules and advisories (including allow rules) while upstream requests keep `-` and `_` as published.
- **Checksum verification:** Decant verifies every downloaded `.crate` archive against the Secure Hash Algorithm 256 (SHA-256) checksum (`cksum`) published in the sparse index.
- **Out of scope:** The legacy Git crates.io index protocol, private registries requiring upstream credentials, Git (`git = ...`) and path (`path = ...`) dependencies, and direct `Cargo.lock` upload in **Check a file** (upload a CycloneDX JSON SBOM containing `pkg:cargo` package URLs instead).

### What does Decant check for PHP packages (Composer), and what is out of scope?

Decant proxies the Composer 2 repository protocol—configured in Decant Desktop at `http://127.0.0.1:4874/composer/` against `https://repo.packagist.org/` for metadata and `https://codeload.github.com/` for archive downloads—and evaluates package versions against the OSV `Packagist` export with a 24-hour default maximum advisory data age (`max_data_age`). Support is tested on Composer 2.11+ and Composer 2.2 Long-Term Support (LTS).

- **Metadata filtering and archive proxying:** Decant rewrites `packages.json` so `metadata-url` points at Decant, filters `p2/<vendor>/<package>.json` metadata to omit blocked versions, strips `source` and `dist.mirrors` fields so Composer does not fall back to Git clones or external mirrors, and rewrites `dist.url` so archive downloads travel through Decant. Ordinary packages without a usable archive from an allowed origin, or with malformed nonempty checksums, are also omitted from `p2` metadata even when policy permits them (metapackages are exempt from the archive requirement).
- **Metadata withholding vs. archive refusals:** When Composer resolves versions from `p2` metadata, Decant returns HTTP `200` with blocked versions omitted. When an enforced rule blocks every version of a package, `p2` metadata requests instead return HTTP `404` before contacting upstream so Composer can continue to any internal repository configured alongside Decant (see [Reserve internal package names](hardening.md#reserve-internal-package-names)). When Composer requests a blocked archive directly (for example during `composer install` from a lockfile generated through Decant), Decant returns HTTP `403` `application/json` naming the package, version, refusal reason, and request ID that you can paste into **Request lookup**.
- **Unrated Packagist advisories:** Advisories that lack recognized severity data—such as unrated Drupal Security Advisory (`DRUPAL-CORE-` and `DRUPAL-CONTRIB-`) records—are classified as **Unrated** (Decant's OSV parser reads `database_specific.severity` independently of `GHSA-` matching). Under the default policy, an unrated finding on its own triggers neither a warning nor a block unless you configure **Unrated as** (globally or on the `composer` ecosystem row in **Settings**). Other rated findings or policy rules on the same version can still warn or block.
- **Package name normalization:** Composer `vendor/package` names are normalized to lower case across requests, rules, advisories, and audit events.
- **Archive integrity verification:** When upstream metadata provides a 40-character Secure Hash Algorithm 1 (SHA-1) `dist.shasum`, Decant verifies the downloaded archive against it before caching. When `dist.shasum` is empty (as is common for Packagist GitHub archives), Decant computes and records a local Secure Hash Algorithm 256 (SHA-256) digest of the downloaded bytes instead.
- **Out of scope:** Composer 1 (including Composer 1 provider paths), development branch metadata (`p2/<vendor>/<package>~dev.json`), private Composer repositories that require upstream credentials, VCS and `path` repositories, pre-existing `composer.lock` files whose `dist.url` values point upstream, and direct `composer.lock` upload in **Check a file** (upload a CycloneDX JSON SBOM containing `pkg:composer` package URLs instead).

### What happens when advisory data is missing?

Decant defaults to fail-open mode: when advisory or scan data is incomplete, Decant serves any version that is not already blocked and records the coverage gap. If you switch to fail-closed mode, Decant refuses the download until complete data is available. Under either mode, any block Decant already knows about still applies even when data is incomplete. See [Missing findings](architecture.md#missing-findings).

### Does report-only mode block anything?

No policy decision blocks a download in report-only mode. Putting a repository into report-only mode tells Decant to log what enforcement would have done without stopping the request—including hard blocks (blocks that allow rules cannot normally override). While report-only is enabled on a repository, Decant serves malware and versions matched by hard-block rules and only logs the block, and all-versions block rules do not stop package names from being sent upstream (see [Reserve internal package names](hardening.md#reserve-internal-package-names)). Request failures unrelated to policy—specifically authentication, integrity, and audit failures—still stop the download. See [Settings](desktop-guide.md#settings).

### Does Decant scan container images?

Yes, using Trivy, a container vulnerability scanner. How you set it up depends on how you run Decant:

- **Linux container:** Trivy is included in the container image, but you provision its vulnerability database separately. See [Provision Trivy for image scanning](registry.md#provision-trivy-for-image-scanning).
- **Decant Desktop:** Trivy and its vulnerability database are optional and not bundled on any desktop platform. Without them, image scans remain pending, and Decant's default fail-open mode lets those pulls succeed. For setup steps on each desktop platform, see the Docker Hub guides for [macOS](desktop.md#docker-hub), [Linux](desktop-linux.md#docker-hub), and [Windows](desktop-windows.md#docker-hub).

## Comparisons and licensing

### How is Decant different from a cooldown proxy?

A cooldown proxy delays newly published package versions for a fixed number of days on the assumption that malicious releases are often spotted and pulled down quickly. Decant instead decides from known advisories, malware findings, and your policy rules. Because the two cover different risk windows, you can pair a package manager's release-age setting with Decant.

### How is Decant different from a commercial package firewall?

You host and run Decant yourself, either through Decant Desktop or as a single-host container. Its enforcement combines your policy rules with public findings from OSV and the Trivy vulnerability database. The web console also displays a watchlist from the Cybersecurity and Infrastructure Security Agency (CISA) Known Exploited Vulnerabilities catalog, which is for visibility only and does not affect enforcement. Commercial package firewalls differ in how they are hosted, what detection feeds they use, and what support they provide, so weigh them against your own requirements.

### Is Decant free?

Yes. Decant is licensed under the GNU Affero General Public License, version 3 or later (`AGPL-3.0-or-later`). See [LICENSE](https://github.com/OttawaCloudConsulting/decant-server/blob/main/LICENSE).
