---
icon: decant/guide
---

# Data sources, credit and your responsibilities

Decant is free software licensed under the GNU Affero General Public License, version 3 or any later version (`AGPL-3.0-or-later`).

When you run Decant—as a shared container service or through Decant Desktop—it reads external vulnerability data and caches packages from the upstream registries you configure. None of that vulnerability data is bundled in Decant's source code or container image. You download or supply it when you operate Decant, and it stays under its original terms.

This page explains which external data Decant uses, how Decant credits advisory sources, and what responsibilities rest with you as the operator. It is not legal advice.

## Advisory data sources

Decant reads vulnerability advisory data from three sources, and only these three:

| Source | How Decant gets it | Update schedule | Used for |
|---|---|---|---|
| Open Source Vulnerabilities (OSV) | Downloaded from `https://osv-vulnerabilities.storage.googleapis.com` by default (`osv.base_url`) | Every 10 minutes by default (`osv.poll_interval`) | npm, Python Package Index (PyPI), Maven, NuGet, Go module, RubyGems, Rust crate (Cargo), and PHP Composer policy checks and console views |
| United States Cybersecurity and Infrastructure Security Agency (CISA) Known Exploited Vulnerabilities (KEV) catalog | Fetched on demand from `https://raw.githubusercontent.com/cisagov/kev-data/develop/known_exploited_vulnerabilities.json` | Cached in memory for 1 hour; retries failures after 5 minutes | Console **Home** watchlist only (does not affect policy enforcement) |
| Trivy vulnerability database | Read from a local cache directory you provide; Decant does not download it | Managed by you | Container image vulnerability scans |

### Open Source Vulnerabilities (OSV)

