---
icon: decant/guide
---

# Decant Desktop user guide

Decant Desktop runs a local package gateway and web console in one app for macOS and Linux. When you point a package manager or container client at it, Decant caches downloads from public registries and checks each version against known vulnerability advisories and your policy rules before serving it.

A vulnerability advisory is a published report describing a known security flaw in specific versions of a package, its severity (such as low, medium, high, or critical), and usually the version that fixes it. Decant downloads package advisories from the Open Source Vulnerabilities (OSV) database (`osv.dev`) and tracks actively exploited flaws from the United States Cybersecurity and Infrastructure Security Agency (CISA) Known Exploited Vulnerabilities (KEV) catalog.

Decant Desktop proxies five public sources: npm, the Python Package Index (PyPI), Maven Central, NuGet, and Docker Hub. This guide applies to both macOS and Linux (the screenshots come from macOS, and keyboard shortcuts differ on Linux—see [Keyboard shortcuts](desktop-linux.md#keyboard-shortcuts)). If you have not built or installed the app yet, start with [Decant for macOS](desktop.md#build-and-launch) or [Decant for Linux](desktop-linux.md#build). For server-only features such as Helm, private upstreams, user accounts, tokens, and approval queues, see [Storage and data sources](desktop.md#storage-and-data-sources).

This guide has two parts:

- **Part 1** walks through routing package pulls through Decant Desktop and responding when Decant blocks a package.
- **Part 2** walks through every page of the app in sidebar order.

## Part 1: Proxy pulls and respond to vulnerabilities

### Start Decant and check advisory coverage

Open `Decant.app`. It opens straight to **Home** with local administrator access and no sign-in. Keep the window open or minimized while installing packages, pulling container images, or checking vulnerabilities—closing the window or quitting Decant stops the gateway.

On first launch, Decant downloads advisory feeds in the background. Look at the **Local gateway** panel on **Home**: an ecosystem shows `Advisories unavailable` while its feed syncs, then changes to `Advisories complete`. Select the refresh icon in the top bar (`Choose Refresh to check advisory coverage.`) to check again. **Docker Hub example** shows `Scans require Trivy` unless you set up Trivy separately, because Trivy and its vulnerability database are optional and not bundled (see [Docker Hub](desktop.md#docker-hub) and [Provision Trivy for image scanning](registry.md#provision-trivy-for-image-scanning)).

![Decant Desktop Home page showing the Coding agent panel, Local gateway addresses with advisory coverage status, and the Security watchlist](images/desktop-guide/home.png)

Out of the box, Decant applies a baseline policy in this order:

1. **Hard-block classes:** **Malware** is blocked before any rule or threshold is checked (**Vulnerability** is unchecked by default).
2. **Rules:** custom rules you add on **Rules** run next.
3. **Severity thresholds:** by default, Decant blocks at **High** (refusing `high` and `critical` findings) and warns at **Medium** (allowing `medium` findings while logging a warning) for every ecosystem.

When advisory or scan data is incomplete (for example, missing or stale), any known reason to block—a hard-block class, a block rule, or a finding at or above the block threshold—still refuses the download. If nothing already blocks the version, the default failure mode (`Fail open (serve)`) lets the download through and records the gap.

### Point a package manager at Decant

Decant's gateway listens only on your computer's loopback address (`127.0.0.1:4874`). Any local process on your computer can pull through it without signing in, and Decant never edits your package manager configuration. Copy the Uniform Resource Locator (URL) or pull command for your client from **Home → Local gateway**, or use these defaults:

| Client setting | Default value |
|---|---|
| Docker Hub image | `127.0.0.1:4874/images/library/alpine:3.22` |
| npm registry | `http://127.0.0.1:4874/npm/` |
| pip index URL | `http://127.0.0.1:4874/pypi/simple/` |
| Maven mirror URL | `http://127.0.0.1:4874/maven/` |
| NuGet package source | `http://127.0.0.1:4874/nuget/v3/index.json` |

- For **NuGet**, set `allowInsecureConnections="true"` on this local package source.
- For **Docker**, keep `/images/` in front of the Docker Hub path; if you use Colima, see [Using Colima](desktop.md#using-colima) to forward the loopback port.
- To run Decant on another port or see where Decant stores local data, see [Try a pull](desktop.md#try-a-pull) and [Local access and storage](desktop.md#local-access-and-storage).

The safest way to try Decant with npm is on a single command, leaving your global configuration untouched:

```sh
npm ci --registry=http://127.0.0.1:4874/npm/
```

To use Decant for every npm command in one project without changing global settings, add `registry=http://127.0.0.1:4874/npm/` to an `.npmrc` file in that project (standard npm behavior; Decant does not create or modify it).

### Read a blocked download

The walkthrough below uses `cdk-zabbix`, an example Amazon Web Services (AWS) Cloud Development Kit (CDK) TypeScript project that deploys Zabbix monitoring on AWS. Its `package.json` pins `"aws-cdk-lib": "2.232.1"`. Your own project, package names, request IDs, rule IDs, counts, and dates will differ from the examples and screenshots here.

Running `npm ci --registry=http://127.0.0.1:4874/npm/` in `cdk-zabbix` stops with a Hypertext Transfer Protocol (HTTP) 403 error:

```text
npm error code E403
npm error 403 403 Forbidden - GET http://127.0.0.1:4874/npm/aws-cdk-lib/-/aws-cdk-lib-2.232.1.tgz - decant refused aws-cdk-lib@2.232.1 (severity_high), request ID 01a28509c35e7efd93d8ae9ad10f47cd
```

That error tells you what was blocked, why, and where to look it up:

- **Package and version:** `aws-cdk-lib@2.232.1`
- **Reason:** `severity_high` (blocked because a finding reached the `High` threshold)
- **Request ID:** `01a28509c35e7efd93d8ae9ad10f47cd` — the identifier Decant attaches to the refusal in both the client error and **Audit trail**

To inspect the full reason, paste the request ID into the **Request ID** box in the top bar (or on **Request lookup**) and choose **Inspect**.

![Request lookup showing the refusal for aws-cdk-lib 2.232.1, comparing At request time with Current decision and listing three GitHub Security Advisory findings](images/desktop-guide/request-blocked.png)

Here is how to read the result:

- **Summary card:** confirms `aws-cdk-lib 2.232.1`, event `artifact_refused`, consumer `anonymous` (local pulls use no account), and repository `npm`.
- **At request time vs. Current decision:** `block · baseline` means Decant's default severity thresholds blocked the package, not a custom rule. If policy or advisory data changed after the original pull, a yellow banner (`The policy or advisories changed since this request.`) appears so you can see both what Decant decided then and what it would decide now.
- **Advisories:** each finding shows its severity, a GitHub Security Advisory (GHSA) identifier (`GHSA-…`) linked to its full record on `osv.dev`, a summary, and a **Fixed in** version:
    - `low` `GHSA-464c-974j-9xm6` — "AWS CDK CodeBuild S3 Log Encryption Boolean Inversion" — Fixed in `2.253.0`
    - `high` `GHSA-999r-qq7v-r334` — "aws-cdk-lib: OS Command Injection in NodejsFunction Bundling" — Fixed in `2.246.0`
    - `high` `GHSA-vcrf-j523-4mrf` — "aws-cdk-lib: OS Command Injection in NodejsFunction Docker Bundling" — Fixed in `2.260.0`

Read the advisory summaries to gauge potential impact in your project. `cdk-zabbix` uses `NodejsFunction` (for example in `lib/zabbix/admin-password-stack.ts` and `configuration-stack.ts`), which makes both high-severity advisories relevant and worth investigating—though using `NodejsFunction` alone does not confirm that the exploit conditions are met.

### Check the whole project first

Package managers such as `npm` stop at the first refused download. Fixing or allowing one package at a time hides everything else that will fail later in the same install.

To see every finding in a lockfile or software bill of materials (SBOM) up front, open **Check a file** (titled **Check a lockfile or SBOM**). Choose the file format—`npm package-lock.json`, `pip requirements.txt (== pins)`, or a CycloneDX JavaScript Object Notation (JSON) SBOM (`CycloneDX JSON SBOM`)—select your file (up to 8 mebibytes (MiB), sent as it is), and choose **Check file**. Decant evaluates every entry as it would for your next install, without downloading packages, recording audit events, or keeping the file.

Uploading `package-lock.json` from `cdk-zabbix` shows the entire picture at once:

![Check a file results for the original cdk-zabbix package-lock.json showing 423 versions by highest severity: 2 critical, 8 high, 7 medium, 1 low, 0 unrated, and 405 none](images/desktop-guide/check-before.png)

Out of `423` versions by highest severity, the lockfile has `2` critical, `8` high, `7` medium, `1` low, `0` unrated, and `405` clean (`none`) versions:

- **Blocked (decision `block`) — 10 versions:** `cross-spawn` `7.0.6` and `handlebars` `4.7.8` (critical), plus `aws-cdk-lib` `2.232.1`, `brace-expansion` `1.1.12`, `browserslist` `4.28.1`, `fast-uri` `3.1.0`, `fast-xml-parser` `5.3.6`, `js-yaml` `3.14.2`, `minimatch` `3.1.2`, and `picomatch` `2.3.1` (high).
- **Warned (decision `warn`) — 7 versions:** medium findings, which Decant still serves under the default policy.

### Choose how to react

Once you can see every blocked version and its **Fixed in** versions, decide which path fits:

- **Upgrade to fixed versions (recommended):** treat **Fixed in** values as candidates to test, not guarantees. A newer version can still be affected—fixes can be branch-specific or regress in a later release, or a newer release can carry other vulnerable dependencies. Confirm any version you pick through Decant before relying on it: run **Check a file** on the updated lockfile, or test a specific candidate beforehand under **Request lookup → Look up a package version** (see [Request lookup](#request-lookup)).
- **Add a temporary allow rule:** use this only when no fixed version exists yet or you need time to test an upgrade. Scope the rule to the exact version, write a clear reason, set an expiry date, and delete the rule after you upgrade. Allow rules apply to every client on this Mac (**Applies to: Everyone**).
- **Never try to allow malware:** **Malware** is a hard-block class by default, so Decant blocks it before checking rules. If you see a malware finding, remove the package and rotate every secret your environment can reach, because installed package code may already have run (see [Fix levels](desktop.md#fix-levels)).
- **Do not weaken Settings for one project:** changes on **Settings** (thresholds, failure mode, or report-only mode) apply to every request immediately and have no dry-run preview. Use **Rules** for a narrow, previewed exception instead.

### Fix by upgrading (recommended)

For `cdk-zabbix`, the highest **Fixed in** version for `aws-cdk-lib` was `2.260.0`. Start with it as a candidate rather than assuming it is clean.

First, update `package.json` from `"aws-cdk-lib": "2.232.1"` to `"aws-cdk-lib": "2.260.0"`, then run `npm update` through Decant so npm refreshes direct dependencies within their `package.json` ranges and transitive dependencies within their allowed ranges:

```sh
npm update --registry=http://127.0.0.1:4874/npm/
```

That upgraded the blocked transitive dependencies (`picomatch` `2.3.1` to `2.3.2`, `minimatch` `3.1.2` to `3.1.5`, `cross-spawn` `7.0.6` to `7.1.2`, `handlebars` `4.7.8` to `4.7.10`, `js-yaml` `3.14.2` to `3.15.3`, `browserslist` `4.28.1` to `4.29.6`, and `brace-expansion` `1.1.12` to `1.1.22`), and the install succeeded. Because `npm update` also moves direct dependencies within their `package.json` ranges (for example, caret ranges such as `"^3.975.0"` and `"^29.7.0"` in `cdk-zabbix`), expect a large `package-lock.json` diff and review it before committing.

Next, check the updated `package-lock.json` again on **Check a file**—do not assume that reaching a **Fixed in** version or getting a passing install means the upgrade is clean. In `cdk-zabbix`, `aws-cdk-lib` `2.260.0` installed without errors, yet that second check still found two blocked versions: `brace-expansion` `5.0.6` and `fast-uri` `3.1.2`, marked `inBundle` in `package-lock.json`. Bundled dependencies ship *inside* the `aws-cdk-lib` `2.260.0` tarball (`node_modules/aws-cdk-lib/node_modules/...`). Because npm never downloads bundled dependencies separately, Decant cannot refuse them at install time, but **Check a file** and the coding agent vulnerability skill still report them.

To clear those bundled dependencies, try a newer candidate—here `"aws-cdk-lib": "2.279.0"` (the latest version at the time)—and reinstall through Decant:

```sh
npm install --registry=http://127.0.0.1:4874/npm/
```

Upload the new `package-lock.json` to **Check a file** to confirm:

![Check a file results after upgrading aws-cdk-lib to 2.279.0 showing 367 versions with 0 critical, 0 high, 1 medium, and 1 low finding](images/desktop-guide/check-after.png)

Down from `423` versions before the upgrade, the `367` resolved versions by highest severity now show `0` critical and `0` high findings, leaving only `1` medium (`glob` `7.2.3`, decision `warn`, fixed in `14.0.6`), `1` low (`esbuild` `0.27.7`, decision `allow below threshold`, fixed in `0.28.1`), `0` unrated, and `365` clean (`none`) versions.

Before committing `package-lock.json`, reset its registry URLs. Commands that rewrite the lockfile (`npm update` and `npm install`) record the `--registry` address in the `"resolved"` URLs, pointing `package-lock.json` at `http://127.0.0.1:4874/npm/...`. If you commit those local gateway URLs, a clean `npm ci` on a teammate's machine or in continuous integration (CI) without Decant will fail. Decant's npm paths mirror `https://registry.npmjs.org/`, and the package files are identical, so the integrity hashes stay valid. Rewrite the `"resolved"` URLs back to the public registry and check that no `127.0.0.1:4874` entries remain (`grep` should print `0`):

```sh
sed -i '' 's#"resolved": "http://127.0.0.1:4874/npm/#"resolved": "https://registry.npmjs.org/#' package-lock.json
grep -c '127.0.0.1:4874' package-lock.json
```

Only commands that rewrite the lockfile need this step: running `npm ci --registry=http://127.0.0.1:4874/npm/` against an existing lockfile that points to `https://registry.npmjs.org/` still routes downloads through Decant and leaves `package-lock.json` untouched.

When you review the `package-lock.json` diff, note that for any version Decant warns about (medium findings under the default policy), npm records Decant's warning in that package's `"deprecated"` field in place of its upstream deprecation message—for example, `glob` `7.2.3` records `"deprecated": "decant warns: severity_medium (GHSA-c6wh-w8c3-cv3g)"`—and prints it as a harmless deprecation warning on later installs.

Finally, verify that your project still compiles and passes tests. In `cdk-zabbix`, `npx tsc --noEmit` passed; before committing an upgrade in your own project, run your build and test commands (for a CDK project, commands such as `npm run build`, `npm test`, and `cdk synth`).

### Add a temporary allow rule and remove it later

If no fixed version exists yet, or you need time to test an upgrade before changing `package.json`, you can add a narrow, expiring allow rule on **Rules**. Using `cdk-zabbix` before the upgrade as an example, here is how to allow `aws-cdk-lib` `2.232.1` temporarily and clean it up afterward.

**Propose and dry-run the rule.** Open **Rules** and fill in **Propose a rule** with the narrowest target that covers your need:

- **Ecosystem:** `npm`, **Repository:** `npm`
- **Package match:** `Exact name`, **Package name:** `aws-cdk-lib`
- **Versions:** `Exact versions`, **Exact versions:** `2.232.1`
- **Action:** `Allow`
- **Reason:** explain why you are adding the exception and when it should be removed
- **Expires:** set a date and time (in the screenshot, `2027-01-15, 12:00 PM` local time, which Decant stores and displays in Coordinated Universal Time (UTC) as `2027-01-15 17:00:00Z`)

![Rules page Propose a rule form filled in for a temporary Allow rule on npm package aws-cdk-lib version 2.232.1 with a reason and expiry](images/desktop-guide/rules-propose-allow.png)

Choose **Dry-run**. Decant replays the proposed change against every version pulled in the last 30 days without modifying anything, and displays **Dry-run: add this rule**. Under **Effect before and after**, verify that `block` → `allow` affects only `1` version (`Unchanged`: `1`) and that the changed-version table shows `aws-cdk-lib` `2.232.1` moving from `block severity high` to `allow rule allow`.

![Dry-run panel showing that adding the allow rule moves aws-cdk-lib 2.232.1 from block severity high to allow rule allow, with the Add rule button](images/desktop-guide/rules-dry-run.png)

**Add the rule.** Choose **Add rule**. Decant reports `Rule added.` and adds the rule to the table with **Applies to** `Everyone`, your reason, **Origin** (`manual`, `by desktop`, date, and a rule ID), **Expires**, and a **Delete…** button.

![Rules table listing the active Allow rule for aws-cdk-lib version 2.232.1 with Applies to Everyone, origin, rule ID, UTC expiry, and Delete button](images/desktop-guide/rules-list.png)

**Retry the install.** Re-run `npm ci --registry=http://127.0.0.1:4874/npm/`. Decant now serves `aws-cdk-lib@2.232.1`, and npm moves on until it hits the next blocked version in the lockfile:

```text
decant refused picomatch@2.3.1 (severity_high), request ID 01a2850bbac47af1b4d9daaee302df42
```

An allow rule covers only the exact version it names. A project with many blocked versions would need many separate rules—another reason to upgrade whenever a fix exists.

**Check the trail.** Open **Audit trail**, filter to **Ecosystem** `npm` and **Package** `aws-cdk-lib`, and choose **Apply filters**:

![Audit trail filtered to npm package aws-cdk-lib showing the earlier artifact refused event and the later artifact served event allowed by rule](images/desktop-guide/audit-trail.png)

The two events appear newest first: the earlier `artifact refused` (`block · baseline`, `severity_high`) and the later `artifact served` (`allow · rule`, `rule_allow · Highest severity high`, citing the matching rule ID). `allow · rule` tells you the package was served only because an allow rule matched it, not because it is free of advisories. Selecting either request ID opens it in **Request lookup**. In **Pulled packages**, `aws-cdk-lib` `2.232.1` also stays listed as severity `high` with decision `allow rule allow`, keeping the accepted risk visible (see [Pulled packages](#pulled-packages)).

**Remove the rule after you upgrade.** On **Rules**, choose **Delete…** on the rule row to open **Remove a rule** (you can choose **Propose a new rule instead** to cancel). Choose **Dry-run** to preview **Dry-run: delete this rule** (`allow` → `block` for `1` version, returning `aws-cdk-lib` `2.232.1` to `block severity high`), then choose **Delete rule**. Decant reports `Rule deleted.`.

![Rules page showing Remove a rule and Dry-run: delete this rule moving aws-cdk-lib 2.232.1 from allow rule allow back to block severity high, with the Delete rule button](images/desktop-guide/rules-remove-dry-run.png)

Rules also stop matching automatically once their **Expires** timestamp passes.

### Let a coding agent check and fix it

If you use a coding agent, Decant Desktop includes two built-in skills on **Home → Coding agent**. Choose **Copy vulnerability skill** (and **Copy install skill**, because the vulnerability skill relies on the install skill to reinstall through Decant) and paste them into your agent's chat with your request.

The vulnerability skill checks your project's resolved public dependencies and container image digests against Decant, prints a findings report, and asks once which fix level to run (**Fix it for me**, **Critical and High**, or **Triaged fixes**). It never adds allow rules, changes severity thresholds or failure mode, purges the cache, uses `--force`, or deletes lockfiles. For full instructions and fix-level details, see [Coding agent skills](desktop.md#coding-agent-skills).

### Keep watching after you install

Advisories change after you install packages, so a version that was clean when you pulled it can gain a finding later:

- Open **Pulled packages** periodically. It evaluates every version pulled in the last 30 days against *current* advisories and policy.
- On **Home → Security watchlist**, choose **Check my pulls** to compare your last 30 days of pulls against recent critical OSV advisories and the CISA KEV catalog.

## Part 2: Page-by-page guide

Every page shares the same navigation shell:

- **Left sidebar:** lists all eight pages in order—**Home**, **Request lookup**, **Pulled packages**, **Check a file**, **Audit trail**, **Dashboards**, **Rules**, and **Settings**—with **This computer / Local Admin** at the bottom.
- **Top bar:** shows a **Request ID** box and **Inspect** button (which opens that request from any page) and a dark mode toggle. **Home** also puts a refresh icon button in the top bar; **Pulled packages**, **Dashboards**, and **Rules** have a **Refresh** button beside the heading, and **Settings** has **Reload**.

Counts, dates, request IDs, and rule IDs in the screenshots below come from the example run and will differ on your Mac.

### Home

Titled **Dashboard** (shown in [Start Decant and check advisory coverage](#start-decant-and-check-advisory-coverage)), **Home** brings together setup details and recent activity:

- **Coding agent:** **Install and pull through Decant** (**Copy install skill**, **Preview install skill**) and **Report and fix vulnerabilities** (**Copy vulnerability skill**, **Preview vulnerability skill**). See [Coding agent skills](desktop.md#coding-agent-skills).
- **Local gateway:** displays the **Listening** badge ("While Decant is open, any app on this computer can pull packages and images without signing in.") and one row per source (`Docker Hub example`, `Maven mirror`, `npm registry`, `NuGet source`, `pip index`) with a **Copy** button and live status (`Advisories complete`, `Advisories unavailable`, or `Advisories stale`; for Docker Hub, `Scans require Trivy`, `Trivy active`, `Trivy database stale`, or `Trivy unavailable`). Choose the refresh button in the top bar to re-check advisory coverage.
- **Enforced blocks** and **Fail-open events:** when Decant has recorded enforced blocks or fail-open events in the last 30 days (UTC), **Home** adds a summary card with the 30-day count, a daily bar chart, and a link to **Dashboards** (**Investigate blocked downloads** or **Check gaps in advisory data**).
- **Security watchlist:** choose **Check my pulls** ("Compare both lists with your last 30 days of pulls.") to check your pulls against both lists and display match counts for advisories and Common Vulnerabilities and Exposures (CVE) entries (for example, `0 of 10 advisories matched your pulls.` and `0 of 10 CVEs matched your pulls.`; any match links to **Pulled packages**):
    - **Critical package vulnerabilities** (`OSV top 10 by last update`), linking each entry to `osv.dev`.
    - **Latest from CISA** (`Known exploited vulnerabilities`), showing recent additions to the CISA KEV catalog.

### Request lookup

Use **Request lookup** to see why Decant allowed or refused a specific download, or to test what current policy would decide for a package version without pulling it.

![Empty Request lookup page with Inspect a request, Find my recent refusals, and the Look up a package version expander](images/desktop-guide/request-lookup.png)

- **Inspect a request:** paste a request ID from a client error message (or select a request ID directly in the **Request** column of **Audit trail**) and choose **Inspect**.
- **Find my recent refusals:** if a package manager omitted the request ID, select an **Ecosystem**, enter the **Package** name, and choose **Find refusals** to list matching recent refusals.
- **Look up a package version:** expand this section, choose a **Repository**, and enter a **Package name** and **Version**—or, for a Docker image, its full Secure Hash Algorithm 256 (SHA-256) digest (`sha256:...`)—then choose **Explain decision**.

When you open a request (as shown in [Read a blocked download](#read-a-blocked-download)), the right pane compares **At request time** with **Current decision**, flags whether policy or advisories changed since the request, and lists every advisory with its severity, `osv.dev` link, summary, and **Fixed in** version.

### Pulled packages

**Pulled packages** lists every distinct package version you pulled in the last 30 days, decided by your *current* policy and advisories.

![Pulled packages page showing 457 versions pulled in the last 30 days by highest severity, with aws-cdk-lib 2.232.1 listed as high severity and decision allow rule allow](images/desktop-guide/pulled-packages.png)

Because this page evaluates past pulls using current advisories, a version that had no findings when you downloaded it will surface here if a vulnerability is disclosed later. Versions let through by an allow rule also stay visible with their severity and `allow rule allow` decision (as `aws-cdk-lib` `2.232.1` does in the screenshot).

At the top, a bar chart breaks down all pulled versions by highest severity (`critical`, `high`, `medium`, `low`, `unrated`, `none`). Filter the table by **Package** or **Severity**, choose **Refresh** to reload, and review columns **Package**, **Version**, **Severity**, **Decision**, **Findings**, **Fixed in**, **Last served**, and **Served**.

### Check a file

Titled **Check a lockfile or SBOM**, **Check a file** evaluates a dependency file locally as Decant would for your next install. It records nothing and does not keep the file.

![Empty Check a file page titled Check a lockfile or SBOM with Format selector, Decide entries in repository mapping, and File chooser](images/desktop-guide/check-a-file.png)

- **Format:** choose `npm package-lock.json`, `pip requirements.txt (== pins)`, or `CycloneDX JSON SBOM`.
- **Decide entries in:** choose which local repository evaluates entries for each ecosystem (`Maven`, `npm`, `NuGet`, `PyPI`), or choose to skip an ecosystem's entries.
- **File:** choose a file up to `8 MiB`, sent as it is, then select **Check file**.

Results display the severity bar chart, **Package** and **Severity** filters, a table (**Package**, **Version**, **Severity**, **Decision**, **Findings**, **Fixed in**, **Lockfile entries**), and an expandable summary of any skipped entries (see the before-and-after lockfile results in Part 1).

### Audit trail

**Audit trail** lists local pulls and policy changes, newest first (shown in [Add a temporary allow rule and remove it later](#add-a-temporary-allow-rule-and-remove-it-later)).

- **Filters:** narrow results by **Ecosystem**, **Package**, Request for Comments (RFC) 3339 timestamps (**Since (RFC 3339)** and **Until (RFC 3339)**, such as `2026-12-10T15:04:05Z`), **Events per page**, and **Count matching events**, then choose **Apply filters** or **Clear filters**.
- **Kind (this page only):** filter the events currently loaded on the page by kind, such as `artifact refused` or `artifact served`.
- **Table columns:** **Time (UTC)**, **Event**, **Account** (`anonymous` for local pulls), **Package**, **Outcome** (decision, reason, highest severity, matching rule ID when applicable, and advisory IDs), and **Request** (select any request ID to open it in **Request lookup**).

### Dashboards

**Dashboards** has four tabs in Decant Desktop—**Blocks**, **Fail-open**, **Advisory impact**, and **Cache**—and a **Refresh** button. The first three tabs summarize the last 30 days in UTC; **Cache** tracks completed downloads since Decant started.

#### Blocks

![Dashboards Blocks tab showing 17 enforced blocks, 0 report-only would-blocks, the Daily blocks chart, and the By reason and severity table](images/desktop-guide/dashboards.png)

**Blocks** tracks **Enforced blocks** (refused requests) and **Report-only would-blocks** (requests served in report-only mode that would have been refused), along with a **Daily blocks** chart (and an expandable **Daily counts as a table**), a **By reason and severity** table, and a list of recent refusals with clickable request IDs. As noted on the page, counts reflect requests for artifact files, not versions hidden from package metadata.

#### Fail-open

**Fail-open** lists versions let through because advisory or scan data was stale, unparseable, or unavailable, showing total **Fail-open events**, a daily chart and table, a **By reason** table, and recent fail-open events. Versions refused under fail-closed mode count under **Blocks** instead.

#### Advisory impact

![Dashboards Advisory impact tab showing 457 versions in use, 0 of 457 with incomplete advisory data, and a breakdown of versions in use by severity](images/desktop-guide/dashboards-impact.png)

**Advisory impact** shows **Versions in use** (distinct versions served in the last 30 days), **Incomplete advisory data** (how many of those versions lacked complete advisory or scan data, `0 of 457` in the screenshot), and **Versions in use by severity** (**Severity**, **Chart**, **Count**, and **Share**) based on current findings.

#### Cache

**Cache** reports completed artifact downloads since Decant started (counts reset when you quit and reopen the app): **Hit rate**, **Hits**, **Misses** (excluding refused and failed downloads), and **Referenced bytes** (each distinct cached artifact or metadata blob counted once, retained across restarts). To check actual cache size on disk or clear cached downloads, see [Purge cache](desktop.md#purge-cache).

### Rules

**Rules** manages custom allow, block, and hard-block rules (shown in [Add a temporary allow rule and remove it later](#add-a-temporary-allow-rule-and-remove-it-later)). Rules decide a version after **Hard-block classes** and before **Severity thresholds**. When no rules are configured, the page displays: `No rules yet. Versions are decided by the hard-block classes and the severity thresholds.`

- **Rules table:** shows **Target**, **Applies to** (`Everyone` on Desktop), **Action**, **Reason**, **Origin** (`manual`, author, date, and rule ID), **Expires**, and **Change** (**Delete…**).
- **Propose a rule:**
    - **Ecosystem** and **Repository:** narrow to one ecosystem and repository, or leave on any.
    - **Package match:** `Exact name`, `Name prefix`, or `Any package`.
    - **Versions:** `All versions`, `Exact versions`, or `Version range` (**Introduced** `from (inclusive)` and **Fixed** `up to (exclusive)`). For Open Container Initiative (OCI) container images, use `All versions` or exact SHA-256 digests (`sha256:...`), because image tags can change to point at different images.
    - **Action:** `Allow` (lets a version through despite severity thresholds, subject to hard-block classes, hard-block rules, and rule precedence), `Block` (refuses matching versions), or `Hard block` (blocks matching versions so no `Allow` rule can override it). An `Allow` rule does not waive incomplete advisory or scan data: when the failure mode is `Fail closed (refuse)`, Decant still refuses a version with incomplete data even if an `Allow` rule matches it, and shows the rule as overridden.
    - **Reason** and **Expires:** explain why the rule exists and set an expiry date-time.
- **Dry-run before every change:** choosing **Dry-run** (when adding or deleting a rule) replays that single change against versions pulled in the last 30 days and changes nothing. Review the before-and-after table, then choose **Add rule** or **Delete rule** (or **Propose a new rule instead** to cancel a removal).

### Settings

**Settings** controls app updates, local cache management, and global policy defaults. Choosing **Reload** at the top right fetches Decant's current policy settings again (discarding any unsaved changes in the form), shows `Settings reloaded.`, and refreshes the cache size.

![Settings page showing Updates, Local cache, Severity thresholds, Report-only repositories, and Hard-block classes](images/desktop-guide/settings.png)

- **Updates:** displays **Current version**, **Latest version**, update status (such as `Decant is up to date.`), and **Check again** (or **Download** and **Install** when a release is available). See [Check for updates](desktop.md#check-for-updates).
- **Local cache:** shows **Size on disk** and **Purge cache**. See [Purge cache](desktop.md#purge-cache).

Everything below **Local cache** is policy configuration. As the page warns: *Settings apply to every request as soon as they are saved. They are not dry-run: preview a rule change on the **Rules** page instead.*

- **Severity thresholds:** sets **Block at**, **Warn at**, and **Unrated as** globally on the **Default** row (`High`, `Medium`, and `Not set` by default). Check **Own** on an ecosystem row (`maven`, `npm`, `nuget`, `oci`, `pypi`) to give that ecosystem its own thresholds; any ecosystem with **Own** unchecked uses the **Default** row.
- **Report-only repositories:** checkboxes for `images`, `maven`, `npm`, `nuget`, and `pypi` (all unchecked by default). **Be careful before turning this on:** report-only records every decision without applying it, hard blocks included. While a repository is report-only, Decant serves malware and versions blocked by hard-block rules and only records the block. It never relaxes authentication, integrity, or audit failures.
- **Hard-block classes:** a finding in a checked class blocks the version before any rule or threshold runs. **Malware** is checked by default; **Vulnerability** is unchecked.
- **Rule precedence:** when two rules match the same package version and disagree, Decant uses the first criterion in this list that tells them apart (**First** through **Fourth**, each listed once). The default order is `More specific target`, `Narrower scope`, `Block over allow`, `Newer rule`.
- **Failure mode:** sets what Decant does when advisory data is missing or older than its maximum age—`Fail open (serve)` (default) or `Fail closed (refuse)`—globally or per ecosystem (`Use default`). See [How a package request works](architecture.md) for trade-offs.
- **Maximum advisory data age:** how old advisory data may be before Decant treats it as stale, written as a Go duration such as `24h` or `168h0m0s`. The default is `24h0m0s` overall, with longer defaults set for `maven` (`168h0m0s`) and `nuget` (`264h0m0s`). Leave an ecosystem empty to use the default.
- **Save settings:** replaces the settings as a whole and applies immediately to the next request. If policy changed after you loaded the page, Decant saves nothing and asks you to reload first.
