---
icon: decant/layers
---

# Pull container images and Helm charts

Decant serves read-only Open Container Initiative (OCI) registries on its gateway listener, the endpoint where package clients connect. Configure a separate repository ID for each upstream registry and ecosystem (`oci` for container images and `helm` for Helm charts). Decant's first Helm transport is OCI, and clients must specify a chart version on every pull.

## Configure the gateway

Add these fields to an existing server configuration while keeping any repositories you already configured. Replace the example chart upstream with a registry your gateway can reach.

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

When routing traffic to the gateway, follow these requirements:

- Route the entire `/v2/` path prefix to the gateway, including `/v2/token`.
- Preserve the `Authorization` header on requests forwarded to the gateway.
- Use Hypertext Transfer Protocol Secure (HTTPS) for both clients and upstreams.
- Set `gateway_url` and each repository's `upstream` to an origin without a path prefix. The gateway builds its login challenge from `gateway_url`.
- Do not use `v2` as a repository ID; it is reserved whenever a registry is configured.

Each upstream registry must support public reads, either directly or through a public bearer token challenge. Decant accepts token endpoints hosted on the upstream's origin, as well as the Docker Hub token service for Docker Hub. It never forwards the client's Decant token upstream.

## Provision Trivy for image scanning

Decant scans container images offline with Trivy. Install Trivy on the server's `PATH` and download its vulnerability database before accepting traffic. Run the download command as the service user:

```sh
trivy image --cache-dir /var/lib/decant/trivy --download-db-only
```

Schedule updates before the database's `NextUpdate` time, and check the terms of the vulnerability feeds you enable.

Decant's background worker scans verified image content offline. It picks up new database revisions automatically and retries failed scans. Missing vulnerability data leaves new scans pending, and results from an old or expired database are marked stale. A scan can populate the cache without authorizing any downloads.

## Issue tokens and pull through Decant

Issue a package token (a pull credential created in Decant) for the repositories the client needs.

For Helm charts, Decant checks the container images a chart names against every configured OCI repository. To see full chart decisions—including why a chart was blocked—the client's token must cover both the chart repository and every image repository the chart uses, such as `"repositories": ["charts","images"]`. If clients use anonymous access instead of a token, anonymous access must cover those image repositories too. Pulling a chart never grants access to its images, and image bytes are never served through a chart pull.

Supply the token secret as `DECANT_TOKEN` from a credential store. Docker and Helm share one gateway host:

```sh
printf '%s' "$DECANT_TOKEN" | docker login packages.example.org --username decant --password-stdin
docker pull packages.example.org/images/library/alpine:3.22
printf '%s' "$DECANT_TOKEN" | helm registry login packages.example.org --username decant --password-stdin
helm pull oci://packages.example.org/charts/team/demo --version 1.0.0
```

## Understand policy decisions

### Failure modes

Configure the failure mode for both `oci` and `helm`.

- **Fail-closed** refuses pulls when scan results are unavailable. A first pull can be refused while a scan runs; retry the pull after the scan completes.
- **Fail-open** lets pulls proceed when scan results are unavailable. Inspect the recorded reason to see when coverage was pending, stale, or incomplete.

### Container images

Image rules target Secure Hash Algorithm 256-bit (SHA-256) digests. For a multi-platform index, Decant checks the index and each distinct platform manifest; a blocked platform blocks the entire index. Nested indexes and unsupported artifacts are rejected.

Every blob download requires a previously admitted manifest for the same repository, image, and client, and Decant checks policy again before serving the blob. Manifest admissions last 30 minutes.

A successful `GET` request for an index lets the same client fetch that index's BuildKit provenance and software bill of materials (SBOM) manifests by digest. Each companion manifest must reference a platform in that index. Decant checks the platform's current policy for the companion and its blobs, keeps the original index bytes unchanged, and scans only runnable images. Passing through an attestation does not verify its claims.

### Helm charts

Chart rules target the chart name and semantic version. When a chart is pulled, Decant checks identifiable images against every configured OCI repository, whatever repositories the caller is allowed to access. A blocked referenced image blocks the chart even if the chart itself has no matching manual rule, under both fail-open and fail-closed settings.

Decant does not render Helm templates. Templates, value overrides, chart dependencies, and missing or ambiguous image registries can leave coverage incomplete, and a chart pull cannot guarantee which images a later installation will render.

### When chart image details are withheld

If the caller's token—or anonymous access for the caller's network address—does not cover one or more of the configured OCI image repositories referenced by a chart, Decant still checks those images and blocks the chart whenever a referenced image is blocked, under both fail-open and fail-closed settings. However, Decant withholds the image details:

- The refusal response and the caller's audit event show only the decision effect and the reason `image_details_withheld`.
- They omit the blocked image, image list, missing images, coverage digest (the digest recording the resolved image set), finding IDs, severity, matching rule, and any `Retry-After` header.
- The stored audit event keeps only the chart's digest and reference, so administrators viewing it also see the withheld version.

Because the full image details are not stored on a withheld pull, several features behave differently for it:

- **Explain** (the console breakdown of why a request was allowed or refused) and **Helm exceptions by request ID** (creating a chart policy exception from a recorded pull) do not work for pulls whose details were withheld. Existing tokens cannot be updated with additional repositories. To get a full decision, create a new package token that covers the chart repository and every image repository the chart uses, log Helm in with that token's secret, and pull the chart again. Revoking the old token is optional.
- The **fail-open dashboard** (pulls allowed while scan data was pending, stale, or incomplete) omits withheld pulls.
- The **impact dashboard** (estimating how policy changes affect past pulls) and **rule dry-run** (testing a draft rule against past pulls) count withheld pulls as unavailable coverage.

No image access is granted by pulling a chart, and image bytes are never served through a chart pull.

### Inspecting decisions in the console

Look up a pull's request ID in Decant's web console to see what was checked at pull time, unless image details were withheld. Each new pull checks current tag targets.

## Verify against a local registry

Run `scripts/slice-e2e/registry.sh` with Docker, Helm, and a populated `TRIVY_CACHE_DIR` to test both clients against a disposable local registry. Set `E2E_REGISTRY_UI=1` to include Chrome checks once the web test dependencies are installed.
