---
icon: decant/guide
---

# FAQ and comparisons

Short answers about what Decant does and does not do. Some answers link to the guide that covers them.

## Does Decant hold back newly published versions?

No. Decant has no release-age or cooldown policy. It decides from known findings, your rules and severity thresholds. Package managers such as npm, pnpm and uv offer their own minimum release age settings, which you can use alongside Decant.

## Does Decant block every route to a package?

No. The npm adapter rewrites only tarball URLs in package metadata. If an allowed npm package declares a direct URL or Git dependency, the npm client fetches it from the external host without a Decant policy check. Block direct outbound access from build hosts and developer machines where enforcement is required, and allow package traffic only through Decant. See the [hardening guide](hardening.md).

Bundled npm dependencies ship inside another package's tarball, so Decant cannot refuse them at install time. **Check a file** still reports them.

## What happens when advisory data is missing?

The default failure mode is fail-open. If nothing already blocks the version, Decant serves it and records the gap. Fail-closed refuses it instead. Known blocks still apply when data is incomplete. See [How a package request works](architecture.md).

## Does report-only mode block anything?

No. Report-only records decisions without applying them, hard blocks included. While a repository is report-only, Decant serves malware and versions blocked by hard-block rules and only records the block.

## Does Decant scan container images?

Yes, with Trivy. On Decant Desktop, Trivy and its database are optional and not bundled. Without them, image scans stay pending, and the default failure mode lets those pulls succeed. See [Decant for macOS](desktop.md#docker-hub).

## How is Decant different from a cooldown proxy?

A cooldown proxy holds back versions published within a set number of days, on the basis that malicious releases are often found and removed quickly. Decant decides from known advisories, malware findings and your rules. The two approaches address different windows, and a package manager cooldown can run alongside Decant.

## How is Decant different from a commercial package firewall?

Decant is free software under the GNU AGPL 3.0 or later, and you run it yourself, as a desktop app or a single-host container. It uses public data from OSV, the Trivy database and the CISA Known Exploited Vulnerabilities catalog. Commercial products differ in hosting, detection data and support. Compare them against your own requirements.

## Is Decant free?

Yes. Decant is licensed under AGPL-3.0-or-later. See [LICENSE](https://github.com/OttawaCloudConsulting/decant-server/blob/main/LICENSE).
