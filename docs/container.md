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

## Automatic releases

Pull requests build and smoke-test a disposable image. Each push to `main`, including a PR merge, queues a release. GitHub Actions checks Go (tests and `govulncheck`), licences, the committed console build and the pushed commits for secrets (gitleaks) before publishing. Only the publish job has write access to Git tags and packages.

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
