---
icon: decant/shield
---

# Why Decant

Decant is a self-hosted package gateway. It sits between package clients and their upstream registries, caches artifacts, applies policy for the requesting consumer and records the decision.

## What it checks

When a client asks for a package, Decant identifies the consumer and repository, combines locally available findings with the current rules and exceptions, records an audit event, then serves or refuses the request. A cache hit saves an upstream transfer. It does not exempt a request from policy checks.

By default, Decant blocks malware before any rule or threshold, blocks findings at High or above and warns at Medium. Advisories without a severity rating trigger neither threshold unless you set **Unrated as**.

## What you can see

- A refused npm download names the package, the version, the reason and a request ID, though some clients do not show the ID. Blocked versions can also be left out of package metadata, so a client may report that no matching version exists. **Request lookup** shows the advisories behind a refusal and any fixed versions, and can find recent refusals without the ID.
- **Check a file** evaluates an npm `package-lock.json`, a pinned pip `requirements.txt` or a CycloneDX JSON SBOM without downloading packages.
- **Pulled packages** re-evaluates versions pulled in the last 30 days against current advisories, so a version that was clean when pulled shows up if a finding is published later.
- **Rules** can dry-run a proposed change against versions pulled in the last 30 days before it applies.

## A worked example

In the [desktop user guide](desktop-guide.md), an npm project pins `aws-cdk-lib` 2.232.1. Decant refuses it with `severity_high`. A check of the lockfile covers 423 versions and marks 10 as blocked: 2 critical and 8 high. Moving `aws-cdk-lib` to 2.260.0 and running `npm update` through Decant clears those 10, but a second check finds two other blocked versions, both bundled inside `aws-cdk-lib`. Moving to 2.279.0 clears them, and the check shows 0 critical and 0 high.

## Where it runs

- **Decant Desktop** runs a local gateway and web console in one app on macOS and Linux. A Windows installer is available from v0.23.0. See [Releases](https://github.com/OttawaCloudConsulting/decant-server/releases).
- **The Linux container** runs Decant as a shared service with user accounts, tokens and approval queues.

The server supports npm, PyPI, Maven, NuGet, OCI images and Helm charts. Decant Desktop proxies npm, PyPI, Maven Central, NuGet and Docker Hub.

## Coding agents

Decant Desktop includes two skills you can paste into a coding agent. One routes installs and pulls through Decant. The other reports known vulnerabilities in the project's dependencies and images, then fixes them at a level you choose.

## Licence

Decant is free software under AGPL-3.0-or-later. See [LICENSE](https://github.com/OttawaCloudConsulting/decant-server/blob/main/LICENSE).

## Limits to know before you rely on it

Read [How a package request works](architecture.md) and the [hardening guide](hardening.md). The [FAQ](faq.md) lists the limits people ask about most.
