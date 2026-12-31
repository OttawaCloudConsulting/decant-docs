---
icon: decant/pulse
---

# How a package request works

A single Decant service exposes a gateway for package clients and a management Application Programming Interface (API) for the web console. The gateway serves npm, Python Package Index (PyPI), Maven, NuGet, Go modules, Open Container Initiative (OCI) images, and Helm charts. The management API controls access, rules, and exceptions.

## Supported ecosystems and limits

Decant Server requires you to declare each repository in `config.json`; Decant Desktop preconfigures the default public upstreams shown below.

| Ecosystem | Identifier | Decant Desktop default upstream | Vulnerability feed | Software Bill of Materials (SBOM) Package Uniform Resource Locator (PURL) |
| --- | --- | --- | --- | --- |
| npm | `npm` | `https://registry.npmjs.org/` | Open Source Vulnerabilities (OSV) `npm` | `pkg:npm` |
| PyPI | `pypi` | `https://pypi.org/` | OSV `PyPI` | `pkg:pypi` |
| Maven | `maven` | `https://repo.maven.apache.org/maven2/` | OSV `Maven` | `pkg:maven` |
| NuGet | `nuget` | `https://api.nuget.org/` | OSV `NuGet` | `pkg:nuget` |
| Go modules | `go` | `https://proxy.golang.org/` | OSV `Go` | `pkg:golang` |
| OCI images | `oci` | `https://registry-1.docker.io` | Trivy vulnerability database | — |
| Helm charts | `helm` | Configured per repository on Decant Server | Referenced OCI image scans (Trivy) | — |

Go modules support (`go`) has five current limits:

- **No private upstreams needing credentials:** Decant does not send authentication credentials to upstream Go module proxies.
- **No `.zip` redirects outside Google's storage bucket:** Decant follows a single HTTPS redirect for a module `.zip`, and only to `https://storage.googleapis.com/proxy-golang-org-prod/`, the bucket used by `proxy.golang.org`. This address is not configurable. Alternate module proxies that serve `.zip` files directly are unaffected, but one that redirects `.zip` downloads to any other origin is unsupported, and those downloads fail with Hypertext Transfer Protocol (HTTP) `502`.
- **No checksum database (`sumdb`) proxying:** Requests under `/sumdb/` return HTTP `404` so the `go` command verifies module checksums directly against `sum.golang.org`.
- **No `stdlib` or `toolchain` advisory matching:** `golang.org/toolchain` is served like any other Go module and is not matched against OSV `stdlib` or `toolchain` entries.
- **No `go.sum` upload format:** **Check a file** (the console tool that checks an uploaded lockfile or SBOM) does not parse `go.sum` directly; generate and upload a CycloneDX JavaScript Object Notation (JSON) SBOM containing `pkg:golang` PURLs instead.

## From request to response

1. The gateway identifies the consumer and repository. It checks access before serving data.
2. The ecosystem adapter interprets the client request and identifies the package, version or digest.
3. Decant combines locally available findings with the current rules and exceptions. The decision can differ for two consumers requesting the same cached bytes.
4. The gateway applies the decision, records the audit event and serves or refuses the request. Report-only mode records what enforcement would have done.

A cache hit saves an upstream transfer. It does not exempt a request from policy checks.

## Missing findings

Background work synchronizes advisory data and scans images. A request can arrive while a scan is pending or after a feed has gone stale. Check the configured failure mode for each ecosystem. A fail-open policy can permit a pull with incomplete data. A fail-closed policy can interrupt installs until data recovers. Monitor [data freshness](alerts.md) and test both outcomes before cutover.

## State and recovery

SQLite holds configuration state, policy, findings and audit records. A separate blob store holds content. Back up the stopped instance and restore both stores together using the [recovery procedure](recovery.md). An audit export cannot replace a backup.

## Measured overhead

The table below tracks measured proxy overhead per ecosystem so operators can estimate added latency and total install time. Each Go modules figure was measured on an Advanced Micro Devices (AMD) Ryzen 7 7840HS host running Linux `x86_64` with Go 1.27.5 across 10 samples per workload, using an offline recorded upstream and a pinned OSV `Go` export. Added latency compares warm-cache responses from Decant against a fast local static upstream at the median (`p50`) and 95th percentile (`p95`).

| Ecosystem | Workload | Date | Version | Added latency | Client run time |
| --- | --- | --- | --- | --- | --- |
| `go` (Go modules) | Warm metadata (`github.com/aws/aws-sdk-go` `/@v/list`, 1,865 versions / 16 KB, and `/@latest`, with 0 findings and with 50 matching ranges); cold client run (`go mod download` on `scripts/slice-e2e/lockfiles/go-load/`, 109 distinct `.zip` files, ~`95 MiB` / `94.88 MiB`, `99,487,698` bytes total) | `2026-12-30` | Decant Server `16e09e8c` (`v0.24.2-0.20261230201440-16e09e8c0afc`), cherry-picked onto the feature branch as `e5f2221` (Decant Desktop on Linux measured with the same implementation) | `github.com/aws/aws-sdk-go` `/@v/list`: `99.1 µs` `p50` (`372 µs` `p95`) with no findings and `102.4 µs` `p50` (`370 µs` `p95`) with 50 ranges; `/@latest`: `106.4 µs` `p50` (`353 µs` `p95`) with no findings and `105.6 µs` `p50` (`412 µs` `p95`) with 50 ranges; small module `rsc.io/quote`: `66.1–78.8 µs` `p50` (`103–138 µs` `p95`) | `1.556 s` through Decant Server vs `1.463 s` direct (`+93 ms` / `+6.4%` across 109 `.zip` files); `1.538 s` through Decant Desktop on Linux |
