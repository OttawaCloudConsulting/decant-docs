---
icon: decant/guide
---

# Frequently Asked Questions (FAQ) and comparisons

Decant is a package gateway you run yourself—either as a single-host Linux container or through the Decant Desktop app—that sits between package clients and upstream registries, checking downloads against known findings and your policy rules. This page gives direct answers about how Decant behaves, where its limits are, and how it compares to other tools.

## Enforcement and scanning

### Does Decant hold back newly published versions?

No. Decant does not enforce a release-age or cooldown window on new releases. It evaluates each request using known vulnerability and malware findings, your policy rules, and your severity thresholds. If you want to delay newly published packages, package managers such as npm, pnpm, and uv have their own minimum release-age settings that you can use alongside Decant.

### Does Decant block every route to a package?

No. Two paths fall outside install-time blocking for npm:

- **Direct Uniform Resource Locator (URL) and Git dependencies:** Decant's npm adapter leaves dependency fields in package metadata untouched. If an allowed npm package declares a direct URL or Git dependency, the npm client downloads it straight from that external host without a Decant policy check. Wherever enforcement matters, block direct outbound internet access from build hosts and developer machines so package traffic can travel only through Decant. See [Block direct egress](hardening.md#block-direct-egress-to-prevent-npm-url-and-git-dependency-bypasses).
- **Bundled npm dependencies:** Packages bundled inside another package's tarball are never requested separately during install, so Decant cannot refuse them at install time. You can still catch findings in bundled dependencies by running **Check a file** (the console tool that checks a lockfile or software bill of materials).

### What happens when advisory data is missing?

Decant defaults to fail-open mode: when advisory or scan data is incomplete, Decant serves any version that is not already blocked and records the coverage gap. If you switch to fail-closed mode, Decant refuses the download until complete data is available. Under either mode, any block Decant already knows about still applies even when data is incomplete. See [Missing findings](architecture.md#missing-findings).

### Does report-only mode block anything?

No policy decision blocks a download in report-only mode. Putting a repository into report-only mode tells Decant to log what enforcement would have done without stopping the request—including hard blocks (blocks that allow rules cannot normally override). While report-only is enabled on a repository, Decant serves malware and versions matched by hard-block rules and only logs the block. Request failures unrelated to policy—specifically authentication, integrity, and audit failures—still stop the download. See [Settings](desktop-guide.md#settings).

### Does Decant scan container images?

Yes, using Trivy, a container vulnerability scanner. How you set it up depends on how you run Decant:

- **Linux container:** Trivy is included in the container image, but you provision its vulnerability database separately. See [Provision Trivy for image scanning](registry.md#provision-trivy-for-image-scanning).
- **Decant Desktop:** Trivy and its vulnerability database are optional and not bundled on any desktop platform. Without them, image scans remain pending, and Decant's default fail-open mode lets those pulls succeed. For setup steps on each desktop platform, see the Docker Hub guides for [macOS](desktop.md#docker-hub), [Linux](desktop-linux.md#docker-hub), and [Windows](desktop-windows.md#docker-hub).

## Comparisons and licensing

### How is Decant different from a cooldown proxy?

A cooldown proxy delays newly published package versions for a fixed number of days on the assumption that malicious releases are often spotted and pulled down quickly. Decant instead decides from known advisories, malware findings, and your policy rules. Because the two cover different risk windows, you can pair a package manager's release-age setting with Decant.

### How is Decant different from a commercial package firewall?

You host and run Decant yourself, either through Decant Desktop or as a single-host container. Its enforcement combines your policy rules with public findings from Open Source Vulnerabilities (OSV) and the Trivy vulnerability database. The web console also displays a watchlist from the Cybersecurity and Infrastructure Security Agency (CISA) Known Exploited Vulnerabilities catalog, which is for visibility only and does not affect enforcement. Commercial package firewalls differ in how they are hosted, what detection feeds they use, and what support they provide, so weigh them against your own requirements.

### Is Decant free?

Yes. Decant is licensed under the GNU Affero General Public License, version 3 or later (`AGPL-3.0-or-later`). See [LICENSE](https://github.com/OttawaCloudConsulting/decant-server/blob/main/LICENSE).
