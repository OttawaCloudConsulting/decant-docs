---
icon: decant/home
---

# Install and operate Decant

Decant is a self-hosted package gateway—a proxy that sits between package clients and their upstream registries. It caches downloaded artifacts, applies policy rules for the requesting consumer, and records every decision. These guides cover both the desktop apps for macOS, Linux, and Windows and the single-host shared service running in a Linux container.

## Choose an installation

Pick the guide that matches how you plan to run Decant:

<div class="cards" markdown>

- **One Mac** — [Download Decant for macOS](desktop.md) to run a local gateway and web console in one app, and test an npm pull without changing your global settings.
- **One Linux workstation** — [Download Decant for Linux](desktop-linux.md) as a single-file AppImage (a self-contained file that runs without an installer) on `x86_64` (64-bit Intel or Advanced Micro Devices (AMD)) Linux, and test an npm pull without changing your global settings.
- **One Windows computer** — [Download Decant for Windows](desktop-windows.md) using the signed per-user Windows installer for 64-bit `x86_64` Windows 10 version 1809 or later, or Windows 11. It needs no administrator privileges and lets you test an npm pull without changing your global settings.
- **Shared service** — [Run the Linux container](container.md), mount persistent storage, and create the first administrator. You can pull the public container image without logging in.
- **Docker and Helm** — [Configure the registry](registry.md), provision the Trivy scanning database, and test a pull.

</div>

Whenever a guide runs commands from `scripts/`—the directory of helper scripts in the `decant-server` repository—run them from the root of your [application checkout](https://github.com/OttawaCloudConsulting/decant-server). Keep the checkout on the same version you deploy so the scripts match your installation.

## Prepare for traffic

Before routing package clients to a shared deployment, complete these steps in order:

1. Understand [how policy decisions work](architecture.md), including what happens when vulnerability findings are missing.
2. Rehearse [backup and restore](recovery.md) before moving any clients onto Decant.
3. Set up [alerts](alerts.md) and decide on your [audit export and retention](audit-history.md) approach.
4. [Switch one client at a time](cutover.md), keeping a tested rollback path ready.

## Data sources

Decant reads vulnerability data from three external sources: Open Source Vulnerabilities (OSV), the Cybersecurity and Infrastructure Security Agency (CISA) Known Exploited Vulnerabilities catalog, and a Trivy vulnerability database you provide. Read [Data sources, credit and your responsibilities](data-and-notices.md) for source terms, how Decant credits advisories, and what to check before serving cached packages to others.
