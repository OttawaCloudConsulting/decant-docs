---
icon: decant/shield
---

# Why Decant

Decant is a self-hosted package gateway. It sits between package managers or container clients and their upstream registries, caches downloaded artifacts, enforces policy for the requesting consumer, and records every decision.

## How Decant evaluates requests

Every policy-evaluated request—artifact downloads and filtered package metadata—follows the same path:

1. Decant identifies the requesting consumer and the target repository.
2. It combines locally available vulnerability and malware findings with your current rules and exceptions.
3. It writes an audit event recording the decision, then serves or refuses the request.

Auxiliary requests—such as Go `.info` and `.mod` files, Cargo `config.json`, and RubyGems `/versions`, `/names`, and legacy Marshal indexes—normally bypass version filtering and do not write decision audit events. When an enforced rule blocks every version of a package name, however, Decant refuses requests for that name (including Go `.info` and `.mod` files and RubyGems legacy gemspec files) before contacting the upstream registry and records an audit event; see [Reserve internal package names](hardening.md#reserve-internal-package-names).

A cache hit saves an upstream transfer, but it never bypasses policy checks. Cached artifacts are still evaluated against current findings and rules on every request.

By default, Decant applies three baseline checks:

- **Malware** is blocked before any custom rule or severity threshold runs.
- **High and Critical findings** (anything rated High or above) are blocked.
- **Medium findings** produce a warning while still allowing the download.

Advisories without a severity rating—including Go Vulnerability Database (`GO-`) records in the Open Source Vulnerabilities (OSV) `Go` export many RustSec Advisory Database (`RUSTSEC-`) records in the OSV `crates.io` export, and Drupal Advisory Database (`DRUPAL-CORE-` and `DRUPAL-CONTRIB-`) records in the OSV `Packagist` export that have no matching GitHub Security Advisory (`GHSA-`) record—carry no Common Vulnerability Scoring System (CVSS) rating and are classified as **Unrated**. Under the default policy, an unrated finding on its own triggers neither the warning nor the block threshold unless you map unrated findings to a level with the **Unrated as** setting, while other rated findings or policy rules on the same version can still warn or block.

## What you can inspect

Decant exposes both the reason for a refusal and the broader state of your dependencies across four console tools and error outputs:

- **Refusal messages and Request lookup:** A refused npm download, Go module `.zip` download (or Go `/@latest` request when every version is withheld), RubyGems `.gem` download, Rust `.crate` download, or Composer archive download returns a Hypertext Transfer Protocol (HTTP) `403` response (`text/plain` for Go modules, Ruby gems, and Rust crates, and `application/json` for Composer) naming the package, module, gem, or crate, the version, the refusal reason, and a request identifier (ID), although some clients do not display the ID. Decant can also omit blocked versions from package metadata, which causes a client to pick another version or report that no matching version exists. For example, an unconditional `GET` to a RubyGems Compact Index `/info/<gem>` endpoint returns HTTP `200` with withheld versions removed; when the client sends a matching `If-None-Match` Entity Tag (ETag), Decant returns HTTP `304` with no body, even if `Range` is also sent. The Cargo sparse index and Composer 2 `p2` metadata omit withheld versions the same way, in an HTTP `200` response. When an enforced rule blocks every version of a package name, Decant instead refuses metadata requests before contacting upstream—returning HTTP `404` (or HTTP `403` for Go modules) with the reason and request ID—see [Reserve internal package names](hardening.md#reserve-internal-package-names). In the web console, **Request lookup** shows the advisories behind a refusal along with any fixed versions, and can locate recent refusals even when you do not have the ID.
- **Check a file:** Evaluate an npm `package-lock.json`, a pinned pip `requirements.txt`, or a CycloneDX JavaScript Object Notation (JSON) Software Bill of Materials (SBOM)—including Go modules (`pkg:golang` package URLs), Ruby gems (`pkg:gem` package URLs), Rust crates (`pkg:cargo` package URLs), and PHP Composer packages (`pkg:composer` package URLs)—without downloading any packages. (`go.sum`, `Gemfile.lock`, `Cargo.lock`, and `composer.lock` are not direct upload formats.)
- **Pulled packages:** Re-evaluates versions pulled over the last 30 days against current advisories, so a package that was clean when installed still appears if a finding is published later.
- **Rules:** Lets you dry-run a proposed policy change against versions seen in the preceding 30 days—including refused versions that were never served—before putting it into effect.

## A worked example

The [Decant Desktop user guide](desktop-guide.md) walks through an npm project that pins `aws-cdk-lib` `2.232.1`:

1. Decant refuses `aws-cdk-lib` `2.232.1` with `severity_high`, indicating a finding at or above the High block threshold.
2. Checking the project's lockfile evaluates `423` versions and marks `10` as blocked: `2` critical and `8` high.
3. Moving `aws-cdk-lib` to `2.260.0` and running `npm update` through Decant clears those `10` blocked versions.
4. A second lockfile check finds two other blocked versions, both bundled inside `aws-cdk-lib`.
5. Moving `aws-cdk-lib` to `2.279.0` clears those bundled versions as well, leaving `0` critical and `0` high findings.

## Where it runs

You can run Decant locally on a single machine or deploy it as a shared service.

### Decant Desktop

Decant Desktop combines a local gateway and web console in one application for macOS, Linux, and Windows:

- [Decant for macOS](desktop.md)
- [Decant for Linux](desktop-linux.md)
- [Decant for Windows](desktop-windows.md)

Downloads for all three platforms—including signed Windows installers available since `decant-server` release `v0.23.0`, which introduced the Windows desktop installer—are published on [GitHub Releases](https://github.com/OttawaCloudConsulting/decant-server/releases).

Decant Desktop proxies nine public sources: npm, the Python Package Index (PyPI), Maven Central, NuGet, the Go module proxy (`proxy.golang.org`), RubyGems (`rubygems.org`), crates.io (`index.crates.io`), Packagist (`repo.packagist.org`), and Docker Hub.

### Linux container

The Linux container runs Decant as a shared service with user accounts, tokens, and approval queues.

The server supports ten ecosystems: npm, PyPI, Maven, NuGet, Go modules, RubyGems, Rust crates (Cargo), PHP Composer, Open Container Initiative (OCI) images, and Helm charts.

## Coding agent skills

Decant Desktop includes two built-in skills—self-contained sets of written instructions you can paste into a coding agent:

- One routes package installs and container image pulls through Decant.
- The other reports known vulnerabilities in the project's dependencies and images, then fixes them at a level you choose.

## Licence

Decant is free software under the GNU Affero General Public License, version 3.0 or later (`AGPL-3.0-or-later`). See [LICENSE](https://github.com/OttawaCloudConsulting/decant-server/blob/main/LICENSE).

## Limits to know before you rely on it

Before relying on Decant for daily installs or shared builds, read:

- [How a package request works](architecture.md) for the request lifecycle and how Decant behaves when advisory or scan data is missing.
- The [hardening guide](hardening.md) for production deployment controls.
- The [Frequently Asked Questions (FAQ)](faq.md) for the limits and comparisons people ask about most.
