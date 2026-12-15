# Pull container images and Helm charts

Decant serves read-only OCI registries on the gateway listener. Use a separate repository ID for each upstream and ecosystem. The first Helm transport is OCI. Clients must specify a version.

## Configure the gateway

Add these fields to an existing server configuration, keeping existing repositories. Replace the example chart registry with one reachable by the gateway.

```json
{
  "gateway_url": "https://packages.example.org",
  "trivy_cache_dir": "/var/lib/decant/trivy",
  "repositories": [
    {"id": "images", "ecosystem": "oci", "upstream": "https://registry-1.docker.io"},
    {"id": "charts", "ecosystem": "helm", "upstream": "https://charts.example.org"}
  ]
}
```

Route the entire `/v2/` prefix to the gateway, including `/v2/token`. Preserve the Authorization header. Use HTTPS for clients and upstreams. The gateway builds its login challenge from `gateway_url`. Both URLs must be origins without path prefixes. The repository ID `v2` is reserved when a registry is configured.

The upstream must support public reads, either directly or with a public bearer challenge. Decant accepts token endpoints on that origin and the Docker Hub token service for Docker Hub. It never forwards the client's Decant token upstream.

Install Trivy on the server's PATH and provision the database before accepting traffic. As the service user, run the following command and schedule updates before the database's `NextUpdate` time. Check the terms of the feeds you enable.

```sh
trivy image --cache-dir /var/lib/decant/trivy --download-db-only
```

The background worker scans verified image content offline. It picks up new database revisions and retries failed scans. Missing data leaves new scans pending. Results from an old or expired database are stale. A scan can populate the cache without authorizing any downloads.

## Pull through Decant

Issue a package token for the repositories the client needs. Supply its secret as `DECANT_TOKEN` from a credential store. Docker and Helm share one gateway host.

```sh
printf '%s' "$DECANT_TOKEN" | docker login packages.example.org --username decant --password-stdin
docker pull packages.example.org/images/library/alpine:3.22
printf '%s' "$DECANT_TOKEN" | helm registry login packages.example.org --username decant --password-stdin
helm pull oci://packages.example.org/charts/team/demo --version 1.0.0
```

## Interpret decisions

- Set the failure mode for both `oci` and `helm`. With fail-closed settings a first pull can be refused while the scan runs. Retry the pull after the scan completes. With fail-open settings, inspect the recorded reason for pending, stale or incomplete coverage.
- Image rules target SHA-256 digests. Decant checks the index and each distinct platform manifest. A blocked platform blocks the index. Nested indexes and unsupported artifacts are rejected. Every blob needs a previously admitted manifest for the same repository, image and client, and policy is checked again. Admissions last 30 minutes.
- A successful index GET lets the same client fetch its BuildKit provenance and SBOM manifests by digest. Each companion must reference a platform in that index. Decant checks the platform’s current policy for the companion and its blobs, keeps the original index bytes and scans only runnable images. Passing through an attestation does not verify its claims.
- Chart rules target the chart name and semantic version. Decant checks identifiable images through configured OCI origins. Templates, overrides, dependencies and missing or ambiguous image registries can leave coverage incomplete. Decant does not render templates. A blocked referenced image can block a chart even if the chart itself has no matching manual rule.
- Look up the request ID in the console to see what was checked at pull time. A new pull checks current tag targets. A chart pull cannot guarantee which images a later installation will render.

Run `scripts/slice-e2e/registry.sh` with Docker, Helm and a populated `TRIVY_CACHE_DIR` to exercise both clients against a disposable local registry. Set `E2E_REGISTRY_UI=1` to include Chrome checks with the web test dependencies installed.