Decant supports OSV exports for eight ecosystems—syncing only the ecosystems configured in your repositories: npm, PyPI, Maven, NuGet, Go (from the `Go` export directory at `https://osv-vulnerabilities.storage.googleapis.com/Go/`, using the 24-hour default `max_data_age` freshness limit), RubyGems (from the `RubyGems` export directory at `https://osv-vulnerabilities.storage.googleapis.com/RubyGems/`, which provides `all.zip` and `modified_id.csv`, using the 24-hour default `max_data_age` freshness limit), Rust crates (from the `crates.io` export directory at `https://osv-vulnerabilities.storage.googleapis.com/crates.io/`, using the 24-hour default `max_data_age` freshness limit), and PHP Composer (from the `Packagist` export directory at `https://osv-vulnerabilities.storage.googleapis.com/Packagist/`, using the 24-hour default `max_data_age` freshness limit). By default, Decant reads from `https://osv-vulnerabilities.storage.googleapis.com`: after an initial bulk load of `all.zip` for each configured ecosystem, it polls `modified_id.csv` every 10 minutes and fetches only changed records. On the server, you can change the base address with `osv.base_url` and the sync interval with `osv.poll_interval` (for example, `"10m"`). See [Harden a Decant deployment](hardening.md#use-https-for-all-upstreams-and-advisory-feeds) for HTTPS transport guidance.

Each OSV record keeps the terms of the upstream database named by its identifier prefix. OSV publishes the full list of upstream sources and their licences at [osv.dev data sources](https://google.github.io/osv.dev/data/). Decant recognizes these OSV prefixes, using Creative Commons Attribution 4.0 (`CC-BY-4.0`), Apache License, Version 2.0 (`Apache-2.0`), and Creative Commons Zero 1.0 (`CC0-1.0`) licences as recorded for each database:

| Prefix | Source database | Licence |
|---|---|---|
| `GHSA-` | [GitHub Advisory Database](https://github.com/advisories) | `CC-BY-4.0` |
| `GO-` | [Go Vulnerability Database](https://pkg.go.dev/vuln/) (maintained by the Go security team at [golang/vulndb](https://github.com/golang/vulndb)) | `CC-BY-4.0` |
| `RUSTSEC-` | [RustSec Advisory Database](https://github.com/rustsec/advisory-db) | `CC0-1.0`, or `CC-BY-4.0` for advisories imported from GitHub |
| `DRUPAL-` | [Drupal Advisory Database](https://github.com/DrupalSecurityTeam/drupal-advisory-database) | `MIT` |
| `MAL-` | [Open Source Security Foundation (OpenSSF) Malicious Packages](https://github.com/ossf/malicious-packages) | `Apache-2.0` |
| `PYSEC-` | [Python Packaging Authority (PyPA) Advisory Database](https://github.com/pypa/advisory-database) | `CC-BY-4.0` |
| `OSV-` | [OSS-Fuzz vulnerabilities](https://github.com/google/oss-fuzz-vulns) | `CC-BY-4.0` |
| `GRADLE-` | [Gradle Advisory Database](https://github.com/gradle/advisory-database) | `Apache-2.0` |
| `GSD-` | [Global Security Database](https://github.com/cloudsecurityalliance/gsd-database) | `CC0-1.0` |
| `EEF-` | [Erlang Ecosystem Foundation CNA](https://cna.erlef.org/) (Common Vulnerabilities and Exposures (CVE) Numbering Authority) | `CC-BY-4.0` |

In the OSV `Go` export (10,110 active records in the 2026-12-30 snapshot), records use three prefixes: `GHSA-` (which carries GitHub's `database_specific.severity` ratings), `GO-` (from the Go Vulnerability Database, which carries no GitHub severity rating, so `GO-` records without a matching `GHSA-` advisory are **Unrated** in Decant), and `MAL-` (classified as malware from OpenSSF Malicious Packages).

In the OSV `RubyGems` export (5,630 total records—5,560 active, 70 withdrawn, and 0 defective—in the 2026-12-30 snapshot, `Last-Modified: Wed, 30 Dec 2026 21:34:24 GMT`), records use the `GHSA-` (carrying GitHub's `database_specific.severity` ratings) and `MAL-` (classified as malware from OpenSSF Malicious Packages) prefixes recognized in Decant's OSV credit table. Any other prefix that might appear in OSV without an entry in that table is credited as `Unrecorded source` with `licence unknown` (the Ruby Advisory Database entry `ruby-advisory-db` in [`internal/findings/credit.go`](https://github.com/OttawaCloudConsulting/decant-server/blob/main/internal/findings/credit.go) applies to Trivy findings, not OSV prefixes).

In the OSV `crates.io` export (3,391 total records—3,261 active, 130 withdrawn, 0 defective—in the 2026-12-30 snapshot, `Last-Modified: Wed, 30 Dec 2026 20:50:22 GMT`), records use three prefixes: `GHSA-` (from the GitHub Advisory Database, with severity ratings), `RUSTSEC-` (from the RustSec Advisory Database; many `RUSTSEC-` records without a matching `GHSA-` advisory carry no GitHub severity rating and are classified as **Unrated** in Decant, so the default policy allows them unless `unrated_as` is configured), and `MAL-` (malicious packages from OpenSSF Malicious Packages, blocked in enforcing repositories while `malware` remains in `hard_block_classes`; report-only repositories still serve them while logging the would-be block).

In the OSV `Packagist` export checked on 2026-12-30, there were 7,671 total records: 7,509 active, 162 withdrawn, and 0 defective. Records use `GHSA-` (with GitHub severity ratings), `DRUPAL-` (such as `DRUPAL-CORE-` and `DRUPAL-CONTRIB-` from the Drupal Advisory Database, which carry no GitHub severity rating, so `DRUPAL-` records without a matching `GHSA-` advisory are **Unrated** in Decant), and `MAL-` (classified as malware from OpenSSF Malicious Packages). Under default policy, an unrated vulnerability outside hard-block classes triggers neither a warning nor a block on its own unless `unrated_as` is configured, while other rated findings or policy rules on the same version can still warn or block. Malware advisories (`MAL-`) are hard-blocked independently of severity in enforcing repositories while `malware` remains in `hard_block_classes`; report-only repositories still serve hard-blocked malware while logging the would-be block.

### CISA Known Exploited Vulnerabilities (KEV) catalog

When someone opens the **Home** watchlist in the web console, Decant fetches the public CISA KEV catalog on demand from `https://raw.githubusercontent.com/cisagov/kev-data/develop/known_exploited_vulnerabilities.json`. Decant caches the catalog in memory for 1 hour and retries failed fetches after 5 minutes. During an outage, Decant continues showing the last successful copy, labelled as stale, for up to 24 hours.

This feed is informational only: it does not affect policy enforcement, and your package names and pull history stay inside Decant.

The KEV catalog is published under `CC0-1.0` with CISA's [licence preamble](https://github.com/cisagov/kev-data/blob/develop/LICENSE): using the data does not grant permission to use the CISA logo or the United States Department of Homeland Security (DHS) seal, does not mean CISA or DHS endorses Decant, and external pages linked from the catalog keep their own terms.

### Trivy vulnerability database

For container image scans, Decant does not download the Trivy vulnerability database. Instead, it runs Trivy with `--skip-db-update` against a database cache directory that you provision and keep current—for example:

```sh
trivy image --cache-dir /var/lib/decant/trivy --download-db-only
```

See [Provision Trivy for image scanning](registry.md#provision-trivy-for-image-scanning) for how to set up and update the cache.

Each Trivy finding keeps the terms of the upstream data source that Trivy names for it. The list of Trivy sources Decant recognizes and their recorded licences lives in [`internal/findings/credit.go`](https://github.com/OttawaCloudConsulting/decant-server/blob/main/internal/findings/credit.go). Terms vary across feeds: several sources have no stated licence, `alpine` (Alpine Secdb) is under Creative Commons Attribution-ShareAlike 4.0 (`CC-BY-SA-4.0`), and some sources (`minimos`, `wolfi`, and `chainguard`) use Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 (`CC-BY-NC-ND-4.0`), with `wolfi` and `chainguard` also naming the Chainguard License for Commercial Scanners. Review the terms of every feed contained in your Trivy database before using it.

### Other network connections

In addition to advisory feeds, Decant contacts the upstream package and container registries you configure (or the nine public registries in Decant Desktop: Docker Hub, npm, PyPI, Maven Central, NuGet, Go modules, RubyGems, crates.io, and Packagist) to fetch requested artifacts and metadata.

For Go modules, Decant fetches version lists, `.info`, `.mod`, `.zip`, and `@latest` responses from the configured module proxy: Decant Desktop defaults to `https://proxy.golang.org/`, whereas Decant Server has no built-in repository defaults and requires an explicit `repositories[].upstream` address. `proxy.golang.org` is the Go module mirror provided by the Go team and run by Google; module authors publish modules by tagging their own source repositories. For large `.zip` archives, the proxy may redirect to signed addresses under `https://storage.googleapis.com/proxy-golang-org-prod/`. Decant follows at most one HTTPS redirect to that address prefix without forwarding request headers, and redacts query parameters from logs and errors. No other redirect target is allowed or configurable, so an alternate module proxy that redirects `.zip` downloads elsewhere is unsupported and those downloads fail with Hypertext Transfer Protocol (HTTP) `502`. Module checksums come from `https://sum.golang.org`, which the `go` command contacts directly because Decant answers `/sumdb/` requests with HTTP `404`.

For RubyGems, Decant fetches Compact Index endpoints (`/versions`, `/names`, and `/info/<gem>`), legacy Marshal index endpoints (`/specs.4.8.gz`, `/latest_specs.4.8.gz`, `/prerelease_specs.4.8.gz`, and `/quick/Marshal.4.8/<file>.gemspec.rz`), and gem archives (`/gems/<name>-<version>[-<platform>].gem`) from the configured RubyGems upstream: Decant Desktop defaults to `https://rubygems.org/` (repository ID `rubygems`, ecosystem `rubygems`), whereas Decant Server has no built-in repository defaults and requires an explicit `repositories[].upstream` address.

For Rust crates, Decant fetches `config.json` and per-crate sparse index files from the configured Cargo sparse registry, and `.crate` tarballs either from beneath that upstream or from a configured artifact origin. Decant Desktop defaults to `https://index.crates.io/` for the Cargo sparse index (`config.json` and crate index files) and `https://static.crates.io/crates/` (`artifact_origins`) for `.crate` tarballs. Decant Server has no built-in repository defaults and requires an explicit `repositories[].upstream` URL; `repositories[].artifact_origins` is only needed when `.crate` archives are served from outside the configured `upstream` URL prefix (such as `https://static.crates.io/crates/` when `upstream` is `https://index.crates.io/`), because Decant accepts artifact URLs beneath the configured `upstream` without an extra mapping.

For PHP Composer, Decant fetches `packages.json`, Composer 2 package metadata (`p2/<vendor>/<package>.json`), and distribution archives from the configured upstream and archive hosts. Decant Desktop configures repository `id: "composer"` (`ecosystem: "composer"`) with `https://repo.packagist.org/` as `upstream` and `artifact_origins` set to `{"https://codeload.github.com/": "https://codeload.github.com/"}`. Decant Server has no built-in repository defaults and requires an explicit `repositories[].upstream` address, plus `repositories[].artifact_origins` for separate archive hosts such as `https://codeload.github.com/` (Decant maps `https://api.github.com/repos/<owner>/<repo>/zipball/<ref>` and `.../tarball/<ref>` archive URLs to `https://codeload.github.com/`).

Decant Desktop also contacts GitHub for app updates—checking for and downloading updates on macOS and Linux, and checking for updates on Windows (where you upgrade manually with the installer). See [Storage and data sources](desktop.md#storage-and-data-sources) for macOS, [Local access and data sources](desktop-linux.md#local-access-and-data-sources) for Linux, and [Local access and data sources](desktop-windows.md#local-access-and-data-sources) for Windows.

## How Decant credits advisory sources

Decant stores only a few fields from each advisory record, such as its identifier, summary, and severity. Whenever Decant displays an OSV record or a Trivy finding—in the web console, in Application Programming Interface (API) and policy decision JSON, and in the `npm audit` response—it includes a credit naming the source, its URL, its licence, and the fact that the record is a modified excerpt:

```text
<source name> (<source URL>) via <OSV or Trivy>, <licence>, shown as a modified excerpt
```

For example, a record from the PyPA Advisory Database appears as:

```text
PyPA Advisory Database (https://github.com/pypa/advisory-database) via OSV, CC-BY-4.0, shown as a modified excerpt
```

If an advisory comes from an OSV prefix or Trivy source not listed in Decant's credit table, Decant marks the licence as unknown—showing `Unrecorded source (https://osv.dev/) via OSV, licence unknown, shown as a modified excerpt` for an unrecognized OSV prefix, or the source name and URL reported by Trivy (falling back to `Unrecorded source`) with `licence unknown` for an unrecognized Trivy source.

In `npm audit` responses, Decant also appends `(source: <credit>)` to each advisory title so the credit appears in `npm audit`'s plain-text report, which shows only the title and URL rather than the separate `source` field.

The web console also displays links to project and licence information:

- The server sign-in page links to OSV, the National Vulnerability Database (NVD), CVE, Decant's source code, and the `AGPL-3.0`, `MIT`, `Apache-2.0`, and `CC-BY-4.0` licences.
- Signed-in console pages (and Decant Desktop) include a footer with the copyright notice, a no-warranty statement, and links to Decant's source code, the `AGPL-3.0` licence, third-party notices (`THIRD_PARTY_NOTICES.md`), and the `CC-BY-4.0` licence. Decant Desktop also includes a link to the user guide.

### Keeping credits intact

If you copy, export, or republish advisory text from Decant—for example, when sharing reports, filing tickets, or feeding findings into another tool—keep the source name, source URL, licence, and modified-excerpt notice with the excerpt so attribution stays intact.

## Cached packages and redistribution

Packages, container images, and Helm charts that Decant caches and serves keep their own licences. Decant does not alter or relicense them.

When you run Decant and serve cached artifacts to other people, teams, or build machines, **you**—not the Decant project—are the party redistributing those packages. Before serving cached packages to other consumers, check the upstream registry terms and permissions for every registry you configure (such as npm, PyPI, Maven Central, NuGet, the Go module mirror at `proxy.golang.org`, RubyGems, crates.io, Packagist and its configured archive origins, Docker Hub, or private registries) as well as the licences of the packages themselves.

## Trademarks and non-affiliation

Trivy, npm, PyPI, Maven, NuGet, Go, Ruby, RubyGems, Bundler, Rust, Cargo, crates.io, PHP, Composer, Packagist, Docker, Helm, and other product and service names mentioned in Decant and in this documentation are the trademarks of their respective owners. They are used only to identify compatible software and services. Their owners do not sponsor, affiliate with, or endorse Decant or this documentation.

## Full notices and licence files

- **Repository notices:** [`THIRD_PARTY_NOTICES.md`](https://github.com/OttawaCloudConsulting/decant-server/blob/main/THIRD_PARTY_NOTICES.md) lists all third-party source code, libraries, test data, and notices included in the repository and container image, along with where to obtain upstream source code.
- **Container image licences:** The Linux container image carries the `AGPL-3.0-or-later` licence and the licence and notice files for everything shipped in the image under `/usr/share/licenses/`. See [Run the Decant image](container.md#run-the-decant-image) for details.
