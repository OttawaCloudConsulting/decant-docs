---
icon: decant/guide
---

# FAQ and comparisons

Short answers about what Decant does and does not do.

## Does Decant hold back newly published versions?

No. Decant has no release-age or cooldown policy. It decides from known findings, your rules and severity thresholds. Package managers such as npm, pnpm and uv offer their own minimum release age settings, which you can use alongside Decant.

## Does Decant block every route to a package?

No. Decant's npm adapter leaves the dependency fields in package metadata unchanged. If an allowed npm package declares a direct URL or Git dependency, the npm client fetches it from the external host without a Decant policy check. Block direct outbound access from build hosts and developer machines where enforcement is required, and allow package traffic only through Decant. See [Block direct egress](hardening.md#block-direct-egress-to-prevent-npm-url-and-git-dependency-bypasses).

Bundled npm dependencies ship inside another package's tarball, so Decant cannot refuse them at install time. **Check a file** still reports them.

## What happens when advisory data is missing?

The default failure mode is fail-open. If nothing already blocks the version, Decant serves it and records the gap. Fail-closed refuses it instead. Known blocks still apply when data is incomplete. See [Missing findings](architecture.md#missing-findings).

## Does report-only mode block anything?

No policy decision blocks a download. Report-only records decisions without applying them, hard blocks included. While a repository is report-only, Decant serves malware and versions blocked by hard-block rules and only records the block. Authentication, integrity and audit failures still stop a request. See [Settings](desktop-guide.md#settings).

## Does Decant scan container images?

Yes, with Trivy. The Linux container includes Trivy, but you provision its database separately. See [Provision Trivy for image scanning](registry.md#provision-trivy-for-image-scanning). On Decant Desktop, Trivy and its database are optional and not bundled. Without them, image scans stay pending, and the default failure mode lets those pulls succeed. See Decant for [macOS](desktop.md#docker-hub) or [Linux](desktop-linux.md#docker-hub).

## How is Decant different from a cooldown proxy?

A cooldown proxy holds back versions published within a set number of days, on the basis that malicious releases are often found and removed quickly. Decant decides from known advisories, malware findings and your rules. The two approaches address different windows, and a package manager cooldown can run alongside Decant.

## How is Decant different from a commercial package firewall?

You run Decant yourself, as a desktop app or a single-host container. Its policy decisions combine your rules with public data from OSV and the Trivy database. The console also shows a watchlist from the CISA Known Exploited Vulnerabilities catalog, which does not affect enforcement. Commercial products differ in hosting, detection data and support. Compare them against your own requirements.

## Is Decant free?

Yes. Decant is licensed under AGPL-3.0-or-later. See [LICENSE](https://github.com/OttawaCloudConsulting/decant-server/blob/main/LICENSE).
