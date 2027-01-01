---
icon: decant/pulse
---

# How a package request works

A single Decant service exposes a gateway for package clients and a management Application Programming Interface (API) for the web console. The gateway serves npm, Python Package Index (PyPI), Maven, NuGet, Go modules, Ruby gems, Rust crates (Cargo), PHP packages (Composer 2), Open Container Initiative (OCI) images, and Helm charts. The management API controls access, rules, and exceptions.

## Supported ecosystems and limits

Decant Server requires you to declare each repository in `config.json`; Decant Desktop preconfigures the default public upstreams shown below.

| Ecosystem | Identifier | Decant Desktop default upstream | Vulnerability feed | Software Bill of Materials (SBOM) Package Uniform Resource Locator (PURL) |
| --- | --- | --- | --- | --- |
| npm | `npm` | `https://registry.npmjs.org/` | Open Source Vulnerabilities (OSV) `npm` | `pkg:npm` |
| PyPI | `pypi` | `https://pypi.org/` | OSV `PyPI` | `pkg:pypi` |
| Maven | `maven` | `https://repo.maven.apache.org/maven2/` | OSV `Maven` | `pkg:maven` |
| NuGet | `nuget` | `https://api.nuget.org/` | OSV `NuGet` | `pkg:nuget` |
| Go modules | `go` | `https://proxy.golang.org/` | OSV `Go` | `pkg:golang` |
| Ruby gems | `rubygems` | `https://rubygems.org/` | OSV `RubyGems` | `pkg:gem` |
| Rust crates (Cargo) | `cargo` | `https://index.crates.io/` (artifact origin `https://static.crates.io/crates/`) | OSV `crates.io` | `pkg:cargo` |
| PHP packages (Composer 2) | `composer` | `https://repo.packagist.org/` (with `artifact_origins` allowing `https://codeload.github.com/`) | OSV `Packagist` | `pkg:composer` |
| OCI images | `oci` | `https://registry-1.docker.io` | Trivy vulnerability database | — |
| Helm charts | `helm` | Configured per repository on Decant Server | Referenced OCI image scans (Trivy) | — |

Go modules support (`go`) has five current limits:

- **No private upstreams needing credentials:** Decant does not send authentication credentials to upstream Go module proxies.
- **No `.zip` redirects outside Google's storage bucket:** Decant follows a single HTTPS redirect for a module `.zip`, and only to `https://storage.googleapis.com/proxy-golang-org-prod/`, the bucket used by `proxy.golang.org`. This address is not configurable. Alternate module proxies that serve `.zip` files directly are unaffected, but one that redirects `.zip` downloads to any other origin is unsupported, and those downloads fail with Hypertext Transfer Protocol (HTTP) `502`.
- **No checksum database (`sumdb`) proxying:** Requests under `/sumdb/` return HTTP `404` so the `go` command verifies module checksums directly against `sum.golang.org`.
- **No `stdlib` or `toolchain` advisory matching:** `golang.org/toolchain` is served like any other Go module and is not matched against OSV `stdlib` or `toolchain` entries.
- **No `go.sum` upload format:** **Check a file** (the console tool that checks an uploaded lockfile or SBOM) does not parse `go.sum` directly; generate and upload a CycloneDX JavaScript Object Notation (JSON) SBOM containing `pkg:golang` PURLs instead.

Ruby gems support (`rubygems`) has five current limits:

- **No private upstreams needing credentials:** Decant does not send authentication credentials to upstream gem servers.
- **Compact Index filtering with legacy index pass-through:** Decant filters versions per policy on Compact Index metadata (`/info/<gem>`) and enforces policy with Secure Hash Algorithm 256-bit (SHA-256) verification on `/gems/<file>.gem`. Compact Index `/versions` and `/names` and legacy Marshal index endpoints (`/specs.4.8.gz`, `/latest_specs.4.8.gz`, `/prerelease_specs.4.8.gz`, and `/quick/Marshal.4.8/<file>.gemspec.rz`) are streamed pass-through without per-version metadata filtering, except that `/quick/Marshal.4.8/<file>.gemspec.rz` is refused before contacting upstream when an enforced rule blocks every version of that gem (see [Reserve internal package names](hardening.md#reserve-internal-package-names)). Otherwise, policy applies when a client downloads `/gems/<file>.gem`. Unsupported endpoints, including the retired `/api/v1/dependencies` API and gem publishing endpoints, are rejected.
- **Public `rubygems.org` sources only:** Advisory matching covers public RubyGems packages. Gems sourced from `git:`, `path:`, or other unproxied `source` blocks in a `Gemfile` bypass Decant.
- **Base-version evaluation for platform gems:** Platform-qualified gems (such as `1.0.0-x86_64-linux`) are evaluated under their base version (`1.0.0`), so a finding or rule on a base version applies to every platform variant of that version.
- **No `Gemfile.lock` upload format:** **Check a file** does not parse `Gemfile.lock` directly; upload a CycloneDX JSON SBOM containing `pkg:gem` PURLs or check explicit version lists instead.

Rust crates support (`cargo`) has four current limits:

- **Sparse index protocol only:** Decant serves the Cargo sparse index protocol (`sparse+https://…`). It does not serve the legacy Git crates.io index.
- **No private upstreams needing credentials:** Decant does not send authentication credentials to upstream private Cargo registries.
- **`crates.io` advisory matching only:** Decant matches advisories against the OSV `crates.io` feed. Git dependencies, path dependencies, and other configured Cargo registries bypass Decant and are not checked against `crates.io` advisories.
- **No `Cargo.lock` upload format:** **Check a file** does not parse `Cargo.lock` directly; generate and upload a CycloneDX JSON SBOM containing `pkg:cargo` PURLs, or check an explicit package version list instead.

PHP packages support (`composer`) is tested with both Composer 2.11+ and Composer 2.2 Long-Term Support (LTS) and has five current limits:

- **Composer 2 `p2` protocol only:** Composer 1 provider endpoints and branch development metadata (`p2/<vendor>/<package>~dev.json`) are unsupported and return HTTP `404`.
- **Archive downloads routed through Decant:** Decant strips `source` (Version Control System (VCS) clone references) and `dist.mirrors` from `p2` metadata and rewrites `dist.url` so Composer fetches archives through Decant. GitHub API archive URLs (`https://api.github.com/repos/<owner>/<repo>/zipball/<ref>` and `tarball/<ref>`) are mapped to `https://codeload.github.com/` (`legacy.zip` and `legacy.tar.gz`) so Decant can fetch archives directly from `codeload.github.com`.
- **No upstream credentials for private repositories:** Decant does not send authentication credentials to private upstream Composer repositories.
- **Existing `composer.lock` files embed upstream URLs:** A pre-existing `composer.lock` records upstream archive URLs directly, so `composer install` bypasses Decant until the lockfile is regenerated or updated through Decant.
- **No `composer.lock` upload format:** **Check a file** in the console accepts only `package-lock.json`, `requirements.txt`, and CycloneDX JSON SBOM uploads, so it does not parse `composer.lock` directly. Upload a CycloneDX JSON SBOM containing `pkg:composer` PURLs, or send an explicit `versions` list to Decant Server's `POST /api/v1/check` API (or Decant Desktop's local `POST /-/decant/v1/check` API).

## From request to response

1. The gateway identifies the consumer and repository. It checks access before serving data.
2. The ecosystem adapter interprets the client request and identifies the package, version or digest.
3. Decant combines locally available findings with the current rules and exceptions. The decision can differ for two consumers requesting the same cached bytes.
4. The gateway applies the decision, records the audit event and serves or refuses the request. Report-only mode records what enforcement would have done.

When an enforced rule blocks every version of a package name for that caller, Decant refuses and audits the request by name alone before reading from the upstream registry or its metadata cache, except in indexed Helm repositories (see [Reserve internal package names](hardening.md#reserve-internal-package-names)).

A cache hit saves an upstream transfer. It does not exempt a request from policy checks.

## Missing findings

Background work synchronizes advisory data and scans images. A request can arrive while a scan is pending or after a feed has gone stale. Check the configured failure mode for each ecosystem. A fail-open policy can permit a pull with incomplete data. A fail-closed policy can interrupt installs until data recovers. Monitor [data freshness](alerts.md) and test both outcomes before cutover.

## State and recovery

SQLite holds configuration state, policy, findings and audit records. A separate blob store holds content. Back up the stopped instance and restore both stores together using the [recovery procedure](recovery.md). An audit export cannot replace a backup.

## Measured overhead

The table below tracks measured proxy overhead per ecosystem so operators can estimate added latency and total install time. Each figure was measured on an Advanced Micro Devices (AMD) Ryzen 7 7840HS host running Linux `x86_64` (Linux 7.0.0 for Ruby gems, Rust crates, and PHP packages) with Go 1.27.5 across 10 samples per workload, using an offline recorded upstream. Client replay runs used a pinned `2026-12-30` OSV export, while warm-cache metadata added-latency benchmarks used synthetic empty and 50-range-advisory OSV fixtures. Added latency compares warm-cache responses from Decant against a fast local static upstream at the median (`p50`) and 95th percentile (`p95`).

| Ecosystem | Workload | Date | Version | Added latency | Client run time |
| --- | --- | --- | --- | --- | --- |
| `go` (Go modules) | Warm metadata (`github.com/aws/aws-sdk-go` `/@v/list`, 1,865 versions / 16 KB, and `/@latest`, with 0 findings and with 50 matching ranges); cold client run (`go mod download` on `scripts/slice-e2e/lockfiles/go-load/`, 109 distinct `.zip` files, ~`95 MiB` / `94.88 MiB`, `99,487,698` bytes total) | `2026-12-30` | Decant Server built from the optimization in commit [`e5f2221`](https://github.com/OttawaCloudConsulting/decant-server/pull/44) (Decant Desktop on Linux measured with the same implementation) | `github.com/aws/aws-sdk-go` `/@v/list`: `99.1 µs` `p50` (`372 µs` `p95`) with no findings and `102.4 µs` `p50` (`370 µs` `p95`) with 50 ranges; `/@latest`: `106.4 µs` `p50` (`353 µs` `p95`) with no findings and `105.6 µs` `p50` (`412 µs` `p95`) with 50 ranges; small module `rsc.io/quote`: `66.1–78.8 µs` `p50` (`103–138 µs` `p95`) | `1.556 s` through Decant Server vs `1.463 s` direct (`+93 ms` / `+6.4%` across 109 `.zip` files); `1.538 s` through Decant Desktop on Linux |
| `rubygems` (Ruby gems) | Warm metadata (`/info/rexml` and `/info/aws-sdk-ec2`, with 0 findings and with 50 matching ranges); cold client run (`bundle cache --no-install` offline replay of `scripts/slice-e2e/lockfiles/ruby-load/`, measuring dependency resolution and gem fetching without native extension compilation or installation: `129` lockfile artifacts totaling `78,466,560` bytes across 111 unique gem names out of `130` recorded `.gem` files totaling `78,893,056` bytes, including `bundler-4.1.4.gem`, across `489` total recorded files totaling `107.17 MiB` / `112,376,317` bytes) | `2026-12-30` | Decant Server built from the optimization in commit [`45a8412`](https://github.com/OttawaCloudConsulting/decant-server/pull/45), before it was rebased and hardened in `d08c996` (Decant Desktop on Linux measured with the same implementation) | `/info/rexml`: `49.6 µs` `p50` (`85.1 µs` `p95`) with no findings and `56.6 µs` `p50` (`81.7 µs` `p95`) with 50 ranges; `/info/aws-sdk-ec2`: `62.1 µs` `p50` (`154.1 µs` `p95`) with no findings and `65.0 µs` `p50` (`133.2 µs` `p95`) with 50 ranges | `2.797 s` through Decant Server vs `3.210 s` direct replay; `2.822 s` through Decant Desktop on Linux |
| `cargo` (Rust crates) | Warm sparse-index metadata (`itoa`, 38 versions / `9,919` bytes, and `aws-sdk-ec2`, 358 versions / `1,546,363` bytes, with 0 advisories and with 50 matching range advisories); cold client run (offline replay of `scripts/slice-e2e/lockfiles/cargo-load`, 320 `crates.io` packages in `Cargo.lock`, `312` recorded index files totaling `25.11 MiB` / `26,326,245` bytes and `268` `.crate` artifacts totaling `34,391,364` bytes) | `2026-12-30` | Decant Server built from the optimization in commit [`3119f1d`](https://github.com/OttawaCloudConsulting/decant-server/pull/48), hardened in `9828b4e` before it was rebased (Decant Desktop on Linux measured with the same implementation) | `itoa`: `56.9 µs` `p50` (`108.1 µs` `p95`) with no advisories and `62.1 µs` `p50` (`110.3 µs` `p95`) with 50 range advisories; `aws-sdk-ec2`: `145.8 µs` `p50` with no advisories and `113.5 µs` `p50` with 50 range advisories | `968.7 ms` through Decant Server vs `931.1 ms` direct (`+37.6 ms` / `+4.0%`); `983.3 ms` through Decant Desktop on Linux |
| `composer` (PHP packages) | Warm `p2` metadata (`psr/log` and `aws/aws-sdk-php` with no advisories and with 50 range advisories); cold client run (offline replay of `scripts/slice-e2e/lockfiles/composer-load`, 107 pinned Laravel packages, `232` recorded files totaling `25.07 MiB` / `26,289,596` bytes, including `107` package archives totaling `13,474,848` bytes, using the pinned 2026-12-30 OSV `Packagist` export served by `scripts/osv-mirror`) | `2026-12-30` | Decant Server built from the optimization in commit [`9d4dc39`](https://github.com/OttawaCloudConsulting/decant-server/pull/47), hardened in `f61c9ec` before it was rebased (Decant Desktop on Linux measured with the same implementation) | `psr/log` `p2`: `63.1 µs` `p50` (`106.5 µs` `p95`) with no advisories and `66.7 µs` `p50` (`116.8 µs` `p95`) with 50 range advisories; `aws/aws-sdk-php` `p2`: `85.9 µs` `p50` with no advisories and `57.0 µs` `p50` with 50 range advisories | `811.1 ms` through Decant Server vs `751.8 ms` direct (`+59.3 ms` / `+7.9%`); `812.0 ms` through Decant Desktop on Linux |
