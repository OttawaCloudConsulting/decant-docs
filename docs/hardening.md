---
icon: decant/shield
---

# Harden a Decant deployment

A Decant server runs as a single process with two required network listeners: the **gateway listener** (`listen.gateway`), where package managers and container clients pull artifacts, and the **management listener** (`listen.api`), which serves the web console and management Application Programming Interface (API). You can also enable an optional loopback-only **debug listener** (`listen.debug`), which exposes unauthenticated diagnostics. Decant expects a TLS reverse proxy in front of the gateway and management listeners.

This guide covers the container pinning, proxy limits, account and identity settings, storage choices, policy settings, and exception-review checks needed to run Decant safely in production.

## Pin the container image

The public Linux container image is published at `ghcr.io/ottawacloudconsulting/decant-server`. It is built without a signature, BuildKit provenance attestation, or embedded Software Bill of Materials (SBOM), and container tags are mutable.

Deploy by immutable Secure Hash Algorithm 256-bit (SHA-256) digest (`ghcr.io/ottawacloudconsulting/decant-server@sha256:...`) rather than by tag. Copy the full digest reference from the release workflow's job summary in GitHub Actions, or resolve a version tag to its digest yourself and pin that digest in your deployment configuration. See the [container deployment guide](container.md#run-the-decant-image) for container runtime flags and storage mounts.

## Configure the reverse proxy

Decant serves plain HTTP behind your TLS reverse proxy. Its HTTP servers set a 10-second header-read timeout and a 120-second idle keep-alive timeout, with no global read or write timeout so large package downloads can stream without being cut off and emergency sign-in backoff can complete. Because of this design, several transport and abuse controls belong at the proxy.

