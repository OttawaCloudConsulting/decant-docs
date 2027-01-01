---
icon: decant/package
---

# Run the Decant image

For a single workstation, see Decant Desktop for [macOS](desktop.md), [Linux](desktop-linux.md), or [Windows](desktop-windows.md).

Use the public Linux amd64 image from GitHub Container Registry (`ghcr.io/ottawacloudconsulting/decant-server`). No authentication is required to pull it. For example, to check a published version, run

```sh
docker run --rm ghcr.io/ottawacloudconsulting/decant-server:<version> version
```

For deployment, copy the full `ghcr.io/ottawacloudconsulting/decant-server@sha256:…` digest reference from the publishing job summary in GitHub Actions (see the [hardening guide](hardening.md#pin-the-container-image) for why). The package contains a single platform manifest with the Git commit and version in its labels. It includes no separate BuildKit attestation. The image runs as UID and GID 65532. The default command is `decant serve -config /etc/decant/config.json`.

- Mount the configuration read-only. Bind the API and gateway to separate container ports. Terminate TLS at the proxy and restrict direct listener access.
- Mount persistent writable storage at `/var/lib/decant` for the database and blob directory. Run one instance. Allow writes to `/tmp` for scanning. Take a [stopped backup](recovery.md) before upgrades.
- Supply `DECANT_BOOTSTRAP_TOKEN` from a secret for initial setup. Remove it from the environment after bootstrap.
- For the Home watchlist, allow outbound HTTPS to the [CISA KEV catalog](https://raw.githubusercontent.com/cisagov/kev-data/develop/known_exploited_vulnerabilities.json). Decant fetches the public catalog on demand, caches it in memory for an hour and retries failures after five minutes. During an outage it labels the last successful copy as stale for up to 24 hours. Package names and pull history stay in Decant. The feed does not affect enforcement.
- The image includes the embedded console, `trivy` and `cache-inventory`. For [Docker or Helm](registry.md), provision the Trivy database separately and keep it current. Override the entrypoint with `trivy` for a database update job. The image contains no shell.
- decant is licensed under AGPL-3.0-or-later. The image carries that licence and the licence and notice files of everything else in it under `/usr/share/licenses/`: the Go modules in `decant` and `cache-inventory`, Trivy and the modules in it, and the CA bundle. [THIRD_PARTY_NOTICES.md](https://github.com/OttawaCloudConsulting/decant-server/blob/main/THIRD_PARTY_NOTICES.md) says where the source of each is. The build collects these files from the binaries and fails if a module has none.

## Set up local access

On a fresh database, open the console over HTTPS. Paste the deployment’s `DECANT_BOOTSTRAP_TOKEN` (at least 32 characters) into **Create the first Admin**. Choose a username such as `alex` and confirm a password of at least 15 characters. The names `admin` and `anonymous` are reserved. Sign in with the new account, then remove the bootstrap token from the deployment.

Open **Local users** to create an account. Choose **Edit** to change its display name, roles or access, reset its password or delete it. Security Analysts can view local users. Only Admins can change them. Disable an account for a temporary suspension. Deleting it also removes all sessions and tokens and permanently reserves its username.

On upgrade, identity migration 9 creates the table of reserved usernames automatically. Existing accounts and sessions stay in place.

To let people sign in through an external identity provider after local setup, see [OpenID Connect sign-in](sign-in.md).

## Add a package repository

Decant Server has no built-in repository defaults. Every repository you want the gateway to serve must be declared in `repositories` inside `/etc/decant/config.json` with its `id`, `ecosystem`, and `upstream`. The gateway serves package repositories—npm, Python Package Index (PyPI), Maven, NuGet, Go modules, Ruby gems, Rust crates (Cargo), PHP packages (Composer 2), and index-mode Helm—under `/<id>/`, while Open Container Initiative (OCI) container image repositories and OCI-mode Helm charts are served under `/v2/<id>/`.

### Go modules

Add an entry to `repositories` in `config.json`:

```json
{
  "id": "go",
  "ecosystem": "go",
  "upstream": "https://proxy.golang.org/"
}
```

Issue a repository-scoped pull token for the Go repository and configure Go clients over Hypertext Transfer Protocol Secure (HTTPS) using `~/.netrc` (`_netrc` on Windows) rather than embedding credentials in the `GOPROXY` Uniform Resource Locator (URL):

```text
machine packages.example.org
login __token__
password <token>
```

Restrict the file permissions on `~/.netrc` to your user (for example, `chmod 600 ~/.netrc`), then point `GOPROXY` at Decant alone:

```sh
export GOPROXY=https://packages.example.org/go/
```

Keep three Go client details in mind:

- Go reads `.netrc` only for HTTPS requests, never plain Hypertext Transfer Protocol (HTTP).
- Go 1.27.5 matches the `machine` entry against the host, including `:port` when the gateway runs on a non-default port (for example, `machine packages.example.org:8443`).
- Never place a pull token in the `GOPROXY` URL, and do not append `|direct` (which tells `go` to bypass Decant and fetch directly from source repositories on proxy errors).

### Ruby gems

Add an entry to `repositories` in `config.json`:

```json
{
  "id": "rubygems",
  "ecosystem": "rubygems",
  "upstream": "https://rubygems.org/"
}
```

Decant serves the repository under `/<id>/` (for example, `https://packages.example.org/rubygems/`).

Issue a repository-scoped pull token for the RubyGems repository, then configure Bundler to mirror `https://rubygems.org` to Decant and store the pull token in Bundler's configuration under the full mirror URL rather than in `Gemfile`:

```sh
bundle config set --local mirror.https://rubygems.org https://packages.example.org/rubygems/
bundle config set --local https://packages.example.org/rubygems/ "__token__:<token>"
```

For a single command without modifying `.bundle/config`, set the mirror in the environment (paired with credentials in a private Bundler config file):

```sh
env 'BUNDLE_MIRROR__HTTPS://RUBYGEMS__ORG/=https://packages.example.org/rubygems/' bundle install
```

Keep three Ruby client details in mind:

- Keep pull tokens out of `Gemfile`, `Gemfile.lock`, and shell history.
- Extra `source`, `git:`, or `path:` entries in a `Gemfile` bypass the `rubygems.org` mirror and do not pass through Decant.
- For the `gem` command-line interface (CLI), pass `--clear-sources --source https://packages.example.org/rubygems/` so `gem` does not fall back to `https://rubygems.org/`.

### Rust crates (Cargo)

Add an entry to `repositories` in `config.json`:

```json
{
  "id": "cargo",
  "ecosystem": "cargo",
  "upstream": "https://index.crates.io/",
  "artifact_origins": {
    "https://static.crates.io/crates/": "https://static.crates.io/crates/"
  }
}
```

Decant Server serves the repository under `/<id>/` using Cargo's sparse index protocol (`sparse+https://<host>/cargo/`). The `artifact_origins` entry authorizes Decant to fetch `.crate` archives from `https://static.crates.io/crates/`, which is the download host advertised in the `crates.io` index `config.json`.

Issue a repository-scoped pull token for the Cargo repository, configure Cargo to replace `crates-io` with Decant in `.cargo/config.toml` (or a temporary file passed with `--config`), and supply the token through `CARGO_REGISTRIES_DECANT_TOKEN`:

```toml
[source.crates-io]
replace-with = "decant"

[registries.decant]
index = "sparse+https://packages.example.org/cargo/"
credential-provider = "cargo:token"
```

```sh
export CARGO_REGISTRIES_DECANT_TOKEN="<token>"
```

Git dependencies, path dependencies, and other `[registries]` entries bypass Decant.

### PHP packages (Composer 2)

Add an entry to `repositories` in `config.json`, including `artifact_origins` so Decant can fetch GitHub-hosted distribution archives from `codeload.github.com`:

```json
{
  "id": "composer",
  "ecosystem": "composer",
  "upstream": "https://repo.packagist.org/",
  "artifact_origins": {
    "https://codeload.github.com/": "https://codeload.github.com/"
  }
}
```

Decant leaves a version out of the package metadata when its archive is neither under `upstream` nor under a listed origin. With only `codeload.github.com` listed, packages whose archives live on another host, such as GitLab or Bitbucket, therefore have no installable versions. You can add another host to `artifact_origins`, but archive addresses that need a query string, which GitLab uses, are not supported.

The gateway serves this repository under `/<id>/` (for example, `https://packages.example.org/composer/`).

Issue a repository-scoped pull token for the Composer repository and configure HTTP Basic authentication in Composer's `auth.json` (in `COMPOSER_HOME` or your project directory, with permissions restricted to your user via `chmod 600`):

```json
{
  "http-basic": {
    "packages.example.org": {
      "username": "__token__",
      "password": "<token>"
    }
  }
}
```

Point `composer.json` at Decant and disable the default Packagist repository so Composer does not fall back to `repo.packagist.org`:

```json
{
  "repositories": [
    { "packagist.org": false },
    { "type": "composer", "url": "https://packages.example.org/composer/" }
  ]
}
```

If the project already has a `composer.lock`, regenerate or update it through Decant (for example, with `composer update`) because existing lockfiles embed upstream archive URLs that bypass Decant during `composer install`.

## Configure bug reporting

By default, **Report a bug** in the web console prepares a reviewable link to Decant's public GitHub issue form. Administrators can redirect or disable it with the top-level `bug_report_url` key in `/etc/decant/config.json`:

```json
{
  "bug_report_url": "https://tracker.example.com/new"
}
```

- **Omitted or `""` (default):** links open the public GitHub bug report form with reviewed diagnostic details. Set `"off"` instead to disable bug reporting.
- **An absolute `http` or `https` URL with a host and no user name or password:** the review page opens that exact address with no details added (every signed-in user can see it), keeps **Copy diagnostics** so users can paste details manually, and sends nothing to GitHub.
- **`"off"`:** removes all **Report a bug** links, the review page, and its `/api/v1/bug-report` Application Programming Interface (API) route.

Any other value stops Decant from starting with an error naming `bug_report_url`. Changing `bug_report_url` requires a restart. For what the review page includes and how users collect logs, see [Report a bug](report-a-bug.md).

## Plan memory and disk

Each configured ecosystem backed by Open Source Vulnerabilities (OSV)—`npm`, `PyPI`, `Maven`, `NuGet`, `Go`, `RubyGems`, `crates.io`, and `Packagist` (PHP packages)—adds advisory records to the SQLite database; Decant Server skips OSV source creation for OCI and Helm repositories. Downloaded package archives and artifacts are cached in `blob_dir`. The table below records measured Decant Server resource usage on Linux `x86_64` (`go1.27.5`, 10 samples), with Decant Desktop figures noted where measured.

| Ecosystem | Advisory database growth | Post-sync heap usage after initial load | Peak resident set size (RSS) during client run |
| --- | --- | --- | --- |
| `go` (Go modules) | `4.39 MiB` (`4.391 MiB` / `4,603,904` bytes) for the full OSV `Go` export (10,299 records, 13.4 MB `all.zip`) | `40.1 MiB` measured post-sync heap usage (maximum `HeapInuse` sampled after each sync completes: `40.05 MiB` in `BenchmarkPerfOSVGoFirstLoad`; first load time `127.1 ms`) | `76.2 MiB` median (`76.24 MiB` across 10 cold 109-module `go mod download` runs); `84.1 MiB` (`88,195,072` bytes) in a single observation started concurrently with the initial advisory load (`client-during-load.txt`, `feed=unavailable`) |
| `rubygems` (Ruby gems) | `3.238 MiB` average SQLite database growth per operation (fresh database including write-ahead log (WAL) and shared-memory (SHM) files) for the OSV `RubyGems` export (`all.zip` `5,502,179` bytes) | `23.98 MiB` measured post-sync heap usage (maximum `HeapInuse` sampled after each sync completes in `BenchmarkPerfOSVRubyGemsFirstLoad`; first load time `44.91 ms`) | `79.76 MiB` median for Decant Server across 10 `ruby-load` client replay runs (down `-19.8%` from `99.40 MiB` baseline); Decant Desktop measured `239.2 MiB` on Linux (down `-10.9%` from `268.6 MiB` baseline) and `170.3 MiB` on macOS (Apple M2 Max, down `-15.0%` from `200.3 MiB` baseline) |
| `cargo` (Rust crates) | `1.195 MiB` average per operation for the full OSV `crates.io` export (3,391 records, `4.22 MB` / `4,217,195`-byte `all.zip`; fresh SQLite database including Write-Ahead Log (WAL) and shared-memory (SHM) files) | `16.27 MiB` measured post-sync heap usage (`HeapInuse` in `BenchmarkPerfOSVCargoFirstLoad`; first load time `34.70 ms`) | `83.11 MiB` median (`ClientRun/cargo/decant`, 10 samples; `-25.0%` vs `110.83 MiB` baseline); Decant Desktop on Linux peak RSS `264.8 MiB` (`-7.4%` vs `285.8 MiB` baseline) |
| `composer` (PHP packages) | `16.17 MiB` average SQLite database growth per operation on a fresh database including Write-Ahead Logging (WAL) and shared-memory (SHM) files (`PerfOSVComposerFirstLoad`, pinned 2026-12-30 OSV `Packagist` export) | `40.12 MiB` measured post-sync heap usage (`HeapInuse` in `PerfOSVComposerFirstLoad`; first load time `161.1 ms`) | `108.6 MiB` median for Decant Server (down `-52.8%` from `230.1 MiB` baseline across 10 cold `composer-load` runs); `279.5 MiB` for Decant Desktop on Linux (down `-30.6%` from `402.8 MiB` baseline) |

**Measurement method:** Offline recorded upstreams and pinned OSV snapshots served locally via `scripts/load-runner`, measuring peak process RSS across 10 fresh-cache rounds of each client workload—the 109-module `go mod download` workload (~`95 MiB` / `94.88 MiB` across 109 `.zip` archives, `99,487,698` bytes total), the `ruby-load` `bundle cache --no-install` replay (`129` lockfile artifacts totaling `78,466,560` bytes out of `130` recorded `.gem` files totaling `78,893,056` bytes, including `bundler-4.1.4.gem`, across `489` total recorded files totaling `107.17 MiB` / `112,376,317` bytes), the `cargo-load` replay (`312` recorded index files totaling `25.11 MiB` / `26,326,245` bytes and `268` `.crate` artifacts totaling `34,391,364` bytes), and the 107-package `composer-load` replay (`232` recorded files totaling `25.07 MiB` / `26,289,596` bytes)—and SQLite database growth via `BenchmarkPerfOSVGoFirstLoad`, `BenchmarkPerfOSVRubyGemsFirstLoad`, `BenchmarkPerfOSVCargoFirstLoad`, and `BenchmarkPerfOSVComposerFirstLoad`. The Rust crates and PHP packages figures were measured before that work was rebased onto the Ruby gems advisory loader.

Plan `blob_dir` disk capacity separately for the distinct package and module archives your teams pull, because Decant does not evict cached blobs automatically. See [isolate and monitor the blob cache volume](hardening.md#isolate-and-monitor-the-blob-cache-volume).

## Automatic releases

GitHub Actions plans verification checks from the paths changed in each pull request (PR) or push. Every run scans the event's commits for secrets with `gitleaks`. Normally, path selection runs Go checks (tests, `govulncheck`, and licences), web console checks (including verifying the committed console build), and desktop checks for the areas touched, and on pull requests builds and smoke-tests a disposable container image when image-affecting files (such as `Dockerfile`, `go.mod`, `go.sum`, `scripts/image/`, `cmd/decant/`, `internal/api/`, `internal/ui/`, or `scripts/cache-inventory/`) change. Changes under `web/` alone trigger web console verification without triggering the container image build. Changes under `.github/workflows/` or `scripts/ci/`, or runs where a diff is unavailable, trigger all checks. Each push to `main`, including a PR merge, queues a release; if a passing same-repository PR run within the last 24 hours already verified the exact same base commit, Git tree, and required checks (and workflow files did not change), GitHub Actions reuses that PR verification instead of rerunning those checks before publishing. Only the publish job has write access to Git tags and packages.

For squash merges, put the change type in the final commit title. The highest applicable bump across all commits since the highest stable tag wins. Prerelease tags do not affect the calculation.

| Commit message | During 0.x | From 1.0.0 |
| --- | --- | --- |
| `feat: ...` or `feat(helm): ...` | Minor | Minor |
| `type!: ...`, `type(scope)!: ...` or a `BREAKING CHANGE:` or `BREAKING-CHANGE:` footer | Minor | Major |
| Anything else, including fixes, documentation and CI changes | Patch | Patch |

Without a stable tag, the starting point is `0.0.0`. Reserve `1.0.0` for an explicit release of the stable public interface. Document required migrations before merging. To preview the next tag locally, run `python3 scripts/image/next-version.py` with full history and tags.

After the image passes its local smoke test, the job pushes an annotated Git tag such as `v0.2.0` and publishes `0.2.0` in the same run. It pulls the image back and tests both listeners by digest. Use the digest in the job summary for deployment.

If publication fails, rerun the failed job. A tagged commit reuses its version, and an existing image must pass verification against the commit and version. An older untagged commit already covered by a later release is skipped.

## Manual releases

To test a prerelease or explicitly start the stable series, push an annotated version tag on a reviewed commit from `main`. Choose an unused version.

```sh
git fetch origin main --tags
tag=v0.3.0-rc.1
git tag -a "$tag" origin/main -m "Decant $tag"
git push origin "refs/tags/$tag"
```

Only full [SemVer](https://semver.org/) versions that fit a container tag are accepted. Build metadata containing `+` is rejected to prevent ambiguous mappings. There are no moving major, minor or `latest` tags. Never move an existing Git tag or replace a published version. If a published image needs a correction, release a new version.

To test the same build locally from the repository root, run

```sh
scripts/image/test-version.sh
scripts/image/test-release.sh
scripts/image/build.sh v0.0.0-dev decant:dev
```
