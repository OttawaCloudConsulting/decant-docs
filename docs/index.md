---
icon: decant/home
---

# Install and operate Decant

Decant sits between package clients and their upstream registries. It caches artifacts, applies policy for the requesting consumer and records the decision. These guides cover the single-host service and the macOS and Linux desktop apps.

## Choose an installation

<div class="cards" markdown>

- **One Mac** — [Download or build Decant Desktop](desktop.md), open the app, and try an npm pull without changing your global settings.
- **One Linux workstation** — [Download or build Decant for Linux](desktop-linux.md), run the single-file AppImage on `x86_64` (64-bit Intel or AMD) Linux, and try an npm pull without changing your global settings.
- **Shared service** — [Run the Linux container](container.md), mount persistent storage and create the first administrator. The image currently requires registry access.
- **Docker and Helm** — [Configure the registry](registry.md), provision the scanning database and test a pull.

</div>

Run commands that use `scripts/` from the root of the [application checkout](https://github.com/OttawaCloudConsulting/decant-server). Match scripts to the version you deploy.

## Prepare for traffic

1. Read [how policy decisions work](architecture.md), including what happens when findings are missing.
2. Rehearse [backup and restore](recovery.md) before moving clients.
3. Configure [alerts](alerts.md) and agree on [audit export and retention](audit-history.md).
4. [Switch one client at a time](cutover.md). Keep a tested rollback path.

## Data sources

Decant downloads advisory data from OSV and uses the Trivy database for image scans. The console can also fetch the CISA Known Exploited Vulnerabilities catalog. Review the terms of the enabled sources and the [third-party notices](https://github.com/OttawaCloudConsulting/decant-server/blob/main/THIRD_PARTY_NOTICES.md). Cached packages retain their own licences. Check upstream registry terms and permissions before serving them to other consumers.