Configure `trusted_proxies` to list only your actual reverse proxies, and strip untrusted forwarding headers at the edge. See [checking the pilot host](cutover.md#check-the-pilot-host-and-identity-provider) for forwarding-header verification.

### Terminate TLS and enable HTTP Strict Transport Security

Terminate TLS at the reverse proxy for both listeners and send a `Strict-Transport-Security` header for HTTP Strict Transport Security (HSTS) on all HTTPS responses. Decant does not send HSTS headers itself because it serves plain HTTP behind the proxy.

### Isolate and rate-limit the management listener

Restrict network access to the management listener (`listen.api`) so only administrators, authorized console users, and approved automation can reach it. Keep it separate from the package gateway rather than exposing both on the same public ingress.

Apply three sets of limits to the management listener at the reverse proxy:

- **General rate and connection limits on `/api/`.** Decant bounds request body size and read time on the management API (64 KiB and 30 seconds for JSON bodies; 8 MiB and 5 minutes for `POST /api/v1/check`), but it does not apply a general request rate limiter or connection cap to `/api/`.
- **Rate limits on `POST /api/v1/sign-in`.** Regular local accounts lock after repeated wrong passwords, while a **break-glass Admin** (an emergency local administrator account) never locks out; instead, consecutive failures trigger an exponential wait starting at 1 second and doubling up to 1 minute per failure. Decant caps waiting attempts at 1 per source address and break-glass account so a single caller cannot lock an administrator out, returning HTTP `429` for extras. However, an attacker who can reach `POST /api/v1/sign-in` from many distinct source addresses can keep extending the wait and delay a legitimate break-glass sign-in. Restricting who can reach `listen.api` and rate-limiting `POST /api/v1/sign-in` at the proxy reduces that risk. Keep the proxy's upstream read timeout on `POST /api/v1/sign-in` above 65 seconds so a legitimate break-glass sign-in waiting in backoff is not disconnected before Decant answers.
- **Rate limits on `PUT /api/v1/users/{name}/password`** (where `{name}` is any username). Password changes share the same password-hashing worker pool as sign-in, are not covered by Decant's per-source concurrent sign-in cap, and accept setting a password to its current value. Without a proxy rate limit, a signed-in user can loop password changes and slow sign-ins for everyone else.

### Limit connections and registry auth routes on the gateway

Apply two controls to the gateway listener (`listen.gateway`) at the reverse proxy:

- **Per-client connection limits and slow-client timeouts.** Decant drops stalled gateway readers that fail to accept 1 MiB every 30 seconds (about 35 kilobytes per second), but rendered metadata documents can be up to 128 MiB in memory. Many concurrent clients reading just above that threshold on large metadata documents can hold large buffers in memory. Cap concurrent connections per client and enforce slow-client timeouts at the proxy.
- **Rate limits on `/v2/` and `/v2/token`.** When serving Open Container Initiative (OCI) container images or Helm charts, Decant's built-in gateway rate limiter (`rate_limits`) runs on manifest and blob requests, not on `/v2/` or `/v2/token`, and unauthenticated callers can reach both endpoints. `/v2/` immediately returns an HTTP `401` challenge when a request carries no bearer token (with no database lookup and no token sealing); when a bearer token is presented, Decant verifies the token and underlying credential and returns `{}`. `/v2/token` performs indexed credential lookups without password hashing and seals a 5-minute registry bearer token only when an exchange succeeds (such as with valid pull credentials or a scoped request to a repository that allows anonymous pulls); unauthenticated requests without a valid scope or credentials fail without sealing a token, and unscoped anonymous requests do no database lookup. Even though per-request cost is low, cover both `/v2/` and `/v2/token` with proxy rate limits.

## Secure accounts, identity providers, and recovery

### Mark a break-glass Admin right after bootstrap

A **break-glass Admin** is a local administrator account that is exempt from account lockouts and remains allowed to sign in with a password even if you restrict local password sign-in to emergency access (`break_glass_only`).

The first administrator created during [initial local setup](container.md#set-up-local-access) is **not** marked as break-glass. Non-break-glass local accounts lock for 15 minutes after 5 failed password attempts within 15 minutes. Until at least one local Admin is marked break-glass, anyone who knows that Admin's username and can reach sign-in can keep the only administrator locked out.

Immediately after bootstrap:

1. Sign in as the new local Admin and open **Local users** in the web console.
2. Choose **Edit** on a local Admin account (either the initial Admin or a dedicated local emergency Admin), check **Break-glass Admin**, and save (or send `PATCH /api/v1/users/{name}` with `{"break_glass": true}`).
3. Store the break-glass credentials in your secret store and monitor the `break_glass` alert in [alerts](alerts.md#respond-to-a-notification) so every use of that account is reviewed.

Once an enabled local Admin with a password is marked break-glass, Decant refuses any change that would remove or disable the last one. If you use an external identity provider for daily sign-in, you can then switch local sign-in to emergency access only via `PUT /api/v1/local-sign-in` with `{"mode": "break_glass_only"}`.

### Recover administrator access from the host

If every administrator loses access to Decant, an operator with access to the host and SQLite database can reopen initial bootstrap to create a new local Admin:

1. Stop the Decant server cleanly.
2. Run `reopen-bootstrap` against the deployment's configuration file (from the host binary or by overriding the container command while keeping the configuration and `/var/lib/decant` storage mounted):

   ```sh
   decant reopen-bootstrap -config /etc/decant/config.json
   ```

   This removes the completed-bootstrap record, resets local sign-in mode to `all`, and writes `bootstrap_reopened` (plus `local_sign_in_changed` if the mode changed) to the audit log.
3. Start `decant serve -config /etc/decant/config.json` with `DECANT_BOOTSTRAP_TOKEN` set to a new secret of at least 32 characters.
4. Open the console over HTTPS and complete **Create the first Admin** (or call `POST /api/v1/bootstrap`).
5. Mark a local Admin as **Break-glass Admin**, remove `DECANT_BOOTSTRAP_TOKEN` from the deployment environment, and restore `break_glass_only` if your deployment uses it.

### Revoke access by disabling or deleting the account

Removing roles from a user or resetting their password does **not** end all of their credentials:

- **Pull tokens** (personal tokens used by package managers and container clients on the gateway) are not checked against a user's roles. Removing all roles from a person leaves their existing pull tokens working until they expire—up to 365 days (default 90 days)—or, for accounts linked to an identity provider, until `max_sign_in_age` (default 30 days) elapses.
- **API tokens** (personal tokens used on the management API) evaluate the user's current roles on each call, so removing roles removes role-based permissions, but the token itself remains valid for basic signed-in routes until revoked or expired.
- **Changing or resetting a password** deletes the user's active web sessions, but it does **not** revoke their pull tokens or API tokens.
- There is no administrator view listing another person's personal tokens (although an Admin can revoke a specific token by its ID via `DELETE /api/v1/tokens/{id}`).

To cut off a user's access immediately, **disable** or **delete** the account under **Local users** (see [local access](container.md#set-up-local-access)) or send `PATCH /api/v1/users/{name}` with `{"disabled": true}`. Disabling ends all active sessions and immediately blocks every pull token and API token until the account is enabled again. Deleting a local account removes all sessions and tokens and permanently reserves the username. If a user's password or workstation may be compromised, have them revoke their personal tokens in the console or disable their account.

### Choose an immutable OpenID Connect username claim

For each provider under `oidc_providers`, Decant defaults `username_claim` to `preferred_username`. The first time someone signs in through an OpenID Connect (OIDC) provider, Decant creates their permanent account name as `<id>:<username_claim>` and links it to the provider's `(issuer, subject)` pair. Existing accounts cannot be taken over because a duplicate name is refused.

However, the user list (`GET /api/v1/users`) does not show each account's OIDC issuer or subject. If your identity provider lets users edit `preferred_username` (or whatever claim `username_claim` names), a user could set their claim to a colleague's name and sign in first, claiming `<id>:<colleague>`. An administrator viewing only the name in Decant could then grant that account roles intended for the colleague.

Set `oidc_providers[].username_claim` to a claim that end users cannot edit at your identity provider (such as an administrator-managed username or immutable identifier). Prefer assigning roles through provider claims (`roles_claim` and `role_map`) rather than manual per-username role grants. See [OpenID Connect sign-in](sign-in.md) for full provider setup, claim mapping, and sign-in verification.

## Harden upstreams, storage, and registries

### Use HTTPS for all upstreams and advisory feeds

Use HTTPS for every package upstream (`repositories[].upstream`), every `repositories[].artifact_origins` target, and the Open Source Vulnerabilities (OSV) advisory feed (`osv.base_url`, which defaults to `https://osv-vulnerabilities.storage.googleapis.com`), just as the [registry guide](registry.md#configure-the-gateway) requires for OCI and Helm registries.

Over plain HTTP, anyone on the network path can replace a package along with the metadata checksums that verify it, or strip advisories from the OSV feed. Decant still allows plain HTTP for loopback testing and air-gapped mirrors, and logs a startup warning (printing scheme and host only, never credentials) for every non-loopback `http://` URL in `osv.base_url`, `repositories[].upstream`, and `repositories[].artifact_origins`. Check startup logs after configuration changes and avoid plain HTTP across any network you do not fully control.

### Understand Go module archive integrity and checksum verification

Unlike registries that publish a file digest in package metadata, `proxy.golang.org` publishes no file checksum for module `.zip` archives. Because there is no upstream file digest to verify on first download, Decant configures `go` repositories to compute and record the SHA-256 digest of the first complete `.zip` download locally, then serve those cached bytes for subsequent requests until the cache is purged.

Keep HTTPS enabled on your Go upstream so the first download is authenticated in transit, and keep the `go` command's normal verification enabled against `go.sum` and `sum.golang.org` (`GOSUMDB`). Because Decant answers `/sumdb/` requests with HTTP `404`, the `go` command contacts `sum.golang.org` directly to check module hashes.

### Understand PHP Composer archive integrity verification

When upstream Composer 2 metadata publishes a valid 40-character hexadecimal Secure Hash Algorithm 1 (SHA-1) `dist.shasum`, Decant verifies the downloaded archive bytes against that digest. Many Packagist packages—especially GitHub archive distributions—omit `dist.shasum` or leave it empty or `null`. Because Decant configures `composer` repositories with local hashing enabled (`AllowLocalHash`), Decant computes and records a local SHA-256 digest (`LocalSHA256`) on the first complete download when `dist.shasum` is absent, empty, or `null`, then serves those cached bytes on subsequent requests until the cache is purged. Keep HTTPS enabled on both `repositories[].upstream` and `repositories[].artifact_origins` (such as `https://codeload.github.com/`) so that first download is authenticated in transit.

If a version publishes a nonempty `dist.shasum` that is malformed (not a valid 40-character hexadecimal SHA-1 digest), Decant treats its archive as unusable and omits the version from served metadata (or omits its `dist` object for a metapackage). If a metadata document maps the same rewritten archive key (`dist/<vendor>/<package>/<version>/<reference>.<type>`) to entries with conflicting upstream URLs or integrity specifications, Decant rejects the archive lookup rather than serving ambiguous bytes.

### Isolate and monitor the blob cache volume

Decant limits each individual cached artifact or image blob to 4 GiB (and Helm chart archives to 16 MiB), but it has **no total disk budget and no automatic cache eviction**.

In addition, when an authorized consumer requests a container image manifest, Decant queues the image for background scanning *before* evaluating policy (except when an enforced rule blocks every version of that image name, in which case Decant refuses before resolving upstream or queueing a scan). The scan worker downloads the image configuration and layers into `blob_dir` to scan them offline, even if policy will refuse the manifest. No image bytes are ever served to the client before the decision, so enforcement holds, but a permitted consumer can still cause Decant to download and store images that policy refuses.

Give `blob_dir` its own dedicated, monitored filesystem or volume—separate from the root filesystem and from the SQLite database (`database`)—and alert on free space before the volume fills. Keeping the cache separate ensures disk exhaustion in `blob_dir` cannot stop SQLite writes, which would halt policy decisions and audit recording. Coordinate storage layout with the [backup and restore procedure](recovery.md#back-up-the-stopped-host).

### Prefer OCI mode over index mode for Helm

Decant supports Helm charts over OCI registries (`helm_mode: "oci"`, the default; see [pull container images and Helm charts](registry.md)) as well as traditional `index.yaml` HTTP chart repositories (`helm_mode: "index"`).

In `index` mode, Decant accepts `index.yaml` files up to 32 MiB and re-parses the entire YAML Ain't Markup Language (YAML) index under a repository-wide lock on every `index.yaml` request, serializing concurrent requests for that repository while parsing.

Use `oci` mode for Helm repositories whenever your upstream supports it. Limit `helm_mode: "index"` to small chart repositories.

### Account for upstream quotas on public container registries

Every tag-based OCI manifest request revalidates upstream regardless of `cache.metadata_ttl`, and Decant does not cache upstream registry bearer tokens—each upstream `401` challenge fetches a fresh token from the upstream token service.

When proxying a public registry that enforces anonymous pull or request quotas, a permitted consumer sending repeated tag requests can spend the gateway's shared upstream quota. Once the upstream begins returning errors, uncached pulls fail for all consumers, while cached manifest metadata can still be reused after an upstream failure, including a failed tag revalidation. Where possible, pull images by immutable digest, place an authenticated private mirror or pull-through cache upstream of Decant, or tighten Decant's `rate_limits`.

## Configure policy enforcement and understand its limits

### Use fail-closed where unscanned container images must not run

Decant's default `failure_mode` is `fail_open` (see [failure modes](registry.md#failure-modes) and [missing findings](architecture.md#missing-findings)).

When a Trivy image scan fails—for example, on an unsupported image or when Trivy's JSON output exceeds Decant's 64 MiB report cap—Decant retries the scan every 1 minute (with a 6-minute worker lease) and never moves the job to a terminal failed state. Under `fail_open`, an image whose scan always fails stays pending indefinitely and continues to be served unscanned with reason `pass_through_pending`.

Set `failure_mode` to `fail_closed` for `oci` (and `helm` if charts referencing unscanned images must also be blocked) anywhere unscanned images must not run. Monitor the `stalled_queue` and `fail_open` notifications in [alerts](alerts.md#respond-to-a-notification).

### Understand advisory severity ratings and keep malware hard-blocked

For OSV advisories (npm, Python Package Index (PyPI), Maven, NuGet, Go, RubyGems, Rust crates (Cargo), and PHP Composer), Decant reads severity **only** from GitHub's `database_specific.severity` field (`LOW`, `MODERATE`/`MEDIUM`, `HIGH`, `CRITICAL`). It does not parse Common Vulnerability Scoring System (CVSS) vectors. Any OSV advisory without that field is recorded as `unrated`.

By default, Decant's `thresholds` block at `high` and warn at `medium`, and leave `unrated_as` unset. When `unrated_as` is unset, an unrated finding alone triggers neither warn nor block, so a "block at High" setting allows unrated advisories through. This matters especially for Go, Rust crates, and PHP Composer:

- Records from the Go Vulnerability Database (`GO-`) do not carry GitHub's `database_specific.severity` field, so `GO-` advisories without a matching `GHSA-` record are **Unrated**.
- Many records from the RustSec Advisory Database (`RUSTSEC-`) without a matching `GHSA-` record also carry no GitHub severity rating and are **Unrated**.
- Records from the Drupal Advisory Database (`DRUPAL-`, such as `DRUPAL-CORE-` or `DRUPAL-CONTRIB-`) likewise carry no GitHub severity rating, so those without a matching `GHSA-` record are **Unrated**.

Because an ecosystem-specific entry under `thresholds` (such as `thresholds.go`, `thresholds.rubygems`, `thresholds.cargo`, or `thresholds.composer`) replaces the default threshold object entirely instead of merging with it, specify `block_at` (for example, `high`) and `warn_at` (for example, `medium`) alongside `unrated_as: high`. Leaving `block_at` unset leaves it empty and allows advisories through.

OSV malware advisories (`MAL-*`) are blocked regardless of severity rating only in enforcing repositories while `malware` remains in `hard_block_classes` (the default); report-only repositories still serve hard-blocked malware while logging the would-be block. **Always keep `malware` in `hard_block_classes`** when changing **Settings** or calling `PUT /api/v1/settings` (which replaces the entire settings document). If your policy also requires blocking or warning on unrated vulnerability advisories, set `unrated_as` in **Settings** (`thresholds.<ecosystem>.unrated_as`).

### Use all-versions rules or fail-closed for must-block packages

When a rule targets version ranges (`target.versions.ranges`), Decant parses each package version with the ecosystem's version comparer. If a version fails to parse, range rules do **not** match it; instead, Decant marks the version's data state as `unparseable`. Under `fail_open`, that version passes through—even past a `block_hard` range rule—with reason `pass_through_unparseable`.

In npm specifically, Decant's comparer enforces strict Semantic Versioning (rejecting non-canonical spellings such as leading zeros like `01.2.3` or a leading `=` like `=1.2.3`), whereas the npm adapter indexes whatever version keys an upstream package metadata document serves.

For any package that must be blocked reliably, either write the rule against all versions (`all: true`, which matches every version string without parsing) or set the ecosystem's `failure_mode` to `fail_closed` so unparseable versions are refused (`unverified_unparseable`). Monitor `fail_open` in [alerts](alerts.md#respond-to-a-notification), which fires whenever `pass_through_unparseable` occurs.

### Reserve internal package names

In a dependency confusion attack, someone publishes a package on a public registry using a company's internal package name. When an enforced rule blocks every version of a package name or prefix for the requesting caller, Decant refuses the request before reading anything from the upstream registry or its own metadata cache. That keeps internal names from being sent to public registries.

**How to reserve a name or prefix.** On the **Rules** page, choose the **Ecosystem** (and optionally a **Repository**), set **Package match** to **Name prefix** (or **Exact name**)—for example, `@acme/` for an npm scope or `com.acme.` for Maven—set **Versions** to **All versions**, and set **Action** to **Block** or **Hard block**. A **Policy admin** (a role permitted to manage policy rules) can save a **Block** rule, while only an **Admin** can save a **Hard block** rule; use **Block** for a prefix that may need exceptions, because an `allow` rule cannot override a **Hard block**. Select **Dry-run**, review the impact, and select **Add rule**.

Include the separator at the end of a prefix: a prefix matches every name that starts with it, so `acme` would also match unrelated public packages such as `acme-tools-by-someone-else`. Decant matches names in each ecosystem's normalized form (for example, Go module paths, NuGet package names, and Composer `vendor/package` names are lower-cased, Cargo crate names are lower-cased with `_` turned into `-`, PyPI names collapse runs of `-`, `_`, and `.` to `-` in lower case, while npm, Maven, and RubyGems names stay case-sensitive; see the ecosystem sections below and [Rules](desktop-guide.md#rules)).

To add the same rule through the management API, send `POST /api/v1/rules`:

```json
{
  "target": {
    "ecosystem": "npm",
    "name": {"kind": "prefix", "value": "@acme/"},
    "versions": {"all": true}
  },
  "scope": {"kind": "everyone"},
  "action": "block",
  "reason": "Reserve internal npm scope"
}
```

**When it applies.** Decant refuses by name alone only when an enforced rule blocks every version of that name for the caller. It falls back to asking upstream as usual when:

- The repository is in **report-only mode** (which records policy decisions without applying them, so the name is still sent upstream).
- The rule targets only specific versions or a version range rather than all versions.
- The rule does not match that caller or has expired.
- A higher-ranking `allow` rule (including an approved exception) lets at least one exact version through, or targets a version range (even if other rules block that whole range). Either way, Decant does not refuse by name alone and handles the request normally—answering from its cache or contacting upstream—so an exception inside a reserved prefix can still send that package name upstream.

**What package clients receive:** In name-only refusals, clients that print the package and version show `*` in place of the version.

- **Package metadata requests** (npm, PyPI, Maven, NuGet, RubyGems, Cargo, and Composer): HTTP `404` with a JSON error body whose message is `decant: NAME is blocked at every version (rule_block) (request ID ID)` (using `rule_block_hard` for a **Hard block** rule, and inserting `, details at URL` before `(request ID ID)` when `public_url` is set). Decant returns `404` rather than `403` because `uv` and Composer stop checking all other configured package sources after a `403`, whereas on `404` they continue to your internal source. This fallback behavior was tested with `uv`, Composer, NuGet, Maven, and Gradle, each configured with Decant and an internal source.
- **Direct file downloads:** HTTP `403` in the client's usual refusal format (PyPI answers with a redirect to a refusal page that returns `403`, as it does for every refusal).
- **Go modules:** HTTP `403` for every module request, because on a `404` the `go` command falls back to the next `GOPROXY` entry or to the module's own host. This includes `.info` and `.mod` files, which normally pass through without a policy check or an audit event; for a module blocked at every version, `.info` and `.mod` are refused and audited too. As a result, a Go build whose module graph mentions a blocked module fails when `go` requests its `.mod` file from Decant, even if the build never uses that module's code. A build is unaffected only if it never requests the blocked module from Decant (for example, when everything it needs is already in the local module cache); caching only the `.mod` file is not enough, because `.info` and `.zip` requests are refused too. Use a version-specific rule if the module graph must still load.
- **RubyGems legacy gemspecs:** `/quick/Marshal.4.8/<file>.gemspec.rz` receives the same name-only check under the same rule, returning HTTP `404` and writing an audit event when blocked at every version.
- **Container images and OCI-mode Helm charts:** HTTP `403` with registry error code `DENIED`.

**Audit events and Request lookup.** Each name-only refusal writes one `artifact_refused` audit event with the package name and matching rule, and no version (because Decant did not ask upstream which versions exist); a file already in the cache is refused with its version recorded, as before. It does not write a `metadata_filtered` event listing every version for that name. Opening the request ID in **Request lookup** shows the recorded decision and directs you to **Look up a package version** on **Request lookup** to check a single version or request an exception—or, for a Helm chart (which **Look up a package version** does not support), to a **Policy admin**.

**Limits:**

- **Indexed Helm repositories (`helm_mode: "index"`):** are not covered. Decant reads the whole `index.yaml`, and a chart archive listed in that index is downloaded from upstream before policy is applied (those chart names come from the upstream's own published index).
- **Exceptions for OCI-mode Helm charts:** a developer cannot request an exception from the request page for an OCI-mode Helm chart blocked at every version, because evaluating the chart's referenced images would require reading the chart upstream. A **Policy admin** can add an `allow` rule directly when the chart is blocked by a **Block** rule (an `allow` rule cannot override a **Hard block**).
- **Images referenced inside a chart:** Decant resolves an image that a chart names only when it belongs to a configured image repository, and that lookup can go upstream even if a rule blocks the image's name.
- **Traffic outside Decant:** a rule protects only requests that go through Decant. A client that also has the public registry configured directly still sends internal names there itself.
- **Lockfile checks and `npm audit`:** evaluate local data only and never send package names upstream.

### Block direct egress to prevent npm URL and Git dependency bypasses

Decant's npm adapter rewrites only `dist.tarball` (and optionally adds `deprecated` warnings) when rendering package metadata. All dependency fields (`dependencies`, `optionalDependencies`, `devDependencies`, and related fields) pass through unchanged.

If an allowed npm package version declares a direct URL tarball or Git dependency, the npm client fetches that dependency directly from the external host with no Decant policy check and no audit event.

Do not rely on Decant alone to prevent direct fetches from external hosts. Block direct outbound internet egress from build hosts and developer environments where policy enforcement is required, allowing package traffic only through Decant.

### Prevent Go proxy bypasses and understand Go matching limits

When enforcing policy for Go modules, watch for four Go-specific bypass paths and matching limits:

- **Do not use the pipe (`|`) separator in `GOPROXY`.** Configuring `GOPROXY=<decant>|direct` tells the `go` command to fall back to the upstream source repository on **any** error, including Decant's HTTP `403` refusal. Use `GOPROXY=<decant>` alone, or use the comma separator (`GOPROXY=<decant>,direct`), which falls back only on HTTP `404` or `410` and never on `403`. Combine this with egress controls that block direct internet access from build hosts and developer machines.
- **Keep `GOPRIVATE` and `GONOPROXY` narrow.** `GONOPROXY` controls which modules bypass `GOPROXY` (and therefore skip Decant, with no policy check and no audit event). It defaults to the value of `GOPRIVATE`, so setting `GOPRIVATE` also bypasses Decant unless you explicitly override `GONOPROXY` (for example, `GONOPROXY=none`).
- **Go toolchain downloads are not matched to `stdlib` or `toolchain` advisories.** Decant serves `golang.org/toolchain` like any other module and does not match it to OSV `stdlib` or `toolchain` entries, so Decant does not flag vulnerable Go toolchain downloads.
- **Module paths are normalized to lower case for policy and advisories.** Rules, advisories, and audit events normalize Go module paths to lower case, while cached files remain distinct by exact case. Two module paths that differ only in letter case share the same rules and advisories—including `allow` rules.

### Prevent RubyGems and Bundler bypasses and understand index limits

When enforcing policy for Ruby gems, account for four RubyGems and Bundler behaviors:

- **Bundler mirrors cover only the configured source host, and local or alternative sources bypass Decant.** Setting `mirror.https://rubygems.org` (or `BUNDLE_MIRROR__HTTPS://RUBYGEMS__ORG/`) redirects only `https://rubygems.org` requests to Decant. Dependencies declared with `git:` or `path:` sources, other explicit `source "..."` hosts in a `Gemfile`, `gem install --source` commands pointing elsewhere, and pre-cached gems (such as `vendor/cache` or a local gem cache) bypass Decant with no policy check and no audit event. Block direct outbound internet egress from build hosts and developer environments where policy enforcement is required, allowing gem traffic only through Decant.
- **Compact Index filtering, legacy Marshal indexes, and `.gem` checksum verification.** Decant filters `/info/<gem>` per version—omitting withheld versions while leaving allowed version lines unchanged, ignoring `Range` headers, and stripping upstream `ETag`, `Digest`, and `Repr-Digest` validators. When a client downloads `/gems/<name>-<version>[-<platform>].gem`, Decant verifies the archive's SHA-256 digest against the `checksum:` field in `/info/<gem>` and refuses tampered archives with HTTP `502` without caching them. By contrast, Decant streams `/versions`, `/names`, and the legacy Marshal index endpoints (`/specs.4.8.gz`, `/latest_specs.4.8.gz`, `/prerelease_specs.4.8.gz`, and `/quick/Marshal.4.8/<file>.gemspec.rz`) as unfiltered pass-through responses—except that `/quick/Marshal.4.8/<file>.gemspec.rz` is refused before contacting upstream when an enforced rule blocks every version of that gem (see [Reserve internal package names](#reserve-internal-package-names)). Otherwise, policy is evaluated when the client requests the `.gem` file itself, which Decant always checks against `/info/<gem>`. In report-only repositories, Decant keeps blocked versions in `/info/<gem>` metadata and serves `.gem` archives that would otherwise be refused while recording the would-be decision in the audit log. Unsupported paths—including the retired `/api/v1/dependencies` endpoint and non-`GET`/`HEAD` requests such as publishing—return HTTP `404`.
- **Keep pull tokens out of `Gemfile` and use HTTPS on Decant Server.** For repositories where anonymous access is disabled or the client's source address is outside an allowed anonymous range, Decant Server's RubyGems adapter challenges unauthenticated requests with HTTP `401` and `WWW-Authenticate: Basic realm="decant"`. Configure Bundler credentials per host with `bundle config set --local <url> "__token__:$DECANT_TOKEN"` (which writes to `.bundle/config`) or the equivalent `BUNDLE_<HOST>` environment variable, and pass `--clear-sources --source "https://__token__:${DECANT_TOKEN}@<host>/<repo>/"` when invoking `gem install`. Never commit pull tokens into `Gemfile` or `.bundle/config`, and use HTTPS outside loopback testing.
- **Gem names are case-sensitive.** Unlike PyPI or NuGet, RubyGems names are kept as written (letter case, `-`, and `_` are distinct), so rules must match the exact gem name.

### Prevent Cargo bypasses and configure credentials

When enforcing policy for Rust crates, watch for Cargo-specific bypass paths and client behaviors:

- **Source replacement redirects only `crates.io`.** Setting `[source.crates-io] replace-with = "decant"` (pointing `[source.decant]` to `sparse+...`) routes only `crates.io` downloads through Decant. Git dependencies (`git = ...`), path dependencies (`path = ...`), alternative registries configured directly under `[registries]`, `cargo install --git`, and pre-populated `CARGO_HOME` caches all bypass Decant with no policy check and no audit event. Block direct outbound internet egress from build hosts and developer environments so Cargo cannot reach external registries or Git hosts directly.
- **Lockfiles, offline builds, and checksum verification.** Cargo's `--offline` flag blocks network access—so Cargo uses local caches without contacting Decant—while still permitting dependency resolution and `Cargo.lock` updates; `--locked` requires an existing `Cargo.lock` that needs no changes; and `--frozen` combines both. When Cargo downloads a `.crate` tarball through Decant, Cargo verifies the `cksum` SHA-256 digest from the sparse index against the downloaded `.crate` file.
- **Configure Cargo's token credential provider for Decant Server.** On Decant Server, configure `[registries.decant]` alongside `[source.crates-io]` and export the pull token in `CARGO_REGISTRIES_<NAME>_TOKEN` (for example, `CARGO_REGISTRIES_DECANT_TOKEN` for a registry named `decant`):

  ```toml
  [source.crates-io]
  replace-with = "decant"

  [registries.decant]
  index = "sparse+https://<gateway>/<repository>/"
  credential-provider = "cargo:token"
  ```

  When a client sends a credential, Decant's `config.json` includes `"auth-required": true` with `Cache-Control: private, no-store` and `Vary: Authorization`. If an unauthenticated request reaches a protected repository, Decant answers HTTP `401` with `WWW-Authenticate: Cargo realm="decant"` so Cargo retries with its configured credential provider. Do not send credentials to Decant Desktop, which accepts only anonymous loopback pulls.

### Prevent PHP Composer bypasses, authenticate pulls, and understand limits

When enforcing policy for PHP Composer 2, account for five Composer-specific bypass paths, protocol limits, and authentication details:

- **Regenerate existing `composer.lock` files through Decant.** A `composer.lock` file generated without Decant embeds upstream `dist` archive URLs directly. Running `composer install` against that lockfile downloads archives straight from upstream hosts, bypassing Decant with no policy check and no audit event, until you regenerate or update the lockfile through Decant.
- **Disable `packagist.org` explicitly.** Omitting `"packagist.org": false` from Composer's `repositories` configuration leaves Packagist enabled as a fallback, letting Composer resolve or download packages directly from Packagist.
- **Control non-Composer repositories, `--prefer-source`, and local caches.** Version Control System (VCS), `path`, and `artifact` repositories declared in `composer.json` bypass Decant. Because Decant strips `source` blocks and `dist.mirrors` from served `p2/<vendor>/<package>.json` metadata (and copies only package lists, advisory and filter settings, and client notices from the upstream `packages.json`, dropping `mirrors`, legacy Composer 1 provider fields, and anything it does not recognize), `--prefer-source` clones directly from source repositories only when source metadata is still available—such as from an existing `composer.lock` or another configured repository. A local repository definition or pre-cached archive in `COMPOSER_CACHE_DIR` can also satisfy an install without contacting Decant. Block direct outbound internet egress from build hosts and developer machines where policy enforcement is required, and clear or isolate `COMPOSER_CACHE_DIR` in clean builds. Note that Decant preserves `security-advisories` and `filter` entries in `packages.json` and resolves their relative URL fields against the upstream host, so restricting client outbound traffic solely to Decant can prevent Composer's optional client-side advisory and filter requests.
- **Branch metadata (`~dev.json`) is not supported.** Decant serves Composer 2 release metadata (`p2/<vendor>/<package>.json`) and rejects `p2/<vendor>/<package>~dev.json` branch metadata requests (as well as Composer 1 provider paths). Pin dependencies to tagged releases rather than dev branches when routing through Decant.
- **Authenticate pulls to Decant Server with HTTP Basic credentials.** When anonymous access is disabled for the repository or the requesting source address is outside an allowed anonymous range, Decant Server challenges unauthenticated Composer requests with HTTP `401` and `WWW-Authenticate: Basic realm="decant"`. Supply a pull token through Composer's `auth.json` (`http-basic` for your gateway host) or the `COMPOSER_AUTH` environment variable using `__token__` as the username and the token secret as the password (`__token__:<secret>`). Do not commit credentials into `composer.json`.

### Schedule audit exports before the retention cutoff

When [audit retention](audit-history.md#enable-retention) is enabled (`audit_retention`), starting a new [audit export](audit-history.md#export-a-snapshot) (`POST /api/v1/audit/export` without a `cursor`) whose `since` timestamp is earlier than the current retention cutoff returns HTTP `400`.

Resuming an already-started export with its saved `cursor` continues to work until the snapshot's 24-hour expiry, even if the cutoff advances in the meantime. Because active export snapshots protect their matching events from deletion, rejecting new exports before the cutoff prevents repeated exports from stalling pruning indefinitely (pruning lags by at most about 24 hours).

Schedule automated export jobs well before events reach the retention cutoff, and keep database backups for any history older than your retention window.

## Guidance for exception approvers

Exceptions use dual control: nobody can approve or deny their own request. An approved exception creates an ordinary exact-version `allow` rule scoped to the requester for up to 90 days from approval (the API defaults to 30 days when a request omits the duration, while the web console prefills 24 hours; approvers can shorten the lifetime). No exception can override a hard-block rule (`block_hard`), a class listed in `hard_block_classes`, or incomplete findings when the ecosystem is set to `fail_closed`. Decant blocks exception requests when a malware finding is already present, though approval does not recheck eligibility (except for Helm chart exceptions tied to a `request_id`); once approved, malware findings stay blocked only in enforcing repositories while `malware` remains in `hard_block_classes` (report-only repositories still serve hard-blocked malware while logging the would-be block).

Before approving an exception, check two behaviors that can grant broader access than the request text suggests:

- **An exception covers every version spelling that compares equal.** Decant matches exact versions using the ecosystem's version comparer, not only literal string equality. For example, in npm, NuGet, Go, Cargo, and Helm, build metadata after `+` does not change equality (`1.2.3` also matches `1.2.3+build1`, and in Go `v2.0.0` also matches `v2.0.0+incompatible` and `1.5.2` matches `v1.5.2`); in PyPI, NuGet, and RubyGems, equivalent numeric forms such as `1.0` and `1.0.0` compare equal (and in RubyGems, hyphenated prereleases such as `1.0.0-alpha` compare equal to `1.0.0.pre.alpha`). Make sure allowing every equivalent spelling is acceptable for that package.
- **An exception for a currently unblocked version waives future threshold findings.** Except for Helm chart exceptions tied to a `request_id` (which require a current chart block and complete image coverage), Decant allows users to request exceptions for package versions that are not currently blocked. Approving such a request writes an `allow` rule that overrides baseline severity thresholds for up to 90 days—pre-emptively waiving future findings that arrive during that window unless blocked by a `block_hard` rule or a class still listed in `hard_block_classes` (so future malware stays blocked only while `malware` remains in `hard_block_classes`). Before approving, check the requested versions with **Explain** (the console breakdown of why a version is allowed or blocked) to confirm each version is actually blocked today for the reason given, shorten the expiry to what is needed, and deny speculative requests.
