---
icon: decant/switch
---

# Rehearse one repository switch and rollback

Keep the previous route available. Use a disposable deployment and a separate client home for each attempt. A passing rehearsal does not authorize a production switch.

**Report-only serves even hard-blocked content, including malware.** Confirm the policy with the security owner before routing real traffic. If hard blocks must stay enforced, replay only synthetic traffic in isolation. Never execute content that a policy would block.

## Run the local rehearsal

Run [cutover.sh](https://github.com/OttawaCloudConsulting/decant-server/blob/main/scripts/slice-e2e/cutover.sh) once per client on a Linux test host. Leave loopback ports 19000 through 19005 free. The script needs Bash, Go, Python 3, OpenSSL, curl, jq, sqlite3 with JSON support, Perl, and GNU coreutils. Install the client for the selected row.

| Command | What the client reads | Extra requirements |
| --- | --- | --- |
| `scripts/slice-e2e/cutover.sh npm` | Exact npm version with install scripts disabled | npm |
| `DECANT_PYTHON=python3.12 scripts/slice-e2e/cutover.sh pip` | Wheel into an empty target | pip in that interpreter |
| `scripts/slice-e2e/cutover.sh maven` | Imported BOM during `validate` | Local Docker Engine with `maven:3.9-eclipse-temurin-21-alpine` already present and host networking |
| `scripts/slice-e2e/cutover.sh dotnet` | Exact NuGet package during restore | .NET 11 SDK |
| `scripts/slice-e2e/cutover.sh go` | Exact Go module version via `go mod download` | Go (already required by the script) |
| `scripts/slice-e2e/cutover.sh rubygems` | Exact gem version via `bundle install` | Ruby and Bundler |
| `scripts/slice-e2e/cutover.sh cargo` | Exact Rust crate version via `cargo fetch` | Cargo |
| `scripts/slice-e2e/cutover.sh docker` | Linux amd64 scratch image by tag, checked by digest | Disposable local Docker Engine on amd64, Trivy |
| `scripts/slice-e2e/cutover.sh helm` | OCI chart without image references | Helm with OCI support, Trivy |

For the registry rows, set `TRIVY_CACHE_DIR` to a [current Trivy cache](registry.md#provision-trivy-for-image-scanning). Allow space in `/tmp` for a private copy of its `db` directory. Docker must be able to pull from loopback. Use an empty test daemon. The script refuses existing trial tags, removes its own tags after pulls, and checks that the layer crossed the network. It never prunes the daemon.

The [local fixture](https://github.com/OttawaCloudConsulting/decant-server/blob/main/scripts/slice-e2e/cutover-fixture.py) serves two releases over HTTPS. The previous route goes straight to this origin. The new route goes through a TLS proxy to a fresh Decant instance. The script signs in a local operator and grants a service token only for `pilot`. It checks the source on a sign-in with a forged forwarding header and on pulls through the trusted proxy. It also tests an occupied configuration directory and interrupts a trial with SIGTERM.

Expect a final `PASS` for the selected client. The script reports the last attempted phase on stderr. Save stdout separately for each client. Raw tool output and credentials stay in a private temporary tree that the script removes on exit.

| Phase | Required evidence |
| --- | --- |
| `previous-cold`, `previous-warm` | Version 1.0.0 (`v1.0.0` for Go) arrives directly from the origin. |
| `cold`, `warm` | Decant delivers 1.0.0 (`v1.0.0` for Go). The first Docker pull can show `pass_through_pending` while the scan runs. |
| `report` | Decant delivers 2.0.0 (`v1.1.0` for Go) and records `artifact_served\|rule_block\|0`. Docker uses the resolved manifest digest as the version. |
| `filtered` | npm, pip, dotnet, rubygems, and cargo fail because the index withholds 2.0.0. The matching `metadata_filtered` group names the version, rule, and enforced block. |
| `deny` | The client fails and Decant returns 403 with `artifact_refused\|rule_block\|1`. For clients that stop at the index, a separate direct file request proves the 403. |
| `enforced` | Decant still delivers 1.0.0 (`v1.0.0` for Go) with `no_findings` and enforcement on. |
| `rollback` | The original profile reads 1.0.0 (`v1.0.0` for Go) again without a proxy request. The previous profile and unrelated file retain their checksums. |

Each decision line gives the client, phase, version, request ID, event ID, and event kind. Artifact lines also show the reason and enforcement flag. The script matches the HTTP status and request ID at the proxy to a new audit event for the expected source, repository, account, and package. The final paths and SHA-256 hashes identify the origin responses on rollback.

Compare successful runs on the same host and inputs. Each attempt starts with an empty client cache. Cold and warm mean the first and second read on that route. Only Decant caches upstream responses in this fixture. Times include client startup and, for container clients, Docker overhead. Upstream counts include origin GET and HEAD requests, including tag revalidation. Keep refusals and retries separate. Repeat with the real fallback on a test host before estimating pilot cost.

## Check the pilot host and identity provider

1. Record the repository ID, upstream, test account, previous URL, configuration checksums, rollback owner, and stop conditions. Rehearse [single-host recovery](recovery.md) separately. Confirm an allowed read through the previous route with an empty client cache.
2. Reproduce the intended ingress on the test host. Set `gateway_url` to the public HTTPS base. Strip any package path prefix once. For [Docker and Helm](registry.md), use an origin without a prefix and forward all of `/v2/`, including the token endpoint. Verify the chain and hostname from each client, including the Docker daemon. Loopback success cannot prove its production trust settings.
3. Limit `trusted_proxies` to the actual forwarding peers. Have the edge discard untrusted forwarding headers and each subsequent proxy append its peer. Restrict direct access to the listeners. Compare recorded sources with known clients on both sides of any allowed network boundary. Send a forged `X-Forwarded-For` from an untrusted test peer and confirm it cannot gain access.
4. Check the target issuer, `public_url`, callback `<public_url>/api/v1/auth/<id>/callback`, secret reference, and claim mappings. Sign in through that provider with a test user. Verify the mapped account, groups, and roles. Test an unauthorized account and the local break-glass path. Issue a pull token limited to the pilot repository and confirm another repository rejects it. The local rehearsal does not exercise the target provider. See [OpenID Connect sign-in](sign-in.md) for provider requirements, verification checks, and error codes.
5. Check advisory freshness, scanner availability, failure modes, and audit retention. Record exact versions, checksums, and manifest digests from a trusted source. Fetch every proposed import through Decant and verify those bytes and decisions. Never copy a legacy cache, catalog, or blob tree into Decant.

## Switch the test client and roll back

1. Create a new private directory with mode `0700`. Abort if it exists. Keep the original configuration in place. Use a temporary job or subshell and change only the selected repository. Keep credentials out of arguments, logs, and shell traces.
2. Point npm's `NPM_CONFIG_USERCONFIG` at a private npmrc with a path-scoped token. For pip, use `PIP_CONFIG_FILE` and clear inherited index overrides. For Maven, use `-s`, a matching server ID, and a mirror limited to the trial repository. For dotnet, use `--configfile` and preserve unrelated sources. For Go modules, set `GOPROXY=https://<decant>/go/` without appending `|direct`, and never put the pull token in the `GOPROXY` URL. Because Go reads `.netrc` literally and does not expand environment variables inside it, bind a dedicated variable such as `REHEARSAL_DIR` to the private `0700` directory from step 1 (for example, `REHEARSAL_DIR="$(mktemp -d)" && chmod 700 "$REHEARSAL_DIR"`), create a fresh `netrc` file inside it with mode `0600` from the start using `(umask 077 && printf 'machine %s login %s password %s\n' "<host>" "__token__" "$DECANT_TOKEN" > "$REHEARSAL_DIR/netrc")` (include `:port` in `<host>` if non-default), and select it for Go with `export NETRC="$REHEARSAL_DIR/netrc"` (or place `.netrc`, or `_netrc` on Windows, inside an isolated temporary `HOME`). Leave `GOSUMDB` at its default so Go verifies public module checksums directly against `sum.golang.org`. For private module paths, prefer `GOPRIVATE`, which both `GONOPROXY` and `GONOSUMDB` inherit when unset; setting `GONOPROXY` alone skips Decant while leaving public checksum database (`GOSUMDB`) lookups enabled. If you configure them separately instead of relying on `GOPRIVATE`, set both `GONOPROXY` and `GONOSUMDB`. An explicit `GONOPROXY` overrides `GOPRIVATE` for proxy selection, so only modules matching the effective `GONOPROXY` setting (explicit `GONOPROXY`, or `GOPRIVATE` when `GONOPROXY` is unset) bypass Decant. For Ruby gems with Bundler, bind `REHEARSAL_DIR="$(mktemp -d)" && chmod 700 "$REHEARSAL_DIR"`, create `"$REHEARSAL_DIR/bundle-app"`, and write the mirror and full repository URL credential key (`https://<host>/rubygems/` with `__token__:<token>`) directly into a mode `0600` Bundler config file rather than passing the token as a command-line argument to `bundle config set` or placing credentials in `Gemfile`: `(umask 077 && key=$(printf 'https://%s/rubygems/' "<host>" | tr '[:lower:]' '[:upper:]' | sed 's/\./__/g') && printf -- '---\nBUNDLE_MIRROR__HTTPS://RUBYGEMS__ORG/: "https://%s/rubygems/"\nBUNDLE_%s: "__token__:%s"\n' "<host>" "$key" "$DECANT_TOKEN" > "$REHEARSAL_DIR/bundle-app/config")`. Export both `BUNDLE_APP_CONFIG="$REHEARSAL_DIR/bundle-app"` and `BUNDLE_USER_CONFIG=/dev/null` (or an empty isolated file under `"$REHEARSAL_DIR"`) so neither existing user settings nor the project's `.bundle/config` interfere, along with `BUNDLE_USER_CACHE="$REHEARSAL_DIR/cache"`, `BUNDLE_USER_PLUGIN="$REHEARSAL_DIR/plugin"`, `BUNDLE_PATH="$REHEARSAL_DIR/vendor/bundle"`, `BUNDLE_DISABLE_SHARED_GEMS=true`, and `BUNDLE_RETRY=0`. For `gem`, isolate with `GEM_HOME="$REHEARSAL_DIR/gem-home"`, `GEM_PATH="$REHEARSAL_DIR/gem-home"`, `GEM_SPEC_CACHE="$REHEARSAL_DIR/spec-cache"`, and `--config-file "$REHEARSAL_DIR/gemrc"`, and pass `--clear-sources --source https://<host>/rubygems/` (avoid embedding tokens in command-line arguments or shared files; prefer Bundler with a private config file for authenticated Server repositories). Check `Gemfile` and `Gemfile.lock` for extra `source`, `git:`, or `path:` entries that bypass Decant. For Rust crates (Cargo), reuse the private `0700` rehearsal directory (`REHEARSAL_DIR="$(mktemp -d)" && chmod 700 "$REHEARSAL_DIR"`), isolate Cargo's cache and state with `export CARGO_HOME="$REHEARSAL_DIR/cargo-home"`, and create that directory with `mkdir -m 700 "$CARGO_HOME"` so the rehearsal never touches `~/.cargo`. Write `"$CARGO_HOME/config.toml"` (or a temporary file passed with `--config`, or a project-local `.cargo/config.toml`) that points `crates-io` at Decant and enables Cargo's token credential provider:

   ```toml
   [source.crates-io]
   replace-with = "decant"

   [registries.decant]
   index = "sparse+https://<host>/cargo/"
   credential-provider = "cargo:token"
   ```

   Export the repository-scoped pull token in `CARGO_REGISTRIES_DECANT_TOKEN` (never write the token into a tracked file) and run `cargo fetch --locked` so Cargo pulls cleanly through Decant Server without modifying `Cargo.lock` or touching `~/.cargo`. Note that `cargo fetch --locked` requires an existing, up-to-date `Cargo.lock`; for projects without a lockfile or automated rehearsals using a fresh manifest, run `cargo fetch` without `--locked`. To catch routes that bypass Decant, check Cargo configuration files (`.cargo/config.toml`) for `[registries]` and `[source]` overrides, `Cargo.toml` manifests for dependency `registry`, `git`, and `path` fields, and `Cargo.lock` for resolved sources. For Docker or Helm, use a private `DOCKER_CONFIG` or `--registry-config` and change only the intended pull reference. Check lockfiles for URLs that bypass the route.
3. On the isolated instance, create an exact block rule for the selected repository, test consumer, and synthetic blocked version. Save the rule ID. As Admin, open **Settings**, select only the trial repository under **Report-only repositories**, and choose **Save settings**. Preserve the previous selections for other repositories.
4. Run both reads with fresh caches. Match proxy request IDs to `GET /api/v1/requests/{id}` with an authorized account. Check the event IDs, consumer, version, rule, outcome, and source. Compare the results with the previous route. Investigate unexpected pass-throughs, missing evidence, or downloads outside the intended host.
5. Clear only the trial checkbox and save. Confirm the blocked read fails for the recorded policy reason and the allowed read still works. Record each client separately. Stop on any mismatch.
6. End the override even after interruption. Restore the previous job inputs and image or chart references. Re-run the allowed read with an empty cache and verify its digest and route. Compare the original checksums and test an unrelated repository. Revoke trial credentials, remove the temporary rule, and restore the recorded test settings. If any step remains unverified, keep that repository on its previous route.
